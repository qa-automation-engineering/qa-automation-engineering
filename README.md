# Max B

**Senior QA Automation Engineer / SDET · Java · Backend & API**

I build automated tests and tools for Java backends: API contracts, distributed workflows, data consistency, failure recovery and performance.

[Русский](README_RU.md) · [HeadHunter](https://hh.ru/resume/4ab050faff117af82e0039ed1f75694a414b50) · [Habr Career](https://career.habr.com/maksb777)

## Stack

**Java 21 · REST Assured · JUnit 5 · TestNG · Spring Boot · PostgreSQL · Kafka**

Contract and integration testing: **OpenAPI, Pact, Testcontainers, WireMock, Awaitility**. Performance: **k6, JMeter**. Build and delivery: **Maven, Docker, GitHub Actions**. Go and Python support QA tooling and test orchestration.

## Selected projects

| Project | What it does |
| --- | --- |
| **[ReleaseGate](https://github.com/qa-automation-engineering/modelforge-qa)** | Compares backend releases using HTTP, PostgreSQL and Kafka evidence, checks business invariants and confirms performance regressions with k6. Includes [CausalQA 1.0.1](https://github.com/qa-automation-engineering/CausalQA/releases/tag/v1.0.1), a standalone workflow comparison and regression reproduction engine. |
| **[OrderFlow](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform)** | Tests orders, payments, inventory and recovery across five Spring Boot services, with API, contract and event-driven checks. |
| **[Aether](https://github.com/qa-automation-engineering/Aether)** | Finds and reduces Java service failures, then exports standalone JUnit 5 regression tests. |
| **[QA TestForge](https://github.com/qa-automation-engineering/qa-testforge)** | Generates Java REST Assured tests for JUnit 5 or TestNG from OpenAPI and Postman definitions. |
| **[LoadTrace QA](https://github.com/qa-automation-engineering/loadtrace-qa)** | Runs API workloads with k6, compares latency and errors, and produces interactive diagnostic reports. |

## Open-source contributions

| Project | Contribution | Status |
| --- | --- | --- |
| TestNG | [#3699](https://github.com/testng-team/testng/pull/3699): preserve CLI test selection across XML export and reload. | Merged |
| TestNG | [#3698](https://github.com/testng-team/testng/pull/3698): reproducible performance benchmarks up to 100,000 test invocations. | Merged |
| REST Assured | [#2093](https://github.com/rest-assured/rest-assured/pull/2093): preserve cookies and sessions across HTTP redirect chains. | Submitted for review |
| WireMock | [#3723](https://github.com/wiremock/wiremock/pull/3723): preserve the original request URL in recording metadata for custom mapping storage; companion [documentation PR #434](https://github.com/wiremock/wiremock.org/pull/434). | Submitted for review |
| Spring Vault | [#1131](https://github.com/spring-projects/spring-vault/pull/1131): use the configured Jackson mapper for typed KV reads through VaultClient. | Submitted for review |
| R2DBC PostgreSQL | [#773](https://github.com/pgjdbc/r2dbc-postgresql/pull/773): support schema-qualified enum registrations, including arrays. | Submitted for review |

## Publication and demo

[Habr: diagnosing API connection-pool contention](https://habr.com/ru/articles/1118598/) · [LoadTrace interactive demo](https://qa-automation-engineering.github.io/loadtrace-qa/)
