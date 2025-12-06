## ⚙️ Справочные документы

### ⚙️ CI/CD и окружения

| Документ | Описание |
|-----------|-----------|
| [CI_Validation_Rules](CI_Validation_Rules) | Справочник обязательных проверок CI: build, тесты, миграции, артефакты, docker, frontend. |
| [Environment_Data_Workflow_Reference](Environment_Data_Workflow_Reference) | Справочник по окружениям (DEV, TST, PRD, CI): деплой, миграции и синхронизация данных. |
| [ENV: DEV / TST и использование CI/CD](env-dev-tst-ci-cd) | Детальное описание окружений DEV и TST, роли CI и CD, логики деплоя и поведения системы при отсутствии TST. |


---

### 🌱 Seeding Data

| Документ | Описание |
|-----------|-----------|
| [SeedingOrganization](SeedingOrganization) | Общие подходы к организации сидирования (Seeding Data): DAG-модель, уровни зависимостей, порядок и фазы заполнения таблиц. |

---

### 🔐 Аутентификация и авторизация (ASP.NET Identity + JWT)

| Документ | Описание |
|-----------|-----------|
| [Use Identity & JWT](Use%20Identity%20%26%20JWT) | Обзор совместной работы ASP.NET Identity и JWT: механизм claims, маппинг, совместимость, различия между вариантами реализации (Identity + JWT / чистый JWT / cookies). |
| [How works JWT Bearer + Identity](How%20works%20JWT%20Bearer%20%2B%20Identity) | Пошаговое объяснение принципа работы схемы Bearer Authentication с ASP.NET Identity: выдача токена, проверка подписи, использование `ClaimsPrincipal` и взаимодействие Middleware. |

---

### ⚠️ Исключения и обработка ошибок

| Документ | Описание |
|-----------|-----------|
| [ExceptionHandling](Exception_handling) | Справочник по централизованной обработке ошибок (ProblemDetails, ExceptionFilter, JWT events, ModelState). |

---

### 🧪 Тестирование (Testing)

| Документ | Описание |
|-----------|-----------|
| [Creation_Testing_Notes](Creation_Testing_Notes) | Информационные заметки о тестировании: роль тестов, практический подход, применение TDD и реальные отраслевые практики. |
| [Analize HTML Coverage Report](Analize%20HTML%20Coverage%20Report) | Как читать HTML Coverage Report: где брать отчёт, как интерпретировать метрики, находить непокрытые участки кода и планировать тесты. |

