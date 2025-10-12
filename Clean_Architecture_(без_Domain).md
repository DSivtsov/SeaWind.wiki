# Clean Architecture (без Domain)
**Version:** v1  
**Date:** 2025-10-12  
**Status:** ✅ Approved  

📖 About this document

Clean Architecture (без Domain) — документ, описывающий пример реализации архитектурных принципов проекта WorkshopCode (MVP).
Он служит референсом для архитектурных решений команды и показывает, как на примере (`класс Tester`) реализованы зависимости между слоями, потоки данных и правила изоляции бизнес-логики от инфраструктуры.
Документ предназначен для использования как эталон при проектировании новых модулей и сервисов, а также для обучения и ревью кода.

---

## Схема слоёв (Layered Scheme)
```
+------------------+        +------------------+
|      Api         | -----> |   Application    |
+------------------+        +------------------+

+------------------+        +------------------+
|  Infrastructure  | -----> |   Application    |
+------------------+        +------------------+

+----------------------+
|     Application      |
|  (нет логических     |
|   зависимостей)      |
+----------------------+
(могут присутствовать технические линки для сборки WebApplication)
```

**Пояснение:**

* `Api` — внешний слой, реализующий Web-интерфейс и точки входа (Controllers, Endpoints).
* `Application` — центральный слой бизнес-логики и use-case’ов, не зависит от инфраструктуры.
* `Infrastructure` — слой реализации: работа с базами данных, внешними API, файлами и пр.
* `Api.Tests` — тестовый проект, проверяющий взаимодействие слоёв и поведение API.

Технические зависимости между слоями ограничиваются минимумом, необходимым для сборки и запуска приложения.  
Такой подход сохраняет принципы Clean Architecture — бизнес-логика изолирована, а инфраструктура и API могут изменяться независимо.

<p align="center">
  <img src="Clean_Pict.jpeg" width="300"/>
</p>

---

**Поток (Tester):**
```
HTTP → TesterController/Endpoints (Api)
    → ITesterService (Application)
    → ITesterRepository (Application, контракт)
    ← TesterRepositoryPostgres (Infrastructure)
    ← UserDto (Application)
    ← HTTP 200/201/400/404/409 (Api)
```
Пояснения к каждому элементу потока:

* **HTTP → TesterController/Endpoints (Api)** — входящий запрос от клиента (браузер, фронтенд, Postman) попадает в контроллер или endpoint слоя API.
* **→ ITesterService (Application)** — контроллер вызывает сервис уровня бизнес-логики, который реализует основное поведение (use-case).
* **→ ITesterRepository (Application, контракт)** — сервис работает через абстракцию репозитория, не зная, какая конкретная реализация используется.
* **← TesterRepositoryPostgres (Infrastructure)** — конкретная реализация репозитория (EF Core для Postgres) возвращает данные.
* **← UserDto (Application)** — результат работы сервиса преобразуется в DTO, который готов для возврата на уровень API.
* **← HTTP 200/201/400/404/409 (Api)** — контроллер возвращает HTTP-ответ клиенту: успешный (200/201) или с ошибкой (400/404/409).

---

## Архитектурные принципы (Clean без Domain)

* Вся **бизнес-логика** и сценарии (`CreateTester`, `UpdateTester`, `DeleteTester`, `GetTester`, `GetAllTester`) находятся в `Application.UseCases`.
* **Контракты** (`ITesterService`, `ITesterRepository`) в `Application.Abstractions` обеспечивают слабую связанность между слоями.
* **DTO** (`CreateTesterRequest`, `UpdateTesterRequest`, `TesterDto`) выделены в `Application.Dto` и не зависят от инфраструктуры или EF Core.
* Репозитории в `Infrastructure.Postgres` реализуют только CRUD-операции (например, `TesterRepositoryPostgres`) и не содержат бизнес-правил.
* **EF Core контекст** (`TimeDbContext`) и **миграции** полностью изолированы внутри `Infrastructure.Postgres`.
* **Api** служит только транспортным слоем: принимает HTTP-запросы, маппит DTO, вызывает сервис и возвращает корректные HTTP-статусы (200, 201, 400, 404, 409).
* Каждый слой подключается через свой **DI-модуль** (`ApplicationDI`, `InfrastructureDI`, `PresentationDI`), что позволяет подключать или подменять реализации независимо.
* Вся компиляция выполняется со строгими настройками (`<Nullable>enable</Nullable>`, `warningsAsErrors` и т.п.), чтобы предотвратить ошибки на этапе сборки.
* **Application** не использует напрямую DbContext — он работает через интерфейсы. Благодаря этому **юнит-тесты можно выполнять без подключения к реальной БД**, подставляя InMemory-реализацию `ITesterRepository`.
* **Готовность к росту:** при добавлении слоя `Domain` или нового источника данных контракты не ломаются — слои остаются независимыми.

---

## Структура каталогов (реальная для MVP)

```
src/
└─ backend/
   ├─ Api/
   │  ├─ Program.cs
   │  ├─ ApiConfigurations.cs
   │  └─ PresentationDI.cs
   │
   ├─ Application/
   │  ├─ ApplicationDI.cs
   │  ├─ Models/
   │  │  └─ Tester.cs
   │  ├─ Dto/
   │  │  └─ Tester/
   │  │     ├─ CreateTesterRequest.cs
   │  │     ├─ UpdateTesterRequest.cs
   │  │     └─ TesterDto.cs
   │  ├─ Abstractions/
   │  │  ├─ Repositories/
   │  │  │  └─ ITesterRepository.cs
   │  │  └─ Services/
   │  │     └─ ITesterService.cs
   │  └─ UseCases/
   │     └─ Tester/
   │        └─ TesterService.cs
   │
   └─ Infrastructure.Postgres/
      ├─ InfrastructureDI.cs
      ├─ InfrastructureConfigurations.cs
      └─ Time/
         ├─ TimeDbContext.cs
         ├─ TimeDbContextFactory.cs
         ├─ Repositories/
         │  └─ TesterRepositoryPostgres.cs
         └─ Migrations/
            ├─ 20251008043903_Init_Testers.cs
            ├─ 20251008043903_Init_Testers.Designer.cs
            └─ AppDbContextModelSnapshot.cs
```

---

## Что это дает?

* **Прозрачные границы:** каждый слой отвечает за свой уровень — Application = правила, Infrastructure = хранение, Api = транспорт.
* **Лёгкость тестирования:** Application можно тестировать без БД, заменив репозиторий заглушкой.
* **Гибкая инфраструктура:** добавление новых хранилищ (Postgres, Mongo, Redis, S3) требует лишь нового модуля `Infrastructure`, без изменения Application.
* **Готовность к микросервисам:** границы уже выделены контрактами. Возможен поэтапный переход:
  * вынос части `Infrastructure` в отдельные сервисы с контрактами HTTP/gRPC,
  * событийное взаимодействие (RabbitMQ/Kafka) + **Outbox** в текущем монолите,
  * идемпотентность обработчиков и версияция API/событий для обратной совместимости,
  * сохранение `Application` как источника бизнес-правил, разделение на bounded contexts при росте.

---
