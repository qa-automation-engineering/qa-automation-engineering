# Max B

### QA Automation & Performance Engineer

Java test automation, reproducible load experiments, SQL and JVM diagnostics.

[Русский](README_RU.md) · [Project catalogue](https://github.com/qa-automation-engineering/Portfolio) · [Selenium credential](https://testingbot.com/resources/courses/certificates/QWBL3BhovjuV)

## Selected projects

| Project | Engineering focus | Verified result |
|---|---|---|
| **[Banking Performance Lab](https://github.com/qa-automation-engineering/banking-performance-engineering-lab)** | Gatling / JMeter, PostgreSQL, Prometheus / Grafana, SQL plans and JFR | Three runs per version: median p95 **23 → 10 ms**; 30-minute soak |
| **[Avito API Automation](https://github.com/qa-automation-engineering/avito-qa-automation-autumn-2026)** | REST Assured, JUnit 5, isolated test data, Allure | **16 scenarios / 40 executions** per full API run; live GitHub CI passed |
| **[Banking E2E Automation](https://github.com/qa-automation-engineering/banking-e2e-automation)** | Selenium / Selenide, API, PostgreSQL, Cucumber | **122 unique cases**, **244 executions** across Chrome and Edge in hosted CI |

Performance comparison: local setup, 100,000 applications, seed 42, 2 journeys/s, three baseline and three optimized runs. Full conditions and evidence are linked in the project.

## Engineering practice

- Design positive, negative, boundary and transactional checks.
- Build repeatable datasets and keep tests independent.
- Connect response-time changes to SQL, JVM and resource telemetry.
- Preserve run versions, raw results and diagnostic evidence.
- Run regression checks in CI and publish actionable reports.

## Stack

| Area | Tools |
|---|---|
| Automation | Java 21, REST Assured, JUnit 5, TestNG, Selenium, Selenide, Cucumber |
| Performance | Gatling Java DSL, JMeter CLI |
| Data and diagnostics | PostgreSQL, JDBC, Flyway, EXPLAIN ANALYZE, JFR |
| Delivery and reporting | Maven, GitHub Actions, Allure, JaCoCo, Prometheus, Grafana |

Projects use synthetic data. Each repository documents its setup, measured results and limits.

Open to remote QA Automation and Performance Engineering roles.
