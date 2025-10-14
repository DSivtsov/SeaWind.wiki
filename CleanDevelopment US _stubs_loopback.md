# Реализация пред- и постусловия при реализации User Story
На пример US2-1

Коротко суть: **пред- и постусловия фиксируются, но не реализуются**, если они лежат за рамками текущей User Story.

Этот документ нужен потому, что при работе по Clean w/o Domain каждая User Story реализуется **изолированно**, без ожидания готовности других фич.

Он помогает:

1. **Сохранить независимость разработки** — описывает, как фиксировать предусловия и постусловия, чтобы не блокировать реализацию текущей US из-за отсутствующих частей (например, UI, авторизации, ролей).
2. **Стабилизировать API-контракты** — показывает, как временно использовать stubs и fakes, чтобы код можно было протестировать и интегрировать без реальной БД или внешних сервисов.
3. **Избежать каскадных зависимостей** — определяет, какие части оставить как контекст, а какие связать ссылками на другие User Stories.
4. **Обеспечить тестируемость MVP** — даёт готовую структуру стабов и флаг `UseStubs`, что позволяет выполнять AC и писать тесты до полной инфраструктуры.

Этот документ нужен просто, чтобы не стопориться, если какие-то куски системы ещё не готовы.
Он объясняет, как зафиксировать контекст (что уже должно быть до и после твоей фичи) и подменить недостающие части простыми заглушками — чтобы можно было писать и проверять код прямо сейчас.

* * *

### 📘 Развернуто

#### 1\. **Если предпосылка (Precondition) зависит от другой User Story**

Например:

> Пользователь находится на странице «Courses»,  
> но сама страница ещё не реализована (UI, навигация).

→ Тогда ты **фиксируешь её как контекст**, но **не реализуешь** в этой User Story.  
В текущем US ты считаешь, что эта страница _существует логически_, даже если пока её нет в коде.

🔹 На практике:

*   В Acceptance Criteria **не добавляешь** требование “страница Courses должна открываться”.
*   В Tasks этой User Story не создаёшь ничего, связанного с навигацией или фронтом.
*   Просто считаешь: “Когда страница появится — API уже готово, и оно будет работать”.

> 💡 Таким образом, ты не создаёшь лишних зависимостей и не тормозишь реализацию US.

* * *

#### 2\. **Если постусловие (Postcondition) выходит за рамки**

Например:

> При клике поведение зависит от роли.

→ Это часть другой User Story — "Переход к списку лекций" или "Role-based navigation".

🔹 Тогда:

*   В текущем US ты **реализуешь только API и выдачу списка**.
*   А клики / переходы / проверки ролей фиксируешь в **бизнес-правилах или ссылке** на связанную User Story.
*   Можешь пометить как:
    ```
    Постусловие частично реализуется в US2-2 (Переход к списку лекций).
    ```

* * *

#### 3\. **Зачем всё равно указывать эти условия**

Потому что они задают **контекст и границы ответственности**:

*   Предусловие показывает, **где твоя фича работает**.
*   Постусловие — **что именно должно быть достигнуто**, даже если частично это сделает другая история.

* * *

### ✅ Итого — правило:

| Случай | Что делать |
| --- | --- |
| Предусловие относится к другой фиче | Оставить как контекст, но не реализовывать. |
| Постусловие затрагивает другую фичу | Указать ссылку на другую US. |
| Всё реализуется в этой фиче | Включить в Acceptance Criteria. |


##  Создание минимальных **stubs / fakes**
❗ Это необязательно, только при необходимости, если не получается реализовать свою функциональность без них

Для ускорения разработки и удобства тестирования, когда реализация связанной функциональности (других User Stories) ещё отсутствует.
Используются временные заглушки для имитации зависимостей — например, репозиториев, внешних сервисов или авторизации — без изменения публичного контракта API.

---

### 💡 Why is that

* **Ускоряет разработку** и позволяет изолированно реализовать конкретную User Story.
* **Гарантирует стабильность API-контракта** даже до появления реальной БД, авторизации или фронтенда.
* **Снижает риск каскадных зависимостей**, упрощает код-ревью и тестирование.
 
Ниже — чистая структура и готовые сниппеты, которые потом уберёшь без боли.

Рекомендуемая структура (MVP)
=============================

```
src/
  backend/
    Application/
      Abstractions/
        ICourseRepository.cs
    Infrastructure.Postgres/
      Repositories/
        CourseRepositoryEf.cs
    Infrastructure.Stubs/              # <- только DEV
      FakeCourseRepository.cs
      FakeAuthMiddleware.cs
      StubsServiceCollection.cs
    Api/
      Program.cs
tests/
  api.tests/
```

> Идея: **Infrastructure.Stubs** подключается только в `Development` (или по флагу `UseStubs=true`).

Кодовые сниппеты
================

1) Контракт репозитория (общий)
-------------------------------

```csharp
// Application/Abstractions/ICourseRepository.cs
public interface ICourseRepository
{
    Task<IReadOnlyList<CourseDto>> GetAllAsync(CancellationToken ct = default);
}

public sealed record CourseDto(Guid Id, string Title, string Description);
```

2) Реализация для БД (боевой код)
---------------------------------

```csharp
// Infrastructure.Postgres/Repositories/CourseRepositoryEf.cs
public sealed class CourseRepositoryEf : ICourseRepository
{
    private readonly AppDbContext _db;
    public CourseRepositoryEf(AppDbContext db) => _db = db;

    public async Task<IReadOnlyList<CourseDto>> GetAllAsync(CancellationToken ct = default) =>
        await _db.Courses
            .AsNoTracking()
            .Select(c => new CourseDto(c.Id, c.Title, c.Description))
            .ToListAsync(ct);
}
```

3) Fake-репозиторий (для DEV)
-----------------------------

```csharp
// Infrastructure.Stubs/FakeCourseRepository.cs
public sealed class FakeCourseRepository : ICourseRepository
{
    private static readonly IReadOnlyList<CourseDto> _seed =
    [
        new(Guid.NewGuid(), "C# Basics", "Intro to C# and .NET"),
        new(Guid.NewGuid(), "ASP.NET Core API", "Build REST APIs with EF Core")
    ];

    public Task<IReadOnlyList<CourseDto>> GetAllAsync(CancellationToken ct = default) =>
        Task.FromResult(_seed);
}
```

4) Fake-авторизация (упростить роли в DEV)
------------------------------------------

```csharp
// Infrastructure.Stubs/FakeAuthMiddleware.cs
public sealed class FakeAuthMiddleware(RequestDelegate next)
{
    public async Task Invoke(HttpContext ctx)
    {
        // Если нет токена — подставим роль Guest
        if (ctx.User?.Identity?.IsAuthenticated != true)
        {
            var identity = new ClaimsIdentity("Fake");
            identity.AddClaim(new Claim(ClaimTypes.Role, "Guest"));
            ctx.User = new ClaimsPrincipal(identity);
        }
        await next(ctx);
    }
}
```

5) Подключение стабов через расширение
--------------------------------------

```csharp
// Infrastructure.Stubs/StubsServiceCollection.cs
public static class StubsServiceCollection
{
    public static IServiceCollection AddStubs(this IServiceCollection services)
    {
        services.AddScoped<ICourseRepository, FakeCourseRepository>();
        return services;
    }
}
```

6) Привязка в Program.cs по ENV/флагу
-------------------------------------

```csharp
// Api/Program.cs
var builder = WebApplication.CreateBuilder(args);
var useStubs = builder.Configuration.GetValue<bool>("UseStubs");

builder.Services.AddDbContext<AppDbContext>(o =>
{
    var cs = builder.Configuration.GetConnectionString("Default");
    o.UseNpgsql(cs); // В тестах/локально можно заменить на InMemory
});

if (builder.Environment.IsDevelopment() && useStubs)
{
    builder.Services.AddStubs();                     // FakeCourseRepository
}

builder.Services.TryAddScoped<ICourseRepository, CourseRepositoryEf>(); // боевую оставляем fallback

var app = builder.Build();

if (builder.Environment.IsDevelopment() && useStubs)
{
    app.UseMiddleware<FakeAuthMiddleware>();         // Роль Guest по умолчанию
}

app.MapGet("/api/courses", async (ICourseRepository repo, CancellationToken ct)
    => Results.Ok(await repo.GetAllAsync(ct)));

app.Run();
```

7) Конфиг для DEV
-----------------

```json
// appsettings.Development.json
{
  "UseStubs": true,
  "ConnectionStrings": {
    "Default": "Host=localhost;Port=5432;Database=workshopcode;Username=postgres;Password=postgres"
  }
}
```

8) InMemory для unit-тестов (без Postgres)
------------------------------------------

```csharp
// Пример bootstrap в тестах
var services = new ServiceCollection();
services.AddDbContext<AppDbContext>(o => o.UseInMemoryDatabase("TestDb"));
services.AddScoped<ICourseRepository, CourseRepositoryEf>();
var sp = services.BuildServiceProvider();

// Arrange seed, Act, Assert...
```

Практические советы
===================

*   **Границы:** stubs должны покрывать только то, что нужно для текущей US (например, список курсов) — не эмулируй весь UI.
*   **Флаг отключения:** всегда можно выключить `UseStubs` и проверить «как в бою».
*   **Контракт first:** сначала фиксируй DTO и маршрут — stub и EF-реализация обязаны возвращать один и тот же формат.
*   **Чистка:** по завершении связанных US просто ставишь `"UseStubs": false`; каталог `Infrastructure.Stubs` можно удалить одним коммитом.


