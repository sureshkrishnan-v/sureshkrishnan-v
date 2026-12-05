# Suresh Krishnan V

**Go · Distributed Systems · Kubernetes & CNCF · Observability**

Go, Distributed Systems & Kubernetes Engineer with ~3 years of experience at **Namlabs Technologies (Atatus)**, based in Chennai, India. Building high-throughput telemetry pipelines, distributed observability storage, and multi-cloud Kubernetes platforms.

---

### Production Focus

- **Go Telemetry & Streaming** — High-throughput Go ingestion pipelines, concurrent multi-region AWS CloudWatch polling (94 services, Redis caching & distributed locking), zero-loss NSQ-to-S3 archiver/replay, and unified ClickHouse batching across 16 consumers.
- **Distributed Observability Storage** — Architected **Atatus Lake** (Rust, S3 Parquet, Apache DataFusion, Arrow Flight, Tantivy, NATS) ingesting 7+ TB/day, speeding up logs, metrics, and traces queries from seconds to milliseconds with multi-tier rollups.
- **Multi-Cloud Kubernetes & CNCF** — Zero-downtime DigitalOcean-to-AWS EKS migration and production operations across 3 AWS EKS and Azure AKS clusters with Helm, Karpenter, KEDA, External Secrets, and CloudNativePG.
- **Observability Collectors** — Go collectors for Kubernetes, Oracle DB, and JMX services (Kafka, Cassandra, Tomcat), plus a 9-region Synthetics fleet and GCP Marketplace releases.

### Open Source & Public Repos

| Project | Stack | Notes |
| --- | --- | --- |
| [bank-vaults/bank-vaults#3460](https://github.com/bank-vaults/bank-vaults/pull/3460) | Go · Kubernetes | Merged — Refactored KV-store interfaces across 25 files to propagate `context.Context` |
| [thomaspoignant/go-feature-flag#3909](https://github.com/thomaspoignant/go-feature-flag/pull/3909) | Go · GoReleaser | Merged — Configured cryptographic release signing in GoReleaser CI workflows |
| [lazynet](https://github.com/sureshkrishnan-v/lazynet) | Go | Terminal-based network monitor |
| [kubePulse](https://github.com/sureshkrishnan-v/kubePulse) | C · Kubernetes | Cluster latency and DNS visibility probe |

### Core Stack

- **Languages:** Go, Rust, SQL, PromQL, JavaScript (Node.js), Python, Bash
- **Backend & Distributed:** Microservices, gRPC / REST / SSE, Concurrency & Worker Pools, `pprof`, NSQ, NATS, Apache Arrow Flight, Kafka
- **Storage & Observability:** ClickHouse, Apache Parquet, Apache DataFusion, Tantivy, PostgreSQL, MySQL, Redis, MongoDB, Oracle DB, OpenTelemetry, Prometheus
- **Cloud & CNCF:** Kubernetes, AWS (EKS, EC2, S3, CloudWatch, IAM), Azure (AKS), GCP, Helm, Karpenter, KEDA, External Secrets, CloudNativePG, Terraform, Docker, GitHub Actions, Linux

### Currently Exploring

- **AI Inference Infrastructure** — LLM serving internals, Prefill vs. Decode, KV-cache memory budgeting, and continuous batching.
- **Systems Rust & Profiling** — Tokio async runtime, Linux performance diagnostics, and low-allocation telemetry pipelines.

---

[sureshkrishnanv.online](https://sureshkrishnanv.online) · [Writing](https://sureshkrishnanv.online/blog) · [LinkedIn](https://www.linkedin.com/in/sureshkrishnanv) · [sureshkrishnanv@outlook.com](mailto:sureshkrishnanv@outlook.com)
