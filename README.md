# Max B

### Senior QA Automation Engineer · Backend / API · Java

I build automated checks for backend APIs, service contracts and distributed business workflows. My projects cover transactional consistency, asynchronous events, failure recovery and performance diagnosis.

**Core stack:** Java 21, Spring Boot, REST Assured, JUnit 5, TestNG, PostgreSQL, Kafka, gRPC, Testcontainers and GitHub Actions. Go and Python support engineering tools and experiment automation.

[Русский](README_RU.md) · [HeadHunter](https://hh.ru/resume/4ab050faff117af82e0039ed1f75694a414b50) · [Habr Career](https://career.habr.com/maksb777)

## Flagship project · ReleaseGate

**Release verification for distributed Java backends.** ReleaseGate compares a baseline and candidate, checks business invariants against HTTP, PostgreSQL and Kafka, and applies a separately confirmed k6 performance budget.

- **Functional evidence:** 32 comparisons across two applications. Clean controls passed and deliberately faulty versions were blocked. A reduced banking scenario reproduced the same failure on fresh infrastructure.
- **Performance evidence:** a controlled latency breach was confirmed in a second run. Baseline p99 was 87.77 ms and the delayed candidate reached 1,292.79 ms against a 650 ms budget.
- **Delivery:** the complete acceptance suite passed from a single clean Linux installation. The download includes a local workspace, CLI and reproducible setup.

[Product and architecture](https://github.com/qa-automation-engineering/modelforge-qa/tree/releasegate-integration/releasegate) · [Download ReleaseGate 1.0.0](https://github.com/qa-automation-engineering/modelforge-qa/releases/tag/releasegate-v1.0.0) · [Full acceptance](https://github.com/qa-automation-engineering/modelforge-qa/actions/runs/48980583298)

## Components and other engineering work

| Project | Engineering result | Review |
| --- | --- | --- |
| **[ModelForge QA](https://github.com/qa-automation-engineering/modelforge-qa)** | Generates scenarios from a business model and exports them to CausalQA. | [Release 1.0.0](https://github.com/qa-automation-engineering/modelforge-qa/releases/tag/v1.0.0) |
| **[CausalQA](https://github.com/qa-automation-engineering/CausalQA)** | Compares two backend versions, checks business invariants and preserves a reduced scenario that reproduces a regression. Java 21, Spring Boot, React. | [Release 1.0.0](https://github.com/qa-automation-engineering/CausalQA/releases/tag/v1.0.0) · [641 Maven tests and seven acceptance workflows](https://github.com/qa-automation-engineering/CausalQA/blob/main/docs/verification-1.0.0.md) |
| **[QA IncidentLab](https://github.com/qa-automation-engineering/qa-incidentlab)** | Reproduces concurrency and infrastructure failures in Java services with PostgreSQL, Kafka and Toxiproxy; independently checks six business invariants. | [32 distributed experiments; four controlled defects](https://github.com/qa-automation-engineering/qa-incidentlab/blob/v1.0.0/docs/REPORT.md) |
| **[OrderFlow](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform)** | Tests the lifecycle of an order across five Spring Boot services: contracts, idempotency, events, compensation and recovery. | [Release 0.1.0](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform/releases/tag/v0.1.0) · [210 scenarios, three complete runs](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform/blob/main/docs/evidence/results.json) |
| **[LoadTrace QA](https://github.com/qa-automation-engineering/loadtrace-qa)** | Runs k6 workloads, correlates latency and error charts, compares a baseline and candidate, and applies CI performance budgets. Go, React, SQLite. | [Release](https://github.com/qa-automation-engineering/loadtrace-qa/releases/latest) · [Measurements](https://github.com/qa-automation-engineering/loadtrace-qa/blob/main/docs/validation.md) |
| **[QA TestForge](https://github.com/qa-automation-engineering/qa-testforge)** | Generates Java REST Assured contract tests from supported OpenAPI/Postman definitions, with JUnit 5 or TestNG. The local generator is written in Go. | [Windows release 0.2.2](https://github.com/qa-automation-engineering/qa-testforge/releases/tag/v0.2.2) · [Architecture](https://github.com/qa-automation-engineering/qa-testforge/blob/main/docs/ARCHITECTURE.md) |

[CausalQA workspace screenshot and browser evidence](https://github.com/qa-automation-engineering/CausalQA/blob/main/docs/images/browser-summary.json)

## Technical writing

[Кнопка, которую нажали дважды](https://habr.com/ru/articles/1118598/) — a Russian-language walkthrough of diagnosing connection-pool contention with k6 and LoadTrace QA, then checking the hypothesis with a second run.

## Open-source contributions

- [TestNG #3698](https://github.com/testng-team/testng/pull/3698): reproducible large-suite performance benchmarks — open.
- [TestNG #3699](https://github.com/testng-team/testng/pull/3699): preserve CLI selection when a suite is serialized and read back — open.

Project measurements use controlled test environments and synthetic data; each report identifies its tested revision.
