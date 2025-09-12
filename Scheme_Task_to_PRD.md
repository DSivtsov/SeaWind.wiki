# Схема «От задачи до продакшена (Task → PRD)»

Пошаговый процесс прохождения задачи:  
от постановки в Backlog и создания ветки до merge в `develop`,  
авто-деплоя на TST и выпуска релиза в продакшен.

1.  **Task создана и назначена разработчику**
    *   в Backlog (Issue с номером).
2.  **Разработчик создаёт ветку**
    *   `ivanov/feature-123` от `develop`.
3.  **Работа над задачей**
    *   код + коммиты с #task-id,
    *   периодически rebase на свежий `develop`.
4.  **Pull Request → develop**
    *   название: `Feature #123: …`.
5.  **CI (временное окружение)**
    *   build, тесты, миграции в temp DB.
    *   если всё зелёное → ревью.
6.  **Merge в develop (ScrumMaster)**
    *   ветка задачи удаляется.
7.  **CD → TST (стейджинг)**
    *   auto-deploy develop,
    *   миграции к постоянной TST-БД,
    *   интеграционные проверки.
8.  **Release → main**
    *   merge develop → main, создаётся тег `vX.Y.Z`.
9.  **CD → PRD (продакшен)**
    *   бэкап PRD-БД,
    *   миграции,
    *   деплой артефакта,
    *   health-check.

* * *

👉 Получается цепочка:  
**Task → Branch → PR → CI → Merge develop → CD TST → Release → CD PRD**.
