# 🛡️ IronGate — Zero-Trust Cloud Security Posture & Secret Leak Scanner

**IronGate** is an enterprise-grade, multi-tenant **Cloud Security Posture Management (CSPM)** and **Infrastructure-as-Code (IaC) Secret Scanner** engineered for high-security, regulated, and hybrid environments. 

Built on **Kubernetes** using **Hexagonal Architecture (Ports & Adapters)**, IronGate decouples core security domain logic from underlying cloud infrastructure—allowing the exact same codebase to run natively on **AWS** (EKS, S3, SQS, Secrets Manager, IRSA) or inside **air-gapped on-premise clusters** (MinIO, RabbitMQ, HashiCorp Vault, Grafana Loki).

---

### 🏗️ Core Architectural Highlights

* **Zero-Trust Quarantine Ingestion:** Clients upload IaC archives (Terraform, Kubernetes manifests, Helm charts) directly to an isolated **Quarantine Bucket** via short-lived pre-signed URLs, keeping untrusted payloads off application compute pods.
* **Sandboxed Static & Policy Analysis:** Event-driven scanner workers unpack archives in hardened, network-isolated containers with archive-bomb protection—running **entropy/regex secret detection** and **Open Policy Agent (OPA/Rego)** compliance checks before promoting clean reports to a **Verified Object Vault**.
* **Secretless Infrastructure & End-to-End Traceability:** Eliminates static cloud credentials via **Workload Identity / OIDC Federation** and **External Secrets Operator (ESO)**, while **Kong Ingress** injects global `Correlation-ID` headers tracked across PostgreSQL 16 audit logs and **OpenTelemetry / Grafana Loki**.
* **Integrated FinOps & Governance:** A dedicated **Ops & FinOps API** correlates Kubernetes pod resource utilization and cloud spend (OpenCost / AWS Budgets) to track security scan unit economics per tenant.

---

### 🧰 Tech Stack

* **Frontend:** Angular v22 (Zoneless Signals, Enterprise Posture & FinOps Dashboards)
* **Backend & Workers:** Node.js / NestJS (Hexagonal Ports & Adapters, Transactional Outbox, Idempotent Consumers)
* **Security & Policy Engine:** Open Policy Agent (OPA / Rego), Entropy & Regex Secret Redaction
* **Data & Messaging:** PostgreSQL 16 (Multi-Tenant Row-Level Security), S3 / MinIO, SQS / RabbitMQ
* **Platform & Observability:** Kubernetes, Kong API Gateway, cert-manager, External Secrets Operator, OpenTelemetry, Fluent Bit, Grafana Loki / CloudWatch
