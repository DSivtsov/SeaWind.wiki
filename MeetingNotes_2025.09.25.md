# Meeting Notes — [25.09.2025]

- [Video record](https://drive.google.com/drive/folders/1Yvr4C12lVO6T9BtFtN9kGmROp-PO2iEn?usp=drive_link)  

## Участники

- [Tatyana Basargina(**TB**)]
- [Denis Sivtsov(**DS**)]
- [Magomed Chapae(**MC**)]
- [Oleg Kalashnikov(**OK**)]
- [Aleksei Opeikin(**AO**)]
- [Petr Liapidevskiy(**PL**)]

## Обсуждаемые вопросы
1. Текущее состоние дел по настроке рабочих мест разработчиков и изучения документации
2. Текущие задачи и ближайшие планы для членов команды по проекту
3. Назначение нового ScrumMaster
4. [Документы по архитектуре системы и БД](https://github.com/DSivtsov/SeaWind/tree/develop/docs)
5. Подготовка к ретроспективе
6. Организация Merge PR -> develop
7. Состояние дел по развертыванию базовой архитектуры

## Принятые решения
- На следующий спринт ScrumMaster - Oleg Kalashnikov

- На основании плана проекта (EPIC Backlog) членам команды предложить разделы фнукциональности, к реализации которой они готовы приступить в ближайщее время:
  - Выделить (из EPICs) и описать (в соответствие с правилами) законченную функциональность  — User Story
  - Выделить (из User Story) и описать (в соответствие с правилами) законченную конкретную задачу — TASK
  - Взять TASK себе на выполнение (в соответствие с правилами)

-  Договориль упростить процесс Merge PR -> develop
  - запуск Merge производить тот же кто и согласовывал соответствующий PR

## Action items
- [ ] [TB,MC,AO,PL,OF] — Получить TASK для разработки функциональности проекта  [02.10.25]
- [ ] [OK] — Завершить [Task: Централизованная обработка исключений в WebAPI #35](https://github.com/DSivtsov/SeaWind/issues/35) [29.09.25]
- [ ] [OK] — Завершить [Task: Перевод MinimalAPI в MVC #34](https://github.com/DSivtsov/SeaWind/issues/34) [27.09.25]
- [ ] [DS] — Завершить [Task: Add frontend (React + Vite)#16](https://github.com/DSivtsov/SeaWind/issues/16) [27.09.25]
- [ ] [DS] — Завершить [Task: Setup Docker (backend + frontend) #17](https://github.com/DSivtsov/SeaWind/issues/17) [29.09.25]
- [ ] [DS] — Завершить [Task: Setup CI/CD (GitHub Actions) #18](https://github.com/DSivtsov/SeaWind/issues/18) [29.09.25]
- [ ] [DS] — Завершить [Task: Backend: Endpoint регистрации пользователя #37](https://github.com/DSivtsov/SeaWind/issues/37) [02.10.25]
- [ ] [DS] — Завершить [Task: Backend: Юнит-тесты регистрации #38](https://github.com/DSivtsov/SeaWind/issues/38) [02.10.25]