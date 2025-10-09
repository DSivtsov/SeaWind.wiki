# Meeting Notes — [09.10.2025]

- [Video record](https://drive.google.com/drive/folders/1GtScoutitoIyUXW3NmZ3tSwlW0lAgt5o?usp=drive_link)  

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
2. Идеология Clean архитектуры ASP.NET
3. Состояние проекта после рефакторинга под Clean архитектуру 
4. Запуск и использование docker compose (backend & db)

## Принятые решения
- Актулизации информации по состоянию проекта
  - Основной документ [WorkshopCode_Onboarding](https://github.com/DSivtsov/SeaWind/wiki/WorkshopCode_Onboarding) - основные руководства и исходные данные
  - Актуальный код проекта ветка `develop` (запуск смотри **WorkshopCode_Onboarding**)
  - Актуальная информация по архитектурным решениям в репо (папка `/docs`)
    - [Architecture_Overview_Current](https://github.com/DSivtsov/SeaWind/blob/develop/docs/Architecture_Overview_Current.md)
    - Файлы в папке `/docs/adr`

  - Актуальное состояние работ
    - Таск-трекер [GitHub Project](https://github.com/users/DSivtsov/projects/5/views/4) - *выполненные задачи и задачаи в работе*
    - Файл [Google Sheets: План TASK](https://docs.google.com/spreadsheets/d/17JjD2hlKKC9WjQa12-OIKCIEr1_GjxZyCSlnxt2O7uo/edit?gid=0#gid=0) - *планируемые задачи* *текущего Spint* (**Sprint #2**)

- Текущий списоке активных Reviewer на которой по умолчанию будут назначаться все PR
  - Tatyana Basargina
  - Denis Sivtsov
  - Magomed Chapae
  - Oleg Kalashnikov

- Приступить к реализации TASK **Sprint #2** после завершение [Task: Setup Docker (backend + frontend) #17](https://github.com/DSivtsov/SeaWind/issues/17):
  - проверить актуальность описание TASK в соответствие с  Clean архитектуру (при необходимости уточнить описание)
  - выбрать задачи в соответствии с [Google Sheets: План TASK](https://docs.google.com/spreadsheets/d/17JjD2hlKKC9WjQa12-OIKCIEr1_GjxZyCSlnxt2O7uo/edit?gid=0#gid=0)


## Action items
- [ ] [TB,OK,MC,AO,PL,OF] — Проверить актуальность описание TASK и взять себе TASK для разработки функциональности проекта  [11.10.25]
- [ ] [DS] — Завершить [Task: Setup Docker (backend + frontend) #17](https://github.com/DSivtsov/SeaWind/issues/17) [10.10.25]
