# Meeting Notes — [04.09.2025]

- [Video record](https://drive.google.com/drive/folders/17fgqEm3Tu99YGPkLEmN8RXQdZDo7hwV5?usp=drive_link) 

## Участники

- [Tatyana Basargina(**TB**)]
- [Denis Sivtsov(**DS**)]
- [Magomed Chapae(**MC**)]
- [Oleg Kalashnikov(**OK**)]
- [Aleksei Opeikin(**AO**)]

## Обсуждаемые вопросы

1. "Очистка ветка" main от "bootstrap commits" 
2. "Bried/Vision WorkshopCode (v5)"
3. Разработка HighLevel Backlog
4. Реализация development workflow в GitHub Projects
5. Выпуск реализов и development workflow в GitHub Projects
6. Использование окружений при разработке проекта

## Принятые решения
- Использовать для "очистки ветки" main
  - Вариант («чистый лист» с историей в отдельной ветке): создать новую «основную» историю (новый корневой коммит с текущим состоянием кода), а все старые коммиты увести в ветку bootstrap-history.
- Выполнить согласование "Bried/Vision WorkshopCode (v5)": сейчас в статусе released version (Wiki) и In Review 
- Использовать при проектировании разработаный Draft HighLevel Backlog (на основании "Bried/Vision WorkshopCode v5)
  - [EPIC] issue в GitHub Projects
- Использовать разработанный development workflow при работе с репозиторием и уточнять его в процессе использования
  - Workflow "SeaWind" ("Personal Branches" + "урощенный" Scrum)
  - Commits base on [TASK] issue в GitHub Projects
- Организовать выпуск релизов проекта, включая в него реализованные законченный функционал к моменту ретроспективы ("урощенный" Scrum)
  - [UserStories] issue в GitHub Projects
- Планируется постоянное использование 3 окружений Dev/Test/Prod
  - Dev на локальной машине каждого разработчика (docker)
  - Test/Prod на VPS (docker)

## Action items
- [ ] [DS] — "Очистить ветку" main — вариант «чистый лист» с историей в отдельной ветке] до [09.09.25]
- [ ] [TB,MC,OK,AO] — Ознакомиться и согласовать "Bried/Vision WorkshopCode (v5)"] до [09.09.25]
- [ ] [DS] — Выложить в wiki guide по workflow "SeaWind" до [09.09.25]
- [ ] [DS] — Подготовить предложения по организации Test/Prod на VPS до [16.09.25]




