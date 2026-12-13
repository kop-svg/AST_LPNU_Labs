# AST-Labs

Лабораторні роботи з курсу «Автоматизовані системи тестування програмного продукту».

**Виконав:** Шаповал А.С., група ПМ-31 · **Варіант:** 6

| Лабораторна | Тема | Інструменти | Папка |
|---|---|---|---|
| №1 | Модульне тестування ПЗ | C#, MSTest, Reflection, SQL Server LocalDB | [Lab1](Lab1) |
| №2 | Web тестування з використанням Selenium | C#, Selenium WebDriver, SpecFlow, NUnit, Page Object | [Lab2](Lab2) |
| №3 | Тестування Web API | C#, RestSharp, SpecFlow, NUnit (Restful-booker, Dog CEO) | [Lab3](Lab3) |
| №4 | Тестування продуктивності | Apache JMeter 5.6.3 (github.com) | [Lab4](Lab4) |

У кожній папці лежить код (або тестовий план) і звіт у форматі `.docx`.

## Лабораторна №1 — модульне тестування
Тести для методів `InsertSymbol` та `IsOperator` бібліотеки `AnalaizerClassLibrary` (калькулятор). Тестові дані зберігаються в базі даних: перед запуском виконайте SQL-скрипт із папки та переконайтеся, що встановлено SQL Server LocalDB.

## Лабораторна №2 — Selenium + SpecFlow
Сайт XYZ Bank: вхід Bank Manager Login, сортування клієнтів за ім’ям. Потрібні .NET SDK та браузер Chrome. Відкрийте рішення `Lab2.slnx` у Visual Studio й запустіть тести в Test Explorer.

## Лабораторна №3 — Web API
CRUD-тести сервісу Restful-booker та тести публічного API Dog CEO за допомогою RestSharp і SpecFlow. Для запуску потрібне підключення до інтернету.

## Лабораторна №4 — JMeter
Файл `Lab4.jmx` — тестовий план для сайту github.com (три запити, пауза між запитами, перевірка коду відповіді 200, слухачі Summary Report та Aggregate Report). Відкрийте його в Apache JMeter 5.6.3. Навантаження свідомо помірне, оскільки сайт є стороннім сервісом.
