# 🧱 Clean Architecture — структура и рекомендации по разработке User Story

Документ объединяет справочные материалы и практические рекомендации по применению архитектуры **Clean w/o Domain** в проекте WorkshopCode.  
Включает описание архитектурных принципов, структуры слоёв и примеры декомпозиции User Story, а также практические рекомендации по их реализации и тестированию.

---

## 🧱 Clean Architecture — примеры декомпозиции User Story

| Документ | Описание |
|-----------|-----------|
| [US2-1_ViewAllCourses](CleanDevelopment%20US%20ViewAllCourses) | Пример реализации User Story «Просмотр списка курсов». |
| [US3-2 — Изменение текущего пароля](CleanDevelopment%20US3-2_ChangePasswd) | Пример реализации User Story «Изменение текущего пароля». |

---

## 🧱 Clean Architecture — структура и принципы

| Документ | Описание |
|-----------|-----------|
| [Clean_Architecture_(без_Domain)](Clean_Architecture_%28без_Domain%29) | Базовый архитектурный референс: связи слоёв (API, Application, Infrastructure), поток данных (`HTTP → Service → Repository → DB`), структура каталогов. |
| [Clean_Layer_Api](Clean_Layer_Api) | Минимальный HTTP-слой для MVP: контроллеры, DTO, обработка ошибок, Swagger. |
| [Clean_Layer_Application](Clean_Layer_Application) | Центр бизнес-логики: сервисы, репозитории, DTO, маппинг и транзакции. |
| [Clean_Layer_Infrastructure](Clean_Layer_Infrastructure) | Хранилище данных: реализация репозиториев через EF Core, `MainDbContext`, миграции, подключение к PostgreSQL. |
| [Clean_MVP_Coding_Guidelines](Clean_MVP_Coding_Guidelines) | Рекомендации по организации кода MVP-проекта на ASP.NET Clean w/o Domain (подход Services-only). |
| [Clean_Naming_WorkshopCode_Format](Clean_Naming_WorkshopCode_Format) | Гайд по именованию: классы, интерфейсы, DTO, таблицы, контроллеры, тесты. |

---

## 🧩 Рекомендации по разработке User Story в рамках Clean Architecture

| Документ | Описание |
|-----------|-----------|
| [CleanDevelopment US Strategy](CleanDevelopment%20US%20Strategy) | Стратегия реализации User Story — порядок декомпозиции и этапы (TASKS). |
| [CleanDevelopment _stubs_loopback](CleanDevelopment%20US%20_stubs_loopback) | Работа с предусловиями, постусловиями и временными заглушками (stubs, fakes). |
| [CleanDevelopment tests](CleanDevelopment%20US%20tests) | Что именно проверять на каждом уровне — API, маппинг, репозитории. |
| [CleanDevelopment tests_structure](CleanDevelopment%20US%20tests_structure) | Как структурировать тесты по уровням и оформлять их по шаблону. |
