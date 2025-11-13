# Meeting Notes — [13.11.2025]

- [Video record](https://drive.google.com/drive/folders/1KjrGj9PuHwa2HKvIZc4Nud6dd3BCNmVz)  

## Участники
- Tatyana Basargina(**TB**)
- Denis Sivtsov(**DS**)
- Magomed Chapae(**MC**)
- Oleg Kalashnikov(**OK**)
- Aleksei Opeikin(**AO**)
- Petr Liapidevskiy(**PL**)
- Oleg Filippskii(**OF**)

## Обсуждаемые вопросы
1. Результаты работ по `Feature #87: Создание инфраструктуры для загрузки данных через DbSeeder`

## Вводная информация
- Обновление документов в папке `docs\` — [описание текущей архитектуры и её параметров](https://github.com/DSivtsov/SeaWind/tree/develop/docs)
   - Architecture_Overview_Current (DS) 
   - ADR-файлы
   - ER-диаграмма
- [Таблица для декомпозиции User Story и планирования TASK](https://docs.google.com/spreadsheets/d/17JjD2hlKKC9WjQa12-OIKCIEr1_GjxZyCSlnxt2O7uo/), а также список приоритетных EPIC для реализации и страница `DataModel` (разработка структуры сущностей и подготовка демо-данных)

## Принятые решения
- В рамках [Feature #87: Создание инфраструктуры для загрузки данных через DbSeeder](https://github.com/DSivtsov/SeaWind/pull/88) создана инфраструктура для загрузки данных через DbSeeder.
  - добавить документацию по использованию(**DS**)
  - необходимо протестировать и согласовать соответствующий PR

- На текущий момент разрабатываются следующие User Story:
  - *Просмотр списка всех курсов с их описанием* (**TB**)
  - *Изменение своего текущего пароля* (**DS**)
  - *Просмотр и редактирование списка изучаемых курсов* (**PL**)

## Action items
- [OK, MC, AO, OF] — выбрать себе User Story и начать её разработку: декомпозицию (проектирование), описание в GitProjects — User Story/TASK и т.д.
- [DS] — завершить задачи:
  - Настроить параметры хранения текстовых файлов репозитория — в репо и локально должен использоваться EOF (Unix-LF).
