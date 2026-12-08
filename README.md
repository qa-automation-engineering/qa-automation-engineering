# Max B

### QA Automation / Performance Engineer

I build test automation for APIs and browser journeys, investigate performance bottlenecks, and turn measurements into reproducible evidence.

[Русский](README_RU.md) · [Project catalogue](https://github.com/qa-automation-engineering/Portfolio) · [Selenium credential](https://testingbot.com/resources/courses/certificates/QWBL3BhovjuV)

## Load testing and diagnostics

| Project | Explore | Verified result |
|---|---|---|
| **[LoadTrace QA](https://github.com/qa-automation-engineering/loadtrace-qa)** · [interactive demo](https://qa-automation-engineering.github.io/loadtrace-qa/) | Go application for API load testing, live charts, comparisons, CI gates and LLM response evaluation. The web demo opens a recorded example; [run your own test](https://github.com/qa-automation-engineering/loadtrace-qa#quick-start). | Built-in SQLite connection-pool case: p99 **3,001 → 122 ms** under the same workload. [Evidence](https://github.com/qa-automation-engineering/loadtrace-qa/blob/main/docs/evidence/browser-report.html). |
| **[Banking Performance Lab](https://github.com/qa-automation-engineering/banking-performance-engineering-lab)** · [release](https://github.com/qa-automation-engineering/banking-performance-engineering-lab/releases/latest) | Synthetic mortgage API, Gatling/JMeter load, SQL plans, JVM and Prometheus/Grafana diagnostics. | Three runs per version: median p95 **23 → 10 ms**; 30-minute soak. [Results](https://github.com/qa-automation-engineering/banking-performance-engineering-lab/blob/main/reports/results.json). |

## API and browser automation

| Project | Explore | Verified result |
|---|---|---|
| **[Banking E2E Automation](https://github.com/qa-automation-engineering/banking-e2e-automation)** · [release](https://github.com/qa-automation-engineering/banking-e2e-automation/releases/latest) | Synthetic mortgage application with Selenium/Selenide, API, database and BDD checks. | **122 unique cases / 244 hosted executions** across Chrome and Edge. [CI](https://github.com/qa-automation-engineering/banking-e2e-automation/actions/runs/47761780674). |
| **[API Access Control & Reliability Lab](https://github.com/qa-automation-engineering/api-access-control-reliability-lab)** · [release](https://github.com/qa-automation-engineering/api-access-control-reliability-lab/releases/latest) | Synthetic service testing API keys, tenant isolation, concurrent quotas and database outages. | **30 JUnit methods, 16 schema checks, 4/4 controlled defects detected**. [Evidence](https://github.com/qa-automation-engineering/api-access-control-reliability-lab/blob/main/docs/EVIDENCE_INDEX.md). |
| **[Avito API Automation](https://github.com/qa-automation-engineering/avito-qa-automation-autumn-2026)** · [release](https://github.com/qa-automation-engineering/avito-qa-automation-autumn-2026/releases/latest) | API option of a public QA assignment; REST Assured, JUnit 5 and isolated test data. | **16 scenarios / 40 executions** per full API run. [Hosted CI](https://github.com/qa-automation-engineering/avito-qa-automation-autumn-2026/actions/runs/47755396164). |

The labs use synthetic data. Avito is an independently completed public assignment, not a customer engagement. Each project explains its setup, results and limits.

**Stack:** Java 21, Go, REST Assured, Selenium, Selenide, JUnit 5, TestNG, Cucumber, Gatling, JMeter, PostgreSQL, Docker, GitHub Actions, Allure, Prometheus and Grafana.

Open to remote QA Automation and Performance Engineering roles.
