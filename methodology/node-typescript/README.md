# Node/TypeScript Methodology

Методика для проєктів на Node.js + TypeScript у звʼязці з queue-driven процесом.
Розділ самодостатній і де-брендований: усі приклади узагальнені («конвертер
JSON-формату у виробничий артефакт», «нода для платформи автоматизації»,
«бібліотека визначень пристроїв»).

## Where Node/TS fits

Rust лишається рекомендацією для standalone CLI (див. [`cli-tools/`](../cli-tools/)),
але є чотири класи задач, де Node/TS — природний вибір, бо **екосистема хоста вже JS**:

1. **Фронтенд-тулчейни.** Збірка, прев'ю, дев-сервери (Vite, tsup, bundlers) —
   усе живе в npm; виносити це в іншу мову означає тягнути два рантайми.
2. **Конвертери / генератори.** Бібліотеки виду «JSON-опис → SVG / виробничий
   файл / 3D-модель»: чисті функції над структурами даних, публікуються в npm,
   споживаються і фронтендом, і CLI. Перевірена форма: вузький вхідний контракт
   (один формат JSON), вузький вихід, нуль I/O всередині ядра.
3. **Інтеграційні ноди / плагіни.** Розширення для хост-платформ
   (Node-RED-стиль, плагіни до редакторів, конвертери для хабів автоматизації):
   хост — JS, тому плагін — JS/TS без варіантів.
   Патерн — у [integration-nodes.md](integration-nodes.md).
4. **Бібліотеки-каталоги.** Великі репозиторії визначень (сотні пристроїв,
   конвертерів, схем): TypeScript дає типобезпеку каталогу, а npm — канал
   доставки споживачам.

Анти-приклад: внутрішній CLI, що ходить по HTTP API і не має JS-споживачів —
для нього Rust (один бінарник, без `node_modules` на цільовій машині).

## Two runtime profiles seen in practice

У реальних проєктах співіснують два профілі — обидва робочі, не змішувати в одному репо:

| | **Bun-профіль** (швидкі бібліотеки/тулчейни) | **Node+pnpm-профіль** (великі каталоги, LTS-стабільність) |
|---|---|---|
| Runtime/PM | bun (`bun.lock`) | Node LTS (`.nvmrc`) + pnpm (`pnpm-lock.yaml`) |
| Build | tsup → ESM + `--dts --sourcemap` | `tsc` з `declaration` + `declarationMap` |
| Тести | `bun test` (вбудований) | jest/vitest (`--maxWorkers` на CI) |
| Lint/format | Biome (один інструмент) | ESLint (flat config) + Prettier |
| Релізи | preview-пакети на кожен PR | release-please / changelog-автоматизація |

Вибір фіксується в queue-рішенні (DECISIONS.md) на старті проєкту і не
переглядається без причини.

## Section overview

| File | Content |
|---|---|
| [project-conventions.md](project-conventions.md) | package.json дисципліна, tsconfig strict, lint/format, тести, структура `src/`+`dist/`, npm publish, monorepo |
| [integration-nodes.md](integration-nodes.md) | Патерн «нода для хост-платформи»: контракт хоста, тонка нода + ядро-бібліотека, тестування поза хостом |

## How to use this section

- **Нова бібліотека/конвертер** — [project-conventions.md](project-conventions.md)
  зверху вниз: package.json → tsconfig → тести → publish.
- **Плагін для платформи** — [integration-nodes.md](integration-nodes.md);
  конвенції пакета — ті самі, що для бібліотеки.
- **Рев'ю чужого TS-репо** — секція «Scripts as the only interface» в
  conventions як перший чекліст: якщо `dev/build/test/lint` не працюють
  «з коробки» — це перша задача в queue.
