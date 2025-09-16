# WorkshopCode — Onboarding Guide

**Version:** v1  
**Date:** 2025-09-14  
**Status:** Draft  

---

## 🎯 Purpose

Документ служит инструментом для актуализации, фокусировки и расстановки приоритетов в работе команды WorkshopCode.
Также документ предназначен для быстрого ввода нового участника команды WorkshopCode.
Он указывает минимальный набор шагов и ссылок на основные документы, необходимые для старта работы.

## 🔑 Step 1. Понять проект и его продуктовую структуру

Прочти краткое описание проекта:
* [WorkshopCode_Brief_MVP](WorkshopCode_Brief_MVP)
  *Зачем проект, его цели, роли пользователей и базовые функции.*

Документы Product Artifacts (артефакты продукта) фиксируют, что мы строим:
* [WorkshopCode_Epics_Backlog](WorkshopCode_Epics_Backlog)
  *Справочник основных Epics, выделенных из MVP Brief. Используется как база для User Stories и Tasks.*

## 🔑 Step 2. Понять, как мы работаем

Изучи правила работы с кодом и задачами:

* [Git_Workflow_Guide](Git_Workflow_Guide)
  *Как работать с ветками, делать Pull Request, CI/CD, ревью.*
* [Git_Naming_Conventions](Git_Naming_Conventions)
  *Документ описывает правила именования веток, коммитов, Pull Request и релизных тегов.*
* [Definition_of_Done](Definition_of_Done)
*Определяет, когда задача может считаться завершённой, и фиксирует обязательные шаги её выполнения.*

Мы работаем по простой цепочке:
**Task → Branch → PR → CI → Merge develop → CD TST → Release → CD PRD**.
Подробно см. [Схема «От задачи до продакшена (Task → PRD)»](Scheme_Task_to_PRD).  

## 🔑 Step 3. Запуск окружения

* [DEV_Environment_Setup](DEV_Environment_Setup.md)  
  *Настройка и проверку локального DEV-окружения для проекта WorkshopCode*

* [Project_Run](Project_Run.md)  
  *Клонирование проекта, запуск backend и frontend, итоговая проверка.*


## 🔑 Step 4. Работа с Backlog (обязателен для текущего ScrumMaster)

* [Backlog_Workflow_Guide](Backlog_Workflow_Guide)
  *Структура и правила постановки задач (Epic → Story → Task), оформление backlog.*

## ✅ Next Steps

1. Настрой окружение DEV у себя локально.
2. Возьми назначенную на тебя Task из Backlog.
3. Создай ветку по правилам Git Workflow.
4. Работай над задачей → открой PR → дождись CI и ревью.
5. После merge код автоматически окажется в TST.

## Change Log

* v1 (2025-09-14) — initial draft onboarding guide.
