## Hi, I'm Syeda Sifat Hasnain — Senior Backend Engineer

I build and fix **event-driven backends** that must not lose work and must not stall under load.
I have 6 years of experience. My current work is a distributed workflow-automation platform that executes large graphs of tasks across many worker pods.

**I help teams with:**

- Slow APIs and slow database queries (PostgreSQL, MongoDB)
- Background jobs and queues that lose or duplicate work (Redis Streams, Kafka, Celery)
- Services that hang or crash when a dependency goes down
- Load testing, profiling and capacity sizing before a launch

### Results from production work

| Problem | Result |
|---|---|
| A dashboard metrics endpoint timed out on large tenants | **105 s → 1.7 ms** after a query and index redesign |
| A Redis stream grew to **17.7M** unacknowledged messages and took the cluster down | Root cause found in the consumer; backlog cleared to **0** |
| A PostgreSQL disk filled with **~700 GB** of WAL | Traced to a stalled replication slot; fixed and monitored |
| Workers stalled when a database or cache restarted | Added health-aware retries, readiness gating and 503 load shedding |
| Jobs stuck after a worker pod died mid-run | Built heartbeat scanners and checkpoint-based recovery |

### Stack

**Languages:** Python (asyncio, FastAPI), Rust
**Data:** PostgreSQL, MongoDB, Redis
**Messaging:** Redis Streams, Kafka
**Infra:** Docker, Kubernetes (EKS), gRPC
**Practices:** profiling, load and chaos testing, observability

### Portfolio

See **[syedasifat.github.io](https://syedasifat.github.io)** for case studies and demo projects.

### Earlier work (ML / AI, 2022–2023)

- [fabric-stain-detection-yolov3](https://github.com/syedasifat/fabric-stain-detection-yolov3) — defect detection with YOLOv3
- [MLOps-Basic-Pipeline](https://github.com/syedasifat/MLOps-Basic-Pipeline) — a basic MLOps training pipeline
- [lipsync](https://github.com/syedasifat/lipsync) — lip-sync model experiments
- [azure-cosmos-db](https://github.com/syedasifat/azure-cosmos-db) — Azure Cosmos DB with Python

### Hire me

Available for freelance backend, performance and reliability work.

[LinkedIn](https://www.linkedin.com/in/syeda-sifat-hasnain-5037ba193) · [Portfolio](https://syedasifat.github.io)
<!-- Add your Upwork / Fiverr / LinkedIn links here, for example:
[Upwork](https://www.upwork.com/freelancers/~YOUR_ID) · [Fiverr](https://www.fiverr.com/YOUR_HANDLE)
-->
