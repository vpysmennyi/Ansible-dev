# Project Structure

Як організовано Rust-проєкт: коли один crate, коли workspace, як тримати
`Cargo.toml` у дисципліні і де проходить межа між `thiserror` та `anyhow`.
CLI-специфічне розкладання `src/` (cli.rs, commands/, output/) — у
[`../cli-tools/project-layout.md`](../cli-tools/project-layout.md); тут —
рівень вище.

## Single binary crate vs workspace

**Дефолт — один бінарний crate.** Обидва зрілі внутрішні CLI (git-сервісний
і календарний) живуть як один crate з `[[bin]]` і модульним `src/` — цього
вистачає до тисяч рядків. Не створюй workspace «на виріст».

**Workspace — коли зʼявляється другий споживач коду.** Реальний тригер з
практики: CLI обріс desktop-компаньйоном на Tauri — і став workspace:

```toml
# Cargo.toml у корені
[workspace]
resolver = "2"
members = [
    "tool-cli",                 # бінарник
    "tool-desktop/src-tauri",   # Tauri 2 member
]

[workspace.package]
version = "0.0.1"
edition = "2021"
license = "LicenseRef-Proprietary"
repository = "git@github.com:example-org/tool.git"
rust-version = "1.82"

[profile.release]               # профілі — ТІЛЬКИ в корені workspace
strip = true
lto = "thin"
codegen-units = 1
```

Правила workspace:

- `[workspace.package]` тримає спільні поля; member-и успадковують через
  `version.workspace = true`, `edition.workspace = true` тощо — одна точка
  правки версії та MSRV.
- `[profile.*]` діє лише з кореня workspace; у member-ах Cargo його ігнорує.
- Типовий поділ на три member-и, коли логіки стає багато:
  **core lib** (доменна логіка, API-клієнт, без I/O в термінал) →
  **cli** (бінарник: clap + вивід) → **tauri member** (desktop-обгортка).
  Поки core потрібен лише CLI — достатньо пари `lib.rs`/`main.rs` в одному
  crate (нижче), виносити в окремий crate — коли core читає другий бінарник.
- `rust-version` (MSRV) фіксується явно — CI і колеги не вгадують.

## lib.rs vs main.rs

Навіть в одному crate бінарник розщеплюється на бібліотеку + тонкий entry:

```
src/
├── lib.rs      # pub mod api; pub mod config; pub mod commands; ...
└── main.rs     # ~10 рядків: tokio main → clap parse → dispatch → exit code
```

Навіщо:

- **інтеграційні тести** в `tests/` лінкуються з lib і можуть викликати
  модулі напряму, а не лише ганяти бінарник;
- `main.rs`, що «розповзся» логікою, — симптом: логіка не має дому в модулях;
- майбутній перехід до workspace (core lib окремим crate) стає механічним.

У реальному проєкті `main.rs` — 5–10 рядків, `lib.rs` — лише реекспорти
модулів. Це не церемонія, а готовність до тестування з першого дня.

## Cargo.toml discipline

```toml
[package]
name = "tool-cli"
version = "1.0.0"
edition = "2024"
publish = false                       # внутрішній інструмент не їде на crates.io випадково
license-file = "LICENSE"
description = "One-line: що робить і для кого."
repository = "https://github.com/example-org/tool-cli"

[dependencies]
anyhow = "1"
clap = { version = "4", features = ["derive"] }
reqwest = { version = "0.12", default-features = false, features = ["json", "rustls-tls"] }
serde = { version = "1", features = ["derive"] }
thiserror = "2"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }

[dev-dependencies]
assert_cmd = "2"
insta = "1"
tempfile = "3"
wiremock = "0.6"
```

Правила:

- **Версії — major-only** (`"1"`, `"4"`, `"0.12"`): Cargo сам тримає
  semver-сумісний діапазон, `Cargo.lock` фіксує точну збірку. Точкове
  пінення (`"1.0.97"`) — лише коли є конкретна причина, і вона записана.
- **Features — мінімальні і явні.** `default-features = false` там, де
  дефолт тягне зайве (класика — reqwest: `rustls-tls` замість системного
  OpenSSL, бінарник лишається самодостатнім). `tokio` — перелічені фічі,
  не `"full"`, якщо проєкт не використовує все.
- **`[dev-dependencies]` — окремо і тільки для тестів**: wiremock, insta,
  tempfile, assert_cmd не потрапляють у release-бінарник.
- **Нова залежність = усвідомлене рішення**: додається окремою задачею в
  queue з одним рядком обґрунтування, не «приїхала разом із фічею».
- `Cargo.lock` **комітиться** для бінарників і workspace-ів з бінарниками —
  відтворювана збірка важливіша за «свіжість» залежностей.

## Error handling — two levels

Залізна межа, однакова в усіх проєктах:

- **`thiserror` — у бібліотечних модулях** (`api/`, `config`, доменна
  логіка): enum з конкретними варіантами (мережа, 401/403, 404, парсинг).
  Той, хто викликає, може **матчитись** на варіант і реагувати по-різному.
- **`anyhow` — на оркестраційному рівні** (`main.rs`, `commands/`):
  помилки лише прокидаються вгору з контекстом (`.context("loading profile")`)
  і перетворюються на людську діагностику + exit code.

```rust
// бібліотечний шар: типізовано
#[derive(Debug, thiserror::Error)]
pub enum ApiError {
    #[error("network error: {0}")]
    Network(#[from] reqwest::Error),
    #[error("authentication failed (HTTP {0})")]
    Auth(u16),
    #[error("resource not found: {0}")]
    NotFound(String),
}

// оркестрація: контекст і прокидання
pub async fn run(args: Args) -> anyhow::Result<()> {
    let cfg = config::load().context("loading config")?;
    // ...
}
```

Анти-патерни: `anyhow` всередині `api/` (споживач втрачає змогу матчитись);
`unwrap()`/`expect()` поза тестами (clippy з `-D warnings` це ловить);
власний error-enum на «все підряд» з єдиним варіантом `Other(String)`.

## Modularity

- **Модуль = відповідальність, файл на ресурс/команду.** Коли система росте,
  ростуть нові файли, а не один god-file (приклад з практики: `api/issues.rs`,
  `api/repos.rs`, `api/releases.rs` — кожен ресурс окремо).
- **Шари не перестрибують**: команда не ходить у мережу повз API-шар,
  API-шар не друкує в термінал. Порушення шару — це майбутній тест, який
  неможливо написати.
- **Unit-тести живуть поряд з кодом** (`#[cfg(test)] mod tests` у тому ж
  файлі) — деталі в [`quality-discipline.md`](quality-discipline.md).
