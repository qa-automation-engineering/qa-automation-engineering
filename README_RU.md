# Max B

### QA Automation & Performance Engineer

Автоматизация на Java, воспроизводимые нагрузочные эксперименты, диагностика SQL и JVM.

[English](README.md) · [Каталог проектов](https://github.com/qa-automation-engineering/Portfolio) · [Сертификат Selenium](https://testingbot.com/resources/courses/certificates/QWBL3BhovjuV)

## Основные работы

| Проект | Задачи | Подтверждённый результат |
|---|---|---|
| **[Banking Performance Lab](https://github.com/qa-automation-engineering/banking-performance-engineering-lab)** | Gatling / JMeter, PostgreSQL, Prometheus / Grafana, SQL-планы и JFR | По три прогона каждой версии: медиана p95 **23 → 10 мс**; 30-минутный soak |
| **[Avito API Automation](https://github.com/qa-automation-engineering/avito-qa-automation-autumn-2026)** | REST Assured, JUnit 5, независимые данные, Allure | **16 сценариев / 40 исполнений** в полном API-прогоне; успешный hosted CI |
| **[Banking E2E Automation](https://github.com/qa-automation-engineering/banking-e2e-automation)** | Selenium / Selenide, API, PostgreSQL, Cucumber | **122 уникальных сценария**, **244 исполнения** в Chrome и Edge в hosted CI |

Условия сравнения производительности: локальный стенд, 100 000 заявок, seed 42, 2 сценария/с, три baseline и три optimized прогона. Полная методика и исходные результаты — в проекте.

## Инженерный подход

- Позитивные, негативные, граничные и транзакционные проверки.
- Воспроизводимые наборы данных и независимые тесты.
- Диагностика времени ответа по SQL, JVM и ресурсным метрикам.
- Сохранение версий, исходных результатов и материалов диагностики.
- Регрессионные проверки в CI и отчёты для разбора ошибок.

## Стек

| Направление | Инструменты |
|---|---|
| Автоматизация | Java 21, REST Assured, JUnit 5, TestNG, Selenium, Selenide, Cucumber |
| Нагрузка | Gatling Java DSL, JMeter CLI |
| Данные и диагностика | PostgreSQL, JDBC, Flyway, EXPLAIN ANALYZE, JFR |
| Запуск и отчётность | Maven, GitHub Actions, Allure, JaCoCo, Prometheus, Grafana |

В проектах используются синтетические данные. Каждый репозиторий содержит условия запуска, результаты и ограничения.

Рассматриваю удалённую работу в QA Automation и Performance Engineering.
