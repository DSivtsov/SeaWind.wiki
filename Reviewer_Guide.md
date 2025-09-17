# 📘 Reviewer Guide
**Version:** v3  
**Date:** 2025-09-17  
**Status:** Draft  

---

## 📖 About this document
**Reviewer Guide** — рабочий регламент для участников команды WorkshopCode, назначаемых ревьюерами Pull Request.  

Документ описывает:
- как настроить уведомления,  
- как найти PR, ожидающие ревью,  
- какие действия доступны ревьюеру,  
- как получить код PR локально и запустить у себя.  

Документ согласуется с [Git Workflow Guide](Git_Workflow_Guide.md).  
При расхождениях: **Git Workflow Guide имеет приоритет по процессу разработки**, а данный гайд уточняет обязанности и шаги именно ревьюера.

---

## 1. Notifications
- Когда тебя назначают в **Reviewers**, GitHub шлёт уведомление (Inbox, Email, Push — по настройкам).  
- Draft PR не шлёт уведомлений до момента **Ready for review**.  
- Чтобы не пропустить:
  - Включи **Watch → Custom → Pull requests** для репозитория.  
  - В **Settings → Notifications** настрой Email / Web / Mobile.  

---

## 2. Find your PRs
- Быстрый фильтр в любом репозитории:
  ```bash
  is:pr is:open review-requested:@me
  ```
- В GitHub UI: **Pull requests → Review requests**.  
- В CLI:
  ```bash
  gh pr list --search "review-requested:@me"
  ```

---

## 3. Reviewer Actions

### 📊 Сравнение типов комментариев

| Вид комментария             | Можно ли Resolved? | Основное назначение |
|-----------------------------|--------------------|----------------------|
| **Conversation**    |❌ Нет             | Общие замечания к PR целиком, вопросы, статусные комментарии |
| **Files changed**| ✅ Да              | Конкретные замечания к строкам кода, фиксируются и закрываются кнопкой *Resolve conversation* |

📌 Примечание.
Использование комментариев во вкладке Files changed (строчные) не обязательно — для ревью вполне достаточно оставлять общие комментарии в Conversation.
 Однако Files changed удобнее для точечных замечаний по конкретным строкам.

---

### Комментарии в целом к PR (вкладка *Conversation*)  

#### Draft PR  
| Действие            | Влияние на merge | Особенности |
|---------------------|------------------|-------------|
| **Comment**         | 🚫 Не влияет     | Просто обсуждение, PR остаётся в Draft |
| **Approve**         | ℹ️ Информативно  | Сохраняется в истории как «предварительное согласие», но Draft PR всё равно не может быть смёржен |
| **Request changes** | ⛔ Блокирует     | Требует исправлений перед переводом PR в Ready for review |

⚠️ **Важно:**  
- Draft PR всегда нельзя смёржить — кнопка **Merge** заблокирована.  
- Approve не меняет статус — это просто сигнал от Reviewer автору PR: «код норм, можно будет мержить после Ready for review».

#### Финальный PR (Ready for review)  
| Действие            | Влияние на merge | Особенности |
|---------------------|------------------|-------------|
| **Comment**         | 🚫 Не влияет     | Просто обсуждение, PR можно мёржить даже с Comments |
| **Approve**         | ✅ Да            | Даёт «зелёный свет». Reviewer подтверждает, что PR готов к merge. |
| **Request changes** | ⛔ Блокирует     | Пока автор не внесёт исправления и не пройдёт повторное ревью |

📌 Примечание:
- **Approve**  -  это не действие merge. Кнопку Merge нажимает ScrumMaster (или назначенный эксперт).
- В соответсвие с настройками develop - хотя бы один Approve обязателен для merge.

---

### Комментарии к строкам кода (вкладка *Files changed*)  
- Можно комментировать конкретные строки кода.  
- У таких комментариев доступно:  
  - **Resolve conversation** — автор или ревьюер закрывает обсуждение после фиксов.  
  - **Unresolve conversation** — если нужно снова открыть.  
- Отметка **Resolved** облегчает повторное ревью: видно, какие замечания ещё открыты.  
- Эти комментарии чаще всего про конкретные изменения в коде (опечатки, стиль, архитектурные предложения).  

---

## 4. How to get PR code locally

### 🔹 Option A — Fastest (рекомендуем)
```bash
gh pr checkout <PR_NUMBER>
```
Автоматически:
1. Скачает ветку PR.  
2. Создаст локальную ветку `pr/<PR_NUMBER>`.  
3. **Сразу переключит тебя на неё**.  

Дальше в **Visual Studio**:
- **Git → Manage Branches** → сравни с `origin/develop`.  
- Или **Compare with Current Branch**.  

### 🔹 Option B — Pure git
```bash
git fetch origin pull/123/head:pr/123
git checkout pr/123
```
Тут нужно вручную переключиться (`git checkout pr/123`).  

### 🔹 Option C — Visual Studio UI (17.11+)
1. Checkout ветку PR (через `gh pr checkout` или **Git → Branches → Checkout**).  
2. В VS появится баннер **Branch has an active pull request**.  
   - **Show comments in files** → комментарии PR в редакторе.  
   - **Open in browser** → финальное **Approve / Request changes**.  

---

## 5. Run PR locally after checkout

### .NET only (без Docker)
1. Убедись, что ты на нужной ветке:
   ```bash
   git status
   # On branch pr/123
   ```
2. В Visual Studio:
   - Открой `.sln`.  
   - **Build → Rebuild Solution**.  
   - **Debug → Start Without Debugging (Ctrl+F5)**.  
   - Backend: `http://localhost:5000` (или порт из `launchSettings.json`).  
3. Фронт (React SPA):
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
   → `http://localhost:5173`

### Docker workflow
```bash
docker compose build
docker compose up
```
- Поднимутся все сервисы (API, PostgreSQL, RabbitMQ, Redis, frontend).  
- Backend: `http://localhost:5000/swagger`  
- Frontend: `http://localhost:3000`  

### Check build only (CI-like)
```bash
dotnet build
dotnet test
```

---

## Why is that?
- **`gh pr checkout`** → самый простой и универсальный способ: ветка уже локально и активна.  
- **Draft PR** экономит внимание: уведомления приходят только когда код готов к ревью.  
- **Run PR locally** показывает, работает ли код реально, а не только в CI.  
- **Review-requested фильтр** гарантирует, что свои PR не потеряются среди чужих.  
- В Visual Studio можно видеть комментарии прямо в коде, но формальное **Approve / Request changes** делать на GitHub.  

---

## Change Log
- v3 (2025-09-17) — раздел 3 переработан: выделены подпункты для комментариев в *Conversation* и *Files changed*, добавлена сравнительная таблица.  
- v2 (2025-09-17) — добавлена таблица сравнения Comment / Approve / Request changes и пояснение про *Dismiss stale approvals*.
- v1 (2025-09-17) — первоначальная версия, базовые шаги для ревьюера.
