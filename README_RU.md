# Max B

**Senior QA Automation Engineer / SDET · Java · Backend и API**

Разрабатываю автотесты для Java-бэкендов и распределённых систем. Основные задачи — проверка API-контрактов, бизнес-правил, согласованности данных и восстановления после сбоев.

[English](README.md) · [Портфолио](https://github.com/qa-automation-engineering/Portfolio/blob/main/README_RU.md) · [HeadHunter](https://hh.ru/resume/4ab050faff117af82e0039ed1f75694a414b50) · [Хабр Карьера](https://career.habr.com/maksb777)

## Вклад в открытый код

**TestNG · Два принятых изменения.** Исправил сохранение выбора тестов при экспорте и повторной загрузке XML ([#3699](https://github.com/testng-team/testng/pull/3699)) и добавил воспроизводимые замеры производительности на нагрузке до 100 000 вызовов тестов ([#3698](https://github.com/testng-team/testng/pull/3698)).

## Проекты

### ReleaseGate — проверка бэкенда перед релизом

Сравнивает новую версию с эталоном. Проверяет бизнес-правила по HTTP, PostgreSQL и Kafka, измеряет задержки через k6 и формирует решение о допуске с воспроизводимыми результатами. В комплекте два демоприложения, локальный интерфейс и CLI.

[Описание и запуск](https://github.com/qa-automation-engineering/modelforge-qa/blob/releasegate-integration/releasegate/README_RU.md) · [Скачать 1.0.0](https://github.com/qa-automation-engineering/modelforge-qa/releases/tag/releasegate-v1.0.0) · [Результаты приёмки](https://github.com/qa-automation-engineering/modelforge-qa/actions/runs/48980583298)

### QA TestForge — генератор Java-тестов для API

Создаёт тесты REST Assured для JUnit 5 или TestNG по поддерживаемым описаниям OpenAPI и Postman. Можно проверить план, открыть сгенерированный Maven-проект и запустить тесты на стенде. Генератор работает локально на Windows.

[Описание и запуск](https://github.com/qa-automation-engineering/qa-testforge/blob/main/README_RU.md) · [Скачать 0.2.2](https://github.com/qa-automation-engineering/qa-testforge/releases/tag/v0.2.2) · [Результаты CI](https://github.com/qa-automation-engineering/qa-testforge/actions/runs/48710582085)

### API Guard — проверка доступа и надёжности API

Показывает, как проверить изоляцию данных клиентов, жизненный цикл API-ключей, лимиты параллельных запросов и восстановление Spring Boot-сервиса после отключения PostgreSQL. В кейсе описаны проверки JUnit, OpenAPI и JMeter и опубликованы результаты.

[Описание кейса](https://github.com/qa-automation-engineering/Portfolio/blob/main/projects/api-guard/README_RU.md) · [Результаты проверок](https://github.com/qa-automation-engineering/Portfolio/blob/main/projects/api-guard/verification.json)
