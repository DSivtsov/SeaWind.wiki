# WorkshopCode — Onboarding Guide

**Version:** v3  
**Date:** 2025-10-22  

---

## 📖 About this document

Помочь быстро стартовать в WorkshopCode и проверить, что всё работает.
Здесь только необходимое: что установить, как клонировать репозиторий, как собрать и запустить тесты/backend, и где найти ключевые документы для работы.

##  1. Основные правила работы с кодом и задачами:

* [Git_Workflow_Guide](Git_Workflow_Guide)  
  *Как работать с ветками, делать Pull Request и выполнять merge.*

* [Git_Naming_Conventions](Git_Naming_Conventions)  
  *Правила именования веток, коммитов, PR и релизных тегов.*

* [Backlog_Workflow_Guide](Backlog_Workflow_Guide)  
  *Правила постановки задач и работы с Issues (Epic → Story → Task).*

Краткая схема организации разработки:
```
Epic → User Story → Task → Branch Task → PR → develop → main
DEV -> TST -> PROD
```
Подробно см. [Схема «От задачи до продакшена (Task → PRD)»](Scheme_Task_to_PRD).  

## 2. Запуск DEV окружения

* [DEV_Environment_Setup](DEV_Environment_Setup)  
  *Настройка и проверка локального DEV-окружения для проекта WorkshopCode.*

* [WorkshopCode_ProjectRun](WorkshopCode_ProjectRun)  
  *Клонирование проекта, запуск и выполнение тестов проекта.*


## ✅ Что нужно делать

**В качестве разработчика**
- Настрой локальное DEV-окружение.
- Прими участие в разработке и согласовании назначенной на тебя Task (Epic → Story → Task).
- Создай ветку под Task в соответствии с правилами.
- Работай над задачей → открой PR → получи Approve.

**В качестве Reviewer**
- Проведи проверку и согласование PR.

**В качестве ScrumMaster**
- Осуществи выпуск релиза в main и CD: DEV → TST → PRD.

## Change Log
* v3 (2025-10-22) — убран раздел "1. Краткое описание проекта"
* v2 (2025-09-26) — добавлен ссылка на WorkshopCode_ProjectRun и изменено форматирование, "Что нужно делать" а также About this document
* v1 (2025-09-14) — draft 
