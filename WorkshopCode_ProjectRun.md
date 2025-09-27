# WorkshopCode Project Run Guide

**Version:** v2 
**Date:** 2025-09-26  
**Status:** In Review  

## 📖 About this document

Документ описывает:
- получение и актуализацию кода проекта,
- сборку проекта,
- запуск тестов,
- запуск проекта
 
---

##  1. Получение кода проекта

### Клонирование репозитория
Будет загружено текущее состояние ветки `develop` (база для разработки)

```bash
git clone https://github.com/DSivtsov/SeaWind.git
cd SeaWind
```
📌Получение последней версии (актуализация)
- Если собираешься делать TASK, то нужно актулизировать `develop`,  см.  [Git Workflow Guide](Git_Workflow_Guide).  
- Если нужно делать ревью на PR TASK, то нужно  скачать код соответствующего `PR`, см.  [Reviewer_Guide](Reviewer_Guide). 

## 2. Запуск и тестирование кода с помощью dotnet
- Может проводиться
    - либо на ветке `develop`
    - либо на ветке PR
    - либо на локальной ветке `TASK`
- Предварительное тестирование (отладка)
    - можно использоват `Debug`, а также Build/Run c помощью `IDE VS`
- Финальное тестирование (загрузка кода для PR, код из PR перед merge)
    - сборка/тесты/запуск — в **Release** через dotnet

### Сборка проекта (Release)
Сборка с помощью dotnet
```bash
# перейти в корень локальной копии репозитория SeaWind
cd <локальная_копия_репозитория_SeaWind>/

# восстановить пакеты
dotnet restore

# собрать решение (Release)
dotnet build -c Release
```

### Запусков тестов
Тесты запускаются с помощью dotnet.
Локально для предварительного тестирования и отладки можно запускать с помощью IDE VS (`Test Explorer`).
```bash
# прогнать тесты (без пересборки)
dotnet test .\tests\backend.tests -c Release --no-build
```

### Запуск проекта и тестирование API backend через Swagger

### Запуск проекта
Запуск backend-проекта
```bash
# запуск (без пересборки)
dotnet run --project .\src\backend -c Release --no-build
```

### Использование Swagger 
Использование Swagger для тестирования API backend
```bash
https://localhost:5001/swagger/index.html
```
📌 При запуске проекта с помощью IDE VS Swagger запускается автоматически

---

## Change Log
- v2 (2025-09-26) — актулизация в соответствие с текущим состоянием проекта (backend,backend.test,run with Swagger)
- v1 (2025-09-14) — первый вариант Project Run Guide (выделено из DEV_Environment_Setup).
