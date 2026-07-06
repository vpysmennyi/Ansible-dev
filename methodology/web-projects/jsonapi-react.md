# JSON:API ↔ React Contract and Build Setup

Як Drupal віддає дані фронтенду і як React-застосунок збирається та вбудовується
в Drupal. Однаково застосовно до обох патернів із [README.md](README.md) —
відрізняється лише місце, де живе бандл.

---

## Frontend Stack

- **React + TypeScript у strict-режимі** (`"strict": true` у tsconfig) —
  типи на межі API ловлять розбіжності контракту ще на етапі збірки.
- **Tailwind CSS** для стилів; **shadcn/ui** за бажанням як база компонентів.
- **Vite** як збирач (dev-сервер + production-бандл).

---

## JSON:API Extras Is Mandatory

Голий JSON:API віддає внутрішні імена Drupal: шляхи `/jsonapi/node/article`,
типи `node--article`, поля `field_tags`. Ці імена — деталь реалізації бекенду,
і фронтенд не повинен від них залежати.

Модуль **JSON:API Extras** ставиться на кожному проєкті й налаштовуються алиаси:

| Що | Було (внутрішнє) | Стало (контракт) |
|---|---|---|
| Базовий шлях | `/jsonapi` | `/api` |
| Ресурс | `node--article` | `articles` |
| Поле | `field_tags` | `tags` |
| Поле | `field_published_date` | `published` |

Результат — **стабільний контракт**: фронтенд (і AI-агент, що його пише)
працює з `/api/articles?fields[articles]=title,tags`, а бекенд може
перейменовувати внутрішні поля, не ламаючи клієнтів. Алиаси — це config,
тому вони експортуються `ddev drush cex -y` і живуть у `config/` як
частина контракту.

Контракт фіксується письмово (один markdown-файл у репозиторії: список
ресурсів, полів, фільтрів) — це перше, що читає новий розробник чи агент.

---

## Query Discipline: Sparse Fieldsets and include

### Sparse fieldsets — завжди

JSON:API за замовчуванням віддає **всі** поля сутності, включно з важкими
(body, ревізії, метадані). Завжди явно перелічуйте потрібні поля:

```
GET /api/articles?fields[articles]=title,created
```

Скорочення payload — до **−90%**. Це не оптимізація «потім», а норма
з першого запиту: список зі 100 статей без sparse fieldsets легко важить
мегабайти.

### include= проти N+1

Зв'язані сутності не дотягуються окремими запитами в циклі. Один запит:

```
GET /api/articles?include=author&fields[users]=name&fields[articles]=title,author
```

— повертає статті разом з авторами в `included[]`. Правило: якщо у
React-коді з'являється `fetch` усередині `map()` — це сигнал, що потрібен
`include=`.

---

## Vite Config for Drupal Embedding

Для progressive decoupling (бандл усередині модуля) потрібен **окремий**
конфіг збірки — не чіпаючи стандартний `vite.config.ts`, який лишається
для dev-режиму та повного decoupled.

### vite.config.drupal.ts

```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  build: {
    lib: {
      entry: 'src/main-drupal.tsx',
      formats: ['iife'],          // один самодостатній файл, без import/export
      name: 'ReportPortalApp',
      fileName: () => 'app.js',
    },
    rollupOptions: {
      output: {
        // без code splitting: Drupal libraries підключають фіксований список файлів
        inlineDynamicImports: true,
        assetFileNames: 'app.[ext]',
      },
    },
    outDir: '../web/modules/custom/report_portal/js',
    emptyOutDir: true,
  },
});
```

Ключові рішення:

- **`format: 'iife'`** — браузер виконує файл без модульної системи,
  сумісно з Drupal aggregation і старими сценаріями підключення.
- **Один JS-файл, без code splitting** (`inlineDynamicImports: true`) —
  `libraries.yml` декларує статичний список файлів; динамічні чанки
  з хешованими іменами туди не вписуються.
- **Окремий entry `src/main-drupal.tsx`** — точка входу для Drupal:
  читає `drupalSettings`, монтується в `#app-root`. Звичайний
  `src/main.tsx` лишається для dev/SPA-режиму.

```tsx
// src/main-drupal.tsx
import { createRoot } from 'react-dom/client';
import App from './App';

declare const drupalSettings: {
  reportPortal: { apiBase: string; currentUserId: string };
};

const el = document.getElementById('app-root');
if (el) {
  createRoot(el).render(<App config={drupalSettings.reportPortal} />);
}
```

### Dev mode

Розробка — звичайний `vite dev` (запускає **людина**, не агент) із proxy
на ddev-сайт, щоб запити `/api/*` йшли в реальний Drupal:

```ts
// vite.config.ts (dev)
server: {
  proxy: {
    '/api': {
      target: 'https://myproject.ddev.site',
      changeOrigin: true,
      secure: false,   // самопідписаний сертифікат ddev
    },
  },
},
```

Цикл: вдень — гарячий перезавантажуваний `vite dev`; перед перевіркою
в Drupal — `npm run build:drupal` (alias на `vite build --config
vite.config.drupal.ts`) + `ddev drush cr`.

---

## libraries.yml and Cache Busting

```yaml
# report_portal.libraries.yml
app:
  version: -1            # content-based cache busting
  js:
    js/app.js: { preprocess: false, minified: true }
  css:
    theme:
      css/app.css: {}
      css/app-reset.css: {}
  dependencies:
    - core/drupalSettings
```

**`version: -1`** змушує Drupal обчислювати версію з вмісту файлів —
після кожного rebuild браузери отримують свіжий бандл без ручного
підняття номера версії (типова пастка: «я ж задеплоїв, а у користувачів
старий JS»).

---

## CSS Isolation

React-острівець живе всередині сторінки з темою Drupal — стилі теми
протікають усередину, стилі бандла назовні. Два файли вирішують це:

1. **`app-reset.css`** — скидання стилів теми всередині контейнера:

   ```css
   #app-root {
     all: initial;
     font-family: ui-sans-serif, system-ui, sans-serif;
     display: block;
   }
   #app-root * { box-sizing: border-box; }
   ```

   Tailwind-стилі застосовуються поверх чистої бази, а не поверх
   непередбачуваної теми.

2. **`page-clean.css`** — опційно, для повноекранних застосунків:
   ховає елементи теми (сайдбари, зайві обгортки) на сторінках застосунку,
   підключається окремою бібліотекою тільки на цих маршрутах.

---

## drupalSettings: PHP → React Config

Конфіг із PHP передається не «зашитими» в бандл константами, а через
`drupalSettings` у render array контролера:

```php
// src/Controller/PortalController.php
return [
  '#theme' => 'report_portal_app',
  '#attached' => [
    'library' => ['report_portal/app'],
    'drupalSettings' => [
      'reportPortal' => [
        'apiBase' => '/api',
        'currentUserId' => $this->currentUser()->id(),
      ],
    ],
  ],
];
```

```twig
{# templates/report-portal-app.html.twig #}
<div id="app-root"></div>
```

Так один і той самий бандл працює на dev/stage/prod без перезбірки,
а React отримує контекст користувача без зайвого API-запиту.

---

## See Also

- [drupal-conventions.md](drupal-conventions.md) — куди комітиться зібраний бандл
- [verification.md](verification.md) — як перевірити, що вбудовування працює
- [starter-template.md](starter-template.md) — повне дерево файлів прикладу
