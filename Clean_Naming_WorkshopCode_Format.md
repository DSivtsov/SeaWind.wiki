# 🧩 Clean Naming Guide (Clean w/o Domain)

## 📖 About this document

Документ описывает стандарты именования и структурирования кода в архитектуре **Clean без слоя Domain**.  
Он служит единым справочником для всей команды и определяет правила нейминга для классов, интерфейсов, DTO, таблиц БД, контроллеров и тестов.

Ключевые принципы:
- **REST-нейминг** — роуты в kebab-case, контроллеры по ресурсу.
- **DTO In/Out** — только между `API` и `Application`.
- **EF-сущности** — живут только в `Infrastructure`.
- **Интерфейсы** — в `Application` (`I...Service`, `I...Repository`).
- **Реализации** — в `Infrastructure` (`...Service`, `...Repository`).
- **Контроллеры** — по ресурсу (`CoursesController`), роуты в `api/...`.

---

## 0. Базовые принципы
Такое разделение предотвращает утечки зависимостей EF наружу и обеспечивает чистую изоляцию слоёв.

| Область        | Правило                                                            | Ссылка / пояснение                                                                                                           |
| -------------- | ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| **Контракты**  | **Application** содержит только интерфейсы и DTO                       | См. [§ 1 Application](#1-application-контракты-dto-use-cases): объяснение назначения интерфейсов и DTO.                      |
| **Реализации** | **Infrastructure** реализует контракты **Application**                     | См. [§ 2 Infrastructure](#2-infrastructure-ef-core-реализации-контрактов-внешние-адаптеры): примеры репозиториев и сервисов. |
| **API**        | Использует только DTO и интерфейсы **Application**                     | См. [§ 3 API](#3-api-контроллеры-и-маршруты): REST-контроллеры и правила маршрутов.                                          |
| **Naming**     | PascalCase для типов, camelCase для параметров, kebab-case для URL | См. [§ 4 Именование таблиц и интерфейсов](#4-Именование-таблиц-и-интерфейсов): принципы форм и пример таблицы.               |

**Why is that?**
Такое разделение предотвращает утечки зависимостей EF наружу и обеспечивает чистую изоляцию слоёв.


###  Нотации именования

| Стиль          | Где используется                                                          | Пример                                                      | Пояснение                                                                                                           |
| :------------- | :------------------------------------------------------------------------ | :---------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------ |
| **PascalCase** | Имена **типов**, **классов**, **методов**, **интерфейсов**                | `CourseService`, `ICourseRepository`, `GetStudentBalance()` | Каждое слово начинается с заглавной буквы. Используется для публичных сущностей кода — делает их легко различимыми. |
| **camelCase**  | Имена **локальных переменных**, **параметров методов**, **частных полей** | `studentCount`, `isActive`, `courseId`                      | Первое слово — с маленькой буквы, последующие — с заглавной. Используется для внутренних элементов кода.            |
| **kebab-case** | **URL-адреса**, **роуты API**, **имена статических файлов**               | `/api/student-balance`, `/api/courses/{id}`                 | Все буквы в нижнем регистре, слова разделяются дефисом. Читаемый и совместимый формат для HTTP-ресурсов.            |

---

**Why is that?**

* PascalCase делает типы и интерфейсы визуально отличимыми от переменных.
* camelCase облегчает чтение кода и подчёркивает локальный контекст.
* kebab-case обеспечивает единообразие и читаемость URL в REST API.


---

## 1. Application (контракты, DTO, use-cases)

### Интерфейсы сервисов
**Формат:** `I<Feature>Service`  
**Примеры:** `ICourseService`, `ILectureService`, `IExerciseService`

### Интерфейсы репозиториев
**Формат:** `I<Aggregate>Repository`  
**Примеры:** `ICourseRepository`, `IStudentBalanceRepository`

Общий базовый контракт (опционально):  
`IRepository<T, TId>` — наружу выдаём только специализированные интерфейсы.

### DTO (In/Out строго между API и Application)

| Тип | Примеры | Назначение |
|------|----------|------------|
| **Запросы (In)** | `CreateCourseRequest`, `UpdateCourseRequest`, `ListCourseQuery` | Входящие данные от клиента |
| **Ответы (Out)** | `CourseResponse`, `CourseListItem`, `PagedResponse<T>` | Возвращаемые данные наружу |

Правила:
- Request/Query — только входящие данные.
- Response — только то, что возвращаем наружу (без EF-навигаций и внутренних ID).

### Команды и запросы (CQRS)
`CreateCourseCommand`, `UpdateCourseCommand`, `GetCourseByIdQuery`, `ListCoursesQuery`  
Хендлеры: `<Name>Handler`

---

## 2. Infrastructure (EF Core, реализации контрактов, внешние адаптеры)

### DbContext и сущности
- Контекст: `<Solution>DbContext` → `WorkshopCodeDbContext`
- EF-сущности (таблицы): единственное число, без суффикса `Entity`
- Конфигурации: `<Entity>Config` реализует `IEntityTypeConfiguration<TEntity>`

**Примеры:**  
`Course`, `Lecture`, `Exercise`, `StudentExercise`, `Journal`, `MentorWork`, `StudentTopUp`, `ExerciseChat`, `StudentBalance`, `UserData`

### Репозитории
Реализация: `<Entity>Repository : I<Entity>Repository`  
Пример: `CourseRepository : ICourseRepository`  
Базовый класс (опционально): `RepositoryBase<TEntity, TId>`

### Сервисы
Инфраструктурные реализации внешних интеграций:  
`<Partner>Client`, `<Service>Options`, `CourseService : ICourseService`

**Why is that?**  
Infrastructure зависит от Application, реализуя его контракты, но Application остаётся изолированным.

---

## 3. API (контроллеры и маршруты)

### Контроллеры
Формат: `<Plural>Controller` (во множественном числе).  
Примеры: `CoursesController`, `LecturesController`

Маршрут: `[Route("api/courses")]`  
**REST-действия:**  
- `GET /api/courses` → `PagedResponse<CourseListItem>`  
- `GET /api/courses/{id}` → `CourseResponse`  
- `POST /api/courses` → `CreateCourseRequest`  
- `PUT /api/courses/{id}` → `UpdateCourseRequest`  
- `DELETE /api/courses/{id}`  

### Нестандартные операции
`POST /api/student-balance/top-up` → метод `TopUp`

**Why is that?**  
Ресурсо-ориентированные URL повышают предсказуемость API и упрощают Swagger-документацию.

---

## 4. Именование таблиц и интерфейсов

| Категория | Форма | Пример |
|------------|--------|--------|
| Интерфейс сервиса | единственное число | `ICourseService` |
| Интерфейс репозитория | единственное число | `ICourseRepository` |
| Класс сущности | единственное число | `Course` |
| Таблица БД | множественное число | `Courses` |
| Контроллер API | множественное число | `CoursesController` |
| URL ресурса | множественное (kebab-case) | `/api/courses` |

**Why is that?**  
Единственное число используется для типов и контрактов, множественное — для коллекций и внешних ресурсов.

---

## 5. Файловая структура проекта

```
src/
├─ Api/
│  ├─ Controllers/
│  ├─ Filters/
│  ├─ Configuration/
│  └─ Program.cs
│
├─ Application/
│  ├─ Abstractions/
│  ├─ Dto/
│  ├─ UseCases/
│  └─ Validation/
│
└─ Infrastructure/
   ├─ Persistence/
   │  ├─ Entities/
   │  ├─ Configurations/
   │  └─ Migrations/
   ├─ Repositories/
   ├─ Services/
   └─ Configuration/
```

**Why is that?**  
Единая структура слоёв позволяет масштабировать проект по фичам, избегая хаоса при росте кода.

---

## 6. Файловая структура для тестов

Коротко: держим **unit / integration / e2e** раздельно, именуем по фичам.

```
SeaWind/
└─ tests/
   ├─ Api.UnitTests/
   ├─ Api.IntegrationTests/
   ├─ Application.UnitTests/
   ├─ Infrastructure.UnitTests/
   ├─ Api.E2E.Tests/
   └─ TestUtilities/
```

| Тип тестов | Пример папки | Назначение |
|-------------|--------------|------------|
| Unit | `Api.UnitTests` | Тесты отдельных компонентов без зависимостей |
| Integration | `Api.IntegrationTests` | Проверка API + БД (Testcontainers / EF) |
| E2E | `Api.E2E.Tests` | Полные сценарии от клиента до базы |
| Общие утилиты | `TestUtilities` | Общие фикстуры, билдеры и моки |

**Why is that?**  
Разделение ускоряет проверки, изолирует ошибки и упрощает CI.

---

## 7. Рекомендации по именованию тестов

| Элемент | Формат | Пример |
|----------|---------|--------|
| Файл | `<TypeUnderTest>Tests.cs` | `CourseServiceTests.cs` |
| Класс | Совпадает с именем файла | `public class CourseServiceTests` |
| Метод | `Method_Should_Behavior_When_Context` | `Create_Should_ReturnConflict_When_NameExists()` |

**Why is that?**  
Единый шаблон имён ускоряет поиск и чтение тестов, повышая предсказуемость и читаемость.

---
