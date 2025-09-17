# DEV Environment Setup Guide

**Version:** v1  
**Date:** 2025-09-14  
**Status:** Draft  

---

## 📖 Purpose

Документ описывает настройку и проверку локального DEV-окружения для проекта WorkshopCode.  
Он фиксирует системные требования, а также включает минимально необходимые команды для проверки установленных компонентов.

---

## Системные требования

### ОС и виртуализация

- **Windows 10 (22H2+) или Windows 11** с включёнными компонентами:
  
  - *Windows Subsystem for Linux* (WSL2)
  - *Virtual Machine Platform*
  - В BIOS/UEFI включена виртуализация (Intel VT-x / AMD-V).

- **WSL2 (Windows Subsystem for Linux)** — версия должна быть 2.  

- **Ubuntu 24.04 LTS** (рекомендуемая версия дистрибутива).  

### Среда разработки

- **Visual Studio 2022** с workload’ами:
  
  - *ASP.NET and web development*
  - *.NET desktop development*
  - (опционально) *Container Development Tools* — для запуска и отладки контейнеров прямо из VS

- **Git** (рекомендуемая версия 2.40+)

### Backend

- **.NET SDK 8.x (LTS)** (Windows).  
  
  > В WSL SDK не требуется, сборка и запуск выполняются из Docker-контейнеров.  

### Frontend

- **Node.js 22.19.0 LTS** (Windows).  
- **npm** (ставится вместе с Node.js).  

### DevOps / контейнеризация

- **Docker Desktop** (последняя стабильная версия).  
  
  - Управляется из **Windows PowerShell** и/или **GUI Docker Desktop**.  
  - General → *Use the WSL 2 based engine* — ON.  
  - Resources → *File sharing* — расшарена только папка проекта (например, `H:\_ASP.NET\SeaWind`).  

- **Docker Compose v2** (идёт в составе Docker Desktop).  

### Аппаратные ресурсы

- **RAM**: минимум 8 GB (рекомендуется 16 GB+).  
- **Диск**: 20–30 GB свободного места (Docker-образы, node_modules и базы данных).  

---

## 🔑 Проверки окружения

*Все команды выполняются в **PowerShell** с административными правами.*

### Проверка Docker Desktop

```powershell
docker version
docker compose version
docker run --rm hello-world
```

Ожидаемый результат: успешный вывод информации о клиенте/сервере Docker и сообщение *Hello from Docker!*

### Проверка .NET SDK

```powershell
dotnet --version
```

Ожидаемый результат: версия 8.0.x

### Проверка Git

```powershell
git --version
```

Ожидаемый результат: версия 2.40+

### Проверка Node.js и npm

```powershell
node -v
npm -v
```

Ожидаемый результат: Node.js 22.19.0 LTS и соответствующая версия npm

### Проверка версии WSL

```powershell
wsl --status
```

Ожидаемый результат:  

```
Default Distribution: Ubuntu
Default Version: 2
```

### Проверка версии Ubuntu

```bash
lsb_release -a
```

Ожидаемый результат: Ubuntu 24.04 LTS

---

## Change Log

- 
- v1 (2025-09-14) — initial draft DEV environment setup guide.
