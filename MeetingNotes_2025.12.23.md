# Meeting Notes — [23.12.2025]

- [Video record](https://drive.google.com/drive/folders/1vqySJLOgR4zBs1NzaHvuylISurOHxZiM)

## Участники
- Denis Sivtsov(**DS**)
- Petr Liapidevskiy(**PL**)
- Oleg Filippskii(**OF**)

## Обсуждаемые вопросы
1. Проектирования фронтенда
2. PullRequest [Создание фронтенда skeleton сайта](https://github.com/DSivtsov/SeaWind/pull/108)

## Информация
- Обновление документов в папке `docs\` — [описание текущей архитектуры и её параметров](https://github.com/DSivtsov/SeaWind/tree/develop/docs)
   - Architecture_Overview_Current (DS)
   - ADR-файлы
   - ER-диаграмма
- [Таблица для декомпозиции User Story и планирования TASK](https://docs.google.com/spreadsheets/d/17JjD2hlKKC9WjQa12-OIKCIEr1_GjxZyCSlnxt2O7uo/), а также список приоритетных EPIC для реализации и страница `DataModel` (разработка структуры сущностей и подготовка демо-данных)
- Данные для разработки фронтенда
    - Эскизы (wireframes) всех страниц проекта.  см FigJam [WorkshopCode v3](https://www.figma.com/board/0U1zyeOQB8GfTILsSDvuJt/WorkshopCode-v3?t=1009ocQJzva4jOZA-1)
    - [SiteMap](https://docs.google.com/spreadsheets/d/1NxdBKKyEu1cZIKvhbvV7RslZDrEWH1-_/edit?usp=drive_link&ouid=104265253026337830638&rtpof=true&sd=true)
    - Описание организация Guards (доступ к маршрутам) [WorkshopCode_Frontend_guard](https://drive.google.com/file/d/1AYamyMW6OS6sPz63awMP1bcMDqkKqBdb/view?usp=drive_link)

## Обсуждение и решения
### Проектирования фронтенда
Ниже — **согласованный и отредактированный вариант протокола** (без расширения scope, строго MVP).

---

## Согласование протокола совещания
### Проектирование фронтенда
* Определена структура всех экранов и их роутинг.
  Все маршруты сайта зафиксированы в `AppRoutes.tsx`.
* Принята следующая архитектура реализации фронтенда
  (паттерн *Container / Presentational Components*), с чётким разделением ответственности по уровням:
  ```
  App → AppRoutes → Layout → Page → PageShell → Content
  ```

  Где:
  * **App** — корень приложения, инициализация провайдеров и глобальных настроек.
  * **AppRoutes** — описание всех маршрутов и связка URL с Layout / Page.
  * **Layout** — каркас экрана (header, tabs, sidebar, outlet), без логики данных.
  * **Page** — контейнер экрана, загрузка и подготовка данных.
  * **PageShell** — обработка UI-состояний (`loading / default / empty / error / disabled`).
  * **Content** — конкретный UI (таблицы, формы, чаты), только данные и callbacks.

* В качестве UI-библиотеки определена **Mantine**.

* Реализованы демонстрационные и рабочие страницы проекта.
  Все URL, **кроме `/courses`**, используются **исключительно для разработки и демонстрации** и **не входят в production-флоу**.

| URL             | Component                                | Назначение                                                                     |
| --------------- | ---------------------------------------- | ------------------------------------------------------------------------------ |
| `/test-page`    | `TestPage.tsx`                           | Пример React-страницы: `App → Page → PageShell → Content` (всё в одном файле). |
| `/testmantine`  | `TestManTine`                            | Версия `TestPage` с использованием Mantine; уровни разделены по модулям.       |
| `/test/courses` | `TestCourses + LayoutTestCourseListPage` | Тестовый список курсов внутри тестового Layout (`Layout + Outlet`).            |
| `/courses-stub` | `CoursesLayoutStub`                      | Страница списка курсов с использованием stub-данных вместо API.                |
| `/courses`      | `CoursesLayout`                          | Основная production-страница списка курсов с реальным Backend API.             |

**Примечание:**
Все URL, кроме `/courses`, предназначены только для разработки и демонстрации.
Для всех URL, кроме `/courses`, **работающий Backend не требуется**.

* Добавлены общие API-утилиты (`shared/api`) для получения данных и унифицированной обработки ошибок при работе с backend:

  * `apiRequests.ts` — единая точка вызова API;
  * `httpWrappers.ts` — обёртки над `fetch` и обработкой HTTP-статусов;
  * `loadPageData.ts` — стандартный helper загрузки данных страницы;
  * `readErrorMessage.ts` — унифицированное чтение ошибок ответа.

* Добавлен базовый auth-хелпер (`shared/auth`) — временная заглушка вместо полноценного сервиса хранения и использования JWT:

  * `auth.ts` — работа с токеном и реакция на `401` (logout + показ `AuthModal`).

**Следующие шаги:**

* Завершить UI-«типовые шаблоны» (страницы, модальные окна и их состояния) в соответствии со **SiteMap**.

### Другие текущие задачи
- Разработка бекенда для следующих User Story:
  - *Изменение своего текущего пароля* (**DS**)
  - *Просмотр и редактирование списка изучаемых курсов* (**PL**)

## Необходимые действия
- [TB, OK, MC, AO, OF] — выбрать себе User Story и начать её разработку: декомпозицию (проектирование), описание в GitProjects — User Story/TASK и т.д.
