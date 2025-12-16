# Meeting Notes — [16.12.2025]

- [Video record](https://drive.google.com/drive/folders/1GgB34ZY23MSNEg9nNtaQtmQ-Cb1VO2hk)

## Участники
- Tatyana Basargina(**TB**)
- Denis Sivtsov(**DS**)
- Petr Liapidevskiy(**PL**)
- Oleg Filippskii(**OF**)

## Обсуждаемые вопросы
1. Проектирования фронтенда

## Информация
- Обновление документов в папке `docs\` — [описание текущей архитектуры и её параметров](https://github.com/DSivtsov/SeaWind/tree/develop/docs)
   - Architecture_Overview_Current (DS)
   - ADR-файлы
   - ER-диаграмма
- [Таблица для декомпозиции User Story и планирования TASK](https://docs.google.com/spreadsheets/d/17JjD2hlKKC9WjQa12-OIKCIEr1_GjxZyCSlnxt2O7uo/), а также список приоритетных EPIC для реализации и страница `DataModel` (разработка структуры сущностей и подготовка демо-данных)

## Обсуждение и решения
### Проектирования фронтенда
- Созданы эскизы' (wireframes) всех страниц, чтобы сформировать полную логическую структуру проекта.
  см FigJam[WorkshopCode v3](https://www.figma.com/board/0U1zyeOQB8GfTILsSDvuJt/WorkshopCode-v3?t=1009ocQJzva4jOZA-1)

  ❗Важно: это не дизайн-макеты.   Основная цель — зафиксировать:
  - количество страниц;
  - их содержание и связи между ними;
  - общую концепцию взаимодействия пользователя с системой.
- На основании них создана [SiteMap](https://docs.google.com/spreadsheets/d/1NxdBKKyEu1cZIKvhbvV7RslZDrEWH1-_/edit?usp=drive_link&ouid=104265253026337830638&rtpof=true&sd=true)

  ❗Информацией в ней приоритета по отношению к эскизам (более актуальная относительно указанной в ней информации)

- Описана организация Guards (доступ к маршрутам) [WorkshopCode_Frontend_guard](https://drive.google.com/file/d/1AYamyMW6OS6sPz63awMP1bcMDqkKqBdb/view?usp=drive_link)

Следующие шаги:
- создать UI-«типовые шаблоны» (единые шаблоны страниц, модальных окон и их состояний) - (артефакт Набор типовых экранов в разных состояниях Figma)
- собрать финальный Frontend skeleton (React + TypeScript) - (артефакт полнофункциональный сайт "с заглушками")
- Разработать дизайн-макет (UI) для окончательного согласования внешнего вида и компоновки элементов на примере страницы **CourseList** (/courses)

### Другие текущие задачи
- Разработка бекенда для следующих User Story:
  - *Изменение своего текущего пароля* (**DS**)
  - *Просмотр и редактирование списка изучаемых курсов* (**PL**)

## Необходимые действия
- [TB, OK, MC, AO, OF] — выбрать себе User Story и начать её разработку: декомпозицию (проектирование), описание в GitProjects — User Story/TASK и т.д.
