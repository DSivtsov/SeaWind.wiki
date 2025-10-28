# Exception Handling — ASP.NET (Описание реализации)
В ASP.NET ошибки могут возникать на разных уровнях конвейера: в контроллерах, фильтрах, middleware аутентификации и при валидации модели. Это приводило к разнородным JSON-ответам и усложняло их обработку на клиенте. Использование только централизованного `CustomExceptionFilter` частично решало проблему, но не охватывало все источники ошибок.

Ниже представлена организация решения **перехода на единый формат ошибок** на базе стандартного **ProblemDetails (RFC 7807)**, поддерживаемого ASP.NET Core.

## 1. ASP.NET Request Pipeline
Ниже показано, на каких уровнях конвейера ASP.NET формируются ошибки и какие компоненты за них отвечают:

```
UseRouting
  ↓
AuthenticationMiddleware ──► JwtBearerEvents (401)
  ↓
AuthorizationMiddleware ───► JwtBearerEvents (403)
  ↓
EndpointMiddleware
  ↓
ControllerActionInvoker
    ├─ [Model Binding]
    ├─ [Validation] ──► InvalidModelStateResponseFactory (400)
    ├─ [Filters: Authorization, Resource, Action, Exception]
    │                   ▲
    │                   └─ CustomExceptionFilter (ProblemDetails)
    └─ [Controller Action]
           (throw ...) ──► перехватывается CustomExceptionFilter
```

**Пояснение:**  
Ошибки могут возникать как на уровне middleware (аутентификация, авторизация), так и внутри MVC-пайплайна (валидация модели, выполнение действий контроллера, фильтры). Для всех этих уровней настроены обработчики, возвращающие унифицированные ответы в формате стандартного **ProblemDetails (RFC 7807)**.

---

## 2. Компоненты, участвующие в обработке исключений

| Компонент                            | Что обрабатывает                                                           | Назначение                                                                                  |
| ------------------------------------ | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **CustomExceptionFilter**            | Исключения из действий контроллера, фильтров и валидации                   | Централизованная обработка исключений с маппингом кодов из `ExceptionToStatusCodeMap.cs`.   |
| **InvalidModelStateResponseFactory** | Ошибки валидации модели (`ModelState.IsValid = false`)                     | Формирует стандартный ответ `400` в формате `ValidationProblemDetails`.                     |
| **JwtBearerEvents**                  | Ошибки аутентификации (`401 Unauthorized`) и авторизации (`403 Forbidden`) | Возвращает ответы в формате `ProblemDetails` вместо редиректов и всплывающих окон браузера. |

**Пояснение:**  
Ранее для формирования ошибок в `CustomExceptionFilter` использовался класс `ResponseDtoBase`, который теперь полностью заменён на `ProblemDetails`.

---

## 3. Формат и структура ответов

| Формат | Назначение | Основные поля | Расширения |
| --- | --- | --- | --- |
| **ProblemDetails** | Общий формат ошибок по [RFC 7807](https://datatracker.ietf.org/doc/html/rfc7807) | `type`, `title`, `status`, `detail`, `instance` | `traceId` — всегда добавляется; при необходимости `correlationId`. |
| **ValidationProblemDetails** | Для ошибок валидации входных DTO | Наследует `ProblemDetails` + `errors` (словарь полей → массив ошибок) | Также содержит `traceId`. |

---

## 4. Swagger / OpenAPI описание

Чтобы Swagger корректно отображал ошибки, нужно явно указать, как выглядят объекты `ProblemDetails` и `ValidationProblemDetails`. Для этого в настройках Swagger используется метод `SwaggerGenOptions.MapType<T>()`, который сообщает:

> "Если в API встречается тип T, показывай его по заданной схеме."

Пример настройки:

```csharp
swgOpt.MapType<ProblemDetails>();
swgOpt.MapType<ValidationProblemDetails>();
```

Это делает описание ошибок в Swagger понятным и единообразным — вместо случайно сгенерированных структур Swagger будет использовать заданные нами поля (`type`, `title`, `status`, `detail`, `instance`, `traceId`, `errors` и т.п.).  
В итоге Swagger UI показывает чёткое описание стандартных ответов RFC 7807, а документация совпадает с фактическим поведением API.
