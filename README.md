# Passport Vyborg · Паспорт Выборга

> **Case study** · Gamified historical quest platform about the city of Vyborg · solo full-stack · production

[![Status](https://img.shields.io/badge/status-production-22c55e)]()
[![Role](https://img.shields.io/badge/role-solo-blue)]()
[![Live](https://img.shields.io/badge/live-passportturisto.com-1f6feb)](https://passportturisto.com/)

**Live:** [passportturisto.com](https://passportturisto.com/) · Landing: [passporttraveling.ru](https://passporttraveling.ru/) ([case](https://github.com/santicc712/case-vyb-landing))
**Code:** private — access on request

---

## TL;DR

A **gamified historical quest platform** about the old town of Vyborg. Tourists buy a digital passport, complete missions across the city (QR scans, quizzes, riddles, photo-spots), unlock articles about each landmark, and track progress on an interactive map. Backend, frontend, admin and cashier flows, and Apache deployment — all solo, all in production at [passportturisto.com](https://passportturisto.com/).

## Why this exists

Vyborg is a tourist town with a rich history that's mostly invisible to short-stay visitors. The client (local tourism operator) wanted to give tourists something more memorable than a printed map — a guided self-tour that turns landmarks into a game, with a tangible artifact (the digital passport) and gentle monetization. Online cashier flow, on-site QR scans at landmarks, and post-quest articles bind the physical city to the app.

## What I built

- **Quest engine** — missions with multi-typed steps: **QR scans**, **quizzes**, **riddles**, **photo-spots**, **article codes**; per-user step completion tracking
- **Interactive map** — landmarks + user-visited points
- **Articles** — unlocked progressively as missions complete
- **Authentication** — PHP sessions + **HMAC token validation with 10-minute windows** for API calls; role-based authorization (`users.role`)
- **Cashier system** — admins generate codes, cashiers issue them on-site; full audit log of code issuance per cashier
- **Admin panel** — code generation, support sections, support requests, mission and content editing
- **Support module** — sections + ticketed requests, all in-app
- **Auto-migrating schema** — tables and missing columns are detected via `information_schema` and added automatically; no migration files, schema evolves through code (deliberate trade-off for a solo single-environment product)
- **YooKassa integration** — passport purchase flow (frontend + backend spec)
- **Russian-language UX** — historical parchment theme: serif fonts (Cinzel, IM Fell English, Caveat), brown/gold palette

## Outcome

| | |
|---|---|
| Live URL | [passportturisto.com](https://passportturisto.com/) |
| Role | Solo: backend, frontend, admin/cashier flows, deploy, payment integration |
| API surface | 71 standalone PHP endpoints |
| Status | Production, in active use |
| Companion landing | [passporttraveling.ru](https://passporttraveling.ru/) ([case](https://github.com/santicc712/case-vyb-landing)) |

## Stack

- **Backend** — PHP (procedural, no framework), MySQL/MariaDB (utf8mb4)
- **Frontend** — Vanilla HTML/CSS/JS, no build tools, no bundler
- **Server** — Apache with `.htaccess` caching rules
- **Auth** — PHP sessions, HMAC-validated API tokens (10-min windows), hardcoded admin guard for ops
- **Payments** — YooKassa
- **Deploy** — direct file sync to reg.ru hosting

## Architecture highlights

```
Browser (vanilla JS pages)
    │   – auth (session)
    │   – HMAC-signed API calls with 10-min token windows
    ▼
71 standalone PHP endpoints (no router, Apache-served)
    │   – each: ob_start → require config → session_start → prepared queries → JSON
    │
    ├── auth (login, register, sessions)
    ├── missions (steps: qr, quiz, riddle, photo_spot, article_code)
    ├── map (objects, visited points)
    ├── articles (unlocked on progress)
    ├── cashier (create, generate code, issue, logs)
    ├── admin (codes, content, support sections)
    └── payments (YooKassa)
    │
    ▼
MySQL/MariaDB
    Tables auto-create on first access; missing columns auto-added
    via information_schema reflection. Schema evolves through code,
    not migration files.
```

### Why no framework?

The original brief was a one-shot delivery on a constrained budget. Vanilla PHP + Apache + flat `.htaccess` caching produced a deployment surface the client's existing hosting (reg.ru) supported natively, with zero opcache / build / deploy infrastructure to maintain. The auto-migrating schema was the riskiest trade-off — it makes schema reasoning harder, but it removed an entire class of "forgot to run migrations" production incidents.

## What I learned

- **Auto-migrating schema is a real trade-off, not magic** — it removes a deploy step but moves the cost into reasoning about state. Worth it for a single-environment product with one developer; would be wrong at any team size
- **HMAC + short windows beat naive session-only APIs** — even for a small product, signing API calls with rotating tokens limits replay risk cheaply
- **Apple-style admin flows on a vanilla stack** — building admin/cashier panels in plain HTML/JS forced clear separation of API surface from UI, which made auth easier to reason about than a framework would have
- **Gamification needs a content pipeline** — half the engineering effort on a quest platform is making the *editing* of missions and articles painless. The admin panel is the product
- **Don't fight the host** — `.htaccess` on reg.ru's stack is a tier-zero environment. Picking PHP + flat files unlocked deploy through standard hosting workflows the client already paid for

## Code access

Source code is in a private repository. Happy to share read access with hiring teams on request — ping me on **[Telegram @santicc712](https://t.me/santicc712)**.

---

<details>
<summary><b>🇷🇺 По-русски</b></summary>

<br/>

**Case study** · Геймифицированная историческая квест-платформа о Выборге · соло full-stack · продакшн

### TL;DR

**Геймифицированная квест-платформа** о Старом Выборге. Туристы покупают цифровой паспорт, проходят миссии по городу (QR-сканы, квизы, загадки, фото-споты), открывают статьи о достопримечательностях, отслеживают прогресс на карте. Бэк, фронт, админка, касса и Apache-деплой — всё соло, всё в продакшне на [passportturisto.com](https://passportturisto.com/).

### Зачем

Выборг — туристический город с богатой историей, которая обычно невидима для приезжающих на день. Заказчик (локальный туроператор) хотел дать туристам что-то более запоминающееся чем печатная карта — гид-самотур с миссиями, материальный артефакт (цифровой паспорт) и мягкая монетизация. Онлайн-касса, QR-сканы на месте и статьи после миссий связывают физический город с приложением.

### Что сделал

- **Движок квестов** — миссии с разными типами шагов: **QR-сканы**, **квизы**, **загадки**, **фото-споты**, **коды статей**; пер-юзер трекинг прохождения шагов
- **Интерактивная карта** — точки достопримечательностей + посещённые
- **Статьи** — открываются по мере прохождения миссий
- **Авторизация** — PHP-сессии + **HMAC-токены с окном 10 минут** для API; роли через `users.role`
- **Кассирская система** — админы генерят коды, кассиры выдают на месте; полный audit log выдачи
- **Админ-панель** — генерация кодов, разделы поддержки, реквесты, редактирование миссий и контента
- **Модуль поддержки** — секции + тикеты внутри приложения
- **Auto-миграции** — таблицы и недостающие колонки определяются через `information_schema` и добавляются автоматически; миграционных файлов нет, схема эволюционирует через код (осознанный трейд-офф для соло-продакта с одной средой)
- **YooKassa-интеграция** — флоу покупки паспорта (фронт + бэк)
- **Русский UX** — пергаментная историческая тема: сериф-шрифты (Cinzel, IM Fell English, Caveat), коричневая/золотая палитра

### Результат

- **Продакшн:** [passportturisto.com](https://passportturisto.com/)
- Соло: бэк, фронт, админка/касса, деплой, платежи
- **71 standalone PHP-эндпоинт**
- В активном использовании
- Парный лендинг: [passporttraveling.ru](https://passporttraveling.ru/) ([case](https://github.com/santicc712/case-vyb-landing))

### Стек

- **Backend** — PHP (процедурный, без фреймворка), MySQL/MariaDB (utf8mb4)
- **Frontend** — vanilla HTML/CSS/JS, без билд-тулов
- **Server** — Apache + `.htaccess` кеширование
- **Auth** — PHP-сессии, HMAC-токены (окно 10 мин), хардкод-guard для ops
- **Payments** — YooKassa
- **Deploy** — прямой sync файлов на reg.ru

### Почему без фреймворка

Изначальный бриф — однократная поставка с ограниченным бюджетом. Vanilla PHP + Apache + flat `.htaccess` дали инфру, которую хостинг заказчика (reg.ru) поддерживает нативно, без opcache / билда / деплой-инфры. Auto-миграции — самый рисковый трейд-офф: усложняют рассуждения о схеме, но убирают целый класс "забыл прогнать миграции" инцидентов.

### Что вынес

- **Auto-миграции — реальный трейд-офф, не магия** — убирают деплой-шаг но переносят стоимость в рассуждение о state. Окупаются на соло-продакте с одной средой; для команды — антипаттерн
- **HMAC + короткие окна побеждают наивные session-only API** — даже для маленького продукта подпись API-каллов с ротируемыми токенами дёшево ограничивает replay-риск
- **Apple-style админка на vanilla-стеке** — построить админ/кассу на чистом HTML/JS заставило чисто разделить API-surface и UI, что упростило рассуждение об авторизации
- **Геймификации нужен контент-пайплайн** — половина инженерных усилий на квест-платформе — это сделать *редактирование* миссий и статей безболезненным. Админка — это продукт
- **Не борись с хостингом** — `.htaccess` на reg.ru — это tier-zero среда. Выбор PHP + flat-файлов разблокировал стандартные деплой-флоу, которые заказчик уже оплачивает

### Доступ к коду

Исходники в приватном репо. Готов дать read-доступ командам найма — пингуй в **[Telegram @santicc712](https://t.me/santicc712)**.

</details>
