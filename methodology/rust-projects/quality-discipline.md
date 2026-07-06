# Quality Discipline

Дисципліна якості, спільна для **всіх** Rust-проєктів команди — від CLI до
Tauri-бекенда. Процесна обвʼязка для CLI (smoke → `## Result`, «one task =
one commit», секція `## Surface`) описана в
[`../cli-tools/quality-gates.md`](../cli-tools/quality-gates.md) — тут
загальний рівень: залізне правило, типи тестів, фікстури, CI.

## The iron rule — before EVERY commit

Три команди перед **кожним** комітом. Без винятків, без «це ж тривіальна
зміна», без «полагоджу наступним комітом»:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all
```

| Команда | Що гарантує |
|---|---|
| `fmt --all -- --check` | канонічне форматування; нуль diff-шуму в ревʼю. Правка — `cargo fmt --all` і перезапуск |
| `clippy --all-targets --all-features -- -D warnings` | warnings = errors; ловить `unwrap()` поза тестами, зайві клони, недоідіоматичний код. `--all-targets` важливо: тести і приклади теж під лінтом |
| `test --all` | зелені unit + integration по всьому workspace; червоний тест = стоп |

Доповнення до правила:

- **Rust-робота завжди ships with tests.** Зміна поведінки без тесту — не
  завершена задача. Виняток лише для суто механічних правок (rename,
  форматування), і він називається явно в описі коміту/задачі.
- `#[allow(...)]` — тільки точково, на конкретний item, з коментарем-причиною.
  Глобальні `allow` у `lib.rs` — заборонені: це вимикання лінтера, а не
  робота з ним.
- У workspace всі три команди ганяються з кореня — `--all` /
  `--all-targets` покривають усі member-и, включно з Tauri-частиною.
- Перед **релізом** додається четвертий gate: `cargo build --release` —
  release-профіль (lto, codegen-units) інколи виявляє те, чого debug не
  бачить, і гарантує, що артефакт реально збирається
  (див. [`release-distribution.md`](release-distribution.md)).

Чому це закон, а не рекомендація: ці перевірки коштують секунди локально і
години — коли зламаний main знаходять колеги чи CI. Для AI-генерованого коду
компілятор + clippy — це безкоштовний перший рецензент, який ловить
галюцинації типів і API до того, як їх побачить людина.

## cargo deny — licenses and advisories

Для проєктів, що їдуть назовні (open-source реліз, дистрибуція бінарників),
до воріт додається [`cargo-deny`](https://github.com/EmbarkStudios/cargo-deny):

```bash
cargo install cargo-deny      # одноразово
cargo deny init               # створює deny.toml
cargo deny check              # advisories + licenses + bans + sources
```

- **advisories** — відомі вразливості залежностей (RustSec);
- **licenses** — allowlist ліцензій (MIT/Apache-2.0/BSD...); транзитивна
  GPL-залежність у пропрієтарному бінарнику — юридична проблема, яку
  дешевше зловити в CI, ніж після релізу;
- **bans** — дублікати версій, явно заборонені crates.

Для суто внутрішніх інструментів `cargo deny check advisories` достатньо
ганяти періодично (щотижневий CI-cron), не на кожен коміт.

## Test taxonomy

```
src/
├── api/issues.rs        # … + #[cfg(test)] mod tests у тому ж файлі  ← unit
└── config.rs            # … + #[cfg(test)] mod tests                 ← unit
tests/
├── auth_login.rs        # інтеграційний: бінарник/lib + wiremock
├── list_output.rs       # інтеграційний: формати виводу
└── help_snapshot.rs     # insta-snapshot --help
```

- **Unit-тести — поряд з кодом** (`#[cfg(test)] mod tests` у тому ж файлі):
  бачать приватні функції, рефакторяться разом з кодом, не відриваються
  від нього.
- **Інтеграційні — у `tests/`**: один файл на сценарій/команду, лінкуються
  з lib (тому й потрібен `lib.rs` навіть в одному crate — див.
  [`project-structure.md`](project-structure.md)).
- **`wiremock` для HTTP**: тести ніколи не ходять у реальний API. Mock-сервер
  піднімається в тесті, відповіді — анонімні фікстури; перевіряється і
  запит (шлях, заголовки, тіло), і обробка відповіді, включно з помилками
  (401, 404, 5xx, обірване зʼєднання).
- **`insta` для snapshot-тестів**: `--help` кожної команди, табличний вивід,
  JSON-структури. Snapshot фіксує контракт назавжди: зміна виводу — це
  усвідомлене `cargo insta review`, а не тиха регресія. Snapshots
  (`tests/snapshots/`) комітяться.
- **`tempfile` для файлової системи**: тести, що пишуть конфіги/кеші,
  працюють у тимчасовій директорії і не торкаються `$HOME` розробника.
  Тест, що залежить від реального `~/.config`, — flaky за визначенням.
- **`assert_cmd` для бінарника** (CLI-проєкти): запуск зібраного бінарника
  end-to-end, перевірка stdout/stderr/exit code.

## Anonymous fixtures

Усі тестові дані — вигадані й узагальнені:

- імена/логіни — `alice`, `bob`, `test-user`; організації — `example-org`;
  домени — `example.com` / `git.example.test`;
- токени і секрети — явні плейсхолдери (`token-for-tests-only`), які не
  пройшли б справжню автентифікацію;
- **ніколи** не вставляти у фікстуру реальну відповідь продакшн-API
  «як є» — у ній реальні імена, email-и, внутрішні URL. Відповідь
  переписується на анонімний еквівалент з тією ж структурою.

Правило перевіряється на ревʼю: `grep` по diff на реальні домени/імена —
частина чекліста коміту.

## CI workflow skeleton

CI **повторює** локальні ворота, не додає нових: розбіжність локального і
CI-пайплайна — баг процесу. Скелет `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

env:
  CARGO_TERM_COLOR: always

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Toolchain version
        run: cargo --version --verbose

      - name: Format check
        run: cargo fmt --all -- --check

      - name: Clippy
        run: cargo clippy --all-targets --all-features -- -D warnings

      - name: Build
        run: cargo build --verbose

      - name: Tests
        run: cargo test --all --verbose

      # Smoke: release-бінарник реально запускається
      - name: Smoke
        run: cargo run --release --quiet -- --version
```

Нотатки:

- порядок навмисний — дешеві перевірки (fmt) падають першими;
- крок `Smoke` — мінімальна перевірка, що release-бінарник стартує
  (`--version`); для бібліотек крок опускається;
- кеш (`Swatinem/rust-cache`) додається, коли збірка стає довгою, — не
  передчасно;
- `cargo deny check` — окремим джобом або щотижневим `schedule:`-cron,
  щоб новий advisory не блокував непричетний PR несподівано.

## Commit checklist (general Rust)

```
[ ] cargo fmt --all -- --check                                  — чисто
[ ] cargo clippy --all-targets --all-features -- -D warnings    — чисто
[ ] cargo test --all                                            — зелено
[ ] зміна поведінки → тест на неї входить у цей самий коміт
[ ] у фікстурах/snapshot-ах немає реальних імен, доменів, секретів
[ ] перед релізом: cargo build --release + cargo deny check
```
