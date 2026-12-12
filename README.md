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

## Independent projects

| Project | Engineering result | Review |
| --- | --- | --- |
| **[QA TestForge](https://github.com/qa-automation-engineering/qa-testforge)** | Generates Java REST Assured contract tests from supported OpenAPI/Postman definitions, with JUnit 5 or TestNG. The local generator is written in Go. | [Windows release 0.2.2](https://github.com/qa-automation-engineering/qa-testforge/releases/tag/v0.2.2) · [Architecture](https://github.com/qa-automation-engineering/qa-testforge/blob/main/docs/ARCHITECTURE.md) |
| **[API Guard](https://github.com/qa-automation-engineering/Portfolio/blob/main/projects/api-guard/README.md)** | Tests API access policies, request limits, and recovery after a database outage. Java, PostgreSQL, JMeter. | [Verification results](https://github.com/qa-automation-engineering/Portfolio/blob/main/projects/api-guard/verification.json) |

## Technical writing

[Кнопка, которую нажали дважды](https://habr.com/ru/articles/1118598/) — a Russian-language walkthrough of diagnosing connection-pool contention with k6 and LoadTrace QA, then checking the hypothesis with a second run.

## Open-source contributions

- [TestNG #3698](https://github.com/testng-team/testng/pull/3698): reproducible large-suite performance benchmarks — open.
- [TestNG #3699](https://github.com/testng-team/testng/pull/3699): preserve CLI selection when a suite is serialized and read back — open.

Project measurements use controlled test environments and synthetic data; each report identifies its tested revision.
