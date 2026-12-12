# Max B

### Senior QA Automation Engineer · Backend / API · Java

Разрабатываю автоматизированные проверки backend API, контрактов сервисов и распределённых бизнес-сценариев. Основные задачи в проектах — согласованность транзакций, асинхронные события, восстановление после сбоев и диагностика производительности.

**Основной стек:** Java 21, Spring Boot, REST Assured, JUnit 5, TestNG, PostgreSQL, Kafka, gRPC, Testcontainers и GitHub Actions. Go и Python использую для инженерных инструментов и автоматизации экспериментов.

[English](README.md) · [Резюме HH](https://hh.ru/resume/4ab050faff117af82e0039ed1f75694a414b50) · [Хабр Карьера](https://career.habr.com/maksb777)

## Основные проекты

| Проект | Инженерный результат | Что посмотреть |
| --- | --- | --- |
| **[CausalQA](https://github.com/qa-automation-engineering/CausalQA)** | Сравнивает две версии backend-системы, проверяет бизнес-инварианты и сохраняет сокращённый сценарий, воспроизводящий регрессию. Java 21, Spring Boot, React. | [Релиз 1.0.0](https://github.com/qa-automation-engineering/CausalQA/releases/tag/v1.0.0) · [641 Maven-тест и семь приёмочных workflow](https://github.com/qa-automation-engineering/CausalQA/blob/main/docs/verification-1.0.0.md) |
| **[QA IncidentLab](https://github.com/qa-automation-engineering/qa-incidentlab)** | Воспроизводит конкурентные ошибки и инфраструктурные отказы Java-сервисов с PostgreSQL, Kafka и Toxiproxy; независимо проверяет шесть бизнес-инвариантов. | [32 распределённых эксперимента; четыре внесённых дефекта](https://github.com/qa-automation-engineering/qa-incidentlab/blob/v1.0.0/docs/REPORT.md) |
| **[OrderFlow](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform)** | Проверяет жизненный цикл заказа в пяти Spring Boot-сервисах: контракты, идемпотентность, события, компенсации и восстановление. | [Релиз 0.1.0](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform/releases/tag/v0.1.0) · [210 сценариев, три полных прогона](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform/blob/main/docs/evidence/results.json) |
| **[LoadTrace QA](https://github.com/qa-automation-engineering/loadtrace-qa)** | Выполняет нагрузочные сценарии k6, сопоставляет графики задержек и ошибок, сравнивает версии и проверяет пороги производительности в CI. Go, React, SQLite. | [Релиз](https://github.com/qa-automation-engineering/loadtrace-qa/releases/latest) · [Результаты измерений](https://github.com/qa-automation-engineering/loadtrace-qa/blob/main/docs/validation.md) |
| **[QA TestForge](https://github.com/qa-automation-engineering/qa-testforge)** | Генерирует Java-тесты контрактов REST Assured из поддерживаемых OpenAPI/Postman-описаний с JUnit 5 или TestNG. Локальный генератор написан на Go. | [Windows-релиз 0.2.2](https://github.com/qa-automation-engineering/qa-testforge/releases/tag/v0.2.2) · [Архитектура](https://github.com/qa-automation-engineering/qa-testforge/blob/main/docs/ARCHITECTURE.md) |

## Интерфейс CausalQA

[![Рабочий интерфейс CausalQA — реальный скриншот приложения](https://raw.githubusercontent.com/qa-automation-engineering/CausalQA/main/docs/images/workspace.png)](https://github.com/qa-automation-engineering/CausalQA)

[Обзор продукта](https://qa-automation-engineering.github.io/CausalQA/) · [Скачать и запустить локально](https://github.com/qa-automation-engineering/CausalQA/releases/tag/v1.0.0) · [Результаты проверки в браузере](https://github.com/qa-automation-engineering/CausalQA/blob/main/docs/images/browser-summary.json)

Обзор размещён на статическом сайте. Проверки выполняются в локальном приложении.

## Технические публикации

[Кнопка, которую нажали дважды](https://habr.com/ru/articles/1118598/) — разбор ожидания свободного места в пуле: измерения k6, диагностика в LoadTrace QA и повторный прогон для проверки гипотезы.

## Вклад в открытый код

- [TestNG №3698](https://github.com/testng-team/testng/pull/3698): воспроизводимые измерения производительности больших наборов тестов — PR открыт.
- [TestNG №3699](https://github.com/testng-team/testng/pull/3699): сохранение CLI-фильтров при записи и повторном чтении XML-набора тестов — PR открыт.

Измерения выполнены в контролируемых тестовых средах на синтетических данных. В отчётах указаны проверенные версии кода.
