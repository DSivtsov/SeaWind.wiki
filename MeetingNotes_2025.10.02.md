# Meeting Notes — [02.10.2025]

- [Video record](https://drive.google.com/drive/folders/1Uhkg7qyY3-vzCWj7wYyjTDY7o1xgqa_2?usp=drive_link)  

## Участники

- [Tatyana Basargina(**TB**)]
- [Denis Sivtsov(**DS**)]
- [Magomed Chapae(**MC**)]
- [Oleg Kalashnikov(**OK**)]
- [Aleksei Opeikin(**AO**)]

## Обсуждаемые вопросы
1. Текущее состоние дел по настроке рабочих мест разработчиков и изучения документации
2. Текущие задачи и ближайшие планы для членов команды по проекту
3. Назначение нового ScrumMaster
4. [Документы по архитектуре системы и БД](https://github.com/DSivtsov/SeaWind/tree/develop/docs)
5. Подготовка к ретроспективе
6. Организация Merge PR -> develop
7. Состояние дел по развертыванию базовой архитектуры

## Принятые решения
- Создаем список активных Reviewer на каторой по умолчанию будут назначаться все PR
  - Reviewer который готов заниматься соответствующим PR должен в комментариях к нему отписаться, типа - "взял в работ", чтобы другие Reviewer им уже не занимались.
  - Reviewer должен при согласовании провести проверку соответствующего PR: базовую порверку (провести полный билд, запуск тестов) и проверить выполнения, указанных в TASK Acceptance Criteria

- При планировании своей работы по курсу договорились: в первую очередь делаем задачи общего проекта, а уже потом личные ДЗ, чтобы не тормозить остальных, у которых работа может зависеть от наших результатов.

- Чтобы быть в курсе архитектурных решений, договорились:
  * смотреть актуальные материалы в [репо /docs](https://github.com/DSivtsov/SeaWind/tree/develop/docs);
  * периодически подтягивать `develop`;
  * поглядывать [список закрытых задач в GitHub Project](https://github.com/users/DSivtsov/projects/5/views/4).

- При реализации **TASK**, которые меняют архитектурные решения и затрагивают других разработчиков, после завершения работ нужно обязательно обновить документациюв разделе [репо doc](https://github.com/DSivtsov/SeaWind/tree/develop/docs):
  - добавить новый ADR-файл в [docs/adr](https://github.com/DSivtsov/SeaWind/tree/develop/docs/adr) (по аналогии с существующими)
  - актуализировать информацию в файле [Architecture_Overview_Current](https://github.com/DSivtsov/SeaWind/blob/develop/docs/Architecture_Overview_Current)

-  Договорились *"относительно распределения TASK по исполнителям"*
    * По задачам добавить колонку «Кто хочет реализовывать» — туда каждый отмечает себя. 
    * Пока выбор идёт по желанию, позже будем учитывать уже выполненные Task, чтобы не перегружать одного человека одним типом задач. 

-  Договорились *"относительно обсуждения архитектурных решений"* (например, доступ к БД)
    * члены команды предлагают своё видение в командном чате, чтобы обсудить и согласовать. 

## Action items
- [ ] [TB,MC,AO,OF] — Выбрать TASK для разработки функциональности проекта  [05.10.25]
- [ ] [DS] — Завершить [Task: Setup Docker (backend + frontend) #17](https://github.com/DSivtsov/SeaWind/issues/17) [04.10.25]
- [ ] [DS] — Завершить [Task: Setup CI/CD (GitHub Actions) #18](https://github.com/DSivtsov/SeaWind/issues/18) [05.10.25]
- [ ] [DS] — Завершить [Task: Backend: Endpoint регистрации пользователя #37](https://github.com/DSivtsov/SeaWind/issues/37) [07.10.25]
- [ ] [DS] — Завершить [Task: Backend: Юнит-тесты регистрации #38](https://github.com/DSivtsov/SeaWind/issues/38) [09.10.25]