# Suresh Krishnan V — Go, Distributed Systems & Kubernetes Engineer

Go (Golang) Backend, Distributed Systems, and Cloud/CNCF Infrastructure Engineer with ~3 years of experience at **Namlabs Technologies (Atatus)**, based in Chennai, India. I engineer high-throughput telemetry pipelines, distributed observability storage (ClickHouse & S3 Parquet), and multi-cloud Kubernetes platforms across AWS EKS and Azure AKS.

---

## Go Backend, Observability & Distributed Systems Work

- **Go Telemetry Pipelines & CloudWatch Polling** — Built high-throughput Go (Golang) ingestion pipelines, concurrent multi-region AWS CloudWatch polling across 94 services (Redis caching & distributed locking), a zero-loss NSQ-to-S3 archiver/replay service, and size-aware ClickHouse batching across 16 consumers.
- **Distributed Observability Storage (Atatus Lake)** — Architected a distributed Rust observability data lake on S3 Parquet (Apache DataFusion, Arrow Flight, Tantivy, NATS) ingesting 7+ TB/day, accelerating logs, metrics, and traces queries from seconds to milliseconds with multi-tier rollups and cutting ingester memory 44%.
- **Multi-Cloud Kubernetes & CNCF Infrastructure** — Led zero-downtime DigitalOcean-to-AWS EKS migration across MongoDB, ClickHouse, and production APIs; managed 3 AWS EKS and Azure AKS clusters with Helm, Karpenter (Graviton/Spot), KEDA, External Secrets, and CloudNativePG (~19% compute reduction, 96% smaller deploy restart blast radius).
- **Observability Collectors & Multi-Arch CI/CD** — Built Go telemetry collectors for Kubernetes, Oracle DB, and JMX services (Kafka, Cassandra, Tomcat), a 9-region ARM64 Synthetics fleet, GCP Marketplace VM releases, and multi-arch `amd64`/`arm64` CI pipelines (93% faster Rust builds).

## Open Source Contributions & Public Repositories

| Project | Stack | Description |
| --- | --- | --- |
| [bank-vaults/bank-vaults#3460](https://github.com/bank-vaults/bank-vaults/pull/3460) | Go · Kubernetes | Merged PR — Refactored KV-store interfaces across 25 files to propagate `context.Context` for timeout and cancellation safety |
| [thomaspoignant/go-feature-flag#3909](https://github.com/thomaspoignant/go-feature-flag/pull/3909) | Go · GoReleaser | Merged PR — Configured cryptographic release signing in GoReleaser CI workflows |
| [lazynet](https://github.com/sureshkrishnan-v/lazynet) | Go · Linux | Terminal-based Go network monitor for real-time connections and traffic inspection |
| [kubePulse](https://github.com/sureshkrishnan-v/kubePulse) | C · Kubernetes · DNS | Lightweight cluster latency and Kubernetes DNS visibility probe |

## Technical Writing (Go, Kubernetes & Observability)

- [Kubernetes Lessons from Production](https://sureshkrishnanv.online/blog/kubernetes-production-lessons) — Resource requests, readiness probes, PodDisruptionBudgets, and safe rollouts
- [Go Interfaces: The Art of Implicit Contracts](https://sureshkrishnanv.online/blog/go-interfaces) — Designing small, decoupled, testable Go backend abstractions
- [Building a Single-Binary Site with Go](https://sureshkrishnanv.online/blog/hello-world) — Zero-framework `net/http`, `html/template`, and `go:embed` architecture

## Core Tech Stack: Go (Golang), Rust, Kubernetes, ClickHouse & AWS

- **Languages:** Go (Golang), Rust, SQL, PromQL, JavaScript (Node.js), Python, Bash
- **Backend & Distributed Systems:** Microservices, gRPC, REST, SSE, Concurrency & Worker Pools, `pprof` Profiling, NSQ, NATS, Apache Arrow Flight, Kafka
- **Storage & Observability:** ClickHouse, Apache Parquet, Apache DataFusion, Tantivy, PostgreSQL, MySQL, Redis, MongoDB, Oracle DB, OpenTelemetry (OTel), Prometheus
- **Cloud & CNCF:** Kubernetes (K8s), AWS (EKS, EC2, S3, CloudWatch, IAM), Azure (AKS), GCP, Helm, Karpenter, KEDA, External Secrets, CloudNativePG, Terraform, Docker, GitHub Actions, Linux

## Currently Exploring: AI Inference Infrastructure & Systems Rust

- **AI Inference Infrastructure** — LLM serving internals, Prefill vs. Decode, KV-cache memory budgeting, and continuous batching.
- **Systems Rust & Linux Performance** — Tokio async runtime, memory profiling, and low-allocation telemetry pipelines.

---

[sureshkrishnanv.online](https://sureshkrishnanv.online) · [Engineering Blog](https://sureshkrishnanv.online/blog) · [LinkedIn](https://www.linkedin.com/in/sureshkrishnanv) · [sureshkrishnanv@outlook.com](mailto:sureshkrishnanv@outlook.com)
