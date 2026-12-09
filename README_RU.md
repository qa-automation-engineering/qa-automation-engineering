# Max B

### QA Automation / Performance Engineer

Автоматизирую проверки API и браузерных сценариев, исследую причины задержек и сохраняю результаты так, чтобы эксперимент можно было повторить.

[English](README.md) · [Каталог проектов](https://github.com/qa-automation-engineering/Portfolio) · [Сертификат Selenium](https://testingbot.com/resources/courses/certificates/QWBL3BhovjuV) · [HackerRank](https://www.hackerrank.com/profile/quantai2024) · [Резюме HeadHunter](https://hh.ru/resume/4ab050faff117af82e0039ed1f75694a414b50)

## Вклад в открытый код — TestNG

Изменения направлены в [официальный репозиторий TestNG](https://github.com/testng-team/testng). На 9 декабря 2026 года оба PR открыты и ещё не приняты в основную ветку; актуальные проверки и обсуждение доступны по ссылкам.

| Работа | Содержание и результаты |
|---|---|
| [PR №3698 — производительность больших тестовых наборов](https://github.com/testng-team/testng/pull/3698) | Java-сценарии от 100 до 100 000 вызовов, три типа нагрузки, 36 измерений; время, память, объём отчётов и воспроизводимый baseline. |
| [PR №3699 — регрессия сериализации XML](https://github.com/testng-team/testng/pull/3699) | Воспроизведено дублирование выполнения, подготовлено исправление и регрессионные тесты; локально успешно прошли 16 целевых проверок. |

## Нагрузка и диагностика

| Проект | Что посмотреть | Подтверждённый результат |
|---|---|---|
| **[LoadTrace QA](https://github.com/qa-automation-engineering/loadtrace-qa)** · [интерактивное демо](https://qa-automation-engineering.github.io/loadtrace-qa/) | Сервис на Go и дашборд TypeScript/React: нагрузка API, живые графики, сравнение прогонов, пороги CI и проверка ответов LLM. В браузере открыт записанный пример; [свой прогон](https://github.com/qa-automation-engineering/loadtrace-qa#quick-start) запускается локально. | На встроенном SQLite-стенде при той же нагрузке p99 **3 001 → 122 мс** после устранения очереди пула. [Отчёт](https://github.com/qa-automation-engineering/loadtrace-qa/blob/main/docs/evidence/browser-report.html). |
| **[Banking Performance Lab](https://github.com/qa-automation-engineering/banking-performance-engineering-lab)** · [релиз](https://github.com/qa-automation-engineering/banking-performance-engineering-lab/releases/latest) | Ипотечный API на Java/Spring Boot, Gatling Java DSL и JMeter; Python — генерация данных, запуск, мониторинг и анализ. SQL-планы, JFR, Prometheus/Grafana. | По три прогона каждой версии: медиана p95 **23 → 10 мс**; 30-минутный soak. [Измерения](https://github.com/qa-automation-engineering/banking-performance-engineering-lab/blob/main/reports/results.json). |

## API и браузерные сценарии

| Проект | Что посмотреть | Подтверждённый результат |
|---|---|---|
| **[Banking E2E Automation](https://github.com/qa-automation-engineering/banking-e2e-automation)** · [релиз](https://github.com/qa-automation-engineering/banking-e2e-automation/releases/latest) | Ипотечное приложение и автотесты на Java: Selenium/Selenide, REST Assured, БД и BDD; Python — управление стендом, дашборд и отчётность. | **122 уникальных сценария / 244 исполнения** в Chrome и Edge. [CI](https://github.com/qa-automation-engineering/banking-e2e-automation/actions/runs/47761780674). |
| **[API Access Control & Reliability Lab](https://github.com/qa-automation-engineering/api-access-control-reliability-lab)** · [релиз](https://github.com/qa-automation-engineering/api-access-control-reliability-lab/releases/latest) | Синтетический сервис на Java/Spring Boot, проверки JUnit/REST Assured/JMeter; Python — скрипты воспроизведения и проверок. | **30 методов JUnit, 16 проверок схем, обнаружены 4 из 4 внесённых дефектов**. [Доказательства](https://github.com/qa-automation-engineering/api-access-control-reliability-lab/blob/main/docs/EVIDENCE_INDEX.md). |
| **[Avito API Automation](https://github.com/qa-automation-engineering/avito-qa-automation-autumn-2026)** · [релиз](https://github.com/qa-automation-engineering/avito-qa-automation-autumn-2026/releases/latest) | Java: REST Assured, JUnit 5; Python — запуск, обработка доказательств и регрессионные проверки инструментария. Самостоятельное публичное задание. | **16 сценариев / 40 исполнений** в полном API-прогоне. [CI](https://github.com/qa-automation-engineering/avito-qa-automation-autumn-2026/actions/runs/47755396164). |

Лабораторные проекты используют синтетические данные. Задание Avito выполнено самостоятельно по открытой постановке; это не клиентский заказ. У каждого проекта есть инструкция запуска, результаты и ограничения.

## Технологический стек

| Направление | Технологии и назначение |
|---|---|
| Java 21 | Тестовые сервисы Spring Boot, автотесты API/UI, интеграционные и нагрузочные сценарии |
| Python | Управление испытаниями, генерация синтетических данных, обработка результатов, отчётность и автопроверки вспомогательных инструментов |
| Go | Сервис и инструментарий LoadTrace QA |
| TypeScript / React | Браузерный дашборд LoadTrace QA |
| Автоматизация тестирования | REST Assured, Selenium, Selenide, JUnit 5, TestNG, Cucumber |
| Производительность | Gatling (Java DSL), JMeter, k6, JFR, Prometheus, Grafana |
| Данные и CI/CD | PostgreSQL, SQLite, Maven, Docker, GitHub Actions, Allure |

Проекты используют несколько языков. Метка языка GitHub отражает объём учитываемых файлов, а не обязательно язык приложения или основного набора автотестов. Python составляет существенную часть инженерного инструментария лабораторий.

Рассматриваю удалённую работу в QA Automation и Performance Engineering.
