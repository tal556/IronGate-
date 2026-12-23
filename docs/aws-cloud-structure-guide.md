# IronGate on AWS: cloud structure and why the steps are in this order

This is the cloud companion to [on-premise-self-build-guide.md](on-premise-self-build-guide.md). The on-prem guide decides the scan loop, the ports, and the invariants. This file explains the AWS shape named in [README.md](../README.md) and drawn in the [architecture diagram](architecture/irongate-architecture.svg): EKS, S3, SQS, Secrets Manager, IRSA, RDS, CloudWatch, and AWS Budgets. The original drawing, [diagram (3).svg](architecture/diagram%20(3).svg), had a few errors. They are explained in [documentation-review-and-corrections.md](documentation-review-and-corrections.md) and fixed in the diagram linked above. If the drawing and this guide ever disagree again, this guide wins.

You implement this yourself. The goal is that you can look at a diagram later and derive the build order, instead of copying boxes from left to right.

Do not start this profile until the on-prem scan loop is green on your laptop. The k3s phase in the on-prem guide is useful practice, and it is not a prerequisite for EKS. Cloud work adds IAM, networking, and cost. If a scan fails, you want one new variable, not ten.

## Two different orders, and why people mix them up

A diagram usually draws the path a request takes. That path starts at the user and ends at storage. A build order starts at the thing every later step depends on, and ends at the thing users see.

On the diagram, the numbered user path is:

1. The browser looks up `vault.yourdomain.com`.
2. The browser connects with TLS.
3. Kong terminates TLS, checks a token, rate-limits, and adds a correlation id.
4. Kong sends `/` to the Angular pod, `/api/v1/vault/*` to the Core Vault API, and `/api/v1/ops/*` to the Ops and FinOps API.
5. The API signs an upload URL. The browser uploads the zip to object storage.
6. A worker reads the object, scans it, writes a report, and publishes the result. The Core Vault API consumes the result and updates Postgres.

If you build in that order, you buy a domain, issue a certificate, and install Kong before a scan can succeed. When the upload fails, you will not know whether DNS, TLS, Kong, IAM, or the scan is wrong. The user path is the right order for explaining the running system. It is the wrong order for constructing it.

The build order in this file is the reverse kind of thinking: put down the dependencies first, prove each one alone, and expose the system to a browser only after the scan works through a port-forward.

## How to choose the next step yourself

Use this test whenever you are unsure what to do next. It is the method, and the phases below are one application of it.

1. Write the invariant the step is supposed to protect. For IronGate the invariants are already listed in the on-prem guide: untrusted bytes stay off the API, the code that parses them holds no credentials, tenants stay isolated, redelivery does not duplicate findings, a hostile archive cannot escape, a finding does not store the raw secret, and a crash does not lose or duplicate the job.
2. Ask what must already exist for this step to be testable. A pod cannot assume an IAM role before the cluster has an OIDC issuer. A bucket policy cannot name a role before the role exists. If the dependency is missing, the dependency is the next step.
3. Ask what you can prove with this step alone. "The bucket exists" is weak. "A role can write one prefix and cannot list the bucket" is a proof.
4. Refuse a step that only makes the demo look finished. DNS, a logo, and a FinOps chart do not change whether tenant B can read tenant A's scan.
5. Keep the domain still. If an AWS feature forces a new scan state, stop and fix the port. The cloud profile is a new adapter, not a new product.

When a later section says "why this step is here", it is applying that test.

## What stays the same as on-prem

The cloud profile changes adapters and the platform around them. These decisions do not change, and the reasons are in the on-prem guide:

- The browser uploads straight to object storage. The API never receives the zip.
- The client calls `complete`. The API checks the object and writes the outbox in the same database transaction. An S3 event is not the primary trigger.
- The outbox is the guarantee. SQS is the transport, the way RabbitMQ is the transport on-prem.
- Each consumer acknowledges only after its result is durable. The worker deletes `scan.requested` after the report is written and `scan.completed` is sent. The API deletes `scan.completed` after its database commit. Permanent failures are not retried. Transient failures are retried with a cap, then dead-lettered, and the API marks dead-lettered scans `failed`.
- The worker has no database credentials. The Core Vault API is the only writer of scan state.
- Unpacking and parsing run in a separate process with no network and no credentials.
- Postgres row-level security, `withTenant`, `auth_lookup`, the relay role, and a non-owner application role stay as they are.
- Findings store a fingerprint and a redacted preview. The raw secret stays out of the database, the report, and the logs.
- The worker is a separate process. It does not run inside the API, and it is not a Lambda in this profile.
- OPA evaluates the same Rego files, as a sidecar in the worker pod. Policy does not move into TypeScript because the cluster is on AWS.
- The API authenticates the caller. Kong may check the credential again. Kong is not the first check.
- Applications read secrets from mounted files through the `SecretPort` file adapter.

If you change one of those because "AWS tutorials do it differently", you now have two products.

## What each on-prem piece becomes on AWS

- MinIO becomes S3. Same two buckets, `quarantine` and `verified`. Same key prefix `tenants/{tenantId}/scans/{scanId}/`.
- RabbitMQ becomes SQS. One queue for `scan.requested`, one for `scan.completed`, each with a dead-letter queue.
- Vault becomes Secrets Manager. External Secrets Operator (ESO) syncs from Secrets Manager instead of from Vault, into the same file mounts. The `SecretPort` file adapter does not change.
- A local Postgres container becomes RDS for PostgreSQL 16, in a private subnet.
- The Compose network becomes a VPC. Security groups and Kubernetes network policy replace "everything on one Docker network".
- Environment variables on your laptop become short-lived AWS credentials from IRSA, plus secrets mounted as files.
- stdout logs become the same JSON logs, shipped to CloudWatch. The fields do not change.
- OpenCost on a cluster becomes OpenCost plus AWS Budgets. Neither one, alone, is cost per tenant scan.
- HashiCorp Vault's place in the diagram is Secrets Manager. Do not run both unless you have a reason you can write down.

The domain package does not get an AWS import. The new code lives in `packages/adapters-aws`, and it is smaller than you expect: S3 for `StoragePort`, SQS for `QueuePort`. Secrets need no AWS adapter at all, because ESO moved that integration into the platform.

## The cloud structure, piece by piece

Read this section as the running system. The build phases come after it.

### Account, region, and the bill

Use one AWS account for this learning deployment, separate from any account that holds real data. Turn on CloudTrail in that account before you create buckets. Set a budget alarm for yourself.

Why this is part of the structure, not paperwork: a public bucket or a forgotten NAT gateway is a security and money failure that no application test will catch. CloudTrail is the record of AWS API calls. Your Postgres audit chain is the record of product events. You need both. CloudTrail can show that a role called `PutObject`, once you enable S3 data events, because object-level calls are not logged by default. It does not know the tenant unless the object key contains the tenant id, which is why the key prefix is part of the design.

### Network

One VPC. Public subnets for the load balancer only. Private subnets for EKS nodes and RDS. RDS has no public address.

VPC endpoints, so private pods and private nodes can reach AWS APIs without a path to the internet:

- S3, as a gateway endpoint. ECR stores image layers in S3, so private nodes need this endpoint to pull images.
- As interface endpoints: `sqs`, `secretsmanager`, `sts`, `ec2`, `ecr.api`, `ecr.dkr`, `logs` for CloudWatch Logs, `monitoring` for CloudWatch metrics, and `elasticloadbalancing` for the load balancer controller. Add `eks-auth` only if you choose EKS Pod Identity instead of IRSA.

Why STS is on that list: IRSA works by exchanging the pod's service-account token for temporary credentials at STS. If the pod has no internet route and no STS endpoint, that exchange fails. The usual bad repair is to paste a static access key into the pod. The endpoint is what makes "no static keys" possible on a private network.

Why the ECR and EC2 endpoints are on that list: a node in a private subnet has to register with the cluster and pull the image. Without those endpoints, the node never becomes ready, and the usual bad repair is to move nodes into a public subnet.

The trap the endpoint list does not solve: third-party images. Kong, OPA, Fluent Bit, ESO, and cert-manager are published on Docker Hub, Quay, or GitHub's registry, not in your ECR. A private node with no NAT cannot pull them. Use an ECR pull-through cache rule for each upstream registry, or copy the pinned images into your own ECR repositories. Both keep the nodes private. Copying is the same habit an air-gapped on-prem cluster forces on you.

The nodes also need to reach the EKS API server. Turn on private access for the cluster endpoint, so that traffic stays in the VPC, and restrict public access to your own address or turn it off.

A NAT gateway is the fallback for anything that has no endpoint, including a public certificate authority and most DNS providers' APIs. It costs money while it exists. Add it when a step truly needs egress, and know which step that is.

Why the network comes before the cluster: EKS nodes, RDS, and endpoints all land in subnets you have already chosen. Moving a database to a private subnet after the API is public is a migration. Choosing the subnets first is a decision.

### Object storage

Two buckets. Block all public access. Default encryption on. The quarantine bucket is readable by the worker role and by nothing that serves browsers. The verified bucket holds JSON reports.

Permissions, per role:

- API role: create pre-signed uploads for the quarantine prefix, which requires `s3:PutObject` there, because a pre-signed URL carries the signer's permissions. Call `HeadObject` on that prefix. Read reports with `GetObject` on the verified prefix, because the API validates each report before committing findings. No `s3:ListBucket`.
- Worker role: `GetObject` on quarantine, `PutObject` on verified. Nothing else.
- Neither role gets `s3:*`.

On S3, `HeadObject` is authorized by `s3:GetObject`. IAM cannot allow the HEAD and forbid the download. The control that remains is the code path: `complete` calls HEAD and does not read the body, and the worker is the only workload whose job is to download the zip.

A detail that will confuse you the first time: without `s3:ListBucket`, S3 answers a HEAD for a missing key with 403, not 404, so that the caller cannot probe which keys exist. The S3 adapter must map that 403 to "object not available", the same result MinIO's 404 produces. Write a contract test for it. Otherwise "the client never uploaded" looks like an IAM outage.

The upload is a pre-signed POST policy with `content-length-range`, the same as on-prem. The quarantine bucket needs a CORS rule that allows only the portal origin to POST.

Add a bucket policy statement that denies `GetObject` on quarantine unless the request comes through your S3 VPC endpoint (`aws:SourceVpce`). Browser uploads still work, because they are writes. A worker credential that leaks out of the cluster then cannot download quarantined archives from the internet.

Why two buckets rather than two prefixes in one bucket: a mistaken bucket policy applies to every prefix in that bucket. Separate buckets make "the browser must never read quarantine" a property of the bucket, not a property of every policy statement you remember to write. Prefixes still matter inside the bucket, because the pre-signed URL must name one key, and `complete` must reject a key outside the caller's tenant prefix.

Why the API process must not read the zip: the process that can sign URLs and talk to Postgres is already a high-value target. Giving it the archive bytes puts untrusted content in that process, which is the property the README's quarantine design exists to prevent. The IAM role is wider than that code path, because HEAD and GET share `s3:GetObject`. A compromised API could download an object it can HEAD. That residual risk is why the key is unguessable, the URL is short-lived, and quarantine is not listable. It is also why you do not widen the role any further.

S3 can notify SQS when an object is created. Leave that notification off as the scan trigger. The reasons are the same as on-prem: next to `complete` it would start every scan twice; it can arrive twice on its own; it carries no caller and no correlation id; and a broken notification fails silently. The `complete` call is the trigger you can see in an API log. You may add the notification later as a detector for uploads whose client died before `complete`, if it only feeds the sweeper and never enqueues a scan directly.

### Queue

SQS standard queues, not FIFO, for the first cloud profile.

Why standard: the consumers are already required to be idempotent, because the outbox relay can publish twice. Standard SQS is at-least-once and can deliver out of order. The conditional status update on the scan row handles that. FIFO adds ordering and a five-minute deduplication window. That window is not a substitute for the conditional update, and FIFO throughput is lower. Use FIFO only if a later requirement needs ordering you can name.

The visibility timeout is how long a received message stays hidden from other consumers. If a scan outlives it, SQS delivers the same message to a second worker while the first is still unpacking. Two ways to handle that, and the second is better. One is a timeout longer than the slowest scan, which also means a crashed worker's message waits that long before anyone retries it. The other is a moderate timeout, a few minutes, that the worker extends with `ChangeMessageVisibility` while it is still making progress. The same call gives you backoff on a transient error: do not delete the message, set its visibility to the delay you want, and let it come back.

Each queue has a redrive policy that moves a message to its dead-letter queue after `maxReceiveCount` receives. That count is SQS's version of RabbitMQ's delivery limit, and it is what catches a message that crashes the worker every time. The API consumes the `scan.requested` dead-letter queue and marks those scans `failed` with code `worker_exhausted`. An alarm on dead-letter depth tells you the worker is stuck.

Split the queue permissions the same way as the buckets:

- API role: send to `scan.requested`, because the outbox relay runs with the API. Receive and delete from `scan.completed` and from the `scan.requested` dead-letter queue.
- Worker role: receive, delete, and change visibility on `scan.requested`. Send to `scan.completed`.

The worker does not send `scan.requested`. A worker that can enqueue its own work can hide a bug by creating scans the API never accepted. The API does not send `scan.completed`, so a bug in the API cannot fabricate a finished scan.

`scan.completed` is how the result travels from the worker to the Core Vault API. It is not a notification for the Ops API, and it is not where the product reads status. `GET /scans/:id` reads Postgres. Messages carry the report location, not the findings, because SQS caps message size and a large archive can produce thousands of findings. If a `scan.completed` message ends in its dead-letter queue, the report is still in the verified bucket at its fixed key, and you can replay the message after you fix the cause.

### Database

RDS PostgreSQL 16, encrypted, private, with automated backups. The schema, the RLS policies, `withTenant`, and `auth_lookup` are the ones you already tested on-prem.

Three database users, the same split as on-prem. The RDS master user runs migrations from a one-off job. The API connects as the application role, which does not own the tables and cannot bypass RLS. The outbox relay connects as the relay role, which sees only `outbox`. The worker has no database user.

Why the API pod must not use the master user: the table owner bypasses row-level security. A compromised API that holds the master password can read every tenant, and every RLS test you wrote becomes irrelevant.

Why the worker has no database user here either: it is the component that parses hostile files, and RLS cannot contain a process that holds a valid credential. There is also a resource reason that bites on AWS first. Workers scale with queue depth. Twenty workers with a connection pool each can exhaust the instance's connection limit during a spike, and then the API cannot serve status. Only the API's pods hold connections, and their count is the one you control.

Enforce that at the network too. With the default VPC CNI, pods use their node's security group, so a security group on RDS cannot tell an API pod from a worker pod on the same node. Use one of two tools. Kubernetes network policy, which the VPC CNI can enforce once you enable it, lets you deny the worker's egress to the RDS address. Security groups for pods give the API pods their own security group, which is the only one the RDS security group allows. Network policy is enough for this profile, and it is the same tool you used on k3s.

Why RDS rather than a new database product: the outbox needs a transaction with the scan row. Findings and audit events are relational. Changing the database when you change clouds would throw away the isolation tests. DynamoDB can store scans. It does not give you this RLS model, and it would make the cloud profile a second design.

### Identity for AWS calls: IRSA

IRSA is how a pod calls S3, SQS, and Secrets Manager without a stored access key.

The pieces, in the order they depend on each other:

1. The EKS cluster publishes an OIDC issuer URL.
2. You register that issuer as an IAM OIDC identity provider.
3. Each workload gets its own IAM role. The role's trust policy allows `sts:AssumeRoleWithWebIdentity` only for that cluster's issuer, and only for one namespace and one service account.
4. The Kubernetes service account is annotated with the role ARN.
5. The pod receives a projected token. The AWS SDK exchanges it at STS for credentials that expire.

The workloads that need a role: the API, the worker, ESO (it reads Secrets Manager), the AWS Load Balancer Controller (it creates the load balancer), and Fluent Bit (it writes CloudWatch Logs). The migration job needs no AWS role, because ESO hands it the master password as a file.

Why one role per workload: the API, the worker, and ESO do different things. A shared role means the worker can do anything the API can do, and a bug in the worker inherits the API's permissions. The trust policy's subject condition is what stops a pod in another namespace from assuming the role. A role that trusts the whole account is a role any principal in the account can try to use.

Why this cannot be "step one": the trust policy names the cluster issuer. The issuer does not exist until the cluster exists. You can write the permission policies earlier, because they name bucket and queue ARNs. You cannot finish the trust relationship before the cluster.

Prove IRSA with a temporary pod, before the application starts: the pod can `HeadObject` on its prefix, and the same pod cannot list all buckets. A pod that works because you attached a node instance role with broad S3 access has not proven IRSA. Check which identity the call used with `aws sts get-caller-identity` from inside the pod. Then make sure the node role itself has no S3 or SQS permissions, so a pod without IRSA fails instead of silently borrowing the node's identity.

### Secrets

Secrets Manager holds the API's database password, the relay's database password, the RDS master password for migrations, and the finding HMAC key. Later it holds the key that signs the audit chain head. RDS can create and rotate the master password in Secrets Manager for you. Use that option, so the master password is never typed.

External Secrets Operator syncs each secret into a Kubernetes secret, and the pod mounts it as a file. The application reads it through the same `SecretPort` file adapter it uses on-prem with Vault. This is the choice the diagram draws, and it is now the choice in both guides, for two reasons. One integration pattern covers both profiles, so the application carries no Vault or Secrets Manager client. And it keeps the AWS SDK out of the secret path, which is one less credential flow to audit.

The cost is real, and you pay it on purpose. A Kubernetes secret is stored in etcd, and it is only base64-encoded unless you turn on encryption. Syncing creates a second place the secret lives. Close the gaps:

- Turn on EKS envelope encryption for Kubernetes secrets with a KMS key.
- Restrict `get` and `list` on secrets with RBAC. Human users do not need them.
- Run the worker in its own namespace. Any pod in a namespace can mount any secret in that namespace, so the API's database password must not live where worker pods run. The worker's namespace holds the HMAC key and nothing else.
- Scope ESO's IAM role to the IronGate secrets by ARN, not `secretsmanager:*` on `*`.

Rotation: ESO refreshes on an interval you set, and the kubelet updates a mounted secret file some time after that. Environment variables never update. That is why the adapter reads files, not environment variables, and reads them again when they change. Mount the secret volume as a directory, not with `subPath`, because `subPath` mounts never receive updates. Test rotation once: change the HMAC key in Secrets Manager, and confirm the worker uses the new value without a restart. A secret that rotates in AWS and stays old in the process is an outage you will misread as a database failure.

Why the HMAC key is a secret and the bucket name is not: the bucket name is configuration. The HMAC key is what makes a finding fingerprint meaningful. If the key is in the image or in git, anyone who has the repo can recompute a fingerprint and test guesses of the secret against it.

### Compute

EKS runs the application containers: Angular static files, Core Vault API, scanner worker with its OPA sidecar, and later the Ops API. Build those images from the scan loop you already proved on the laptop. Images live in ECR. Nodes are in private subnets. The worker has no Service that receives traffic from Kong.

Why a container on EKS, when the diagram also says Lambda: the scanner unpacks an untrusted archive onto disk, enforces a byte budget, and should run under a network policy with a tight lifetime. A long-lived worker consuming SQS matches the on-prem worker, so one image and one set of tests cover both profiles. Lambda is a reasonable later consumer if every scan is small and short. It is a poor first cloud shape, because you would be debugging Lambda limits and the scan at the same time, and the on-prem image would no longer be the thing you ship.

Why the worker has no ingress: nothing outside the cluster has a reason to call it. Work arrives from SQS. A worker with a public URL is a second API you did not mean to write.

The parser runs as a child process with the same isolation you built in on-prem Phase G: a different user that cannot read the worker's credential files, no network, and limits on memory and time. On EKS, also make sure that user cannot read the projected IRSA token file. That token is a credential. If you later move parsing to its own short-lived pod for stronger isolation, give that pod no service account token (`automountServiceAccountToken: false`), no IRSA annotation, and a deny-all egress policy.

### Ingress, TLS, and DNS

A load balancer in the public subnets is the only public entry. The AWS Load Balancer Controller creates it from a Kubernetes Service or Ingress, using its own IRSA role. Kong, or another ingress you can also run on-prem, routes the three paths from the diagram. TLS terminates at the edge. The browser speaks HTTPS.

On AWS you have two honest certificate options:

- ACM certificates on the load balancer. AWS renews them. This is the smaller operational load when the deployment is allowed to use AWS.
- cert-manager with Let's Encrypt, as the diagram draws. This matches a portable cluster. It needs egress to Let's Encrypt, and the ACME challenge must succeed, through DNS-01 or a public HTTP-01 path.

DNS-01 proves control of the domain by writing a DNS record. It works when the cluster is not otherwise public, and it can issue wildcard names. It needs cert-manager to reach your DNS provider's API. Most DNS provider APIs have no VPC endpoint, so plan the egress, usually through NAT. HTTP-01 proves control by serving a token on port 80. It is simpler, and it requires that challenge path to be reachable from the internet.

Why DNS and certificates are late in the build: you can prove the scan with `kubectl port-forward`. A certificate does not make `complete` transactional. Add the public name when the port-forwarded scan already passes, so a TLS failure cannot hide an application failure.

Kong's correlation id, rate limit, and token check are useful at the edge. The API still generates a correlation id when the header is missing, and the API still rejects a missing credential. A request that reaches the pod through a port-forward skips Kong. That request must still fail closed.

### Observability

The application keeps writing the JSON log line defined on-prem: timestamp, level, service, tenant id, scan id, correlation id. No zip contents, no tokens, no secrets.

On AWS, Fluent Bit or the OpenTelemetry collector ships those lines to CloudWatch through the `logs` endpoint. The application does not import the CloudWatch SDK. The collector is the adapter, in the same sense as `StoragePort`.

Why CloudWatch here and Loki on-prem: each is the sink that profile can run. The log schema is what must stay identical, or you cannot follow one scan id across profiles. Traces are worth adding once a request crosses Kong, the API, SQS, and the worker. A trace without the scan id is a second system you have to correlate by hand. Put the scan id on the span.

CloudWatch alarms that earn their place early: API 5xx rate, SQS age of oldest message, depth of both dead-letter queues, RDS storage and connection count, and the budget alarm. An alarm on CPU alone will not tell you that scans have stopped.

### FinOps

The README wants scan cost per tenant. AWS Budgets answers a different question: is this account, or this tagged set of resources, over a money threshold. OpenCost answers: what did this cluster workload cost. Neither one knows what a scan is.

The scan row already stores duration and bytes, from the on-prem design. Per-tenant scan cost is those measurements, attributed with the tenant id, plus a rate you choose and write down. Budgets is the guardrail that pages you when the account spends too much. Build FinOps after scans exist and after the cluster emits metrics. A FinOps API with no scan rows has nothing honest to divide.

Tag every resource with environment and system. Tags are how a budget and a cost report know which spend belongs to IronGate. Add the tags when you create the resource, and activate them as cost allocation tags. Tagging later means a month of untagged cost you cannot split.

## Build order

Each phase names the dependency that puts it here, the proof that lets you leave it, and the mistake that looks like progress.

```mermaid
flowchart TD
  guardrails["1 Account guardrails"] --> network["2 Network"]
  network --> dataPlane["3 Data plane, closed"]
  network --> cluster["4 Cluster control plane"]
  dataPlane --> irsa["5 Roles, IRSA, ESO"]
  cluster --> irsa
  irsa --> dbRoles["6 Database roles and migrations"]
  dbRoles --> adapters["7 Cloud adapters"]
  adapters --> portForward["8 Scan through port-forward"]
  portForward --> edgePhase["9 Edge: LB, TLS, DNS, Kong"]
  edgePhase --> observe["10 Logs and alarms"]
  observe --> finops["11 FinOps"]
```

### Phase 1. Account guardrails

Turn on CloudTrail. Create the budget alarm. Confirm you are not using the account root user for daily work. Pick one region and stay in it.

Why first: every later resource is an AWS API call. If CloudTrail is off, you cannot reconstruct who created a public bucket. If there is no budget, the first lesson in cloud cost is an invoice.

Done when: a test API call appears in CloudTrail, and the budget exists.

You understand this when you can say what CloudTrail records that the application audit chain does not.

Mistake that looks like progress: creating the EKS cluster because the README says Kubernetes.

### Phase 2. Network

Create the VPC, public and private subnets, the S3 gateway endpoint, and the interface endpoints named in the network section. Leave NAT off until a phase names the egress it needs.

Why here: buckets can be created without a VPC, but RDS, EKS, and private endpoints cannot be placed correctly until the subnets exist. Doing the network after the cluster means rebuilding the cluster.

Done when: you can draw which subnet is public, which is private, and which AWS API each private workload will reach through an endpoint.

You understand this when you can explain why a missing STS endpoint pushes people toward static access keys.

Mistake that looks like progress: one public subnet "so the tutorial works".

### Phase 3. Data plane, with access still closed

Create the two buckets with their CORS rule, the two queues and their dead-letter queues with a redrive policy, the RDS instance with its master password managed in Secrets Manager, and the KMS keys if you are using customer-managed keys. Block public access on the buckets. Put RDS in a private subnet. Do not invent the application or relay passwords yet. Those roles are created in the database phase, and their passwords are written to Secrets Manager then. Nothing secret goes in git.

Why before compute: a workload that starts before its bucket policy exists gets fixed with a broad policy "just for now". Closed resources force the next phase to grant the minimum.

AWS-managed and customer-managed KMS keys both encrypt the data, and both show up in CloudTrail. The difference is control. With a customer-managed key, you write the key policy, you decide which roles may decrypt, and you can disable the key, which makes everything encrypted with it unreadable at once. You cannot edit an AWS-managed key's policy. If you choose customer-managed keys for the buckets, remember the extra permissions. The API role needs `kms:GenerateDataKey` on the quarantine key, because browser uploads are signed with its credentials. The worker needs `kms:Decrypt` on quarantine and `kms:GenerateDataKey` on verified. The API needs `kms:Decrypt` on verified. Turn on S3 Bucket Keys to cut the number of KMS calls. AWS-managed keys are acceptable for the first deployment if you write down that you will revisit them. The bucket being private matters more than which KMS key you picked.

Done when: the buckets reject a public read, RDS is not publicly reachable, and the master password exists in Secrets Manager with no copy in the repository.

You understand this when you can name which role will be allowed to read quarantine, and confirm that role does not exist yet.

Mistake that looks like progress: uploading a sample zip with a public-read ACL to see the object in a browser.

### Phase 4. Cluster control plane

Create the EKS cluster with nodes in the private subnets and private endpoint access on. Turn on envelope encryption for Kubernetes secrets. Turn on network policy enforcement in the VPC CNI. Record the OIDC issuer URL. Create the ECR repositories for your images, and the pull-through cache rules or mirrored repositories for third-party images. Do not deploy the application yet.

Why after the network and before IRSA: the issuer URL is an output of the cluster, and IRSA cannot be finished without it. Why before the application: you want a cluster you can inspect while it is still empty. Why secrets encryption now: it is easiest to turn on before any secret exists.

Done when: you can read the issuer URL, nodes are not in the public subnets, and a node can pull one third-party image with no NAT gateway.

You understand this when you can point at the issuer URL and say which later trust policy will contain it.

Mistake that looks like progress: deploying the hello-world Nest image to "see the cluster work". That proves the scheduler. It does not prove IronGate, and it starts the habit of shipping the scaffold.

### Phase 5. Roles, trust, IRSA, and ESO

Create one IAM role per workload: API, worker, ESO, load balancer controller, and Fluent Bit. Permission policies name the exact bucket prefixes, queues, and secrets. Trust policies name the issuer, namespace, and service account. Create the namespaces (the worker gets its own), the service accounts, and the annotations. Install ESO with its role, and sync one test secret into a file mount.

Why after the cluster and the data plane: permissions need ARNs, and trust needs the issuer. Why before the application: the first start of the API should already be unable to use a static key, because no static key was created. ESO is here because the next phase's migration job reads the master password through it.

Done when:

- A test pod with the API service account can head an object in the quarantine prefix and cannot list the bucket.
- A test pod with the worker service account can read quarantine and cannot write to it, so a URL it signed would be refused.
- A pod with no service account annotation can do neither, because the node role has no S3 permissions.
- Every call succeeded as the IRSA role, not the node role.
- A pod in the worker namespace cannot reach the RDS endpoint.
- The test secret appears as a file, and updates after you change it in Secrets Manager.

You understand this when you can explain the difference between the permission policy and the trust policy. One says what the role may do. The other says who may become the role.

Mistake that looks like progress: one role named `irongate-admin` attached to every pod.

### Phase 6. Database roles and migrations

From a one-off job inside the VPC, connect as the master user, create the application role and the relay role, and run the same migrations you ran on-prem, including `auth_lookup`. Confirm neither role can bypass RLS. Write each role's password to its own secret in Secrets Manager.

Why after RDS and IRSA, and before the API: the API should boot against a schema that already enforces tenant isolation. Running migrations as the API user would require giving the API the owner role.

Done when: the on-prem RLS tests pass against RDS, using the application role through `withTenant`, plus the `auth_lookup` and relay-role tests.

You understand this when you can say why the migration job and the API must not share a database user, and why the worker has no user at all.

Mistake that looks like progress: pointing the API at the master user because the connection string was already in the RDS console.

### Phase 7. Cloud adapters, proven by the old tests

Implement `packages/adapters-aws`: S3 for `StoragePort` and SQS for `QueuePort`. Run the existing contract tests against these adapters from a one-off job inside the VPC, using the IRSA roles. RDS and the private endpoints are not reachable from your laptop, and opening them to the laptop would undo the network phase. The domain tests do not change. `SecretPort` needs no new adapter. Phase 5 already proved the file mount.

Why here: the cluster, the roles, and the schema exist, so a failing test is about the adapter. Why before deploying the product pods: an adapter bug is cheaper to see in a test than in a CrashLoop.

Done when: the storage and queue contract tests pass on AWS, including these three: a pre-signed upload cannot write outside the key it was given; a HEAD for a missing key returns "not available", not an error; and sending the same payload twice is visible to the consumer, which is why the consumer deduplicates.

You understand this when you can name one behavior that MinIO and S3 must share, and one AWS detail the port must hide, such as the SQS receipt handle or the 403 for a missing key.

Mistake that looks like progress: importing the S3 client into a Nest controller because the adapter package felt slow to create.

### Phase 8. Run the scan through a port-forward

Deploy the worker with its OPA sidecar and the same Rego files. The worker must not report ready until OPA has loaded the policies, because a missing policy looks like a scan bug. Deploy the API with its outbox relay and its two consumers. No public DNS yet. Port-forward the API. Run the same scan you ran on-prem: create, upload with the pre-signed URL, complete, and read findings. The upload goes from your laptop to S3. A private bucket still accepts a pre-signed request, because the signature is the authorization. Do not make the bucket public to make the upload work. Run the tenant isolation check, the zip-slip check, and the forced-crash check that ends in `failed`.

Why before ingress: this is the first time the whole cloud path runs, and you want the failure to be the application, IAM, OPA, or the network, not a certificate. Why after the adapter tests: a port-forward demo that skips the contract tests will pass once and fail on the second tenant.

Done when: the on-prem definition of done for the scan slice passes against EKS, S3, SQS, and RDS. The worker pod has no public route and no route to RDS.

You understand this when you can follow one scan id from the API log, to the `scan.requested` message, to the worker log, to the `scan.completed` message, to the Postgres row.

Mistake that looks like progress: opening the load balancer because the pods are Running.

### Phase 9. Edge: load balancer, TLS, DNS, Kong

Install the AWS Load Balancer Controller. Create the public load balancer. Attach the certificate. Point DNS at the load balancer. Configure Kong routes for `/`, `/api/v1/vault/*`, and `/api/v1/ops/*`. Keep the Ops route unused until that API exists. Confirm the API still returns 401 when the credential is missing, including on a request that did not pass through Kong.

Why last among the user-facing pieces: every dependency of a successful scan is already proven. TLS and DNS now have a working origin.

Done when: the browser path in the diagram works for one scan, the certificate is valid, and a direct pod request without a credential is still rejected.

You understand this when you can explain why DNS is step 1 for the user and a late step for you.

Mistake that looks like progress: treating a successful HTTPS response from the Angular starter page as a successful IronGate deployment.

### Phase 10. Logs, traces, and alarms

Ship the existing JSON logs to CloudWatch. Add the scan id to traces if you enable them. Create the alarms for 5xx, oldest queue message, both dead-letter queues, and database storage and connections.

Why after the scan works: an alarm on a system that has never completed a scan teaches you to ignore alarms. Why before FinOps: cost work is useless if you cannot see that scans are failing.

Done when: one scan id finds the API line and the worker line in CloudWatch, and a deliberately failed message appears on the dead-letter alarm path you chose to test.

You understand this when you can say which log field you would search to follow a tenant's failed scan, and confirm that field is not the raw secret.

Mistake that looks like progress: installing a dashboard before the log line contains the scan id.

### Phase 11. FinOps, after there is something to measure

Activate the cost allocation tags you added at creation. Read OpenCost for cluster workload cost. Use AWS Budgets as the account guardrail. Compute per-tenant scan cost from duration, bytes, and tenant id. Only then build the Ops and FinOps API and the dashboard. The Ops API reads Postgres with a read-only role. It does not write scan state.

Why last: the inputs do not exist earlier. Building the API earlier produces charts of zero, and you will "fix" them with sample data.

Done when: one completed scan contributes a duration and a byte count to a tenant total, and a budget alarm exists independently of that total.

You understand this when you can explain why an AWS Budgets alert is not a per-tenant scan price.

Mistake that looks like progress: wiring the Budgets API into the first version of the vault API.

## Decisions that the diagram leaves open

The diagram shows more than one product in a few boxes. These are the choices this guide makes, and the condition that would reverse each one.

**Container worker, not Lambda.** The same worker image runs on-prem and on EKS, and the unpack budget needs disk and time you control. Reverse this if scans are small, short, and you accept a second runtime with its own isolation tests.

**The worker publishes results, and the Core Vault API writes them.** The diagram has the Ops API consume the result queue and update scan status. This guide gives the worker no database and makes the API the only writer, so the most exposed component cannot reach tenant data, and scanning does not depend on the FinOps service. Reverse this only if the extra hop is measured to be the bottleneck. Even then, a worker with a database role can forge findings for any tenant, because RLS trusts whoever holds the credential, so measure twice.

**`complete` plus outbox, not S3-to-SQS as the trigger.** The API log shows the moment the job was accepted, and the outbox ties that moment to the database commit. Reverse this only if uploads arrive from a producer that cannot call your API. Then the event still has to be verified and deduplicated, and the `complete` path must go, or every scan starts twice.

**Standard SQS, not FIFO.** Idempotency is already required. Reverse this if you gain a requirement for ordered processing that you can state in one sentence.

**IRSA, not EKS Pod Identity.** Pod Identity is the newer mechanism. It needs no OIDC provider per cluster, its trust policy names one AWS service instead of an issuer URL, and you associate roles through the EKS API instead of annotating service accounts. This guide uses IRSA because the README names it, and because it teaches the mechanism underneath. A signed service-account token is exchanged for credentials, and the trust policy decides who may make the exchange. That is the same idea as Vault's Kubernetes auth method on-prem. Reverse this when you run several clusters or many roles, and the per-cluster trust policies become the work. Pod Identity then needs the `eks-auth` endpoint and the Pod Identity Agent add-on.

**ESO into file mounts, not the application calling Secrets Manager.** One secret path for both profiles, and no cloud SDK in the application's secret path. The cost is a copy in etcd, which is why envelope encryption, RBAC on secrets, and a separate worker namespace are part of the choice. Reverse this if a compliance rule forbids secrets in etcd. Then add a Secrets Manager adapter behind `SecretPort`, and the callers still do not change.

**Kong, kept portable, with the API still authenticating.** The README promises one system on AWS and on-prem. An Application Load Balancer with ACM is less work on AWS alone, and it ties the edge to AWS. Reverse the Kong choice if you drop the portable-cluster promise.

**ACM or cert-manager, chosen by egress.** Use ACM when this deployment may use AWS certificate management. Use cert-manager and Let's Encrypt when the certificate process must match the portable cluster, and the cluster can reach the CA and complete DNS-01. Reverse either choice when the network rules change.

**CloudWatch as the AWS log sink.** The application log schema stays the same as on-prem. Reverse this if you operate Loki on AWS as well and you want one query language. Do not change the log fields when you change the sink.

**RDS, not a self-managed Postgres pod, for this cloud profile.** AWS operates backups, patching, and failover. A StatefulSet is the on-prem choice, and it is more database operations than this profile needs. Reverse this if a constraint forbids RDS. The schema does not change either way.

**One quarantine bucket for all tenants, with a tenant prefix and RLS on the metadata.** A bucket per tenant is stronger isolation and a large operational load. Reverse this if a customer contract requires a separate bucket or a separate key per tenant. The object key must still contain the tenant id.

## What "done" means for the cloud profile

The cloud profile is done when all of the following are true, and not before:

- The on-prem scan tests pass against S3, SQS, and RDS, with secrets synced from Secrets Manager by ESO.
- No pod uses a static AWS access key, and the node role has no S3, SQS, or Secrets Manager permissions.
- The API `complete` path heads the object and does not download it. The worker is the only workload that downloads the zip. The worker role cannot write to quarantine. The API role cannot list the quarantine bucket.
- The worker has no database credentials and no network path to RDS. A message that crashes the worker every time ends with the scan in `failed`.
- The application and relay database users cannot bypass row-level security.
- A browser can complete one scan through HTTPS, and a request that skips Kong still needs a credential.
- One scan id is findable in the API log, the worker log, and the database.
- The account has CloudTrail and a budget alarm.

A cluster that serves the Angular starter page over TLS is an earlier, smaller achievement. It is not this list.

## How this teaches the next design

When you face a new diagram, separate the user path from the build path before you create anything. Build the dependency first, and leave a phase only when you have a proof that names what the step was for. Keep one domain, and treat each cloud service as an adapter with a contract test. Put identity in place before the workload, so the workload never learns to run on a static key. Give the component that touches hostile input the fewest credentials of anything in the system. Expose DNS and TLS after the private path works, so a certificate problem cannot impersonate an application problem. Add cost reporting after the system emits the measurements the report claims to divide.

If you can apply those sentences to a system that is not IronGate, the order of these steps has done its job.
