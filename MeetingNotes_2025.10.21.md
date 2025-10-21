# Meeting Notes — [21.10.2025]

- [Video record](https://drive.google.com/drive/folders/1j9sGxzUnbwhYvoRAr_X6sPDO2vNBrBoA)  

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
2. Организация совместной работы при разработки функциональности User Story в соответствии с Clean w/o Domain
3. Вовлечение команды в активную разработку функциональностей User Story проекта

## Вводная информация
- Документации по Архитектура Clean w/o Domain + рекомендации по организации разработки кода в соответствие с принятой архитектурой (именование объектов, подходы к декомпозии User Story и т.п.) на wiki проекта:
  - [Архитектура Clean w/o Domain-Index](https://github.com/DSivtsov/SeaWind/wiki/Clean_Wiki_Index)**
  - [Реализация User Story в архитектуре Clean w/o Domain  — Index](https://github.com/DSivtsov/SeaWind/wiki/CleanDevelopment_index)

## Принятые решения
- **"Архитектурные изменения за прошедную неделю"** (по [списку принятых PR](https://github.com/DSivtsov/SeaWind/pulls?q=is%3Apr+is%3Aclosed) )
    - Добавлены документы в docs\adr\, включая обновление Architecture_Overview_Current (DS):
      - 0013-xml-documentation-swagger (Возможность использовать дополнительное документария для Swagger с помощью XML комментариев при описании методов контролера Api )

- Разработку функциональности User Story (в соответствии с Clean w/o Domain) проводим в соответствие с описанными процедурами:
  - [UserStory_Organization](https://github.com/DSivtsov/SeaWind/wiki/UserStory_Organization) — Организация совместной работы при разработки функциональности User Story в соответствии с Clean w/o Domain
  - [UserStory_MainDbContext](https://github.com/DSivtsov/SeaWind/wiki/UserStory_MainDbContext) — дополнение к **UserStory_Organization**, уточнение процесс взаимодействия разработчиков в части общей базы данных проекта (MainDbContex).

- На текущий момент, разрабатываются следующие User Story:
  - *Просмотр списка всех курсов с их описанием* (**TB**)
  - *Изменение своего текущего пароля* (**DS**)

- Решение об "обязательном создании интеграционных тестов при разработке функциональности User Story" - решили вынести окончательное решение по данному вопросу в чат для опроса (**TB**)


## Action items
- [OK,MC,AO,PL,OF] — Выбрать себе User Story и начать ее разработку (декомпозцию (проектирование), описание в GitProjects - User Story/TASK и т.д.
- [DS] — Завершить задачи:
  - Перевод фроненда на Type script
  - Создание описавние MainDbContext в репозитории, чтобы можно было начать создавать таблицы и делать сидеры
  - Настроить параметры хранения тектовых файлов репозитория — в репо и локально должен использоваться EOF (Unix- LF)


