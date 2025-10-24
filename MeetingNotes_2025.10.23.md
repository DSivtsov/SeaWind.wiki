# Meeting Notes — [23.10.2025]

- [Video record](https://drive.google.com/drive/folders/10fb4CfsJGz_4V-f4gM9l5spmov6GTdSt)  

## Участники

- Tatyana Basargina(**TB**)
- Denis Sivtsov(**DS**)
- Magomed Chapae(**MC**)
- Oleg Kalashnikov(**OK**)
- Aleksei Opeikin(**AO**)
- Petr Liapidevskiy(**PL**)
- OlegFilippskii(**OF**)

## Обсуждаемые вопросы
1. Ретроспектива — Отчет по Спринту 2
2. Обновление структуры Wiki проекта
3. Текущее состояние дел по проекту
3. Вовлечение команды в активную разработку функциональностей User Story проекта

## Вводная информация
- Обновление документов в папке `docs\` — [описание текущей архитектуры и ее параметров](https://github.com/DSivtsov/SeaWind/tree/develop/docs)
   - Architecture_Overview_Current (DS) 
   - adr файлов
   - ER-диаграмма
- [Таблица для декомпозиции User Story и планирования TASK](https://docs.google.com/spreadsheets/d/17JjD2hlKKC9WjQa12-OIKCIEr1_GjxZyCSlnxt2O7uo/), а также список приоритетных EPIC для реализации и страница `DataModel` (разработка структуру сущностей и подготовка демо данных)

## Принятые решения
- Согласовали информацию которая будет представлена в качестве отчета по **Спринту 2** на **Ретроспективе**

- Проинформированы о новой стуктуре [wiki проекта](https://github.com/DSivtsov/SeaWind/wiki)

- Обсудили последние выполненные TASK по [списку принятых PR](https://github.com/DSivtsov/SeaWind/pulls?q=is%3Apr+is%3Aclosed) 
  - Refactoring фронтенда JSX->TSX 
  - Добавлен MainDbContext в проект Infrastructure.Postgres 
  - Feature #66: API: метод получения списка курсов 

- На текущий момент, разрабатываются следующие User Story:
  - *Просмотр списка всех курсов с их описанием* (**TB**)
  - *Изменение своего текущего пароля* (**DS**)

- Необходимо большая вовлеченность команды в активную разработку функциональностей User Story проекта

## Action items
- [OK,MC,AO,PL,OF] — Выбрать себе User Story и начать ее разработку — декомпозцию (проектирование), описание в GitProjects - User Story/TASK и т.д.
- [DS] — Завершить задачи:
  - Подготовить документ по использованию сидеров для загрузки данных
  - Настроить параметры хранения тектовых файлов репозитория — в репо и локально должен использоваться EOF (Unix- LF)
