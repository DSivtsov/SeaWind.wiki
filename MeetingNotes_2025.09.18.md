# Meeting Notes — [18.09.2025]

- [Video record](https://drive.google.com/drive/folders/1Hv3cZyTd6d8OXwumLP4BulRaojVzU6DJ?usp=drive_link)  

## Участники

- [Tatyana Basargina(**TB**)]
- [Denis Sivtsov(**DS**)]
- [Magomed Chapae(**MC**)]
- [Oleg Kalashnikov(**OK**)]
- [Aleksei Opeikin(**AO**)]
- [Petr Liapidevskiy(**PL**)]

## Обсуждаемые вопросы
1. Необходимость и цели использование SSOT в проекте
2. Документы согласование которых завершилось, т.к. не было замечаний
3. Обсуждение и согласование документоа на митинге
4. Состояние дел по основным рабочим инструкциям
5. Документы которые еще будут дорабатываться и дополнительные справочники
6. Состояние дел по развертыванию базовой архитектуры
7. Ближайшие планы и задачи для членов команды

## Принятые решения
- Согласовали необходимость и целесообразность использования SSOT в проекте.

- Договорись следующие документы считать согласоваными:
  - WorkshopCode_Epics_Backlog [REF] — *верхнеуровневый scope/группировка задач (EPIC Backlogs)*
  - Backlog Workflow Guide  [GUIDE]  — *сосоздание/изменение задач (Epic → UserStory → Task)*

- Cогласовали документы:
  - Definition_of_Done (DoD) [GUIDE] — *определяющий, когда "работа" (Task, PR, релиз) выполнена и можно "идти дальше"*
  - DEV_Environment_Setup  [GUIDE] — *Настройка и проверка DEV ENV*

- Документ в процессе уточнения и тестирования
  - Git_Workflow_Guide [GUIDE]  + Git_Naming_Conventions [REF] — *основные документы для работы*
  - Author_PR_Guide [GUIDE] + Reviewer_Guide [GUIDE]  — *работа с Pull Request (PR)*

- Документ в процессе разработки [DRAFT]
  - WorkshopCode_Onboarding [REF]  — {ENTER} ⚠️*Основные момент и ссылки на основные документы"*
  - Project_Run [REF] — *Клонирование проекта, запуск backend и frontend, итоговая проверка*

-ℹ️Состояние дел по развертыванию базовой архитектуры
  - Всем надо установить ПО см **DEV_Environment_Setup**  

  - Развертывания базовой архитектуры
    - Описание работ по  [UserStory](https://github.com/DSivtsov/SeaWind/issues/14)
    - [Статус работ](https://github.com/users/DSivtsov/projects/5)
    - [ПАПКА "Рабочая техническая документация по проекту"](https://github.com/DSivtsov/SeaWind/tree/develop/docs)

- Ближайшие планы и задачи для членов команды
  - Согласовать и уточнить состав [User Story: Регистрация пользователя (email + пароль)](https://github.com/DSivtsov/SeaWind/issues/11)
  - Согласовать и уточнить состав TASKs для **User Story: Регистрация пользователя (email + пароль)**
  - Назначит **исполнителей** и  **Reviewer** на TASKs для **User Story: Регистрация пользователя (email + пароль)**

Примечание. Типа документа:
- [REF] — справочно/информационно документ или данные
- [GUIDE] — инструкция

## Action items
- [ ] [TB,MC,OK,AO,PL,OF] — **Установить ПО см. DEV_Environment_Setup**   (v2) до [19.09.25]
- [ ] [TB,MC,OK,AO,PL,OF] — **Согласовать и уточнить состав [User Story: Регистрация пользователя (email + пароль)]** [20.09.25]
- [ ] [TB,MC,OK,AO,PL,OF] — **Согласовать и уточнить состав TASKs для User Story** [20.09.25]
- [ ] [TB,MC,OK,AO,PL,OF] — **Назначит **исполнителей** и  **Reviewer** на TASKs** [21.09.25]
- [ ] [DS] — Завершить [Task: Add frontend (React + Vite)#16](https://github.com/DSivtsov/SeaWind/issues/16) [20.09.25]
