# Meeting Notes — [28.10.2025]

- [Video record](https://drive.google.com/drive/u/0/folders/1RvPKbvlsYkZP7u3YY35BPP9HKMPAxxLW)  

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
2. Настройка "единый формат ошибок"
3. Вовлечение команды в активную разработку функциональностей User Story проекта

## Вводная информация
- Обновление документов в папке `docs\` — [описание текущей архитектуры и ее параметров](https://github.com/DSivtsov/SeaWind/tree/develop/docs)
   - Architecture_Overview_Current (DS) 
   - adr файлов
   - ER-диаграмма
- [Таблица для декомпозиции User Story и планирования TASK](https://docs.google.com/spreadsheets/d/17JjD2hlKKC9WjQa12-OIKCIEr1_GjxZyCSlnxt2O7uo/), а также список приоритетных EPIC для реализации и страница `DataModel` (разработка структуру сущностей и подготовка демо данных)

## Принятые решения
- Обсудили последние выполненные TASK по [списку принятых PR](https://github.com/DSivtsov/SeaWind/pulls?q=is%3Apr+is%3Aclosed) 
  - Feature #75: Добавлена проверка email и пароля (TB)

- Согласовали используемые подходы в разработке
  - код перед отправкой на согласование в PR должен билдиться  под `Release` с build option `-warnaserror`
  - использование корректно стиля вывода результатов для контроллеров - `ActionResult<T>`

- На текущий момент, в работе следующие **TASK** по разработку функционала **WorkshopCode**:
  - [Feature #67: Application (сервис CourseService)](https://github.com/DSivtsov/SeaWind/pull/89)
  
- В рамках [Chore: Настроен единый формат ошибок (ProblemDetails + traceId) для всех сервисов: фильтры, ModelState, JWT events](https://github.com/DSivtsov/SeaWind/pull/91) сделан переход на единый формат описание ошибок (RFC 7807) для CustomExceptionFilter, а также поддерживаемый сервисами middleware ModelState, JWT events.
  - используется  расширенный формат (ProblemDetails/ValidationProblemDetails + traceId) описание ошибок
  - настроено корректное отображения данного формата в Swagger
  - добавлена документация см **Обновление документов в папке `docs\`** а также [wiki](https://github.com/DSivtsov/SeaWind/wiki/Reference_Index#%EF%B8%8F-%D0%B8%D1%81%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D1%8F-%D0%B8-%D0%BE%D0%B1%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B0-%D0%BE%D1%88%D0%B8%D0%B1%D0%BE%D0%BA)
  - ❗ ждет согласование Reviewer

- В рамках [[DRAFT] Chore: Add support X-Correlation-Id to API](https://github.com/DSivtsov/SeaWind/pull/92) добавлена поддержка X-Correlation-Id (trace logging)
  - пока отсутствует документация

- В рамках [[DRAFT] Feature #87: Создание инфраструктуры для загрузки данных через DbSeeder](https://github.com/DSivtsov/SeaWind/pull/88) создается инфраструктуры для загрузки данных через DbSeeder
  - работает предварительная версия - Создан сидер для cущности Tester (TimeDbContext) (можно смотреть тестировать)
  - пока отсутствует документация

- На текущий момент, разрабатываются следующие User Story:
  - *Просмотр списка всех курсов с их описанием* (**TB**)
  - *Изменение своего текущего пароля* (**DS**)
  - *Просмотр и редактирование списка изучаемых курсов*(**PL**)

- Необходимо большая вовлеченность команды в активную разработку функциональностей User Story проекта

## Action items
- [OK,MC,AO,OF] — Выбрать себе User Story и начать ее разработку — декомпозцию (проектирование), описание в GitProjects - User Story/TASK и т.д.
- [DS] — Завершить задачи:
  - Подготовить документ по использованию сидеров для загрузки данных
  - Настроить параметры хранения тектовых файлов репозитория — в репо и локально должен использоваться EOF (Unix- LF)
