# Max B

### Senior QA Automation Engineer (Java / Backend / API) / SDET

Автоматизация тестирования REST API, распределённых систем и микросервисов на Java. Проектирую тестовые фреймворки, автоматизирую интеграционные и контрактные проверки, создаю собственные инструменты для сокращения трудозатрат.

[English](README.md) · [Портфолио](https://github.com/qa-automation-engineering/Portfolio) · [Резюме HH](https://hh.ru/resume/4ab050faff117af82e0039ed1f75694a414b50) · [Хабр Карьера](https://career.habr.com/maksb777)

## Основные проекты

| Проект | Инженерная задача | Код и результаты |
|---|---|---|
| **[CausalQA — анализ регрессий](https://github.com/qa-automation-engineering/CausalQA)** | Java 21 / Spring Boot, React/TypeScript. Сценарии baseline/candidate, наблюдения HTTP/gRPC/SQL/Kafka, бизнес-инварианты, проверяемые результаты и минимизация с новым воспроизведением. | [v1.0.0](https://github.com/qa-automation-engineering/CausalQA/releases/tag/v1.0.0) · [641 Maven-тест; 7 приёмочных workflow; установка Windows/Linux/контейнер](https://github.com/qa-automation-engineering/CausalQA/blob/main/docs/verification-1.0.0.md) |
| **[QA IncidentLab — Distributed Systems Reliability Lab](https://github.com/qa-automation-engineering/qa-incidentlab)** | Java 21 / Spring Boot, PostgreSQL, Kafka, Testcontainers, Toxiproxy. Контролируемые отказы, конкурентные транзакции, шесть независимых инвариантов и проверка первичных доказательств. | [Релиз v1.0.0](https://github.com/qa-automation-engineering/qa-incidentlab/releases/tag/v1.0.0) · [32 реальных распределённых эксперимента, 4/4 внесённых дефекта](https://github.com/qa-automation-engineering/qa-incidentlab/blob/v1.0.0/docs/REPORT.md) · [CI](https://github.com/qa-automation-engineering/qa-incidentlab/actions/runs/48795711017) |
| **[OrderFlow](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform)** | Java 21 / Spring Boot; пять микросервисов, REST, gRPC, Kafka, PostgreSQL, Pact и Testcontainers. Транзакции, согласованность данных, контракты и восстановление после сбоев. | [Автотесты](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform/tree/main/tests/src/test/java) · [Архитектура](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform/blob/main/docs/test-architecture.md) · [210 сценариев, 630/630 исполнений, 8/8 внесённых дефектов](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform/blob/main/docs/evidence/results.json) · [CI](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform/actions/runs/48614143278) |
| **[QA TestForge](https://github.com/qa-automation-engineering/qa-testforge)** | Локальный инструмент генерации Java-автотестов REST Assured из поддерживаемых OpenAPI/Postman-описаний с JUnit 5 или TestNG. | [Исходники](https://github.com/qa-automation-engineering/qa-testforge/tree/main/internal/forge) · [Архитектура](https://github.com/qa-automation-engineering/qa-testforge/blob/main/docs/ARCHITECTURE.md) · [Windows v0.2.2](https://github.com/qa-automation-engineering/qa-testforge/releases/tag/v0.2.2) · [CI](https://github.com/qa-automation-engineering/qa-testforge/actions) |
| **[API Access Control & Reliability Lab](https://github.com/qa-automation-engineering/api-access-control-reliability-lab)** | Интеграционные автотесты Java API: права доступа, изоляция данных, конкурентные операции и надёжность синтетического сервиса. | [Автотесты](https://github.com/qa-automation-engineering/api-access-control-reliability-lab/tree/main/banking-service/src/test/java) · [30 методов JUnit, 16 проверок схем, обнаружены 4/4 внесённых дефекта](https://github.com/qa-automation-engineering/api-access-control-reliability-lab/blob/main/docs/EVIDENCE_INDEX.md) · [CI](https://github.com/qa-automation-engineering/api-access-control-reliability-lab/actions) |
| **[Banking Performance Lab](https://github.com/qa-automation-engineering/banking-performance-engineering-lab)** | Производительность Java API, Gatling, JMeter, оптимизация SQL и диагностика JVM. | [Сценарии Gatling](https://github.com/qa-automation-engineering/banking-performance-engineering-lab/tree/main/gatling-tests/src/test/java) · [Медиана p95: 23 → 10 мс, по три прогона каждой версии](https://github.com/qa-automation-engineering/banking-performance-engineering-lab/blob/main/reports/results.json) · [CI](https://github.com/qa-automation-engineering/banking-performance-engineering-lab/actions) |

## Технологии и выбор языков

**Java 21** — основной язык серверных приложений, тестовых фреймворков и API/интеграционных автотестов. Единая JVM-экосистема позволяет использовать строго типизированные модели, Spring Boot, REST Assured, JUnit 5 и TestNG. Kafka, gRPC, PostgreSQL, Pact, OpenAPI и Testcontainers используются для проверок распределённых систем.

**Go** — язык самого приложения QA TestForge: парсер, генератор, CLI и локальный веб-сервер поставляются как самостоятельный исполняемый файл. Генерируемые автотесты написаны на Java, а не Go.

**Python** — подготовка тестовых данных, управление стендами, автоматические проверки результатов и отчётность. **SQL** — проверка данных и анализ запросов. Метка GitHub зависит от объёма распознанных файлов, поэтому у Java-стенда с большим объёмом вспомогательного инструментария может отображаться Python.

[Матрица компетенций и подтверждений](https://github.com/qa-automation-engineering/Portfolio/blob/main/skills/evidence-matrix.md)

## Вклад в открытый код

[TestNG PR №3698](https://github.com/testng-team/testng/pull/3698) — воспроизводимые измерения больших наборов тестов.  
[TestNG PR №3699](https://github.com/testng-team/testng/pull/3699) — исправление регрессии сериализации XML и тесты.

На 11 декабря 2026 года оба PR открыты и ещё не приняты.

Результаты относятся к контролируемым лабораторным прогонам на синтетических данных, а не промышленным внедрениям или коммерческим контрактам. Код OrderFlow и результаты CI опубликованы; релиз v0.1.0 пока в черновике.
