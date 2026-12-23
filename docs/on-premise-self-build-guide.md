# IronGate on-premise: build it yourself

This is the plan for you to implement. It is not a request to generate the system. The goal is a scanner you can defend in a design review, and a sequence that teaches the judgment behind each choice.

Read one phase, build only that phase, and do not start the next until you can answer that phase's "you understand this when" questions out loud without looking at this file.

## What you have today

[README.md](../README.md) and the [architecture diagram](architecture/irongate-architecture.svg) are the specification. The repository is four scaffolds and several empty files.

- [apps/core-vault-api](../apps/core-vault-api), [apps/scanner-worker](../apps/scanner-worker), and [apps/ops-finops-api](../apps/ops-finops-api) are NestJS 12 hello-world apps. Each listens on port 3000. Each is wired to NestJS Observe, which phones a public SaaS. That contradicts an air-gapped deployment.
- [apps/web-portal](../apps/web-portal) is the Angular 22 starter. Routes are empty.
- [infra/local-airgap/docker-compose.yml](../infra/local-airgap/docker-compose.yml), [infra/local-airgap/.env.example](../infra/local-airgap/.env.example), and both files in [policies/rego](../policies/rego) are empty.
- The root [package.json](../package.json) declares `packages/*`, and that directory does not exist. There are no Dockerfiles, migrations, or scan tests.
- `core-vault-api` already depends on the AWS SDK, `amqplib`, `pg`, `typeorm`, and the OpenTelemetry Node SDK. `scanner-worker` depends on the AWS SDK, `amqplib`, and `adm-zip`. Nothing calls them. `adm-zip` is the wrong library for untrusted archives, and client libraries in an app manifest invite the app to bypass its ports.

Treat the diagram as a target topology, not as a build order. Several boxes on it cannot exist in an air gap (Let's Encrypt, public DNS, CloudWatch, AWS Budgets, IRSA). The original drawing, [diagram (3).svg](architecture/diagram%20(3).svg), had a few errors. They are explained in [documentation-review-and-corrections.md](documentation-review-and-corrections.md) and fixed in the diagram linked above. If the drawing and this guide ever disagree again, this guide wins. Build the scan loop first. Add the cluster only after the loop is correct on one machine.

## The system in one story

A tenant user has a zip of Terraform and Kubernetes YAML. Those files are untrusted: they may contain real secrets, a zip bomb, or a path that tries to escape the unpack directory.

1. The user calls the Core Vault API. The API authenticates them and creates a scan row for their tenant. When the client asks for an upload URL, the API records the file size and SHA-256 the client declares, and returns a short-lived URL that can write exactly one object in the quarantine bucket.
2. The browser uploads the zip straight to MinIO. The API process never holds the bytes.
3. The browser calls "complete". The API sends a HEAD request for the object: it must exist, and its size must match the declared size and stay under the cap. The API does not download the bytes, so it cannot check the SHA-256. The worker does that. In one database transaction, the API marks the scan queued and inserts an outbox row.
4. A relay publishes that row to RabbitMQ as `scan.requested`, and only then marks it published. The worker, a different process with no public port and no database credentials, consumes the message.
5. The worker downloads the zip to a size-capped temporary file and checks the declared SHA-256. A separate parser process, with no network and no credentials, unpacks it under hard limits. The worker runs the secret rules and OPA, and writes a JSON report to the verified bucket. Findings do not contain the raw secret. The original zip stays in quarantine.
6. The worker publishes `scan.completed`, which carries the report location, and only then acknowledges `scan.requested`.
7. The API consumes `scan.completed` and validates the report. In one transaction it writes the findings, the final status, and an audit event, then acknowledges the message. Postgres is the source of truth. The portal reads status from the API, never from the bucket.

If you cannot draw this from memory, you are not ready to add Kong, Kubernetes, or FinOps.

```mermaid
flowchart LR
  portal[AngularPortal]
  api[CoreVaultApi]
  db[Postgres]
  minio[MinIOQuarantine]
  outbox[OutboxRelay]
  rabbit[RabbitMQ]
  worker[ScannerWorker]
  parser[SandboxedParser]
  opa[OPA]
  verified[MinIOVerified]

  portal -->|"create, then complete"| api
  portal -->|"pre-signed upload"| minio
  api --> db
  api -->|"HEAD only"| minio
  db --> outbox
  outbox -->|"scan.requested"| rabbit
  rabbit -->|"scan.requested"| worker
  worker -->|"download"| minio
  worker --> parser
  worker --> opa
  worker -->|"report"| verified
  worker -->|"scan.completed"| rabbit
  rabbit -->|"scan.completed"| api
  api -->|"read report"| verified
```

Scan states, and the only legal moves:

```mermaid
stateDiagram-v2
  [*] --> requested
  requested --> uploadIssued
  requested --> expired
  uploadIssued --> queued
  uploadIssued --> rejected
  uploadIssued --> expired
  queued --> completed
  queued --> rejected
  queued --> failed
```

`rejected` means permanent: the input is hostile or invalid. That covers a size mismatch found at complete, and a checksum mismatch or an archive-bomb found by the worker. `failed` means the platform broke: the worker kept crashing, or retries ran out. A human or a retry policy may look at it. `expired` means the URL died and nobody completed the upload. Illegal transitions throw in the domain, before any database call.

There is no persisted `uploaded` state, because `complete` moves the scan to `queued` in the same transaction. A state nobody can observe is noise. There is no persisted `scanning` state either, because only the API writes scan rows, and the worker has no database credentials. If you want a "scanning" badge later, have the worker publish a `scan.started` event and treat it as a display hint, not as a state the domain depends on.

## What "best" means here

Best means the smallest system that preserves the invariants below, with a place to add AWS later without rewriting the scan rules. It does not mean every box on the diagram in the first month.

Invariants, in priority order:

- Untrusted bytes never enter the API process.
- The code that parses untrusted archives holds no database credentials, no cloud credentials, and no network access.
- A tenant can never read or enqueue another tenant's scan. The database enforces this, not only the query you remembered to filter.
- A redelivered message does not create a second set of findings.
- A hostile archive cannot overwrite host files, fill the disk, or run as code.
- A finding does not become a second copy of the secret.
- A crash between "saved" and "published", or between "saved" and "acknowledged", loses nothing and duplicates nothing.
- The air-gap profile makes no call to the public internet.

Anything that does not protect one of these is a later phase, however prominent it is on the diagram.

## Decisions and the tradeoffs that produced them

Each decision names the alternatives and what you are refusing. Reverse a decision only when the reason in "reverse if" becomes true, not because a new tool looks cleaner.

### 1. Docker Compose before k3s

Choice: one Compose project on your machine for Postgres, MinIO, RabbitMQ, and OPA. The apps run on the host, against those ports, until the scan loop is tested. Then the same images move to k3s.

You refuse k3s first. A cluster teaches certificates, CNI, storage classes, and image pulls. None of those fail a test that says "zip slip was rejected". You will spend weeks debugging the platform and learn nothing about the product. You also refuse a pure in-memory fake for the whole system. Fakes are for unit tests. The integration test has to hit real Postgres and real MinIO, because RLS and pre-signed URLs do not exist in a mock.

Compose does not prove the production security boundary. There is no NetworkPolicy. A container can still reach the internet unless you add that later. Do not tell yourself the laptop is air-gapped just because the README uses that word.

Reverse if: you already have a k3s cluster you can reset in minutes, and you are practicing deployment rather than the scan. Even then, keep the domain tests free of the cluster.

### 2. One vertical slice before the rest of the diagram

Choice: the first finished thing is "authenticated user uploads a zip and sees findings". Not the portal, not FinOps, not Kong, not DNS.

You refuse to scaffold every service in parallel. Three Nest apps that return "Hello World" feel like progress and teach nothing. `ops-finops-api` has no honest data source until something records scan duration and bytes. Store those two numbers on the scan row now. Build the FinOps API when a cluster actually exports cost.

Reverse if: a paying constraint forces a UI demo before the API is safe. Even then, the UI must talk to the real state machine, not a mock that skips quarantine.

### 3. A few ports, not a port per function

Choice: a `packages/domain` library with no Nest imports, plus ports only for things that change between your laptop, on-prem, AWS, and tests.

Ports: `StoragePort`, `QueuePort`, `SecretPort`, `PolicyPort`, `ScanStore`, `Clock`, `IdGenerator`.

You refuse to wrap every function in an interface. A port you never fake and never swap is noise. The state machine is not a port. It is the domain. If it imports `@nestjs/common`, you cannot test a transition without booting a framework, and you will stop testing transitions.

The AWS SDK already sitting in the Nest apps is the failure mode this decision prevents. Adapters live in `packages/adapters-onprem`. The apps wire them in. The domain never imports MinIO, amqplib, or AWS.

Reverse if: a port has only one implementation and no test double after the slice is done. Delete it.

### 4. Direct upload to object storage

Choice: MinIO, two buckets, `quarantine` and `verified`. The API returns a pre-signed POST policy, and the browser uploads with it.

Alternatives and why they lose:

- The API accepts the multipart file. Simple, and it destroys the main security property. One large or slow upload occupies API memory and disk. The process that holds your database credentials also holds untrusted bytes.
- Store the zip in Postgres. The metadata and the bytes commit together, which is attractive, and it will not survive a 200 MB archive, a backup, or a later move to S3.
- A shared folder on disk. Fastest on a laptop, and it teaches a storage API you cannot take to AWS or to a second node.

Pre-signed URLs are capabilities. Bind them: object key `tenants/{tenantId}/scans/{scanId}/source.zip`, expiry of a few minutes, content type, and a maximum size. A pre-signed PUT enforces size only if you sign the exact `Content-Length`. A pre-signed POST policy can enforce a range with `content-length-range`, which is why this guide uses POST. Always check the size again with HEAD on complete, and reject a mismatch. The bucket is not public. Nobody lists it. The API can sign uploads, HEAD quarantine objects, and read reports from verified. The worker can read quarantine and write verified.

The browser uploads from the portal's origin to MinIO's origin, so the bucket needs a CORS rule that allows the portal origin to POST. Allow only that origin. A wildcard CORS rule lets any website use a URL that leaks.

Reverse if: you are building a CLI that already runs inside the trust boundary and the files are tiny. The product in the README is not that CLI.

### 5. The client completes the upload; the bucket webhook is not the trigger

Choice: after the upload, the client calls `complete`. The API heads the object and writes the outbox in the same transaction as the status change.

A MinIO `ObjectCreated` webhook looks decoupled and is a bad primary trigger. Events are at-least-once, so the same upload can start two scans. An event carries no caller and no correlation id. A misconfigured webhook fails silently. You would debug "the scan never started" with no request to look at. The diagram draws this webhook and a queue publish from the API side by side. Keeping both would start every scan twice, which is why this guide removes the webhook.

The hole you must name, and not pretend is solved: the client can upload and die before `complete`. The object sits in quarantine forever. A later sweeper lists `uploadIssued` scans older than the URL TTL, heads the key, and either completes or marks `expired`. Do not build the sweeper in the first slice. Write the state `expired` and the sentence above into the domain notes so you do not discover the hole in production.

Reverse if: you have no client you control (a bucket you do not issue URLs for). Then the webhook becomes the trigger, and you still verify the object before enqueue, and you still dedupe.

### 6. The outbox is the guarantee; RabbitMQ is only the transport

Choice: `scan.requested` is a row committed with the status change. A relay reads unpublished rows, publishes with publisher confirms, then marks them published. RabbitMQ carries the message to the worker. There is a dead-letter queue.

Publishing straight to RabbitMQ from the request handler is the bug this exists to kill. Two failures:

- Database commits, publish fails: the scan sits in `queued` forever.
- Publish succeeds, database rolls back: the worker scans a scan that does not exist.

The outbox makes those one transaction. The remaining failure is "published, crashed before marking published", which delivers twice. That is acceptable only because the consumer is idempotent. Exactly-once delivery is not a real broker feature. You build the effect of it with a unique key.

The relay selects unpublished rows with `FOR UPDATE SKIP LOCKED`. When you run two API replicas, each relay then claims different rows instead of both publishing the same row. Duplicates are still possible after a crash. `SKIP LOCKED` only stops the routine case.

RabbitMQ rather than "the worker polls the outbox": the worker has no database credentials at all (decision 19), so it cannot poll a table, and you want a transport you can later swap for SQS behind `QueuePort`. Keep the relay next to the API.

The return path does not need an outbox. The worker has no database, so it has no dual write. Its only side effects are overwriting one report object at a fixed key and publishing `scan.completed`. Both are safe to repeat.

Postgres `FOR UPDATE SKIP LOCKED` as the queue, with no RabbitMQ, is a legitimate smaller system. You refuse it here because the worker would need database access to claim jobs, and keeping the worker away from the database is a security decision. The cloud twin is SQS. You are allowed to use an in-memory `QueuePort` in unit tests. Do not use it as the integration environment.

Reverse if: you are still alone on one machine after the slice works and RabbitMQ is only failing your dev setup. Then a Postgres-backed `QueuePort` is an adapter, not a domain change. Keep the port.

### 7. Acknowledge only after the next step is durable, and split permanent from transient errors

Choice: every consumer acknowledges a message only after its own result is durable somewhere else. Prefetch is 1 until you have measured memory.

- The worker writes the report object, publishes `scan.completed` with publisher confirms, and only then acknowledges `scan.requested`.
- The API commits findings, status, and audit event in one transaction, and only then acknowledges `scan.completed`.

Acknowledging first loses work if you crash in between: the broker has forgotten the message, and the result was never stored. Acknowledging last can redeliver. Redelivery is safe because the worker's outputs are repeatable and the API's commit is guarded: `UPDATE scans SET status = ... WHERE id = $1 AND status = 'queued'` updates zero rows the second time, and the API then acknowledges without inserting findings again.

Classify errors, or you will retry a zip bomb until the disk fills:

- Permanent: illegal archive, checksum mismatch, budget exceeded. The worker publishes `scan.completed` with status `rejected` and a stable code, then acknowledges. It does not retry.
- Transient: MinIO down, OPA timeout, broker unavailable. The worker waits, with a delay that grows on each attempt, and then rejects the message with requeue. RabbitMQ redelivers a requeued message immediately, so the backoff has to come from the worker. A delayed-retry queue (a queue with a message TTL that dead-letters back to `scan.requested`) is the later, cleaner form.

Retries need a cap the broker enforces, because a worker that crashes cannot count its own attempts. Declare `scan.requested` as a RabbitMQ quorum queue with a delivery limit and a dead-letter exchange. A classic queue does not track delivery counts reliably. The API consumes the dead-letter queue and marks the scan `failed` with code `worker_exhausted`. Without that consumer, a message that crashes every worker sits in the dead-letter queue while the scan shows `queued` forever.

Reverse if: you cannot tell permanent from transient for a new dependency. Then the safe default is retry with a hard cap, never infinite retry.

### 8. Row-level security, with one function that is allowed to touch the database

Choice: one Postgres database, shared schema, RLS on every tenant table. The application role does not own the tables and does not have `BYPASSRLS`. Migrations run as the owner. Application code gets a database handle only from `withTenant(tenantId, fn)`, which opens a transaction and runs `SELECT set_config('app.tenant_id', $1, true)` before any query. `true` means the setting dies at the end of the transaction.

Alternatives:

- A `WHERE tenant_id = ?` you remember to write. You will forget one, in a join, and leak data. RLS is the backstop, not a substitute for also writing the predicate. Write both.
- A database per tenant. Strongest isolation, and it makes migrations, connections, and "list all tenants" a product of their own. Wrong at this size.
- A schema per tenant. Migrations times N, and `search_path` bugs that look like cross-tenant leaks.

The traps that make RLS a false sense of safety:

- The table owner bypasses RLS. If the app connects as the owner, you have no RLS.
- A superuser bypasses RLS. The app is not a superuser.
- `SET` at session level breaks under a transaction-mode pooler, because the next request inherits the previous tenant. `SET LOCAL` / `set_config(..., true)` does not. Do not "optimize" this away.
- A forgotten `withTenant` must fail closed. No helper that runs a query without a tenant. Write the policies with `current_setting('app.tenant_id', true)`, which returns NULL when the setting is missing, so a forgotten tenant matches no rows instead of raising a confusing error. Tests: connect as the app role with no tenant set and assert every read returns zero rows and every write throws.
- RLS protects you from your own bugs, not from a compromised process. Whoever holds the app role's password can call `set_config` with any tenant id. That is why the worker, which parses hostile input, gets no database credentials at all. RLS cannot make a stolen credential safe.

Two jobs legitimately need rows from more than one tenant. Design them in now, or you will "fix" them later by giving the whole app `BYPASSRLS`:

- Authentication. When a request arrives, you do not know its tenant until you find its API key. Do the lookup through one `SECURITY DEFINER` function, `auth_lookup(key_hash)`, which returns only the tenant id and the key's permissions. Pin its `search_path`. The app role can execute that function and cannot select from `api_keys` directly.
- The outbox relay. It publishes unpublished rows for every tenant. Run it as a separate `relay` role that has grants on `outbox` only and a policy that lets it see every outbox row. It cannot read scans or findings.

The tenant is the isolation key. Users belong to a tenant. Do not put `user_id` in the RLS policy. Two users in one tenant are an authorization problem, solved in the API, not a database isolation problem.

Reverse if: a regulator requires physical separation. That is a second deployment profile, not a rewrite of the scan state machine.

### 9. Drizzle, not the TypeORM already in package.json

Choice: Drizzle for migrations and queries inside `withTenant`. Remove the unused `typeorm` dependency. Do not upgrade it "because it is already there".

The ORM is not the important decision. The transaction wrapper is. TypeORM's repository pattern makes it easy to run a query on a connection that never set the tenant. Drizzle is closer to SQL, which is what you want while you are learning RLS. Raw SQL would teach you more and slow every feature down. You refuse raw SQL as the application default, and you keep one raw-SQL test that proves RLS with `psql` as the app role, so you are not trusting the ORM to tell you the truth.

Reverse if: you already know TypeORM deeply and you still funnel every query through `withTenant`. A dependency that happens to be in the scaffold is not that knowledge.

### 10. The API authenticates requests; Kong does not get a vote yet

Choice: first client is curl with `Authorization: Bearer` and a hashed API key stored for one seeded tenant. Passwords are not stored. The key is shown once. The database stores a hash.

When the Angular app arrives, the browser uses an httpOnly, Secure, SameSite cookie issued by the API. The API key remains for automation. The long-lived token does not live in `localStorage`. That is the common SPA mistake: any script on the page can read it. A cookie brings back cross-site request forgery, so state-changing routes also require a CSRF token or a custom header the browser will not send cross-site. SameSite alone is a strong default, and it is not the whole defense.

You refuse, for now: Keycloak or any OIDC provider, JWT in the browser, and Kong as the only authenticator. An identity provider before a second user is a month of login screens and no scanner. Kong, later, may check the same credential again. If Kong is the only check, the local Compose profile and every port-forward are wide open.

401 means "no usable credential". 403 means "the credential is valid, and it lacks permission for this action", for example a read-only key that tries to create a scan. Another tenant's scan is 404. Row-level security already makes that row invisible, and a 403 would confirm that the id exists. Do not collapse these three.

Reverse if: you have a real second organization to sign in. Add OIDC behind an `IdentityPort`. Do not sprinkle `jsonwebtoken` through the controllers.

### 11. OPA as a server, policies in the repo

Choice: the worker sends a small JSON document to OPA and puts the violations OPA returns into the report. Policies live in [policies/rego](../policies/rego) and load into OPA at startup. The first two are the files that are empty today: a Kubernetes pod that is privileged or mounts the host path, and a Terraform S3 bucket that is world-readable.

You refuse to encode those rules as TypeScript `if` statements. Security review of policy then requires a worker release. You also refuse to start by embedding a Rego interpreter inside the worker. A separate OPA gives you decision logs and a policy change that does not rebuild the scanner. The cost is a network hop and one more container. That cost is worth it as soon as the rule is real.

`PolicyPort` in unit tests returns a fixed decision. The policies have their own unit tests: Rego ships a test runner, so write `*_test.rego` files and run `opa test policies/rego`. The integration test hits real OPA with the real files. A policy you have not executed against a fixture does not exist.

In Compose, OPA is its own container. In Kubernetes, run it as a sidecar in the worker pod, reached on localhost. The worker's network policy then does not need another destination, and the policies still deploy separately from the scanner code.

One bad YAML file is a finding (`unparseable`), not a crash of the whole scan. A hostile archive is `rejected` before parsing.

Reverse if: policy evaluation must happen with no network at all inside a tighter sandbox. Then compile the same Rego to WASM behind the same port. The policies do not move.

### 12. Static text only; do not run Terraform or kubectl

Choice: parse YAML and HCL statically, evaluate Rego, run secret rules. Do not run `terraform plan`, Helm, or Kubernetes apply.

"Scan IaC" sounds like it wants a plan. A plan executes provider plugins, needs credentials, and can phone home. That is a sandbox product: separate kernel, no network, seccomp, thrown away every run. It is not this phase, and it is not a Nest function call.

Static means you evaluate what is written, not what would be deployed. Be honest about what that misses, so the product does not claim more than it checks:

- Terraform. Convert HCL to JSON with a parser such as `hcl2json` (there is a WebAssembly build for Node), and give OPA that JSON. Variables, modules, and expressions are not resolved. A bucket whose ACL is `var.acl` cannot be judged. Record it as `not_evaluated`. Do not count it as a pass.
- Kubernetes manifests. Parse multi-document YAML with a safe schema and an alias limit (the `yaml` package's `maxAliasCount`), so a "billion laughs" file cannot exhaust memory.
- Helm charts. Files in `templates/` are Go templates, not YAML, until Helm renders them, and rendering is out of scope. Run the secret rules on them as text. Skip OPA on them, and record them as `not_evaluated` rather than `unparseable`. Otherwise every chart floods the report with false parse errors. `values.yaml` is real YAML, and it gets both the secret rules and OPA.

Reverse if: a customer requirement is "fail the pipeline the way `terraform plan` would". Budget an isolated runner, and do not put it in the API pod.

### 13. Validate the archive before extracting it, count real bytes, and parse in a separate process

Choice: the worker downloads the zip to a temporary file and stops at the maximum compressed size. It then reads the zip's central directory with a library that validates entries without inflating them (`yauzl` is one example), and rejects the archive before writing any file when it breaks a rule: too many entries, a declared total uncompressed size over budget, an absolute path, a `..` segment, a symlink, path depth over the limit, or a nested archive in the first version. Only then does it extract, counting the bytes that actually come out of each entry, and abort the moment the real total crosses the budget.

Three tempting shortcuts, and why each one fails:

- `adm-zip` inflates entries in memory and does not enforce these limits. It is how scanners get owned by the files they scan.
- "Stream the zip from the first byte" trusts the local file headers. A zip's authoritative index is the central directory at the end of the file. Attackers build archives where the local headers and the central directory disagree, and those archives exist to defeat streaming scanners.
- "Check the declared sizes and stop there" trusts numbers the attacker wrote. A zip bomb lies about its uncompressed size. The declared size is a cheap early reject. The byte count during extraction is the real guard.

Zip slip writes `../../` outside the work directory. A zip bomb claims gigabytes from a few kilobytes. Nested archives multiply both. Symlinks point at `/etc/passwd` or at the worker's own files.

Privilege separation. Unpacking and parsing run in a child process, not in the worker process that holds credentials. The child receives only the path of the temporary file and a work directory. It gets an empty environment, a memory limit, a CPU time limit, and a wall-clock timeout. It writes its result (files, matches, parsed documents) as JSON on stdout. The worker validates that JSON against a schema and a size cap before using it, because a compromised parser controls what it prints. The worker then computes the HMAC fingerprints and calls OPA. The parser never sees the HMAC key.

Be precise about what this buys you in each phase. On your laptop, a child process with an empty environment keeps secrets out of the parser's environment, which prevents accidental leaks. It does not stop a parser exploit that runs as the same user from reading the parent's files or making network calls. Phase G closes that gap: the parser runs as a different user that cannot read the credential files, and with no network. The README's "network-isolated" promise is satisfied in Phase G, not before. Write that down so you never claim it early.

Delete the work directory and the temporary file in a `finally`. Cap how many scans a worker runs at once (prefetch 1 is the simple form).

Reverse if: you accept only archives you created yourself. You do not.

### 14. Findings store a fingerprint, never the secret

Choice: a finding has rule id, severity, path, line, a short redacted preview, and an HMAC of the matched value. The HMAC key comes from `SecretPort`. The raw secret is not in Postgres, not in logs, and not in the verified report.

The obvious approach copies the offending line into the finding so the UI can show it. The findings table is then a smaller, easier-to-query copy of every leaked credential, and it is the table your future admin UI will read. Quarantine can stay locked. The findings table will not.

Entropy on every string will flag minified JavaScript and commit hashes. You will train users to ignore the product. First rules: private-key headers, a handful of well-known token shapes, and high entropy only when the assignment's name matches secret, token, password, or key. Skip lockfiles. Record the rule id so you can delete a noisy rule without a schema change.

The verified bucket receives the JSON report. Quarantine keeps the original until a retention policy deletes it. Do not rewrite the customer's archive in this phase. A rewritten file destroys evidence and breaks the checksum they need during an incident. The README's phrase "write redacted file" is a later, explicit transformation that writes a new object and leaves the original in place.

Reverse if: a workflow truly needs a cleaned file as output. Write a new object. Never overwrite quarantine.

### 15. The hash chain detects editors, it does not detect a compromised writer

Choice: each audit event stores `prev_hash` and `hash = sha256(prev_hash + canonical_json)`. Canonical means UTF-8, sorted keys, no insignificant whitespace. The chain is per tenant.

A chain needs one writer at a time per tenant. Two concurrent requests for the same tenant both read the same `prev_hash`, both insert, and the chain forks. Take a per-tenant lock inside the transaction before reading the head: `SELECT ... FROM audit_heads WHERE tenant_id = $1 FOR UPDATE`, or `pg_advisory_xact_lock` on the tenant id. Then insert the event and move the head. Add a test that writes from two connections at once and verifies one unbroken chain.

This catches someone who edits a row in `psql` and does not recompute every following hash. It does not catch the API itself. The API holds the ability to write a fresh chain. Do not describe it as tamper-proof. Do not add a blockchain. A later improvement is to periodically sign the latest hash with a key the database host does not have, and store that signature outside Postgres.

Reverse if: you do not need to detect a DBA editing history. Then a plain append-only audit table, with grants that do not include `UPDATE` or `DELETE` for the app role, gets you most of the value. Keep the chain anyway if you want the practice; it is small once canonical JSON exists.

### 16. No SaaS telemetry on the air-gap path

Choice: structured JSON logs on stdout. Every line includes `timestamp`, `level`, `service`, `tenantId`, `scanId`, `correlationId`. No file bodies, no tokens, no secrets. Disable NestJS Observe in this profile. Do not point OpenTelemetry at a public collector.

You still need observability. A vendor is not what makes a log useful. Correlation id: the API accepts one from the client only if it matches a strict pattern and length, otherwise it generates one, and the queue message carries it. Reject odd characters so a client cannot inject extra log lines.

Loki and Fluent Bit, from the diagram, belong with the cluster. On the laptop, stdout is enough if the fields are stable.

Reverse if: this profile is explicitly allowed to reach a collector you run. The air-gap profile never is.

### 17. Secrets: a port now, Vault before a second machine

Choice: `SecretPort` is the only way to read the database password (API only), the finding HMAC key (worker only), and, later, the key that signs the audit chain head (API only). It has two adapters, and only two:

- An environment adapter, for your laptop, so you are not blocked on Vault unseal.
- A file adapter, everywhere else. It reads secrets from mounted files and reads them again when they change.

Something else puts the files there. In Compose, from Phase G, that is Vault Agent, which logs in to Vault and renders secrets to files. In Kubernetes, the External Secrets Operator (ESO) syncs them from Vault on-prem, or from AWS Secrets Manager on AWS, into Kubernetes secrets mounted as files. The application never imports a Vault client or the Secrets Manager SDK. The platform changes, and the adapter does not.

Run Vault with integrated storage (Raft), not dev mode. Vault dev mode puts a root token in memory and allows everything. It teaches the API and lies about operations. Real Vault has init, unseal, policies, and leases. The thing you are learning is this: the process must keep working when a secret rotates, and it must not log the value it just read.

An `.env` file without a port becomes the production design. That is the failure. The port is cheap. Running Vault on day one is not, and it will stall the scan loop.

Reverse if: you are studying Vault itself this month. Then start with Vault and Vault Agent now, and still keep the port.

### 18. Identity of rows and time

Choice: UUIDv7 for scan ids, so the primary key sorts roughly by time. Generate them in the application (the `uuid` package supports v7), because PostgreSQL 16 has no built-in v7 function. Inject `Clock` and `IdGenerator`. Tests pass a fixed clock. Do not call `Date.now()` inside the domain.

This looks fussy until a test fails at midnight or an id collision story gets invented in a review. The domain becomes a pure function of its inputs.

### 19. The worker is a different failure domain, and it has no database

Choice: `scanner-worker` is a separate process. It has no HTTP API. It does not run inside the API process "for convenience". It has no database credentials. It reads quarantine, writes verified, reads its HMAC key, and talks to the broker and OPA. The API is the only writer of scan state.

A parse crash, a memory spike, or a poisoned job must not take down upload and status. Separate processes give you that. Taking the database away from the worker gives you three more things:

- Blast radius. The worker is the component most likely to be exploited, because it handles hostile files. If it held a database role, row-level security would not contain it, because whoever holds the credential sets the tenant. Without the credential, an exploited worker cannot read other tenants' findings or API keys.
- One writer. The state machine is enforced in one process. You never debug two services disagreeing about a scan's status.
- Connections. Workers scale with the queue. Each one holding a Postgres connection pool is how you exhaust the database's connection limit during a traffic spike.

The cost is one more hop. The worker publishes `scan.completed`, and the API consumes it. The API treats the report as untrusted input. It checks that the report key is the expected `tenants/{tenantId}/scans/{scanId}/report.json`, that the scan is still `queued` for that tenant inside `withTenant`, and that the report matches its schema and size cap. A forged message for another tenant's scan fails those checks and writes nothing.

The diagram has the Ops & FinOps API consume the result queue and update scan status. This guide moves that job to the Core Vault API, because the service that owns the scans table should be the one that writes it, and scanning should not depend on the FinOps service being up.

### 20. Config fails closed

Choice: on boot, parse the environment with a schema. If a required value is missing, exit. Do not default the database URL to localhost in the production entrypoint. A default belongs only in `.env.example`, which is documentation.

The Observe scaffold defaults `YOUR_APP_KEY`. That is fail-open. You are refusing that pattern.

## Data you design before you write handlers

Write these down in `packages/domain` as types and a one-page note. Then generate the migration. Do not discover columns from the UI.

Tenant tables, all with RLS: `tenants`, `api_keys`, `scans`, `artifacts`, `findings`, `audit_events`, `audit_heads`, `outbox`. Remember the two deliberate exceptions from decision 8: the auth lookup goes through `auth_lookup(key_hash)`, and the relay role reads `outbox` across tenants.

`api_keys`: id, tenant id, key hash, key prefix (for display), permissions, created at, revoked at.

`scans`: id, tenant id, status, failure code, correlation id, idempotency key, declared byte size, declared sha256, actual byte size from HEAD, bytes scanned, scan duration, created at, updated at. Unique `(tenant_id, idempotency_key)`. `POST /scans` takes the key from an `Idempotency-Key` header, so a client that retries after a timeout gets the same scan back instead of a second one.

`artifacts`: scan id, purpose (`quarantine` or `verified`), bucket, object key, sha256, byte size.

`findings`: scan id, rule id, severity, path, line, redacted preview, fingerprint. Add a unique `(scan_id, rule_id, path, line, fingerprint)` as a second guard. The first guard is the conditional status update in decision 7, which stops a redelivered result before any insert.

`outbox`: id, tenant id, type, payload, created at, published at. The relay selects `published_at is null` with `FOR UPDATE SKIP LOCKED`.

`audit_events`: tenant id, scan id, sequence, type, canonical payload, prev hash, hash. `audit_heads`: tenant id, last sequence, last hash. That row is what the per-tenant lock in decision 15 locks.

Queue messages. No file bytes and no secrets in either one. Both carry `messageId`, `tenantId`, `scanId`, `correlationId`, and `idempotencyKey`.

- `scan.requested` adds: the quarantine object key, the declared size, and the declared SHA-256.
- `scan.completed` adds: the outcome (`completed` or `rejected`), the failure code if rejected, the report object key and its SHA-256, bytes scanned, scan duration, and finding counts by severity. The findings themselves live in the report object, not in the message. Brokers cap message size, and a large archive can produce thousands of findings.

API, first slice, all under `/api/v1/vault`:

- `POST /scans` creates a row in `requested` and returns the id.
- `POST /scans/:id/upload-url` takes the declared size, SHA-256, and content type. It moves the scan to `uploadIssued` and returns the URL and the form fields the upload must include.
- `POST /scans/:id/complete` moves the scan to `queued`, or returns the existing scan if this complete already happened.
- `GET /scans/:id` returns status, failure code, and findings.

Errors: 401 with no usable credential. 403 when the credential lacks the permission. 404 for a scan that does not exist or belongs to another tenant. 409 for an illegal transition. 413 when the declared size is over the cap at `upload-url`. 422 when `complete` finds a missing object or a size that does not match the declaration, in which case the scan becomes `rejected` with code `size_mismatch`.

The worker's later `rejected`, for example a checksum mismatch or an archive bomb, shows up on GET, not as the response to complete. Complete only means "the object is stored, its size is right, and the job is queued".

## The order you build it

Do not reorder these. Later phases assume the previous invariant tests exist.

### Phase A. Draw and test the domain with no I/O

Build `packages/domain`: states, legal transitions, the audit canonical hash, the finding fingerprint function given a key, the archive budget rules as pure functions (given a list of entry metadata, accept or reject), and the Zod schemas for both queue messages and the report.

Tests: every illegal transition, including `queued` to `queued`; a hash chain that breaks when one payload byte changes; a fingerprint that is stable for the same secret and different for another; a `../` entry rejected; a declared uncompressed size over budget rejected; and a report that fails its schema rejected.

You understand this when you can explain why these tests do not import Nest, MinIO, or Postgres.

Mistake that looks like progress: starting with a controller that returns a hard-coded scan.

### Phase B. Bring up the infrastructure, and nothing else

Fill [infra/local-airgap/docker-compose.yml](../infra/local-airgap/docker-compose.yml) and `.env.example`. Postgres 16, MinIO, RabbitMQ, OPA. Healthchecks. With an init container or a tiny script, create the two buckets, the bucket CORS rule for the portal origin, and the queues: `scan.requested` as a quorum queue with a delivery limit, `scan.completed`, and a dead-letter queue for each. Publish ports only so your host can reach them. Pin image tags. Do not use `latest`.

Do not put the Nest apps in Compose yet. Run them on the host so your edit loop is a save, not an image rebuild.

Write the Rego files for one privileged pod and one public bucket, with a passing and a failing fixture each, and `*_test.rego` files that `opa test` runs. Then load the policies into the OPA container and send it both fixtures, to prove the server returns what the tests promised.

You understand this when you can say which guarantees Compose does not give you (no NetworkPolicy, no secret rotation, no air gap).

Mistake that looks like progress: adding Vault, Kong, cert-manager, and Loki in this compose file because the diagram has them.

Vault waits for Phase G. Kong waits for the cluster. Loki waits for the cluster.

### Phase C. Database, RLS, and the adapters

Migrations run as the table owner. Two runtime roles, neither with `BYPASSRLS`: the app role for the API, and the relay role for the outbox. The worker gets no role at all. Add `auth_lookup(key_hash)` and `withTenant`. Then the adapters: `StoragePort` on MinIO, `QueuePort` on RabbitMQ with publisher confirms, `PolicyPort` on OPA, `SecretPort` on the environment.

Remove the AWS SDK, `amqplib`, `adm-zip`, and TypeORM from the app manifests so the wrong path is not an import away. Client libraries belong in `packages/adapters-onprem`. An S3 client is allowed there, because MinIO speaks the S3 API. Never put one in an app or in the domain. Do not add `pg` to the worker, because it has no database. Keep the apps ESM. Give the root workspace no runtime. Assign ports now: API 3001, worker has no port, FinOps untouched.

Prove RLS in a test that uses the app role: insert two tenants, set tenant A, read, and assert tenant B's scan is invisible. Then run one statement without `set_config` and assert it returns no tenant rows. Prove the exceptions as well: the app role cannot `SELECT` from `api_keys` but can call `auth_lookup`, and the relay role can read `outbox` and cannot read `scans`.

You understand this when you can explain why the migration user and the app user are different, what the third argument of `set_config` does, and why RLS would not have protected you if the worker held the app role.

Mistake that looks like progress: a repository class that calls `pool.query` from five services.

### Phase D. The API slice, still no scanner logic

Implement the four routes. Complete writes the outbox in the same transaction. The relay is a loop in the API process for now: read, publish with confirm, mark published. Log the correlation id.

Tests against real Postgres and MinIO: a wrong bearer token is 401; another tenant's scan is 404; a second complete does not insert a second outbox row; a `POST /scans` retried with the same `Idempotency-Key` returns the same scan; an object whose size differs from the declaration is `rejected` and not enqueued; a missing object does not enqueue.

Drive it with curl. Do not open Angular yet.

You understand this when you can walk the dual-write failure on a whiteboard and point at the transaction that prevents it.

Mistake that looks like progress: returning a MinIO root access key to the browser.

### Phase E. The worker, and the API's result consumer

The worker: a separate process, prefetch 1, no database. Download to a size-capped temporary file, check the SHA-256, validate the central directory, and extract and parse in the child process from decision 13. Run the secret rules and OPA. Write the report to `verified` at the fixed key. Publish `scan.completed` with confirms, then acknowledge `scan.requested`.

The API gains two consumers. One reads `scan.completed`, validates the report, and commits findings, status, scan duration, bytes scanned, and the audit event in one transaction, then acknowledges. The other reads the dead-letter queue of `scan.requested` and marks those scans `failed`.

Tests, and these are the definition of done, not an extra:

- Zip slip and an over-budget expansion end in `rejected`, the work directory is gone, and nothing was written outside it.
- An archive whose bytes do not match the declared SHA-256 ends in `rejected`.
- A fixture with a private key produces one finding, and the raw key is absent from the database, the report, and the captured logs.
- The public-bucket fixture and the privileged-pod fixture produce violations. The clean fixtures do not. A Helm template is `not_evaluated`, not `unparseable`.
- Delivering the same `scan.completed` twice leaves one finding set and one `completed` transition.
- Delivering the same `scan.requested` twice produces the same report key and, in the end, one finding set.
- A `scan.completed` whose tenant or report key does not match the scan row writes nothing.
- A message that crashes the worker on every delivery ends in the dead-letter queue, and the scan becomes `failed`, not stuck in `queued`.
- The worker process cannot connect to Postgres, because it has no credentials and, from Phase H, no network route.

You understand this when you can explain why each acknowledgement comes last, why a zip bomb is not a transient error, and what an attacker who owns the parser can and cannot reach.

Mistake that looks like progress: shelling out to `unzip` or `terraform`.

### Phase F. The portal, thin

Angular routes: create scan, upload the file to the URL the API returned (the browser posts to MinIO, not to Nest), poll GET until a terminal state, show findings. Cookie or a dev bearer token you do not commit. The browser computes the file's SHA-256 before asking for the URL, with the Web Crypto API, because the API needs the declared value. If the upload fails with a CORS error, fix the bucket's CORS rule for the portal origin. Do not route the file through the API to avoid CORS.

The portal is done when those screens work against Phase E, including a rejected archive. It is not done when the layout looks like the diagram.

You understand this when you can show, in the network panel, that the zip request does not go to the API.

Mistake that looks like progress: building the FinOps dashboard beside an empty scan page.

### Phase G. Hardening you do before a second computer

- Vault with integrated storage (Raft), and Vault Agent rendering secrets to files for the `SecretPort` file adapter. No dev mode, no root token in the app.
- Non-root user in the Dockerfiles, read-only root filesystem, a writable emptyDir only for unpack.
- Parser isolation: the child process runs as a different user that cannot read the worker's credential files, with no network. Run it under a sandbox such as `nsjail` or `bubblewrap`, or later under a gVisor runtime class. Prove it with a test parser that tries to open a socket and read the credential file, and fails at both.
- A sweeper for abandoned `requested` and `uploadIssued` scans.
- Boot-time env schema. Observe disabled.
- Retention note: how long quarantine lives, and which role can delete it. Implementing the delete can wait; the decision cannot.

You understand this when you can describe what Vault dev mode hid from you, and what the parser could reach before this phase.

### Phase H. k3s, only after A through G are green

Phase G comes first because this phase syncs secrets from the Vault you set up there.

Same images. Internal CA, not Let's Encrypt, if the network is truly air-gapped. Let's Encrypt is a second profile for clusters allowed to reach the public internet. External Secrets Operator syncs from Vault into Kubernetes secrets, mounted as files. Vault's Kubernetes auth method is the on-prem form of workload identity: a pod proves which service account it runs as, and Vault grants only that account's policy. NetworkPolicy: the worker reaches only MinIO, RabbitMQ, and the cluster DNS service. A deny-all egress policy without a DNS exception breaks every hostname lookup, and the resulting errors look like broker outages. OPA runs as a sidecar on localhost. There is no route to Postgres or Vault. ESO already put the HMAC key in a mounted file. Kong, when you add it, forwards the credential and generates or propagates the correlation id. It is not the first time that credential is checked.

OpenCost and `ops-finops-api` start here, and they read the duration and bytes you already store, plus cluster metrics. They do not block the scanner.

The AWS profile, much later, is a new adapter package for S3 and SQS. Secrets still arrive as mounted files, synced by ESO from AWS Secrets Manager, so `SecretPort` does not change. The domain tests do not change. If an AWS feature requires a domain change, the port was drawn wrong. Fix the port before adding the adapter.

## How you know you are thinking like a senior

You can refuse a component that is on the diagram and say which invariant it does not protect yet.

You can point at a crash window and say whether you lose a message, duplicate a side effect, or neither.

You can name what your test does not prove. Compose does not prove network isolation. The hash chain does not prove the writer is honest. A green unit test with an in-memory queue does not prove publisher confirms.

You change one adapter when the deployment target changes, and you do not change the state machine.

You would rather ship four routes that reject a zip bomb than a cluster that serves Hello World over TLS.

## What you leave written in the repo as you go

This file is the reason. Keep it in the repo and update it when a decision changes. The AWS profile is a separate document: [aws-cloud-structure-guide.md](aws-cloud-structure-guide.md). Read that only after the scan loop in this file is green. As you build, add a short `docs/adr` note only when you reverse a decision in this file: the context, the choice, and the reverse-if condition. Do not copy this whole document into the README. The README should grow a "what works today" section that stays shorter than the diagram's promises, so the next person does not think FinOps or Kong already exist.
