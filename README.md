# Max B

### Senior QA Automation Engineer (Java / Backend / API) / SDET

Java backend test automation for REST APIs, event-driven microservices and distributed systems. I design test frameworks, automate integration and contract verification, and develop tools to reduce repetitive engineering work.

[Русский](README_RU.md) · [Portfolio and evidence](https://github.com/qa-automation-engineering/Portfolio) · [HeadHunter](https://hh.ru/resume/4ab050faff117af82e0039ed1f75694a414b50) · [Habr Career](https://career.habr.com/maksb777)

## Selected projects

| Project | Engineering scope | Reproducible evidence |
|---|---|---|
| **[CausalQA — regression intelligence](https://github.com/qa-automation-engineering/CausalQA)** | Java 21 / Spring Boot, React/TypeScript. Baseline/candidate workflows, HTTP/gRPC/SQL/Kafka observations, business invariants, verified evidence and fresh-replay minimization. | [v1.0.0](https://github.com/qa-automation-engineering/CausalQA/releases/tag/v1.0.0) · [641 Maven tests; 7 accepted hosted gates; Windows/Linux/container installation](https://github.com/qa-automation-engineering/CausalQA/blob/main/docs/verification-1.0.0.md) |
| **[QA IncidentLab — Distributed Systems Reliability Lab](https://github.com/qa-automation-engineering/qa-incidentlab)** | Java 21 / Spring Boot, PostgreSQL, Kafka, Testcontainers, Toxiproxy. Controlled failures, concurrent transactions, six independent invariants and raw-evidence verification. | [v1.0.0](https://github.com/qa-automation-engineering/qa-incidentlab/releases/tag/v1.0.0) · [32 real distributed experiments, 4/4 controlled defects](https://github.com/qa-automation-engineering/qa-incidentlab/blob/v1.0.0/docs/REPORT.md) · [CI](https://github.com/qa-automation-engineering/qa-incidentlab/actions/runs/48795711017) |
| **[OrderFlow](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform)** | Java 21 / Spring Boot; five services, REST, gRPC, Kafka, PostgreSQL, Pact and Testcontainers. Transactions, consistency, contracts and recovery. | [Test source](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform/tree/main/tests/src/test/java) · [Architecture](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform/blob/main/docs/test-architecture.md) · [210 scenarios, 630/630 executions, 8/8 controlled defects](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform/blob/main/docs/evidence/results.json) · [CI](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform/actions/runs/48614143278) |
| **[QA TestForge](https://github.com/qa-automation-engineering/qa-testforge)** | Portable local tool for generating Java REST Assured tests from supported OpenAPI/Postman definitions with JUnit 5 or TestNG. | [Source](https://github.com/qa-automation-engineering/qa-testforge/tree/main/internal/forge) · [Architecture](https://github.com/qa-automation-engineering/qa-testforge/blob/main/docs/ARCHITECTURE.md) · [Windows release v0.2.2](https://github.com/qa-automation-engineering/qa-testforge/releases/tag/v0.2.2) · [CI](https://github.com/qa-automation-engineering/qa-testforge/actions) |
| **[API Access Control & Reliability Lab](https://github.com/qa-automation-engineering/api-access-control-reliability-lab)** | Java API integration tests, authorization, tenant isolation, concurrent operations and reliability on a synthetic service. | [Test source](https://github.com/qa-automation-engineering/api-access-control-reliability-lab/tree/main/banking-service/src/test/java) · [30 JUnit methods, 16 schema checks, 4/4 controlled defects](https://github.com/qa-automation-engineering/api-access-control-reliability-lab/blob/main/docs/EVIDENCE_INDEX.md) · [CI](https://github.com/qa-automation-engineering/api-access-control-reliability-lab/actions) |
| **[Banking Performance Lab](https://github.com/qa-automation-engineering/banking-performance-engineering-lab)** | Java API, Gatling, JMeter, SQL optimization and JVM diagnostics. | [Gatling scenarios](https://github.com/qa-automation-engineering/banking-performance-engineering-lab/tree/main/gatling-tests/src/test/java) · [Median p95: 23 → 10 ms; three runs per version](https://github.com/qa-automation-engineering/banking-performance-engineering-lab/blob/main/reports/results.json) · [CI](https://github.com/qa-automation-engineering/banking-performance-engineering-lab/actions) |

## Technical focus and language choices

**Java 21** is the primary language for backend services, test frameworks and API/integration tests. A shared JVM ecosystem supports typed domain models, Spring Boot, REST Assured, JUnit 5 and TestNG. Kafka, gRPC, PostgreSQL, Pact, OpenAPI and Testcontainers support distributed-system verification.

**Go** powers QA TestForge: its parser, generator, CLI and embedded server can be packaged as a portable executable. The generated test code is Java, not Go.

**Python** supports test data, orchestration, quality gates and evidence processing. **SQL** supports database verification and query analysis. GitHub's language badge reflects detected source volume, so it may show Python for a Java-based laboratory with substantial supporting tooling.

[Competency-to-evidence matrix](https://github.com/qa-automation-engineering/Portfolio/blob/main/skills/evidence-matrix.md)

## Open-source contributions

[TestNG PR #3698](https://github.com/testng-team/testng/pull/3698) — reproducible large-suite benchmarks.  
[TestNG PR #3699](https://github.com/testng-team/testng/pull/3699) — XML suite round-trip regression fix and tests.

Both PRs were open and not merged as of 11 December 2026.

All measurements describe controlled laboratory runs using synthetic data, not production deployments or commercial contracts. OrderFlow source and CI evidence are public; v0.1.0 is a release draft.
