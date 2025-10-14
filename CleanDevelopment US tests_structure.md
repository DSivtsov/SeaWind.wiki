# Структура тестов по проектам
На примере  US2-1

Коротко: один **проект тестов на слой** + понятные суффиксы. Для US — папка `US<id>_<slug>` внутри каждого тест-проекта с одинаковыми именами тест-классов.

```text
/solution-root
├─ src/
│  ├─ backend/
│  │  ├─ Api/                         # ASP.NET Core API
│  │  ├─ Application/                 # CQRS/Handlers
│  │  ├─ Infrastructure.Postgres/     # EF Core / Repositories
│  │  └─ Infrastructure.Stubs/        # DEV-only stubs
│  └─ frontend/ (если есть)
└─ tests/
   ├─ api.tests/                       # Интеграция HTTP (Minimal API/MVC) + Swagger shape
   │  ├─ Api.Tests.csproj
   │  └─ US2_1_ViewAllCourses/
   │     ├─ GetAllCourses_ContractTests.cs        # 200/Content-Type/JSON schema
   │     ├─ GetAllCourses_RolesSmokeTests.cs      # Guest/Student/Mentor/Admin = 200
   │     └─ GetAllCourses_RealDbTests.cs          # WebApplicationFactory + Testcontainers Pg
   │
   ├─ application.tests/               # Юниты для хендлеров/валидаторов/маппинга
   │  ├─ Application.Tests.csproj
   │  └─ US2_1_ViewAllCourses/
   │     ├─ GetAllCourses_Handler_HappyPath.cs    # Repo→DTO list
   │     ├─ GetAllCourses_Handler_Empty.cs        # []
   │     └─ GetAllCourses_Handler_Exceptions.cs   # bubbling/Policy
   │
   ├─ infrastructure.tests/            # Интеграция с БД на уровне репозитория
   │  ├─ Infrastructure.Tests.csproj
   │  └─ US2_1_ViewAllCourses/
   │     ├─ CourseRepository_GetAll_ReturnsSeed.cs
   │     ├─ CourseRepository_Nullables_Mapping.cs
   │     └─ CourseRepository_Sorting_AsNoTracking.cs
   │
   └─ e2e.tests/ (опционально, Post-MVP)          # Full stack: API+DB(+frontend mock)
      ├─ E2E.Tests.csproj
      └─ Smoke/
         └─ Courses_List_IsVisible.cs
```

Привязка тест-проектов к слоям
------------------------------

| Слой | Проект тестов | Что проверяем (минимум) |
| --- | --- | --- |
| **API** | `api.tests` | HTTP статусы/схема JSON/роли/Swagger присутствует/эндпоинт ходит в БД |
| **Application** | `application.tests` | Логика хендлеров, маппинг DTO, реакции на исключения, пустые результаты |
| **Infrastructure** | `infrastructure.tests` | Репозиторий с реальной схемой (Testcontainers Postgres), AsNoTracking/сортировка/nullable |
| **(E2E, опц.)** | `e2e.tests` | Сквозной сценарий по AC User Story |

Нейминг и организации
---------------------

*   Папка на US: `US2_1_ViewAllCourses`.
*   Файл = «ЧтоТестируем\_ЧтоОжидаем.cs» (читабельно в `Test Explorer`).
*   Namespace дублирует путь: `Api.Tests.US2_1_ViewAllCourses`.
*   Один и тот же тест-кейс может существовать на разных уровнях (контракт на API, тот же happy-path на Application).

NuGet (рекомендовано)
---------------------

*   Все тест-проекты: `xunit` (или NUnit), `FluentAssertions`.
*   `api.tests`: `Microsoft.AspNetCore.Mvc.Testing`, `WebApplicationFactory`, `Swashbuckle.AspNetCore.SwaggerGen` (verify doc), при интеграции с БД — `DotNet.Testcontainers`, `Npgsql`.
*   `infrastructure.tests`: `DotNet.Testcontainers`, `Respawn` (reset), `Npgsql`, `EFCore.Design`.
*   `application.tests`: только мок-фреймворк (`Moq`/`NSubstitute`) + `FluentAssertions`.

Быстрый шаблон тест-классов (сигнатуры)
---------------------------------------

```csharp
// api.tests/US2_1_ViewAllCourses/GetAllCourses_ContractTests.cs
public class GetAllCourses_ContractTests : IClassFixture<ApiFactory>
{
    [Fact] public async Task Returns200_And_JsonArrayWithSchema(){ /* ... */ }
    [Fact] public async Task Guest_NoToken_Returns200(){ /* ... */ }
}

// application.tests/US2_1_ViewAllCourses/GetAllCourses_Handler_HappyPath.cs
public class GetAllCourses_Handler_HappyPath
{
    [Fact] public async Task MapsEntitiesToDto(){ /* ... */ }
}

// infrastructure.tests/US2_1_ViewAllCourses/CourseRepository_GetAll_ReturnsSeed.cs
public class CourseRepository_GetAll_ReturnsSeed : IAsyncLifetime
{
    [Fact] public async Task ReturnsSeededRows(){ /* ... */ }
}
```

Практика CI
-----------

*   Матрица: `application.tests` (быстро) → `api.tests` (TestServer + InMemory) → `infrastructure.tests` (Testcontainers Pg)
*   На PR к US: минимум зелёные `application.tests` + `api.tests`; `infrastructure.tests` по времени можно запускать nightly или по label.

