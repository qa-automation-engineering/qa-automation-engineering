# Max B

**Senior QA Automation Engineer / SDET · Java · Backend / API**

I build automated tests for Java backends and distributed systems. My focus is API contracts, business invariants, data consistency, and recovery after failures.

[Русский](README_RU.md) · [Portfolio](https://github.com/qa-automation-engineering/Portfolio) · [HeadHunter](https://hh.ru/resume/4ab050faff117af82e0039ed1f75694a414b50) · [Habr Career](https://career.habr.com/maksb777)

## Core stack

| Area | Tools |
| --- | --- |
| Backend and API automation | Java 21, REST Assured, JUnit 5, TestNG, OpenAPI |
| Integration and reliability | Spring Boot, PostgreSQL, Kafka |
| Performance testing | k6, JMeter |
| Build and CI | Maven, GitHub Actions |
| QA tooling | Go for portable tools; Python for orchestration and reports |

## Featured projects

### ReleaseGate — backend release verification

Compares a candidate build with a known-good baseline. It checks business rules against HTTP, PostgreSQL and Kafka, measures performance with k6, and records a release decision with reproducible evidence. The download includes two sample applications, a browser workspace and a CLI.

[Product guide](https://github.com/qa-automation-engineering/modelforge-qa/tree/releasegate-integration/releasegate) · [Download 1.0.0](https://github.com/qa-automation-engineering/modelforge-qa/releases/tag/releasegate-v1.0.0) · [Acceptance run](https://github.com/qa-automation-engineering/modelforge-qa/actions/runs/48980583298)

### Aether — turn Java service failures into JUnit tests

Finds and reduces a sequence of actions that breaks a Java service rule, then exports a standalone JUnit 5 / Maven regression test. Examples cover persistence after restart and Unicode normalization in API responses. The published acceptance results cover 40 runs against defective versions and 40 against fixes.

[Project and quick start](https://github.com/qa-automation-engineering/Aether) · [Release 0.3.0](https://github.com/qa-automation-engineering/Aether/releases/tag/v0.3.0)

### QA TestForge — Java API test generator

Turns supported OpenAPI and Postman definitions into reviewable Java REST Assured tests for JUnit 5 or TestNG. You can review the plan, export a Maven project and run it against a test API. The generator runs locally on Windows.

[Product guide](https://github.com/qa-automation-engineering/qa-testforge) · [Download 0.2.2](https://github.com/qa-automation-engineering/qa-testforge/releases/tag/v0.2.2) · [CI results](https://github.com/qa-automation-engineering/qa-testforge/actions/runs/48710582085)

### API Guard — API access and reliability testing

Shows how to test customer data isolation, API key lifecycle, concurrent rate limits and database outage recovery in a Spring Boot and PostgreSQL service. The case study documents the JUnit, OpenAPI and JMeter checks and their results.

[Case study](https://github.com/qa-automation-engineering/Portfolio/blob/main/projects/api-guard/README.md) · [Verification data](https://github.com/qa-automation-engineering/Portfolio/blob/main/projects/api-guard/verification.json)

## Article and interactive demo

My Habr article examines how waiting for a connection affects API latency. The LoadTrace QA demo lets you compare two recorded k6 runs and inspect individual requests in a selected second.

[Read the article in Russian](https://habr.com/ru/articles/1118598/) · [Open the demo](https://qa-automation-engineering.github.io/loadtrace-qa/)

## Open source

**TestNG · Two merged contributions.** Fixed CLI test selection across XML export and reload ([#3699](https://github.com/testng-team/testng/pull/3699)) and added reproducible performance benchmarks for up to 100,000 test invocations ([#3698](https://github.com/testng-team/testng/pull/3698)).
