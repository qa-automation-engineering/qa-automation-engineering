# Max B

### QA Automation / Performance Engineer

I build test automation for APIs and browser journeys, investigate performance bottlenecks, and turn measurements into reproducible evidence.

[Русский](README_RU.md) · [Project catalogue](https://github.com/qa-automation-engineering/Portfolio) · [Selenium credential](https://testingbot.com/resources/courses/certificates/QWBL3BhovjuV) · [HackerRank](https://www.hackerrank.com/profile/quantai2024) · [HeadHunter résumé](https://hh.ru/resume/4ab050faff117af82e0039ed1f75694a414b50)

## Open-source contributions — TestNG

Submitted to the official [TestNG repository](https://github.com/testng-team/testng). Both PRs were open and not merged when checked on 9 December 2026; follow the linked pages for review and CI status.

| Upstream work | Scope and evidence |
|---|---|
| [PR #3698 — Large-suite performance benchmarks](https://github.com/testng-team/testng/pull/3698) | Java workloads from 100 to 100,000 invocations, three workload types, 36 measured samples; timing, memory, report sizes and reproducible baseline. |
| [PR #3699 — XML suite round-trip regression](https://github.com/testng-team/testng/pull/3699) | Reproduced duplicate execution, implemented a focused fix and added regression tests; 16 targeted tests passed locally. |

## Load testing and diagnostics

| Project | Explore | Verified result |
|---|---|---|
| **[LoadTrace QA](https://github.com/qa-automation-engineering/loadtrace-qa)** · [interactive demo](https://qa-automation-engineering.github.io/loadtrace-qa/) | Go service and TypeScript/React dashboard for API load testing, live charts, comparisons, CI gates and LLM response evaluation. The web demo opens a recorded example; [run your own test](https://github.com/qa-automation-engineering/loadtrace-qa#quick-start). | Built-in SQLite connection-pool case: p99 **3,001 → 122 ms** under the same workload. [Evidence](https://github.com/qa-automation-engineering/loadtrace-qa/blob/main/docs/evidence/browser-report.html). |
| **[Banking Performance Lab](https://github.com/qa-automation-engineering/banking-performance-engineering-lab)** · [release](https://github.com/qa-automation-engineering/banking-performance-engineering-lab/releases/latest) | Java/Spring Boot mortgage API, Gatling Java DSL and JMeter; Python for data generation, orchestration, monitoring and analysis. SQL plans, JFR and Prometheus/Grafana diagnostics. | Three runs per version: median p95 **23 → 10 ms**; 30-minute soak. [Results](https://github.com/qa-automation-engineering/banking-performance-engineering-lab/blob/main/reports/results.json). |

## API and browser automation

| Project | Explore | Verified result |
|---|---|---|
| **[Banking E2E Automation](https://github.com/qa-automation-engineering/banking-e2e-automation)** · [release](https://github.com/qa-automation-engineering/banking-e2e-automation/releases/latest) | Java/Spring Boot mortgage application and Java UI/API/DB/BDD tests (Selenium/Selenide, REST Assured); Python for lab orchestration, dashboard and reporting. | **122 unique cases / 244 hosted executions** across Chrome and Edge. [CI](https://github.com/qa-automation-engineering/banking-e2e-automation/actions/runs/47761780674). |
| **[API Access Control & Reliability Lab](https://github.com/qa-automation-engineering/api-access-control-reliability-lab)** · [release](https://github.com/qa-automation-engineering/api-access-control-reliability-lab/releases/latest) | Java/Spring Boot and JUnit/REST Assured/JMeter checks on a synthetic service; Python scripts for reproduction and checks. | **30 JUnit methods, 16 schema checks, 4/4 controlled defects detected**. [Evidence](https://github.com/qa-automation-engineering/api-access-control-reliability-lab/blob/main/docs/EVIDENCE_INDEX.md). |
| **[Avito API Automation](https://github.com/qa-automation-engineering/avito-qa-automation-autumn-2026)** · [release](https://github.com/qa-automation-engineering/avito-qa-automation-autumn-2026/releases/latest) | Java API automation (REST Assured, JUnit 5); Python runner, evidence processing and runner regression tests. Independent public assignment. | **16 scenarios / 40 executions** per full API run. [Hosted CI](https://github.com/qa-automation-engineering/avito-qa-automation-autumn-2026/actions/runs/47755396164). |

The labs use synthetic data. Avito is an independently completed public assignment, not a customer engagement. Each project explains its setup, results and limits.

## Technical stack

| Area | Technologies and role |
|---|---|
| Java 21 | Spring Boot test services; API, UI, integration and load-test code |
| Python | Test orchestration, synthetic data generation, evidence processing, reporting and automated checks of supporting tools |
| Go | LoadTrace QA service and tooling |
| TypeScript / React | LoadTrace QA browser dashboard |
| Test automation | REST Assured, Selenium, Selenide, JUnit 5, TestNG, Cucumber |
| Performance | Gatling (Java DSL), JMeter, k6, JFR, Prometheus, Grafana |
| Data and delivery | PostgreSQL, SQLite, Maven, Docker, GitHub Actions, Allure |

These are mixed-language engineering projects: GitHub's language label reflects the volume of classified files, not necessarily the language of the application or primary test suite. Python is a substantial part of the lab tooling, not just generated output.

Open to remote QA Automation and Performance Engineering roles.
