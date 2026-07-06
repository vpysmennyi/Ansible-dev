# Project Layout

Канонічна структура Rust CLI-проєкту. Перевірена на кількох внутрішніх інструментах (CLI для self-hosted git-сервісу, календарний CLI, клієнти внутрішніх API). Мета — щоб будь-який розробник або агент, відкривши новий проєкт, одразу знав, де що лежить.

## Directory tree

```
<cli-name>/
├── Cargo.toml
├── README.md                      # встановлення, quick start, приклади команд
├── docs/
│   └── architecture.md            # рішення, що пережили код: чому так, а не інакше
├── .github/
│   └── workflows/
│       └── ci.yml                 # fmt + clippy + test + release build
├── src/
│   ├── main.rs                    # entry: tokio main → clap parse → dispatch
│   ├── cli.rs                     # #[derive(Parser)] дерево команд, БЕЗ I/O
│   ├── config.rs                  # load/save atomic, TOML; права 0600
│   ├── api/
│   │   ├── mod.rs                 # реекспорти
│   │   ├── client.rs              # reqwest-клієнт: base_url, auth, retry
│   │   ├── error.rs               # thiserror enum помилок API
│   │   ├── types.rs               # спільні DTO (serde)
│   │   └── <resource>.rs          # модуль на ресурс: issues.rs, repos.rs, ...
│   ├── commands/
│   │   ├── mod.rs                 # dispatch: enum команд → виконавці
│   │   └── <cmd>.rs               # оркестрація: parse → api → output
│   └── output/
│       ├── mod.rs                 # Formatter trait + вибір формату
│       ├── table.rs               # людський вивід (tabled)
│       └── json.rs                # машинний вивід
└── tests/
    ├── fixtures.rs                # анонімні дані: alice, bob, acme-org
    └── integration/               # wiremock + assert_cmd: бінарник проти фейкового API
```

## Module roles

### `src/main.rs` — entry point

Мінімальний, ~10–20 рядків. Робить рівно три речі: піднімає tokio-рантайм, парсить аргументи через clap, диспатчить у `commands::`. Жодної бізнес-логіки — `main.rs`, який «розповзся», означає, що шар `commands/` не виконує свою роль.

### `src/cli.rs` — command tree, no I/O

Усе дерево команд як `#[derive(Parser)]` / `#[derive(Subcommand)]` структури. **Жодного I/O**: ні мережі, ні файлів, ні друку. Це чисте описання синтаксису — завдяки цьому:

- `--help` генерується автоматично і тестується snapshot-тестом (insta);
- секцію `## Surface` задачі (див. [quality-gates.md](quality-gates.md)) можна перенести в код 1:1;
- дерево команд читається як специфікація без занурення в реалізацію.

### `src/config.rs` — configuration

Завантаження/збереження конфігурації: TOML у `~/.<cli>/config.toml`, профілі в `~/.<cli>/profiles/<name>/`. Два жорсткі правила: **атомарний запис** (`.tmp` + `rename`) і **права 0600** на файли з секретами. Деталі резолюції — у [conventions.md](conventions.md).

### `src/api/` — HTTP layer

- `client.rs` — один сконфігурований `reqwest::Client`: base URL, заголовки автентифікації, таймаути, (за потреби) retry. Команди ніколи не створюють `reqwest::Client` самі.
- `error.rs` — `thiserror` enum: окремі варіанти для мережевої помилки, 401/403, 404, помилки десеріалізації. Команди матчаться на варіанти і дають людську діагностику.
- `types.rs` — спільні DTO з `serde::{Serialize, Deserialize}`. DTO віддзеркалюють API, а не внутрішні структури CLI.
- `<resource>.rs` — **модуль на ресурс**: усі виклики до `/issues` живуть в `issues.rs`. Коли API росте, ростуть файли-ресурси, а не один god-file.

### `src/commands/` — orchestration

Один файл на команду (або групу підкоманд). Шаблон кожної команди незмінний: **parse → api → output** — взяти розпарсені аргументи, викликати методи `api/`, віддати результат у `output/`. Команда не форматує текст сама і не ходить у мережу напряму.

### `src/output/` — formatting

- `mod.rs` — `Formatter` trait + функція вибору формату (TTY-детекція: термінал → таблиця, pipe → JSON; явний `--format` перекриває).
- `table.rs` — людський вивід через `tabled`.
- `json.rs` — стабільний машинний вивід (`serde_json`), контракт для скриптів і агентів.

Окремий шар виводу гарантує: додавання нового формату (tsv, csv) не торкається команд.

### `tests/` — integration tests

- `integration/` — `assert_cmd` запускає реальний бінарник, `wiremock` грає роль API. Перевіряється весь шлях: аргументи → HTTP → вивід → exit code.
- `fixtures.rs` — **тільки анонімні дані**: `alice@example.com`, `bob`, `acme-org`, `https://git.example.com`. Реальні логіни, домени, токени у фікстурах заборонені (див. [conventions.md](conventions.md)).

### `docs/architecture.md`

Рішення, які не видно з коду: чому такий формат профілів, чому retry саме такий, які обмеження API обходимо. Пишеться, коли рішення приймається, а не «потім».

### `.github/workflows/ci.yml`

CI повторює локальний pre-flight ([quality-gates.md](quality-gates.md)): fmt-check, clippy `-D warnings`, тести, release-збірка. Те, що не пройшло локально, не пройде і в CI — без сюрпризів.

## Cargo.toml — core dependencies

```toml
[package]
name = "<cli-name>"
version = "0.1.0"
edition = "2021"

[dependencies]
anyhow = "1"                                                    # помилки верхнього рівня (main, commands)
clap = { version = "4", features = ["derive"] }                 # дерево команд
reqwest = { version = "0.12", default-features = false, features = ["json", "rustls-tls"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
thiserror = "2"                                                 # типізовані помилки шару api/
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
dirs = "5"                                                      # ~/.<cli>/ кросплатформно
tabled = "0.17"                                                 # табличний вивід
toml = "0.8"                                                    # config.toml
tracing = "0.1"                                                 # діагностика (--verbose)
tracing-subscriber = { version = "0.3", features = ["env-filter"] }

[dev-dependencies]
wiremock = "0.6"      # фейковий HTTP API
insta = "1"           # snapshot-тести (--help, вивід)
tempfile = "3"        # ізольований HOME/конфіг у тестах
assert_cmd = "2"      # запуск бінарника в тестах
```

Зауваження:

- `reqwest` з `rustls-tls` і `default-features = false` — без залежності від системного OpenSSL, бінарник лишається самодостатнім.
- `thiserror` — для бібліотечного шару (`api/`), `anyhow` — для верхнього рівня (`commands/`, `main`). Не навпаки.
- Нові залежності додаються через задачу в queue з обґрунтуванням, не «між іншим».
