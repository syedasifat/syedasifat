## Hi, I'm Syeda Sifat Hasnain — Senior Software Engineer

6 years in software engineering. I build distributed backends in Python and Rust, on PostgreSQL, MongoDB, Redis and Kafka, with a focus on performance and reliability.
Today I work on a workflow-automation platform that runs large task graphs across many worker pods.

### Projects

**Backend & distributed systems**

- [slow-api-rescue](https://github.com/syedasifat/slow-api-rescue) — five FastAPI + PostgreSQL performance fixes, each measured on 1,000,000 orders; OFFSET pagination 41× faster
- [crash-safe-queue](https://github.com/syedasifat/crash-safe-queue) — a Redis Streams job queue measured under killed workers; lost jobs and duplicate applies go to 0
- [resilient-service-kit](https://github.com/syedasifat/resilient-service-kit) — timeouts, retry budgets, circuit breaker, bulkhead and load shedding, each measured; outage retry load 3.35× → 1.05×
- [mini-dag-engine](https://github.com/syedasifat/mini-dag-engine) — a DAG engine on PostgreSQL under killed and paused workers; atomic claim, leases, fencing and fan-in counters take duplicate runs and stuck tasks to 0
- [outbox-claim-check](https://github.com/syedasifat/outbox-claim-check) — transactional outbox, consumer dedup, outbox cleanup and claim check under killed processes; lost events and duplicate effects go to 0
- [kafka-lag-toolkit](https://github.com/syedasifat/kafka-lag-toolkit) — a consumer-lag tool with a Prometheus exporter and five consumer fixes; peak lag 16.0 s → 0.9 s, lost messages after a crash 571 → 0
- [trace-the-slowdown](https://github.com/syedasifat/trace-the-slowdown) — OpenTelemetry traces, Prometheus metrics and Grafana on an API and a Redis Streams worker; a diagnose step names the cause of a slowdown (database, backlog or retries) and named all three injected causes
- [doc-extraction-eval](https://github.com/syedasifat/doc-extraction-eval) — field extraction on synthetic specimen documents, an OCR baseline against two local LLMs with validation, a review rule and a regression gate; baseline 95.4 % field accuracy, review rule caught 10 of 10 errors

**Data & backend**

- [azure-cosmos-db](https://github.com/syedasifat/azure-cosmos-db) — bulk data generation and migration into Azure Cosmos DB
- [TDD-Learning](https://github.com/syedasifat/TDD-Learning) — a temperature service built test-first from user stories

**Machine learning**

- [fabric-stain-detection-yolov3](https://github.com/syedasifat/fabric-stain-detection-yolov3) — fabric stain detection with YOLOv3, served through a REST API
- [lipsync](https://github.com/syedasifat/lipsync) — Google TTS + Wav2Lip + GFPGAN lip-sync video pipeline
- [deep-learning-model-evaluation](https://github.com/syedasifat/deep-learning-model-evaluation) — training and comparison of deep neural network models

### Contact

[Portfolio](https://syedasifat.github.io) · [LinkedIn](https://www.linkedin.com/in/syeda-sifat-hasnain-5037ba193)
