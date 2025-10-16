# Meeting Notes — [16.10.2025]

- [Video record](https://drive.google.com/drive/folders/1TwRmSrOs9tIoXPeWrJK1FXA5FXB9zgQO)  

## Участники

- Tatyana Basargina(**TB**)
- Denis Sivtsov(**DS**)
- Magomed Chapae(**MC**)
- Oleg Kalashnikov(**OK**)
- Aleksei Opeikin(**AO**)
- Petr Liapidevskiy(**PL**)
- OlegFilippskii(**OF**)

## Обсуждаемые вопросы
1. Текущее состояние дел по проекту
2. Развертывание и использование ASP.Net Identity
3. Использование Clean архитектуры при разработке
4. Организация совместной работы при разработки функциональности User Story в соответствии с Clean w/o Domain

## Вводная информация
- Актуальная информации по состоянию проекта
  - Основной документ [WorkshopCode_Onboarding](https://github.com/DSivtsov/SeaWind/wiki/WorkshopCode_Onboarding) - основные руководства и исходные данные
  - Актуальный код проекта ветка `develop` (запуск смотри **WorkshopCode_Onboarding**)
  - Актуальная информация по архитектурным решениям в репо (папка `/docs`)
    - [Architecture_Overview_Current](https://github.com/DSivtsov/SeaWind/blob/develop/docs/Architecture_Overview_Current.md)
    - Файлы в папке `/docs/adr`

  - Актуальное состояние работ
    - Таск-трекер [GitHub Project](https://github.com/users/DSivtsov/projects/5/views/4) - *выполненные задачи и задачаи в работе*
    - Файл [Google Sheets: План TASK](https://docs.google.com/spreadsheets/d/17JjD2hlKKC9WjQa12-OIKCIEr1_GjxZyCSlnxt2O7uo/edit?gid=0#gid=0) - *планируемые задачи* *текущего Spint* (**Sprint #2**)

## Принятые решения
- **"Архитектурные изменения за прошедную неделю"** (по [списку принятых PR](https://github.com/DSivtsov/SeaWind/pulls?q=is%3Apr+is%3Aclosed) )
    - Добавлено описание **Централизованной обработки исключений** — `ADR 0008-add-custom-exception-filter` и актуализация `Architecture_Overview_Curren` (OK)
    - Добавлено описание [Конфигурации DEV environments при разработке и тестировании](https://github.com/DSivtsov/SeaWind/blob/develop/docs/dev/Dev_Configurations.md) (DS)
    - Добавлены документы в docs\adr\, включая обновление Architecture_Overview_Current (DS):
      - add 0009-refactoring-clean-architecture
      - 0010-use-docker-compose
      - 0011-tune-data-protection-keys
      - 0012-centralized-build-config

- **Развертывание и использование ASP.Net Identity**, см [Feature #37: Добавлены endpoint для регистрации пользователей](https://github.com/DSivtsov/SeaWind/pull/69)
  - Развертывание (см. описание PR):
    - загрузка кода из репо
    - установка "секретов"
    - проведение миграции (создания таблиц) для Identity DbContext
    - тестирование использование через Swagger (с авторизацией) AuthController

- **Использование Clean архитектуры** 
  -  [Архитектура Clean w/o Domain-Index](https://github.com/DSivtsov/SeaWind/wiki/Clean_Wiki_Index)**
      - общая теория
      - пример проектирования (декомпозиции) для  **User Story 3-2 ("Изменение текущего пароля")**
      - **Clean Naming Guide** (рекомендации по именованию и разделению кода по разным проекта )
      - **Clean_MVP_Coding_Guidelines** (рекомендации по разработке кода под Clean)
      - **Раздел "Слои архитектуры"** - рекомендации по разработке кода для `Api/Application/Repository слоев`

  - [Реализация User Story в архитектуре Clean w/o Domain  — Index](https://github.com/DSivtsov/SeaWind/wiki/CleanDevelopment_index)
    - *разработка кода под US (стратегия/последовательность)*
    - *пример проектирования (декомпозиции) для* **User Story 2-1 («Просмотр списка курсов")**
    - *разработка US пред- и постусловия_stubs_loopback* (как фиксировать предусловия и постусловия User Story, не реализуя их, если они зависят от других частей системы)
    - *разработка US — содержание тестов* (что именно проверять на каждом уровне)
    - *разработка US — структура тестов* (правильно разнести тесты по уровням)

- Организации совместной работы при разработки функциональности User Story в соответствии с Clean w/o Domain - решили вынести окончательное решение по данному вопросу в чат

## Action items
- [TB,OK,MC,AO,PL,OF,DS] — Произвести декомпозцию (проектирование) User Story на TASK и взять себе TASK для разработки функциональности проекта

