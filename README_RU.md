# Max B

**Senior QA Automation Engineer / SDET · Java · Backend и API**

Разрабатываю автотесты и инструменты для Java-бэкендов: проверяю API-контракты, распределённые процессы, согласованность данных, восстановление после сбоев и производительность.

[English](README.md) · [HeadHunter](https://hh.ru/resume/4ab050faff117af82e0039ed1f75694a414b50) · [Хабр Карьера](https://career.habr.com/maksb777)

## Стек

**Java 21 · REST Assured · JUnit 5 · TestNG · Spring Boot · PostgreSQL · Kafka**

Контрактные и интеграционные тесты: **OpenAPI, Pact, Testcontainers, WireMock, Awaitility**. Нагрузочное тестирование: **k6, JMeter**. Сборка и CI: **Maven, Docker, GitHub Actions**. Go и Python использую для QA-инструментов и управления тестовыми прогонами.

## Основные проекты

| Проект | Какую задачу решает |
| --- | --- |
| **[ReleaseGate](https://github.com/qa-automation-engineering/modelforge-qa)** | Сравнивает версии бэкенда по HTTP, PostgreSQL и Kafka, проверяет бизнес-инварианты и подтверждает регрессии производительности через k6. |
| **[OrderFlow](https://github.com/qa-automation-engineering/OrderFlow-API-Quality-Platform)** | Проверяет заказы, платежи, остатки и восстановление пяти Spring Boot-сервисов через API, контракты и события. |
| **[Aether](https://github.com/qa-automation-engineering/Aether)** | Находит и сокращает сценарий сбоя Java-сервиса, затем экспортирует автономный регрессионный тест JUnit 5. |
| **[QA TestForge](https://github.com/qa-automation-engineering/qa-testforge)** | Генерирует Java-тесты REST Assured для JUnit 5 или TestNG по описаниям OpenAPI и Postman. |
| **[LoadTrace QA](https://github.com/qa-automation-engineering/loadtrace-qa)** | Запускает нагрузку через k6, сравнивает задержки и ошибки API, формирует интерактивные диагностические отчёты. |

В репозитории каждого проекта находятся описание возможностей, инструкции запуска и результаты проверок.

## Вклад в открытый код

Два изменения приняты в **TestNG**:

- [#3699](https://github.com/testng-team/testng/pull/3699): сохранение CLI-фильтров выбора тестов при экспорте и повторной загрузке XML-набора.
- [#3698](https://github.com/testng-team/testng/pull/3698): воспроизводимые измерения производительности на нагрузке до 100 000 вызовов тестов.

**REST Assured — исправление отправлено на рассмотрение:** [#2093](https://github.com/rest-assured/rest-assured/pull/2093) — устранение потери cookies и состояния сессии при цепочках HTTP-редиректов в `CookieFilter` и `SessionFilter`, включая аутентификацию через форму.

**WireMock — исправление отправлено на рассмотрение:** [#3723](https://github.com/wiremock/wiremock/pull/3723) — сохранение исходного URL запроса в метаданных записи для пользовательских хранилищ маппингов, с регрессионными тестами и [документацией](https://github.com/wiremock/wiremock.org/pull/434).

## Публикация и демо

[Статья на Хабре: диагностика очереди соединений API](https://habr.com/ru/articles/1118598/) · [Интерактивный стенд LoadTrace](https://qa-automation-engineering.github.io/loadtrace-qa/)
