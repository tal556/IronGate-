# Documentation review and corrections, 20 December 2026

This file explains every correction made to the IronGate documents in one review, and the reason for each one. It covers four files: [README.md](../README.md), the [architecture diagram](architecture/diagram%20(3).svg), the [on-premise self-build guide](on-premise-self-build-guide.md), and the [AWS cloud structure guide](aws-cloud-structure-guide.md).

The short version: the documents described a system that would have started every scan twice, let the most exposed component hold database credentials, and claimed checks that no component could actually perform. The three markdown files are corrected. The original diagram is kept unchanged. The corrected diagram is a new file, `docs/architecture/irongate-architecture.svg`, rendered from a Mermaid source, with a hand-edited copy of the original for comparison. Part 5 lists every diagram correction.

Each correction has three parts: what changed, why, and the lesson, which is the habit that would have caught the error. The lessons are the part worth keeping.

## Part 1. The design corrections behind most edits

Most edits in the three markdown files come from twelve design problems. They are explained once here, and the file sections refer back to them by name.

### 1.1 One scan trigger, not two

What was wrong: the diagram draws an `ObjectCreated` event from object storage to the message broker, and it also draws the API publishing to the same broker with `QueuePort.enqueue()`. The guides said "the API completes the scan and enqueues it". With both paths, every upload starts two scans.

The correction: the client calls `complete`, and the API writes the outbox row in the same transaction as the status change. The bucket event is not a trigger. At most it can feed the sweeper that finds abandoned uploads.

Why: an object event is at-least-once, carries no caller and no correlation id, and fails silently when misconfigured. `complete` is a request you can see in a log, authorize, and make idempotent.

Lesson: when two arrows enter the same queue, ask what happens when both fire. Duplicate triggers are a common distributed-systems bug, and they hide on diagrams because each arrow looks reasonable alone.

### 1.2 The worker has no database

What was wrong: the guides had the worker connect to Postgres as the application role, commit findings, and update status. The diagram had a third story: the Ops & FinOps API consumes the result queue and updates scan status.

The correction: the worker writes the report to the verified bucket and publishes `scan.completed`. The Core Vault API consumes that message, validates the report, and commits findings, status, and the audit event in one transaction. The API also consumes the dead-letter queue and marks exhausted scans `failed`. The Ops API only reads.

Why, three reasons:

- Blast radius. The worker parses hostile files, so it is the component most likely to be exploited. Row-level security trusts whoever holds the credential, because that process chooses the tenant with `set_config`. An exploited worker with the app role could read every tenant. A worker with no credential cannot.
- One writer. The scan state machine is enforced in one process. Two services writing the same row is how status bugs that nobody can reproduce are born.
- Connections. Workers scale with queue depth. If each one holds a connection pool, a traffic spike exhausts the database's connection limit and takes the API down with it.

The cost is one more hop, which is why the API treats the report as untrusted input: it checks the report key, the tenant, the scan's current state, the schema, and the size.

Lesson: give the component that touches untrusted input the fewest credentials in the system. Then check whether the other security controls you rely on, RLS here, still hold if that component is compromised.

### 1.3 The checksum is verified by whoever reads the bytes

What was wrong: the guide said the API verifies the SHA-256 on `complete`. The same guide said the API only sends HEAD requests and never downloads the object. A HEAD request returns metadata, not content, so the API could not compute a hash.

The correction: the client declares size and SHA-256 when it asks for the upload URL. The API checks size and existence with HEAD. The worker, which downloads the bytes anyway, computes the hash and rejects a mismatch as `rejected` with a stable code.

Lesson: for every check a document claims, name the component that performs it and confirm that component has the input. A check without an owner is a promise nobody keeps.

### 1.4 A smaller state machine

What was wrong: the state diagram had `uploaded` and `scanning`. `uploaded` could never be observed, because `complete` moves the scan to `queued` in the same transaction. `scanning` would have to be written by the worker, which no longer has a database.

The correction: `requested`, `uploadIssued`, `queued`, then `completed`, `rejected`, `failed`, or `expired`. `uploadIssued` can go directly to `rejected` when the size does not match at `complete`. A "scanning" badge, if you want one later, comes from a `scan.started` event and is a display hint, not a domain state.

Lesson: every state should be observable and should have exactly one writer. A state that nobody can observe adds transitions to test and protects nothing.

### 1.5 Acknowledge last, on both hops, with a cap the broker enforces

What was wrong: the guide said "ack after commit" for a worker that committed to the database. After correction 1.2 there are two hops, and the rule had to be restated for each. There was also no mechanism to stop a message that crashes the worker every time, because a crashing worker cannot count its own attempts. And "reject so the broker redelivers it, with backoff" was wrong for RabbitMQ, which redelivers a requeued message immediately.

The correction:

- The worker writes the report, publishes `scan.completed` with confirms, then acknowledges `scan.requested`.
- The API commits in one transaction, then acknowledges `scan.completed`. A conditional `UPDATE ... WHERE status = 'queued'` makes the second delivery a no-op.
- `scan.requested` is a RabbitMQ quorum queue with a delivery limit and a dead-letter exchange. On SQS, the redrive policy's `maxReceiveCount` plays the same role.
- The API consumes the dead-letter queue and marks those scans `failed`.
- Backoff on RabbitMQ comes from the worker waiting before it requeues, or later from a delayed-retry queue. On SQS, it comes from `ChangeMessageVisibility`.

Lesson: for each message, ask three questions. What happens if the consumer crashes before acknowledging? After? Every single time? A design that answers only the first two leaves poison messages stuck forever.

### 1.6 Row-level security has two exceptions, and they must be designed

What was wrong: the guide put RLS on `api_keys` and `outbox`, and required every query to run inside `withTenant`. Two jobs cannot work that way. Authentication must find a key before it knows the tenant, and the outbox relay publishes rows for every tenant. The usual fix under pressure is to give the whole app `BYPASSRLS`, which removes RLS entirely. The guide also implied RLS protects against a compromised process. It does not.

The correction: a `SECURITY DEFINER` function, `auth_lookup(key_hash)`, with a pinned `search_path`, returns only the tenant id and permissions. A separate `relay` role can see all outbox rows and nothing else. Policies use `current_setting('app.tenant_id', true)`, so a missing tenant matches no rows instead of raising an error. The guide now says plainly that RLS contains your bugs, not a stolen credential.

Lesson: when you add a blanket rule, immediately list the legitimate jobs that break it. Design those exceptions narrowly up front, or someone will later open the whole rule to fix one of them.

### 1.7 401, 403, and 404 mean different things

What was wrong: one place said another tenant's scan returns "404 or 403", another said 403, and the error list mixed them.

The correction: 401 means no usable credential. 403 means a valid credential without the permission, for example a read-only key that tries to create a scan. 404 means the scan does not exist or belongs to another tenant. RLS already hides the row, and a 403 would confirm that the id exists.

Lesson: write the error contract once, in one place, and make every other mention link to it.

### 1.8 Parser isolation, and when the promise is actually kept

What was wrong: the README promised "network-isolated containers", and the guide's laptop phases ran the parser inside the worker process, which held the HMAC key and broker credentials.

The correction: unpacking and parsing run in a child process with an empty environment and resource limits. That process returns JSON, and the worker validates it before use, because a compromised parser controls its own output. The guide says honestly that on a laptop this stops accidental leaks, not an exploit. Real isolation (a different user that cannot read credential files, no network) arrives in Phase G. The AWS guide adds that the parser must not be able to read the projected IRSA token.

Lesson: when a document promises a security property, write down the phase in which it becomes true. Claiming it early is how audits fail.

### 1.9 One secret path in both profiles

What was wrong: the on-prem guide had `SecretPort` reading Vault directly and called the storage "Vault file backend", which is a real but different Vault feature. The AWS guide preferred the application calling Secrets Manager, and treated ESO as an option. The README and diagram showed ESO. Three documents, three designs.

The correction: in both profiles, ESO (or Vault Agent in Compose) writes secrets to files, and `SecretPort` has only an environment adapter for the laptop and a file adapter everywhere else. Vault runs with integrated Raft storage, not dev mode. On AWS, the costs of ESO are paid explicitly: envelope encryption for Kubernetes secrets, RBAC on secrets, a separate namespace for the worker, and a scoped IAM role for ESO.

Why files and not environment variables: environment variables never change in a running process, so a rotated secret would need a restart that nobody remembers. A mounted file is updated by the kubelet, and the adapter rereads it.

Lesson: when two documents describe the same concern, diff them explicitly. Inconsistency between documents is a design bug, not a writing problem.

### 1.10 Be honest about what static analysis sees

What was wrong: the guide said "parse YAML and HCL" and ran OPA on everything. Helm templates are Go templates, not YAML, so every chart would have flooded the report with false parse errors. Terraform variables and modules are not resolved without running Terraform, so a rule could not judge `acl = var.acl`. YAML aliases can expand into gigabytes (the "billion laughs" attack).

The correction: Helm templates get the secret rules and are marked `not_evaluated` for OPA. Unresolvable Terraform values are `not_evaluated`, never a pass. HCL is converted with `hcl2json`. YAML is parsed with an alias limit.

Lesson: a security tool that silently treats "could not check" as "passed" is worse than no tool, because it creates false confidence. Make "not evaluated" a first-class result.

### 1.11 Archive safety: validate the index, count the real bytes

What was wrong: the guide said "stream-unzip with limits". Streaming reads local file headers, which an attacker can make disagree with the central directory, the zip's authoritative index. Declared sizes are written by the attacker, so checking them alone does not stop a zip bomb.

The correction: download to a size-capped temporary file, validate the central directory with a library such as `yauzl`, reject before extraction, then count actual bytes during extraction and abort at the budget.

Lesson: never trust a number the attacker wrote. Use it for a cheap early rejection, then measure the real thing.

### 1.12 The audit chain needs one writer at a time per tenant

What was wrong: the chain stored `prev_hash`, but two concurrent requests for the same tenant could read the same head and fork the chain.

The correction: lock the tenant's row in an `audit_heads` table with `FOR UPDATE` (or take a transaction-scoped advisory lock) before appending, and test with two concurrent connections.

Lesson: any "read the latest, then append after it" pattern is a race unless something serializes it.

## Part 2. README.md

The README was rewritten from the committed version. Every change, and why.

**Title.** Before: "Zero-Trust Cloud Security Posture & Secret Leak Scanner". After: "Zero-Trust IaC Security Posture & Secret Leak Scanner". Why: CSPM means scanning live cloud accounts through their APIs. IronGate scans uploaded configuration files. Calling it CSPM promises a different product.

**Status note, added.** The README now says the project is in the design stage and that no scanning feature exists yet. Why: a README written in the present tense makes a reader, a reviewer, or an interviewer believe the features exist. A status line costs one sentence and prevents that.

**Description.** Before: "enterprise-grade ... CSPM and IaC Secret Scanner". After: a multi-tenant IaC scanner for Terraform, Kubernetes manifests, and Helm charts, with an explicit sentence that it does not connect to live accounts. Why: correction of scope, as for the title. "Enterprise-grade" was removed because it is a claim no test can verify.

**Profiles.** Before: one sentence that the "exact same codebase" runs on AWS or on-prem. After: two bullet lists, adding RDS for PostgreSQL and k3s, plus the clarification that the domain code and images are the same while the adapters and platform configuration change. Why: "exact same codebase" is not true of a hexagonal design. The adapters differ by definition. The precise claim is the one the architecture actually delivers.

**Zero-Trust Quarantine Ingestion.** Added: URLs bound to one object and a size limit, the client confirming the upload, and the transactional outbox. Why: "pre-signed URL" alone does not say what makes the upload safe. The binding and the outbox are the safety properties (corrections 1.1 and 1.3).

**Sandboxed Static & Policy Analysis.** Before: "Event-driven scanner workers ... in hardened, network-isolated containers". After: queue-driven workers, zip-slip and archive-bomb limits, a parser process with no network and no credentials, a redacted JSON report, workers with no database credentials, and findings that store a fingerprint. Why: "event-driven" suggested the bucket event trigger (correction 1.1). The new text names the real isolation boundary (1.8) and the worker's lack of a database (1.2).

**No Static Credentials & End-to-End Traceability.** Before: "Secretless Infrastructure ... Eliminates static cloud credentials ... Kong Ingress injects global Correlation-ID headers". After: "No Static Credentials", with IRSA on AWS and Vault Kubernetes auth on-prem, ESO syncing secrets, and a correlation id set by Kong or generated by the API. Why: the system still has secrets (database passwords, the HMAC key), so "secretless" was false. What it removes is static cloud keys. The correlation id must not depend on Kong alone, because requests that bypass Kong, such as port-forwards or local runs, still need one.

**Tenant Isolation, added.** Why: row-level security is one of the main design guarantees, and the old README listed it only in the tech stack.

**FinOps.** Before: correlates pod usage and cloud spend "(OpenCost / AWS Budgets)" to track unit economics per tenant. After: per-tenant scan cost from measured duration and bytes, combined with OpenCost, with AWS Budgets as the account guardrail. Why: AWS Budgets is an alarm on account spending and knows nothing about tenants or scans. Per-tenant cost needs per-scan measurements, which the design now stores.

**Tech stack.** Added Drizzle ORM, EKS / k3s, and Docker Compose for local development. "Entropy & Regex Secret Redaction" became "Secret Detection with Redaction". "Enterprise" was removed from the dashboard line. Why: the stack should list what the guides actually choose. Detection is the job, and redaction is how its output is stored.

**Documentation section, added.** It links the corrected diagram and its Mermaid source, the original drawing (kept for history), both guides, and this file. Why: a README that does not link to its design documents gets read without them.

Lesson for the README as a whole: every adjective in a README is a claim. For each one, ask which test or document proves it. Delete the ones that have no proof, or mark them as planned.

## Part 3. on-premise-self-build-guide.md

**"What you have today".** It now points to this file for the diagram's errors and says the guide wins where they disagree. The dependency inventory now matches the manifests: `amqplib` in both apps, and the OpenTelemetry Node SDK in the API. A claim that the TypeORM version "is not a current release" was removed, because it could not be verified. Lesson: an inventory must match the files exactly, or the reader stops trusting the rest.

**"The system in one story".** It is now seven steps, not five. The declared size and SHA-256 are recorded at upload-URL time. `complete` is HEAD only, and the worker verifies the checksum. A sandboxed parser was added. The worker publishes `scan.completed` and then acknowledges, and the API consumes the message and commits. Why: corrections 1.2, 1.3, and 1.8.

**Flowchart.** Added the parser node, edge labels, and the return path from the worker through RabbitMQ to the API. Added the API reading the report from the verified bucket. Removed the edge from the worker to the database. Why: correction 1.2. A diagram that draws an edge the design forbids teaches the forbidden design.

**State diagram and its explanation.** Replaced with the states from correction 1.4, plus a paragraph on why `uploaded` and `scanning` are not persisted.

**Invariants.** Added: the code that parses untrusted archives holds no database credentials, cloud credentials, or network access. The crash invariant now covers both "saved but not published" and "saved but not acknowledged". Why: corrections 1.2, 1.5, and 1.8.

**Decision 4, direct upload.** The text now chooses a pre-signed POST, and explains that a pre-signed PUT enforces size only if the exact `Content-Length` is signed, while a POST policy can enforce a range with `content-length-range`. Added the bucket CORS rule for the portal origin, and a warning about wildcard CORS. The API's storage permissions now include reading reports from verified. Why: the old text hedged between POST and PUT and did not mention that the browser's cross-origin upload fails without CORS. That is the first error you hit in Phase F.

**Decision 5, completion.** "After the PUT" became "after the upload". The old claim that the event can "arrive before the object is readable" was replaced with the real reasons: duplicates, no caller, and silent failure. The double-trigger problem from correction 1.1 was added.

**Decision 6, outbox.** Added `FOR UPDATE SKIP LOCKED` for multiple relays. Explains that the worker cannot poll the outbox because it has no database, and that the return path needs no outbox because the worker's two side effects are both safe to repeat. Why "Postgres as the queue" is refused is restated: the worker would need database access.

**Decision 7, acknowledgement.** Rewritten as correction 1.5, including the RabbitMQ backoff fix.

**Decision 8, RLS.** Added `current_setting(..., true)`, the statement that RLS does not contain a stolen credential, `auth_lookup`, and the relay role. Why: correction 1.6.

**Decision 10, authentication.** Added the Secure cookie flag, a CSRF token or custom header for state-changing routes, and the 401 / 403 / 404 paragraph. Why: a cookie sent automatically by the browser brings back cross-site request forgery, and SameSite alone is not the whole defense. The error codes come from correction 1.7.

**Decision 11, OPA.** Policies now have `*_test.rego` files run by `opa test`. OPA is its own container in Compose and a sidecar in Kubernetes. The worker puts violations into the report instead of storing them. Why: a policy needs its own unit tests, independent of the worker. A sidecar keeps the worker's network policy small. The worker has no database (correction 1.2).

**Decision 12, static analysis.** Added the limits from correction 1.10. "Parse YAML and HCL as text" became "statically", because the files are parsed, not treated as text. Fixed "a isolated" to "an isolated".

**Decision 13, archives.** Rewritten as corrections 1.11 and 1.8, including why each shortcut fails and the honest note on when isolation becomes real. One unclear phrase ("accident-proof default") was replaced with a precise statement.

**Decision 15, audit chain.** Added the per-tenant lock and the concurrency test from correction 1.12.

**Decision 17, secrets.** Rewritten as correction 1.9. The "audit key" became "later, the key that signs the audit chain head", because the chain itself uses an unkeyed SHA-256 and no audit key exists in the first slice.

**Decision 18, ids.** UUIDv7 is generated in the application, because PostgreSQL 16 has no built-in v7 function.

**Decision 19, the worker.** Rewritten as correction 1.2, including why the result consumer moves from the Ops API to the Core Vault API.

**"Data you design before you write handlers".** Rewritten:

- Columns for `api_keys`.
- An `Idempotency-Key` header on `POST /scans`, backed by a unique `(tenant_id, idempotency_key)`, so a client that retries after a timeout gets the same scan.
- Declared size and SHA-256, and measured bytes and duration, on `scans`.
- A second uniqueness guard on findings.
- The outbox relay query, and the `audit_heads` table.
- Both message payloads. They carry no bytes and no secrets, and findings travel in the report because brokers cap message size.
- `upload-url` takes the declared size, SHA-256, and content type.
- The corrected error list, with 422 on a size mismatch at `complete` making the scan `rejected`.

**Phase A.** Added the Zod schemas for messages and the report, the `queued` to `queued` transition test, and the rejected-report test.

**Phase B.** Added the bucket CORS rule, quorum queues with a delivery limit, a dead-letter queue for each queue, and `opa test` before loading policies into the container.

**Phase C.** Two runtime roles, the app role and the relay role. The worker gets none. Client libraries move to the adapter package, and the S3 client is allowed there because MinIO speaks the S3 API. "Do not add `pg` to the worker" replaced an instruction to remove a dependency the worker never had. Added tests for the RLS exceptions.

**Phase D.** "404 or 403" became 404. Added the idempotency test. A size mismatch now ends in `rejected`, not just "not enqueued".

**Phase E.** Rewritten for the worker without a database, the parser child process, and the API's two consumers. New tests: checksum mismatch, Helm `not_evaluated`, duplicate `scan.completed`, forged tenant or report key, crash to dead-letter queue to `failed`, and the worker unable to reach Postgres.

**Phase F.** The browser computes the SHA-256 with the Web Crypto API, and CORS errors are fixed in the bucket, never by routing the file through the API.

**Phase G.** Vault with Raft and Vault Agent replaced "Vault file backend". Added parser isolation with a test that proves the parser cannot open a socket or read the credential file. The sweeper now covers `requested` as well as `uploadIssued`.

**Phase H.** "Only after A through E" became "A through G", because this phase syncs secrets from the Vault built in Phase G. ESO now mounts secrets as files. Added Vault's Kubernetes auth method as the on-prem form of workload identity. The worker's network policy now allows MinIO, RabbitMQ, and cluster DNS, with OPA on localhost and no route to Postgres or Vault. The DNS exception matters: a deny-all egress policy without one breaks every hostname lookup, and the failures look like broker outages. The AWS paragraph no longer lists a Secrets Manager adapter.

## Part 4. aws-cloud-structure-guide.md

This file was rewritten as a whole so it stays consistent. Every change, and why.

**Opening.** Links to this file, and states that the guide wins over the drawing.

**User path, step 6.** Before: the worker "updates Postgres". After: the worker publishes the result, and the Core Vault API updates Postgres. Why: correction 1.2.

**"How to choose the next step".** The invariant list now includes "the code that parses them holds no credentials".

**"What stays the same".** Acknowledgement is restated for both hops, with dead-lettered scans marked `failed`. Added bullets for the worker having no database, the parser process, `auth_lookup` and the relay role, OPA as a sidecar, and secrets read from files. Why: corrections 1.2, 1.5, 1.6, 1.8, and 1.9. This section exists so that nothing on-prem is quietly dropped on AWS.

**"What each piece becomes".** Vault becomes Secrets Manager behind ESO, with no change to `SecretPort`. The adapter package is now only S3 and SQS. Why: correction 1.9.

**CloudTrail.** Added that object-level S3 calls appear only after you enable S3 data events. Why: the old text implied CloudTrail shows every `PutObject` by default. It does not, and you discover that during an incident.

**Network.**

- Interface endpoints are listed by service name. Added `logs`, `monitoring`, and `elasticloadbalancing`, plus `eks-auth` for Pod Identity. Why: a vague "CloudWatch" hid the fact that logs and metrics are two endpoints. The load balancer controller calls the Elastic Load Balancing API.
- Added the third-party image problem. Kong, OPA, Fluent Bit, ESO, and cert-manager come from public registries, and private nodes without NAT cannot pull them. The fix is an ECR pull-through cache or mirroring. Why: without it, the "no NAT" network fails on the first install of any third-party component.
- Added private access for the EKS API endpoint. Why: private nodes must reach the control plane.
- NAT now also covers DNS provider APIs, which the DNS-01 challenge needs.

**Object storage.**

- The API role needs `s3:PutObject` on the quarantine prefix, because a pre-signed URL carries the signer's permissions. It also needs `GetObject` on the verified reports. Why: the old text said "do not grant the API access to the verified bucket", which became wrong once the API validates reports (correction 1.2). And a URL signed by a role without `PutObject` simply fails.
- Added the S3 behavior that a HEAD for a missing key returns 403, not 404, when the caller lacks `s3:ListBucket`, and the adapter must map it. Why: without this, "the client never uploaded" looks like an IAM failure.
- Added the POST policy with `content-length-range`, CORS, and a bucket policy that denies quarantine reads from outside the VPC endpoint. Why: these are the same upload properties as on-prem, plus one AWS-specific defense against leaked worker credentials.
- The S3 notification paragraph replaced the false claim "the event can arrive before you have committed the scan row" (the row exists before the URL is even issued) with the real reasons and the double trigger.

**Queue.**

- Visibility timeout now recommends a moderate value extended with `ChangeMessageVisibility`, explains both options, and uses the same call for backoff.
- Added the redrive policy and `maxReceiveCount` as the equivalent of RabbitMQ's delivery limit, and the API's dead-letter consumer.
- Permissions per role were rewritten. The API sends requests and receives results and dead letters. The worker receives requests and sends results.
- The old paragraph called `scan.completed` "a notification for the Ops API". It is now the result handoff to the Core Vault API, with the report location instead of the findings, and a replay path for dead letters.

Why: corrections 1.2 and 1.5. A timeout longer than the slowest scan also delays every retry after a crash by that long, which the old text did not mention.

**Database.** Three users instead of two, and the worker has none. Added the connection-count argument. Added how to enforce "the worker cannot reach RDS" at the network level. With the default VPC CNI, pods share the node's security group, so you need Kubernetes network policy or security groups for pods. Why: correction 1.2. "The worker cannot reach RDS by security group" sounds simple and does not work by default, which is exactly the kind of detail a senior engineer is expected to know.

**IRSA.** Listed which workloads need a role: API, worker, ESO, load balancer controller, and Fluent Bit. The migration job needs none. Added `aws sts get-caller-identity` as the proof, and removing S3 and SQS permissions from the node role so a misconfigured pod fails instead of silently borrowing the node's identity.

**Secrets.** Rewritten as correction 1.9, with envelope encryption, RBAC, a separate worker namespace, a scoped ESO role, RDS-managed master passwords, and two rotation details. Mounted files update and environment variables never do. A `subPath` mount never updates. The HMAC paragraph now says why a leaked key matters: anyone can recompute fingerprints and test guesses against them.

**Compute.** OPA is a sidecar. Added parser isolation on EKS, including protecting the projected IRSA token file.

**Ingress.** Added the AWS Load Balancer Controller and its role. DNS-01 needs egress to the DNS provider's API.

**Observability.** Alarms now cover both dead-letter queues and RDS connections.

**Build order.** Added a dependency diagram.

- Phase 3: CORS, redrive, and RDS-managed master password. The KMS paragraph was corrected. Both AWS-managed and customer-managed keys are logged in CloudTrail. The real difference is control of the key policy and the ability to disable the key. Added the KMS permissions each role needs for SSE-KMS uploads and reads.
- Phase 4: private endpoint access, secrets envelope encryption, network policy enforcement, and third-party image pulls.
- Phase 5: the extra roles, a separate worker namespace, and ESO installed here, because Phase 6's migration job reads the master password through it. "The worker cannot create a pre-signed upload" became "cannot write to quarantine", because signing is a local computation that always succeeds. What fails is the upload made with that signature.
- Phase 6: the relay role and `auth_lookup`.
- Phase 7: no Secrets Manager adapter, and a 403-for-missing-key contract test.
- Phase 8: OPA readiness, the API's consumers, the forced-crash test, and tracing through both messages.
- Phase 11: the Ops API reads Postgres with a read-only role.

**Decisions.**

- Added "the worker publishes results, and the Core Vault API writes them".
- Added "IRSA, not EKS Pod Identity", with what Pod Identity changes and when to switch.
- Replaced the Secrets Manager decision with "ESO into file mounts".
- The trigger decision now notes that switching to the event means removing `complete` as a trigger, or every scan starts twice.

**Done list.** No static keys, and the node role has no data permissions. The worker cannot write to quarantine. The worker has no database credentials or route to RDS. A crash ends in `failed`. Both database users cannot bypass RLS.

## Part 5. The architecture diagram

The original drawing, [diagram (3).svg](architecture/diagram%20(3).svg), is unchanged. The corrections below were applied in three new files next to it in `docs/architecture/`:

- [irongate-architecture.mmd](architecture/irongate-architecture.mmd): the Mermaid source of the corrected diagram. Edit this file when the design changes.
- [irongate-architecture.svg](architecture/irongate-architecture.svg): rendered from that source. It applies **every** label and structural change below, including the worker pod inside the cluster, the parser, OPA, the dead-letter path, split secrets, and routing that no longer misleads. This is the diagram the README and both guides link to.
- [irongate-architecture-hand-edited.svg](architecture/irongate-architecture-hand-edited.svg): a copy of the original, edited in place so it keeps the original look. Use it to compare old and new side by side.

The hand-edited copy applies every label change, structural changes 1, 2, 3, and 5, and the routing fix for the result consumer, which now leaves the Core Vault API from the right instead of passing behind the Ops API. It differs from the table below in four small ways, all forced by keeping the old layout:

- The queue titles are "scan.requested + DLQ" and "scan.completed + DLQ", because the longer subtitles do not fit the original boxes.
- The backends group is titled "Cloud-Agnostic Backends & Scanner Worker", because the worker is still drawn there.
- The worker's secret edge is relabelled "Fingerprint HMAC Key (Mounted File)" instead of being deleted.
- The worker-to-quarantine edge runs up the left side (x 300), so it does not cross the request queue's incoming arrows.

It does not apply structural changes 4, 6, and 7: moving the worker into the cluster, the dead-letter edge, and re-laying-out the API boxes. Each of those needs a new layout, which is what the Mermaid version provides.

### Label changes

Each row names the node or edge by the `id` it has in the SVG, so you can find it.

| Element (SVG id) | Current text | Corrected text |
| --- | --- | --- |
| node `ObjectStore` | S3-Compatible Object Storage / (AWS S3 / MinIO / GCS) | Quarantine Object Store / (AWS S3 / MinIO) |
| node `ServerlessWorker` | Event-Driven Scanner Worker / (AWS Lambda / Knative / Container Worker) | Sandboxed Scanner Worker + OPA / (Container, No Ingress, No DB Access) |
| node `CleanStore` | Verified Object Vault / (Redacted Clean Files) | Verified Object Vault / (Redacted JSON Reports) |
| node `MsgBroker` | Message Broker / (AWS SQS / RabbitMQ) | Request Queue + DLQ / (scan.requested: SQS / RabbitMQ) |
| node `ResultQueue` | Result Queue / (SQS / RabbitMQ) | Result Queue + DLQ / (scan.completed: SQS / RabbitMQ) |
| node `OpsSvc` | NestJS Ops & FinOps API / (Queue Consumer, Logs, Costs) | NestJS Ops & FinOps API / (Logs, Costs, Reports) |
| node `VaultSvc` | NestJS Core Vault API / (Hexagonal Ports & Adapters) | NestJS Core Vault API / (Outbox Relay + Result Consumer) |
| node `ESO` | (Polls & Rotates Secrets) | (Polls & Syncs Secrets) |
| node `WorkloadID` | (IRSA on AWS / Federated Token on Any K8s) | (IRSA on AWS / Vault K8s Auth On-Prem) |
| node `CustomDNS` | (A / CNAME Records -> Cluster IP) | (A / CNAME Records -> Ingress IP) |
| node `LetsEncrypt` | Let's Encrypt CA | Let's Encrypt or Internal CA |
| group title | Cloud-Agnostic Infrastructure Backends (Swappable via Adapters) | Cloud-Agnostic Backends (Swappable via Adapters) |
| edge `ObjectStore__MsgBroker` | ObjectCreated Webhook/Event | delete the edge |
| edge `MsgBroker__ServerlessWorker` | Trigger | Delivers scan.requested |
| edge `VaultSvc__MsgBroker` | QueuePort.enqueue() | Outbox Relay: QueuePort.enqueue() |
| edge `VaultSvc__ObjectStore` | StoragePort.getUploadUrl() | StoragePort: Upload URL + HEAD |
| edge `ServerlessWorker__CleanStore` | Write Redacted File | Writes Redacted Report |
| edge `ServerlessWorker__ResultQueue` | Publish Status | Publishes scan.completed |
| edge `OpsSvc__ResultQueue` | QueuePort.consume() | re-point to `VaultSvc`, label "QueuePort.consume(): scan.completed" |
| edge `OpsSvc__Postgres` | Update Scan Status | Read-Only Reporting Queries |
| edge `VaultSvc__Postgres` | Read/Write + SHA-256 Audit Chain | Scans, Findings, Outbox + Audit Chain |
| edge `ESO__SecretVault` | Fetches Secrets via IRSA | Fetches Secrets (IRSA / Vault Auth) |
| edge `ServerlessWorker__SecretVault` | Reads Redaction Salt/Keys | delete; see structural change 4 |
| edges `K8sSecret__VaultSvc`, `K8sSecret__OpsSvc` | Mounted as Env/Volume | Mounted as Files |
| edge `User__ObjectStore` | Direct Upload (Pre-Signed URL) | Pre-Signed POST to Quarantine |

Why each change:

- **GCS removed.** The README names two profiles. GCS's S3 interoperability does not cover everything this design uses, including the pre-signed POST policy behavior. Listing GCS promises a third profile with no adapter and no tests.
- **Worker node.** Lambda contradicts both guides' reasons for a container worker: disk budget, one image for both profiles, and network policy. "Event-driven" suggested the bucket event trigger. The worker has no database (correction 1.2).
- **Redacted reports, not files.** The guides never rewrite the customer's archive. A rewritten file destroys evidence and breaks the checksum. The worker writes a JSON report.
- **Queue nodes name their message and dead-letter queue.** Without dead-letter queues, poison messages have nowhere to go (correction 1.5).
- **Ops API is read-only.** Correction 1.2: one writer of scan state.
- **"Polls & Syncs".** ESO copies secrets. Rotation happens in Secrets Manager or Vault. Saying ESO rotates suggests a feature it does not provide.
- **Vault K8s Auth On-Prem.** "Federated token on any K8s" is vague. On-prem, the concrete mechanism is Vault's Kubernetes auth method, which accepts a service account token and grants that account's policy.
- **Ingress IP, not Cluster IP.** A Kubernetes ClusterIP is reachable only inside the cluster. Public DNS must point at the ingress or load balancer address.
- **Internal CA.** Let's Encrypt needs internet access. An air-gapped cluster uses an internal CA, so the drawing must show both options.
- **Single trigger.** Correction 1.1.
- **Outbox relay label.** Without it, the drawing shows the request handler publishing directly, which is the dual-write bug the outbox exists to prevent.
- **Mounted as Files.** Environment variables do not update on rotation (correction 1.9).
- **Pre-signed POST.** The POST policy is what enforces the size range (decision 4 of the on-prem guide).

### Structural changes

1. **Add a read edge from the worker to object storage.** Today, nothing shows the worker reading the archive, so the drawing implies it receives the bytes from the broker. Add `ServerlessWorker` to `ObjectStore`, labelled "Reads Quarantine Object". In the original layout, route it up the left side of the request queue (x 300), because a line on the right side would cross the two arrows entering the queue.
2. **Remove the double arrowhead on `ESO__SecretVault`.** The path has both `marker-start` and `marker-end`. ESO only reads from the secret store, so delete `marker-start`.
3. **Add an edge from `VaultSvc` to `CleanStore`**, labelled "Reads Report for Validation". The API reads every report before committing findings (correction 1.2).
4. **Move the worker into the cluster.** The worker is drawn inside the backends group, outside the Kubernetes cluster, which suggests it is a managed service. Move it into the cluster as its own pod group, with no edge from Kong. Then replace the deleted `ServerlessWorker__SecretVault` edge with an edge from `K8sSecret` to the worker, labelled "Mounted as Files: HMAC Key". Ideally, split `K8sSecret` into an API secret and a worker secret, because the guides put the worker in its own namespace.
5. **Add OPA.** Both guides use it, the README names it, and the drawing has no OPA node. Add "OPA Sidecar (Rego Policies)" inside the worker pod, with an edge labelled "PolicyPort.evaluate()".
6. **Add the dead-letter path.** Add a dotted edge from the request queue's dead-letter queue to `VaultSvc`, labelled "Marks Exhausted Scans Failed" (correction 1.5).
7. **Fix the routing that misleads the eye.** Every edge leaving `VaultSvc` runs straight down at x 1529.46 through the `OpsSvc` box below it, so those edges look as if they start at the Ops API. `Kong__OpsSvc` likewise runs through `VaultSvc`. Place the two API boxes side by side, or route their edges out of different sides. This visual bug made the diagram seem to say the Ops API writes everything.

Optional, and only when you build that phase: Kong's "JWT" and the "JWT Verification Key" edge imply an OIDC identity provider that the drawing does not show, and that the on-prem guide defers (decision 10). Keep them as target-state, or relabel them "Credential Check" until an identity provider exists.

### The new name, and a text source

`diagram (3).svg` is a download name. The space and parentheses force `%20` in every link, and the "(3)" tells a reader nothing. The corrected diagram uses the name `irongate-architecture`. The original was not renamed or overwritten. It stays in place so you can compare the two.

The corrected diagram has a text source. An SVG produced by a drawing tool cannot be reviewed in a pull request, because every edit changes hundreds of coordinates. A Mermaid source shows the real change in one line. Edit [irongate-architecture.mmd](architecture/irongate-architecture.mmd), then render it again:

```text
npx -y -p @mermaid-js/mermaid-cli mmdc -i docs/architecture/irongate-architecture.mmd -o docs/architecture/irongate-architecture.svg -b white
```

The source sets `htmlLabels: false`, so the SVG uses plain SVG text instead of embedded HTML. Embedded HTML labels disappear in many SVG viewers and editors.

![Corrected IronGate architecture](architecture/irongate-architecture.svg)

Lesson for diagrams: a diagram is a claim like any sentence, and it is read more often than the text. Review it edge by edge, asking who calls whom, with which credential, and what happens when the call is repeated.

## Part 6. Files scanned and deliberately left unchanged

- **Root [package.json](../package.json).** It declares a `packages/*` workspace that does not exist yet. That is recorded in the on-prem guide, and creating `packages/` is Phase A of your build. Changing it now would be building the project, which you asked to do yourself.
- **App manifests in `apps/*/package.json`.** They contain dependencies the guide tells you to remove or move: the AWS SDK, `amqplib`, `adm-zip`, `typeorm`, and `pg` in the API. That is Phase C work, for the same reason.
- **App source, `infra/local-airgap/`, and `policies/rego/`.** These are scaffolds and empty files. The guides describe what goes in them.
- **Generated scaffold documents:** the `README.md`, `AGENTS.md`, and `CLAUDE.md` files in each app, and the NestJS skill files under `.agents/` and `.claude/`. They were produced by the NestJS and Angular generators, describe the frameworks rather than IronGate, and were outside the four files in scope.
- **The planning file outside the repository** that first produced the on-prem guide. The guides in `docs/` are now the source of truth.

## Part 7. How this review was checked, and how to check it yourself

The review made two full passes over every corrected file.

The first pass read each file from top to bottom and checked every claim against two things: the other documents, and the component that would have to perform it. That pass found the issues in Part 1.

The second pass re-read the corrected files and searched all markdown for terms that should no longer appear outside an explanation: `scanning`, `uploaded`, `worker --> db`, `After the PUT`, `Lambda / Knative`, `file backend`, `A through E`, `404 or 403`, `notification for the Ops`, `access to the verified bucket`, `key use in CloudTrail`, and `before you have committed`. Every remaining match is intentional, for example the sentence explaining why `scanning` is not a state. The second pass also found and fixed several smaller errors:

- the RabbitMQ backoff claim
- an instruction to remove `pg` from a worker that never had it
- the missing DNS exception in the worker's network policy
- the pre-signed URL permission detail
- the S3 403-for-missing-key behavior
- the KMS permission list
- a TypeORM version claim that could not be verified

To check it yourself:

1. Read Part 1 of this file, then read the story and the two diagrams at the top of the on-prem guide. They should tell the same story with no contradictions.
2. Pick any component and list its credentials from both guides. The worker should have quarantine read, verified write, the request queue, the result queue, the HMAC key file, and nothing else.
3. Trace one message through a crash at every step, on-prem and on AWS, and confirm each crash ends in either a retry or `failed`, never a lost or stuck scan.
4. Open the diagram next to Part 5 and confirm each listed problem is visible in it.
5. Render the Mermaid blocks, for example in a GitHub preview, and confirm they draw.

## Part 8. Patterns to take away

These are the habits that caught the errors in this review. They apply to any system you design.

- For every check, name its owner and confirm the owner has the input (1.3).
- For every queue, ask what happens on a crash before acknowledging, after, and on every attempt (1.5).
- Give the code that touches untrusted input the fewest credentials, then check which controls still hold if it is compromised (1.2, 1.8).
- For every blanket rule, list the jobs that legitimately break it, and design those exceptions narrowly (1.6).
- Never trust a number the attacker wrote; measure the real thing (1.11).
- Treat "could not check" as its own result, never as a pass (1.10).
- When two documents describe the same concern, diff them (1.9).
- Every adjective in a README is a claim that needs a test or a document behind it (Part 2).
- Review diagrams edge by edge. The drawing is read more often than the text (Part 5).
