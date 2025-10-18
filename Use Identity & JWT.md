# Совместная работа ASP.NET Identity и JWT

## 1. Как было до JWT

До появления JWT (примерно до 2015 года) ASP.NET использовал **claims-based identity** с токенами на основе XML — SAML, WS-Federation, WS-Trust. 

Идентификация и авторизация строятся не вокруг логина или ролей напрямую, а вокруг набора утверждений (claims).

Ключевые моменты:

- **Claim** — элементарное утверждение вроде «email = alice@example.com» или «role = Admin».
- **ClaimTypes** — стандартные константы для типов утверждений (`ClaimTypes.Name`, `ClaimTypes.Email`, `ClaimTypes.Role` и др.), чтобы избежать разнобоя в именах.
- **ClaimsIdentity** — совокупность claims, описывающих конкретного пользователя.
- **ClaimsPrincipal** — оболочка, которая может содержать несколько `ClaimsIdentity` (например, если пользователь вошёл через разные источники).

Каждое утверждение (`claim`) представляло собой XML-элемент с длинным URI, например:

```
http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress
http://schemas.microsoft.com/ws/2008/06/identity/claims/role
```

Соответственно **ASP.NET Identity** в те годы опирался именно на эти клеймы.  
Код, проверяющий права, ожидал такие URI в `ClaimTypes.*` (`ClaimTypes.Email`, `ClaimTypes.Role`, и т.д.).  
Браузерная аутентификация строилась на **Forms Authentication Cookies**, где внутри cookie хранился сериализованный `ClaimsPrincipal`.

---

## 2. Чем JWT отличается от классической модели claims-based identity

| Критерий | Claims-based Identity (до JWT) | JWT |
|-----------|--------------------------------|------|
| Формат токена | XML (SAML, WS-Federation) | JSON (`header.payload.signature`) |
| Механизм подписи | XML Signature | HMAC или RSA (JSON Web Signature) |
| Хранение данных | Серверная сессия / Cookie | Самодостаточный, без состояния |
| Типы клеймов | URI (`http://schemas...`) | Простые (`sub`, `email`, `role`) |
| Транспорт | Обычно cookie / POST | Заголовок `Authorization: Bearer` |
| Совместимость | Жёстко привязан к ASP.NET | Независим от платформы |

JWT стал **облегчённым и универсальным контейнером** для переноса клеймов между сервисами, не требующим состояния на сервере.

---

## 3. Как совместили ASP.NET Identity и JWT

Когда ASP.NET Core перешёл на JWT (начиная с 2016 года), нужно было сохранить обратную совместимость со старым кодом, который использовал `ClaimTypes.*`.  
Для этого ввели механизм **`MapInboundClaims`** — он автоматически преобразует короткие JWT-клеймы в старые URI-форматы:

```
sub   → http://schemas.xmlsoap.org/ws/2005/05/identity/claims/nameidentifier
email → http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress
role  → http://schemas.microsoft.com/ws/2008/06/identity/claims/role
```

Таким образом, `[Authorize]`, `User.Identity.Name`, `User.IsInRole()` продолжали работать без переписывания старого кода.

Если приложение использует **Чистый JWT**  (без обратной совместимости с ClaimTypes), этот маппинг можно отключить.

---

## 4. Варианты использования сегодня

| Вариант | Описание | Плюсы | Минусы |
|----------|-----------|--------|--------|
| **ASP.NET Identity + JWT** | Сервер использует ASP.NET Identity (`UserManager`, `RoleManager`) для управления пользователями, но выдает JWT-токены при логине. | - Простая интеграция с существующими системами ролей и пользователей<br>- Автоматическая поддержка `UserManager`, `[Authorize]`<br>- Можно использовать refresh-токены | - Избыточный код, если нужен только API и не используется функционал ASP.NET Identity (например, `AspNetRoles`)<br>- Привязка к базе данных Identity<br>- Нужно вручную разруливать refresh, revoke и хранение ключей |
| **Чистый JWT** | Нет ASP.NET Identity. JWT формируется вручную, а валидация выполняется через `JwtBearer` без базы данных. | - Минимальная зависимость от ASP.NET<br>- Простота и кросс-платформенность<br>- Отлично подходит для микросервисов | - Нет встроенного управления пользователями и ролями<br>- Нужно вручную разруливать refresh, revoke и хранение ключей |
| **Cookies + Identity (без JWT)** | Старый вариант, когда токен хранится в cookie, а не в заголовке. | - Простая реализация логина<br>- Поддержка MVC и анти-CSRF<br>- Полная интеграция с ASP.NET Identity | - Неудобно для API и SPA<br>- Требует состояния на сервере |

---

## 5. Итог

JWT не заменяет claims-based identity — он **транспортирует** её.  
ASP.NET Identity продолжает опираться на клеймы, а JWT просто стал удобным контейнером для их безопасной передачи между клиентом и сервером.

**JWT = контейнер, ASP.NET Identity = источник и интерпретатор claims.**  
Совместимость между ними обеспечивается через `MapInboundClaims` и настройку `NameClaimType` / `RoleClaimType`.

---

### 🔍 Резюме

1. До JWT — XML-токены и `ClaimTypes.*` в ASP.NET.  
2. JWT упростил формат и сделал его независимым от платформы.  
3. ASP.NET Core сохранил обратную совместимость через `MapInboundClaims`.  
4. Сегодня можно выбрать: классический Identity + JWT или полностью независимый JWT.  
5. JWT — самодостаточный контейнер, но смысл клеймов остался тем же.
