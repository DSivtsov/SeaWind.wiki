# 📘 Reviewer Guide
**Version:** v4  
**Date:** 2025-09-26  
**Status:** In Review  

## 📖 About this document
**Reviewer Guide** — рабочий регламент для участников команды WorkshopCode, назначаемых ревьюерами Pull Request.  

Документ описывает:
- как настроить уведомления,  
- как найти PR, ожидающие ревью,  
- какие действия доступны ревьюеру,  
- как получить код PR локально и запустить у себя и выполнить необходимые тесты.  

Освновной документ [Git Workflow Guide](Git_Workflow_Guide).  
 **Git Workflow Guide** описывает весь процесс разработки, данный гайд только детализирует обязанности и шаги ревьюера PR

## 1. Notifications
- Когда тебя назначают в **Reviewers**, GitHub шлёт уведомление (Inbox, Email, Push — по настройкам).  
- Draft PR не шлёт уведомлений до момента **Ready for review**.  
- Чтобы не пропустить:
  - Включи **Watch → Custom → Pull requests** для репозитория.  
  - В **Settings → Notifications** настрой Email / Web / Mobile.  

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
⚠️ Чтобы увидеть действия ниже, необходимо сначала нажать кнопку **Add your review** (правый верхний угол в PR). Только тогда откроется окно с выбором опций:

| Действие            | Влияние на merge | Особенности                                     |
| ------------------- | ---------------- | ----------------------------------------------- |
| **Comment**         | 🚫 Не влияет     | Просто обсуждение, PR остаётся в Draft или Open |
| **Approve**         | ℹ️ Информативно  | Сохраняется в истории как «согласие на merge»   |
| **Request changes** | ⛔ Блокирует      | Требует исправлений перед merge                 |

---

### Важно:

* Для **Draft PR** кнопка **Merge** всегда заблокирована, даже если ревьюеры нажали **Approve**.
* **Approve** в Draft — это просто сигнал автору PR: «код норм, можно переводить в Ready for review».


#### Финальный PR (Ready for review)  
⚠️ Чтобы увидеть действия ниже, необходимо сначала нажать кнопку **Add your review** (правый верхний угол в PR). Только тогда откроется окно с выбором опций:

| Действие            | Влияние на merge | Особенности |
|---------------------|------------------|-------------|
| **Comment**         | 🚫 Не влияет     | Просто обсуждение, PR можно мёржить даже с Comments |
| **Approve**         | ✅ Да            | Даёт «зелёный свет». Reviewer подтверждает, что PR готов к merge. |
| **Request changes** | ⛔ Блокирует     | Пока автор не внесёт исправления и не пройдёт повторное ревью |

📌 Примечание:
- **Approve**  -  это не действие merge. Кнопку Merge нажимает ревьюер.
- В соответствии с настройками репозитория, для merge в develop требуется как минимум один Approve от ревьюера.
- Без Approve PR технически не может быть смёржен.

----

### Комментарии к строкам кода (Inline comments)
- Можно комментировать конкретные строки кода.  
- У таких комментариев доступно:  
  - **Resolve conversation** — автор или ревьюер закрывает обсуждение после фиксов.  
  - **Unresolve conversation** — если нужно снова открыть.  
- Отметка **Resolved** облегчает повторное ревью: видно, какие замечания ещё открыты.  
- Эти комментарии чаще всего про конкретные изменения в коде (опечатки, стиль, архитектурные предложения).  

⚠️ Чтобы комментарии к конкретным строкам кода попали в PR, нужно:

1. На вкладке **Files changed** выбрать строку и нажать **+**.
2. Написать комментарий — он будет отображаться как «Pending» (черновик).
3. Когда все нужные комментарии добавлены, нажать **Add your review** (в правом верхнем углу PR).
4. В открывшейся панели выбрать действие (**Comment / Approve / Request changes**) и нажать **Submit review**.

---

📌 Важно:

* Пока не нажата кнопка **Submit review**, все inline-комментарии видит только сам автор комментариев (они в статусе Pending).
* После отправки ревью комментарии становятся видны всем участникам PR.

## 4. Как загрузить код из PR локально для просмотра или тестирования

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

## 5. Run PR locally after checkout

### Test .NET only (без Docker)

1. **Build (Release)**

    ```bash
    # перейти в корень локальной копии репозитория SeaWind
    cd <локальная_копия_репозитория_SeaWind>/

    # восстановить пакеты
    dotnet restore

    # собрать решение (Release)
    dotnet build -c Release
    ```

2. **Запусков тестов (отдельно от запуска)**

    ```bash
    # прогнать тесты (без пересборки)
    dotnet test .\tests\backend.tests -c Release --no-build
    ```

3. **Запусков и проверка через Swagger (отдельно от тестов)**

    ```bash
    # запустить backend (Release, без пересборки)
    dotnet run --project .\src\backend -c Release --no-build

    # используйте **Swagger (для проверки API)**
    https://localhost:5001/swagger/index.html
    ```

## 6. Frontend (React SPA)

1. **Install dependencies**

  ```bash
  cd frontend
  npm install
  ```
> Выполняется один раз или при изменении `package.json`.

2. **Run dev server (Vite)**

  ```bash
  npm run dev
  ```

3. **Open app in browser**
   По умолчанию:

  ```
  http://localhost:5173
  ```

⚠️ Если порт `5173` занят, Vite автоматически выберет следующий (`5174`, `5175`, …).
Точный адрес всегда показывается в консоли после запуска `npm run dev`.

---

## 7. Docker workflow
```bash
docker compose build
docker compose up
```
- Поднимутся все сервисы (API, PostgreSQL, RabbitMQ, Redis, frontend).  
- Backend: `http://localhost:5000/swagger`  
- Frontend: `http://localhost:3000`  

## 📝 Примечание: Check build only (CI-like)
Это минимальный набор шагов, который выполняется автоматически в базовом CI:
  ```bash
  dotnet build
  dotnet test
  ```
📌 Ревьюеру выполнять эти команды **не требуется** — они приведены только для информации.

---

## Why is that?
- **`gh pr checkout`** → самый простой и универсальный способ: ветка уже локально и активна.  
- **Draft PR** экономит внимание: уведомления приходят только когда код готов к ревью.  
- **Run PR locally** показывает, работает ли код реально, а не только в CI.  
- **Review-requested фильтр** гарантирует, что свои PR не потеряются среди чужих.  
- В Visual Studio можно видеть комментарии прямо в коде, но формальное **Approve / Request changes** делать на GitHub.  

---

## Change Log
- v4 (2025-09-26) — уточнены раздел 5,6 и 7, About this document, а также использования UI GitHub для раздела 3 
- v3 (2025-09-17) — раздел 3 переработан: выделены подпункты для комментариев в *Conversation* и *Files changed*, добавлена сравнительная таблица.  
- v2 (2025-09-17) — добавлена таблица сравнения Comment / Approve / Request changes и пояснение про *Dismiss stale approvals*.
- v1 (2025-09-17) — первоначальная версия, базовые шаги для ревьюера.
