# Max B

### Senior QA Automation Engineer · Backend / API · Java

Разрабатываю автоматизированные проверки backend API, контрактов сервисов и распределённых бизнес-сценариев. Основные задачи в проектах — согласованность транзакций, асинхронные события, восстановление после сбоев и диагностика производительности.

**Основной стек:** Java 21, Spring Boot, REST Assured, JUnit 5, TestNG, PostgreSQL, Kafka, gRPC, Testcontainers и GitHub Actions. Go и Python использую для инженерных инструментов и автоматизации экспериментов.

[English](README.md) · [Резюме HH](https://hh.ru/resume/4ab050faff117af82e0039ed1f75694a414b50) · [Хабр Карьера](https://career.habr.com/maksb777)

## Флагманский проект · ReleaseGate

**Проверка релизов распределённых Java-бэкендов.** ReleaseGate сравнивает эталон и кандидата, проверяет бизнес-правила по HTTP, PostgreSQL и Kafka и отдельно подтверждает выполнение порогов производительности через k6.

- **Функциональные проверки:** 32 сравнения на двух приложениях. Исправные версии допущены, версии с известными дефектами заблокированы. Сокращённый банковский сценарий повторил дефект на свежем окружении.
- **Нагрузка:** контролируемое превышение задержки подтверждено повтором. p99 эталона составил 87,77 мс, кандидата с задержкой — 1 292,79 мс при бюджете 650 мс.
- **Поставка:** весь стенд прошёл приёмку из одной чистой установки на Linux. В выпуске есть локальный интерфейс, CLI и инструкция.

[Описание и архитектура](https://github.com/qa-automation-engineering/modelforge-qa/blob/releasegate-integration/releasegate/README_RU.md) · [Скачать ReleaseGate 1.0.0](https://github.com/qa-automation-engineering/modelforge-qa/releases/tag/releasegate-v1.0.0) · [Полная приёмка](https://github.com/qa-automation-engineering/modelforge-qa/actions/runs/48980583298)

## Самостоятельные проекты

| Проект | Инженерный результат | Что посмотреть |
| --- | --- | --- |
| **[QA TestForge](https://github.com/qa-automation-engineering/qa-testforge)** | Генерирует Java-тесты контрактов REST Assured из поддерживаемых OpenAPI/Postman-описаний с JUnit 5 или TestNG. Локальный генератор написан на Go. | [Windows-релиз 0.2.2](https://github.com/qa-automation-engineering/qa-testforge/releases/tag/v0.2.2) · [Архитектура](https://github.com/qa-automation-engineering/qa-testforge/blob/main/docs/ARCHITECTURE.md) |
| **[API Guard](https://github.com/qa-automation-engineering/Portfolio/blob/main/projects/api-guard/README_RU.md)** | Проверки прав доступа, лимитов запросов и восстановления API после сбоя. Java, PostgreSQL, JMeter. | [Результаты проверок](https://github.com/qa-automation-engineering/Portfolio/blob/main/projects/api-guard/verification.json) |

## Технические публикации

[Кнопка, которую нажали дважды](https://habr.com/ru/articles/1118598/) — разбор ожидания свободного места в пуле: измерения k6, диагностика в LoadTrace QA и повторный прогон для проверки гипотезы.

## Вклад в открытый код

- [TestNG №3698](https://github.com/testng-team/testng/pull/3698): воспроизводимые измерения производительности больших наборов тестов — PR открыт.
- [TestNG №3699](https://github.com/testng-team/testng/pull/3699): сохранение CLI-фильтров при записи и повторном чтении XML-набора тестов — PR открыт.

Измерения выполнены в контролируемых тестовых средах на синтетических данных. В отчётах указаны проверенные версии кода.
