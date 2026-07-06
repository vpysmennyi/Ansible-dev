# Quality Gates

Ворота якості, через які проходить кожна зміна в CLI-проєкті. Вони однакові локально і в CI — те, що не пройшло на машині розробника чи агента, не має шансів пройти ревʼю.

## Pre-flight before every commit

Перед **кожним** комітом — без винятків, без «це ж однорядкова зміна»:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all
cargo build --release
```

| Gate | What it catches | Policy |
|---|---|---|
| `fmt --check` | відхилення від канонічного форматування | нуль diff-шуму в ревʼю; правка — `cargo fmt --all` |
| `clippy -D warnings` | підозрілі патерни, зайві клони, недоідіоматичний код | warnings = errors; `#[allow]` лише точково і з коментарем-причиною |
| `test --all` | регресії unit- та інтеграційних тестів | червоний тест — стоп; не комітити «полагоджу наступним» |
| `build --release` | помилки, видимі лише в release-профілі; гарантія, що артефакт збирається | бінарник з цього кроку використовується для smoke |

Той самий список — у `.github/workflows/ci.yml`. CI не «додає» перевірок, він повторює локальні: розбіжність локального та CI-пайплайна — баг процесу.

## Manual smoke → `## Result`

Автотести ходять у wiremock; перед комітом потрібен **ручний smoke проти реальної системи** (тестовий сервер/стенд):

1. зібраним release-бінарником виконати команду, якої стосується зміна;
2. скопіювати **реальний вивід** (із замаскованими секретами) у секцію `## Result` відповідної задачі в queue.

```markdown
## Result
- All 4 pre-flight gates pass (fmt, clippy, test 17/17, release build)
- Smoke against staging registry:
  $ incident-cli list --format json | head -3
  [{"id":"INC-101","title":"VPN tunnel flapping","severity":"high",...
- Exit code 0; TTY-режим показує таблицю — перевірено вручну
```

Правило ґрунтовності: твердження «працює» без вставленого виводу команди не приймається. Якщо smoke не виконувався (немає доступу до стенду) — у `## Result` так і пишеться: «smoke skipped: no staging access», це видима прогалина, а не замовчана.

## One task = one commit

- Кожна задача queue (`P0-skeleton`, `P1-config`, ...) завершується **рівно одним комітом**, повідомлення якого посилається на задачу.
- Проміжні WIP-коміти сквошуються локально **до** пушу (історія main лишається «одна задача — один коміт»; переписування вже запушеного — заборонене).
- Помітили сусідній баг під час роботи? Не виправляти «заодно» — завести нову задачу в queue. Коміт, що змішує дві задачі, не проходить ревʼю.

Навіщо: атомарні коміти = тривіальний bisect, читабельний журнал, і queue стає точним дзеркалом git-історії.

## `## Surface` — command syntax before code

Кожна задача, що додає або змінює команду CLI, **до написання коду** містить секцію `## Surface` — специфікацію синтаксису:

```markdown
## Surface
incident-cli list [--status open|closed|all] [--format table|json|tsv|csv] [--limit N]
incident-cli add --title <text> [--severity low|medium|high] [--assignee <user>]

Defaults: --status open, --limit 30, format = TTY-autodetect
Exit codes: 0 ok, 2 invalid args, 3 API error
JSON fields (list): id, title, severity, status, created_at
```

Правила:

- `## Surface` пишеться і **погоджується на ревʼю задачі до імплементації** — синтаксис команди є API-контрактом для скриптів та агентів, його дорожче міняти, ніж код.
- Імплементація в `src/cli.rs` має відповідати `## Surface` 1:1; snapshot-тест `--help` (insta) фіксує відповідність назавжди.
- Розбіжність, виявлена під час роботи (API не вміє фільтр, флаг конфліктує) → спочатку оновити `## Surface` у задачі, потім код. Спека ніколи не «наздоганяє» код постфактум мовчки.

## Commit checklist (summary)

```
[ ] cargo fmt --all -- --check            — чисто
[ ] cargo clippy ... -- -D warnings       — чисто
[ ] cargo test --all                      — зелено
[ ] cargo build --release                 — збирається
[ ] ручний smoke виконано, вивід у ## Result задачі
[ ] коміт відповідає рівно одній задачі queue
[ ] для нових/змінених команд: ## Surface погоджено, --help snapshot оновлено свідомо
[ ] у diff немає секретів, реальних імен/доменів у фікстурах
```
