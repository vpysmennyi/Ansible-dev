# Project Conventions — Node/TypeScript

Наскрізні конвенції пакета. Перевірені на практиці в бібліотеках-конвертерах,
фронтенд-тулчейнах і великих каталогах визначень; узагальнені, без привʼязки
до конкретних продуктів.

## package.json discipline

`package.json` — головний контракт репозиторію. Людина і агент читають його
першим; усе, що там оголошено, має працювати.

### Lockfile — завжди в git

`bun.lock` / `pnpm-lock.yaml` / `package-lock.json` комітиться **завжди** —
і для застосунків, і для бібліотек. Без lockfile «працює в мене» не
відтворюється ні на CI, ні в агента у свіжому worktree. Один пакетний
менеджер на репо: поява другого lockfile — баг, який лагодиться в тому ж PR,
де помічений.

### engines + версія рантайму

```json
"engines": { "node": ">=20" }
```

плюс файл-пін поряд: `.nvmrc` для Node або `packageManager`-поле для pnpm.
Це знімає клас помилок «у CI інший Node» ще до першого тесту.

### Scripts as the only interface

Чотири дієслова обовʼязкові і однакові в усіх репо команди:

```json
"scripts": {
  "dev":   "...",          // живий цикл розробки (watch / dev-server)
  "build": "...",          // повна збірка dist/
  "test":  "...",          // всі тести, exit code значущий
  "lint":  "..."           // format-check + статичний аналіз, нуль warnings
}
```

Правила:

- Ніяких «магічних» команд у README, яких нема в `scripts`. CI викликає лише
  `npm run <verb>` (або `bun run`) — отже локально і на CI шлях один.
- Складні кроки — в `scripts/*.ts|sh`, а в package.json лише виклик
  (`"build": "bun run scripts/build.ts"`). package.json не перетворюється
  на shell-однорядники по 300 символів.
- `prepack`/`prepublish` = `clean && build`: пакет фізично не може поїхати
  в registry зі старим `dist/`.

## tsconfig: strict from day one

Базовий компромісів не має:

```jsonc
{
  "compilerOptions": {
    "strict": true,
    "target": "ES2022",
    "module": "ESNext",            // або commonjs для Node-host плагінів
    "moduleResolution": "bundler", // "node" для commonjs-профілю
    "verbatimModuleSyntax": true,
    "skipLibCheck": true,
    "noFallthroughCasesInSwitch": true,
    "declaration": true,           // бібліотека без .d.ts — не бібліотека
    "declarationMap": true,
    "sourceMap": true
  }
}
```

Помічений у практиці робочий компроміс: `noUnusedLocals`/`noUnusedParameters`
можуть бути off у репо з активною AI-генерацією (інакше кожен draft падає
на типі warning-а, який і так зніме lint) — але `strict: true` не вимикається
ніколи. Послаблення `strict` у легасі-репо — окрема задача queue з планом
повернення, не тихий komit.

## Lint + format

Два робочі варіанти, один на репо:

- **Biome** — formatter + linter одним інструментом, один `biome.json`.
  Менше залежностей, швидше, природний вибір для bun-профілю.
- **ESLint (flat config `eslint.config.mjs`) + Prettier** — для великих
  каталогів і репо зі сталою контриб'юторською базою; ключ — `--max-warnings=0`:
  warning дорівнює помилці, інакше їх стає 400.

Спільне: format-check і lint входять у `npm run lint`; pre-commit hook
(husky або аналог) запускає той самий скрипт — не власну копію правил.

## Tests

- Runner: `bun test` (bun-профіль) або vitest/jest (node-профіль). Vitest —
  дефолт для нових node-проєктів; jest лишається у великих легасі-каталогах.
- Структура: `tests/` дзеркалить `src/`; для каталогів визначень — тест на
  **кожен** клас визначення плюс снапшоти згенерованого виходу.
- Конвертери тестуються парами фікстур: `tests/fixtures/<case>/input.json` →
  очікуваний вихід поряд. Снапшот-тест на повний вихід + точкові asserts на
  критичні поля. Регенерація снапшотів — окремий явний крок, не side effect.
- На CI: `--maxWorkers=50%` (jest) чи аналог — тести не повинні класти runner.

## Layout: src/ in, dist/ out

```
src/ (або lib/)     # єдине джерело правди, тільки TS
tests/              # тести + fixtures
scripts/            # збірка/генерація, викликаються зі scripts package.json
dist/               # артефакт збірки — НЕ в git, у .gitignore
```

- `dist/` ніколи не комітиться: він або зібраний свіжим (`prepack`), або
  його нема. Закомічений dist — гарантований дрейф від src.
- `package.json` → `"files": ["dist"]` (плюс README/LICENSE автоматично):
  у пакет їде лише артефакт, не тести й не сирці.
- Entry points через `exports`-мапу, не лише `main`:

```json
"type": "module",
"exports": {
  ".":        { "import": "./dist/index.js", "types": "./dist/index.d.ts" },
  "./cli":    "./dist/cli.js"
}
```

## npm publish basics

- Версія росте лише через реліз-процес: або автоматизація
  (release-please-стиль: conventional commits → changelog → tag → publish),
  або ручний `npm version` + tag у одному PR. «Підняв версію в коміті між
  справ» — заборонено.
- Preview-пакети на PR (pkg-pr-new-стиль) — дешевий спосіб дати споживачу
  спробувати зміну до мержа; вмикати у бібліотеках з >1 споживачем.
- Перед publish: `npm pack --dry-run` і очима перевірити список файлів —
  раз на проєкт хтось публікує `tests/` або `.env.example` з зайвим.
- Scoped-пакети (`@org/name`) для внутрішніх бібліотек; доступ через
  registry-токен лише в CI, ніколи в локальному `.npmrc` під git.

## Monorepo (workspaces) — when actually needed

Дефолт — **полірепо**: одна бібліотека = один репозиторій зі своєю queue,
версією і релізним циклом. Це збігається з worktree-моделлю роботи агентів.

Workspaces (npm/pnpm/bun) виправдані, коли:

- 3+ пакети релізяться **завжди разом** (ядро + адаптери до нього);
- спільний тулчейн важить більше за незалежність версій;
- зміни регулярно ріжуть кілька пакетів одним PR.

Якщо завели monorepo: один lockfile у корені, `lint`/`test` у корені ганяють
усі пакети, версіонування — синхронне або через changesets-стиль інструмент.
Половинчастий monorepo (спільний код через `../../other-repo` relative import)
— найгірший з варіантів, не робити.

## Repo hygiene checklist

- [ ] lockfile у git, один пакетний менеджер
- [ ] `engines` + `.nvmrc`/`packageManager`
- [ ] `dev`/`build`/`test`/`lint` працюють зі свіжого clone
- [ ] `strict: true`, declaration files для бібліотек
- [ ] `dist/` у `.gitignore`, `files` у package.json
- [ ] `exports`-мапа, `"type": "module"` усвідомлено вибраний
- [ ] CLAUDE.md/AGENTS.md у корені: essential commands + архітектура у 1 екран
- [ ] renovate/dependabot для залежностей (каталоги пристроїв старіють швидко)
