# Starter Template: Report Portal

Скелет гіпотетичного проєкту «портал звітів» — внутрішній портал, де
авторизовані користувачі переглядають, фільтрують і створюють звіти.
Патерн — **progressive decoupling** (React-бандл усередині Drupal-модуля),
з опційним каталогом `frontend/` для повного decoupled, якщо проєкт
виросте (див. [README.md](README.md)).

---

## Directory Tree

```
report-portal/
├── backend/                                  # корінь Drupal-проєкту (composer)
│   ├── composer.json
│   ├── composer.lock                         # ніколи не правити руками
│   ├── .ddev/
│   │   └── config.yaml                       # ddev: php, db, назва проєкту
│   ├── config/                               # експортована конфігурація (cex)
│   │   └── sync/
│   │       ├── node.type.report.yml
│   │       ├── field.field.node.report.*.yml
│   │       ├── jsonapi_extras.jsonapi_resource_config.*.yml
│   │       └── user.role.*.yml
│   └── web/
│       └── modules/custom/report_portal/     # кастомний модуль = дім застосунку
│           ├── report_portal.info.yml
│           ├── report_portal.module
│           ├── report_portal.routing.yml
│           ├── report_portal.permissions.yml
│           ├── report_portal.libraries.yml
│           ├── drush.services.yml
│           ├── src/
│           │   ├── Controller/
│           │   │   └── PortalController.php
│           │   ├── Access/
│           │   │   └── PortalAccessCheck.php
│           │   └── Drush/Commands/
│           │       └── ReportPortalCommands.php
│           ├── templates/
│           │   └── report-portal-app.html.twig
│           ├── js/                           # ЗІБРАНИЙ бандл (артефакт, комітиться)
│           │   └── app.js
│           ├── css/
│           │   ├── app.css
│           │   ├── app-reset.css
│           │   └── page-clean.css
│           └── app/                          # СИРЦІ React (збираються у ../js, ../css)
│               ├── package.json
│               ├── tsconfig.json             # strict: true
│               ├── tailwind.config.ts
│               ├── vite.config.ts            # dev-режим: proxy /api → ddev
│               ├── vite.config.drupal.ts     # build: iife, один файл, outDir ../js
│               └── src/
│                   ├── main.tsx              # entry для vite dev / SPA
│                   ├── main-drupal.tsx       # entry для Drupal: drupalSettings + #app-root
│                   ├── App.tsx
│                   ├── api/
│                   │   ├── client.ts         # fetch-обгортка над /api
│                   │   └── types.ts          # TS-типи = JSON:API контракт
│                   ├── components/
│                   │   ├── ReportList.tsx
│                   │   ├── ReportFilters.tsx
│                   │   └── ReportDetail.tsx
│                   └── styles/
│                       └── index.css         # tailwind layers
│
├── frontend/                                 # ОПЦІЙНО: повний decoupled SPA
│   └── ...                                   # окремий Vite-проєкт, споживає той самий /api
│
└── docs/
    ├── api-contract.md                       # письмовий контракт: ресурси, поля, фільтри
    └── smoke-test.md                         # checklist smoke-тесту (10–15 рядків)
```

### File Purposes

| Файл | Призначення |
|---|---|
| `report_portal.routing.yml` | маршрут `/reports` → `PortalController::page()` |
| `PortalController.php` | render array: twig-шаблон + library + `drupalSettings` (apiBase, userId) |
| `report-portal-app.html.twig` | `<div id="app-root"></div>` — точка монтування React |
| `report_portal.libraries.yml` | бібліотека `app`: `js/app.js` + css, `version: -1` |
| `report_portal.permissions.yml` | право `access report portal` |
| `PortalAccessCheck.php` | доступ до маршруту за правом/роллю |
| `drush.services.yml` + `ReportPortalCommands.php` | службові Drush-команди (напр. генерація демо-звітів) |
| `app/src/api/types.ts` | TS-типи відповідей `/api` — компілятор стереже контракт |
| `vite.config.drupal.ts` | iife-збірка одним файлом у `../js` (див. [jsonapi-react.md](jsonapi-react.md)) |
| `config/sync/jsonapi_extras.*.yml` | алиаси `/api`, `reports`, людські імена полів |
| `docs/api-contract.md` | перше читання для нового розробника/агента |
| `docs/smoke-test.md` | сценарій із [verification.md](verification.md) |

---

## First Queue: W0-foundation

Перша хвиля робіт — фундамент. Кожна фаза має чіткий критерій «зроблено»
і перевіряється перед переходом до наступної.

### P0-ddev-install

Підняти середовище з нуля.

- ddev-конфіг, `ddev start`, встановлення Drupal 11 через composer.
- Увімкнути базові модулі: `jsonapi`, `jsonapi_extras`.
- `ddev drush uli` працює, сайт відкривається.
- **Done:** свіжий clone + `ddev start` + `ddev composer install` +
  `ddev drush si` дає робочий сайт за одну інструкцію з README.

### P1-content-model

Модель контенту «звіт».

- Тип контенту `report`: title, body, дата звіту, категорія (taxonomy),
  статус, автор.
- Ролі та права: хто бачить, хто створює.
- `ddev drush cex -y`, конфіг у `config/sync/`.
- **Done:** звіт створюється в UI; `git diff config/` показує тільки
  очікувані файли; на чистій базі `cim` відтворює модель.

### P2-jsonapi-contract

Стабільний API-контракт.

- JSON:API Extras: шлях `/api`, ресурс `reports`, поля без префіксів
  `field_`.
- Перевірені запити зі sparse fieldsets та `include=`
  (див. [jsonapi-react.md](jsonapi-react.md)).
- `docs/api-contract.md` написано; конфіг експортовано.
- **Done:** `curl https://<site>/api/reports?fields[reports]=title,created`
  повертає рівно те, що описано в контракті.

### P3-react-shell

Каркас React усередині модуля.

- Модуль `report_portal`: маршрут `/reports`, twig із `#app-root`,
  libraries, permissions.
- Vite: `vite.config.ts` (dev + proxy) і `vite.config.drupal.ts`
  (iife → `js/app.js`); `app-reset.css`.
- `App.tsx` тягне список звітів з `/api/reports` і рендерить його.
- **Done:** pre-flight з [verification.md](verification.md) проходить:
  `npm run build:drupal` → `ddev drush cr` → сторінка `/reports` показує
  реальні дані, консоль чиста, скріншоти 1440/390 прикладені.

Після W0 проєкт має повний вертикальний зріз: середовище → дані → API →
UI. Наступні хвилі (W1+) додають функціональність уже на перевіреному
фундаменті.

---

## Typical Working Day

```
Ранок
  ddev start
  git pull → якщо змінився config/: ddev composer install && ddev drush cim -y && ddev drush cr
  Людина запускає: npm run dev (vite dev із proxy на ddev — гаряче перезавантаження)

День
  Розробка компонентів проти живого /api через proxy.
  Зміни в адмін-UI Drupal → одразу ddev drush cex -y.

Перед перевіркою в Drupal
  npm run build:drupal        # iife-бандл → js/app.js, css/
  ddev drush cr               # Drupal підхоплює свіжий бандл (version: -1)
  Ручна перевірка /reports + скріншоти 1440/390

Кінець дня / завершення задачі
  git diff config/            # переглянути експортований конфіг
  Коміт АТОМАРНО: js/ + css/ + config/ + PHP/Twig разом —
    checkout будь-якого коміту = робочий стан
  PR із результатами pre-flight і скріншотами (verification.md checklist)
```

---

## See Also

- [README.md](README.md) — вибір патерну інтеграції
- [drupal-conventions.md](drupal-conventions.md) — ddev, config workflow, структура модуля
- [jsonapi-react.md](jsonapi-react.md) — деталі Vite-конфігів і API-контракту
- [verification.md](verification.md) — checklist перед merge
