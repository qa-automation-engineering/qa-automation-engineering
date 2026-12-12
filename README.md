# Max B

### Senior QA Automation Engineer · Backend / API · Java

I build automated checks for backend APIs, service contracts and distributed business workflows. My projects cover transactional consistency, asynchronous events, failure recovery and performance diagnosis.

**Core stack:** Java 21, Spring Boot, REST Assured, JUnit 5, TestNG, PostgreSQL, Kafka, gRPC, Testcontainers and GitHub Actions. Go and Python support engineering tools and experiment automation.

[Русский](README_RU.md) · [HeadHunter](https://hh.ru/resume/4ab050faff117af82e0039ed1f75694a414b50) · [Habr Career](https://career.habr.com/maksb777)

## Selected projects

| Project | Engineering result | Review |
| --- | --- | --- |
| **[CausalQA](https://github.com/qa-automation-engineering/CausalQA)** | Compares two backend versions, checks business invariants and preserves a reduced scenario that reproduces a regression. Java 21, Spring Boot, React. | [Release 1.0.0](https://github.com/qa-automation-engineering/CausalQA/releases/tag/v1.0.0) · [641 Maven tests and seven acceptance workflows](https://github.com/qa-automation-engineering/CausalQA/blob/main/docs/verification-1.0.0.md) |
| **[QA IncidentLab](https://github.com/qa-automation-engineering/qa-incidentlab)** | Reproduces concurrency and infrastructure failures in Java services with PostgreSQL, Kafka and Toxiproxy; independently checks six business invariants. | [32 distributed experiments; four controlled defects](https://github.com/qa-automation-engineering/qa-incidentlab/blob/v1.0.0/docs/REPORT.md) |
| **[OrderFlow](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform)** | Tests the lifecycle of an order across five Spring Boot services: contracts, idempotency, events, compensation and recovery. | [Release 0.1.0](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform/releases/tag/v0.1.0) · [210 scenarios, three complete runs](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform/blob/main/docs/evidence/results.json) |
| **[LoadTrace QA](https://github.com/qa-automation-engineering/loadtrace-qa)** | Runs k6 workloads, correlates latency and error charts, compares a baseline and candidate, and applies CI performance budgets. Go, React, SQLite. | [Release](https://github.com/qa-automation-engineering/loadtrace-qa/releases/latest) · [Measurements](https://github.com/qa-automation-engineering/loadtrace-qa/blob/main/docs/validation.md) |
| **[QA TestForge](https://github.com/qa-automation-engineering/qa-testforge)** | Generates Java REST Assured contract tests from supported OpenAPI/Postman definitions, with JUnit 5 or TestNG. The local generator is written in Go. | [Windows release 0.2.2](https://github.com/qa-automation-engineering/qa-testforge/releases/tag/v0.2.2) · [Architecture](https://github.com/qa-automation-engineering/qa-testforge/blob/main/docs/ARCHITECTURE.md) |

## CausalQA workspace

[![CausalQA workspace — actual application screenshot](https://raw.githubusercontent.com/qa-automation-engineering/CausalQA/main/docs/images/workspace.png)](https://github.com/qa-automation-engineering/CausalQA)

[Product overview](https://qa-automation-engineering.github.io/CausalQA/) · [Download and run locally](https://github.com/qa-automation-engineering/CausalQA/releases/tag/v1.0.0) · [Verified browser run](https://github.com/qa-automation-engineering/CausalQA/blob/main/docs/images/browser-summary.json)

The overview is a static website. Test execution runs in the local application.

## Technical writing

[Кнопка, которую нажали дважды](https://habr.com/ru/articles/1118598/) — a Russian-language walkthrough of diagnosing connection-pool contention with k6 and LoadTrace QA, then checking the hypothesis with a second run.

## Open-source contributions

- [TestNG #3698](https://github.com/testng-team/testng/pull/3698): reproducible large-suite performance benchmarks — open.
- [TestNG #3699](https://github.com/testng-team/testng/pull/3699): preserve CLI selection when a suite is serialized and read back — open.

Project measurements use controlled test environments and synthetic data; each report identifies its tested revision.
