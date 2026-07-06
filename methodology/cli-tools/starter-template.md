# Starter Template: Incident Registry CLI

Покрокова заготовка нового CLI за методикою розділу — на **вигаданому** прикладі: `incident-cli`, клієнт внутрішнього реєстру інцидентів (REST API на `https://api.example.com`). Приклад демонструє звʼязку двох методик: канонічний Rust-скелет ([project-layout.md](project-layout.md)) + перша queue, що ним керує.

## Step 0 — bootstrap

```bash
cargo new incident-cli && cd incident-cli
mkdir -p src/api src/commands src/output tests/integration docs .github/workflows
```

Додати залежності в `Cargo.toml` за списком із [project-layout.md](project-layout.md) (core: anyhow, clap derive, reqwest rustls, serde, serde_json, thiserror, tokio, dirs, tabled, toml, tracing; dev: wiremock, insta, tempfile, assert_cmd).

## Step 1 — `src/main.rs` (повністю)

Entry point — три дії, жодної логіки:

```rust
mod api;
mod cli;
mod commands;
mod config;
mod output;

use clap::Parser;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let args = cli::Cli::parse();
    commands::init_tracing(args.verbose);
    commands::dispatch(args).await
}
```

## Step 2 — `src/cli.rs` (дерево команд, без I/O)

Дві стартові підкоманди — `list` і `add`. Це прямий переклад секції `## Surface` із задачі P2 (нижче):

```rust
use clap::{Parser, Subcommand, ValueEnum};

#[derive(Parser)]
#[command(name = "incident-cli", version, about = "Internal incident registry client")]
pub struct Cli {
    /// Profile name (overrides active profile from config)
    #[arg(long, global = true)]
    pub profile: Option<String>,

    /// Output format (default: auto — table on TTY, json on pipe)
    #[arg(long, global = true, value_enum)]
    pub format: Option<Format>,

    /// Enable DEBUG diagnostics on stderr
    #[arg(long, global = true)]
    pub verbose: bool,

    #[command(subcommand)]
    pub command: Command,
}

#[derive(Subcommand)]
pub enum Command {
    /// List incidents
    List {
        #[arg(long, value_enum, default_value_t = Status::Open)]
        status: Status,
        #[arg(long, default_value_t = 30)]
        limit: u32,
    },
    /// Register a new incident
    Add {
        #[arg(long)]
        title: String,
        #[arg(long, value_enum, default_value_t = Severity::Medium)]
        severity: Severity,
    },
}

#[derive(Clone, Copy, ValueEnum)]
pub enum Format { Table, Json, Tsv, Csv }

#[derive(Clone, Copy, ValueEnum)]
pub enum Status { Open, Closed, All }

#[derive(Clone, Copy, ValueEnum)]
pub enum Severity { Low, Medium, High }
```

## Step 3 — `src/config.rs` (скорочено)

Резолюція flag > env > active profile > default; атомарний запис; 0600:

```rust
use serde::{Deserialize, Serialize};
use std::{fs, path::PathBuf};

#[derive(Serialize, Deserialize, Default)]
pub struct Config {
    pub active: Option<String>,        // активний профіль
    pub base_url: Option<String>,
}

pub fn config_dir() -> PathBuf {
    dirs::home_dir().expect("no home dir").join(".incident-cli")
}

pub fn resolve_profile(flag: Option<&str>) -> anyhow::Result<String> {
    if let Some(p) = flag { return Ok(p.to_string()); }                      // 1. CLI flag
    if let Ok(p) = std::env::var("INCIDENT_CLI_PROFILE") { return Ok(p); }   // 2. env
    let cfg = load()?;
    Ok(cfg.active.unwrap_or_else(|| "default".into()))                       // 3. config / 4. default
}

pub fn load() -> anyhow::Result<Config> {
    let path = config_dir().join("config.toml");
    if !path.exists() { return Ok(Config::default()); }
    Ok(toml::from_str(&fs::read_to_string(path)?)?)
}

pub fn save(cfg: &Config) -> anyhow::Result<()> {
    let dir = config_dir();
    fs::create_dir_all(&dir)?;
    let path = dir.join("config.toml");
    let tmp = dir.join("config.toml.tmp");
    fs::write(&tmp, toml::to_string_pretty(cfg)?)?;          // атомарно: tmp → rename
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        fs::set_permissions(&tmp, fs::Permissions::from_mode(0o600))?;
    }
    fs::rename(tmp, path)?;
    Ok(())
}
```

(Секрети профілю — `profiles/<name>/secret.json` — за тим самим патерном: tmp + rename + 0600; див. [conventions.md](conventions.md).)

## Step 4 — `src/api/client.rs` (скелет)

```rust
use crate::api::error::ApiError;
use crate::api::types::Incident;

pub struct Client {
    http: reqwest::Client,
    base_url: String,
    token: String,
}

impl Client {
    pub fn new(base_url: String, token: String) -> Self {
        Self { http: reqwest::Client::new(), base_url, token }
    }

    pub async fn list_incidents(&self, status: &str, limit: u32) -> Result<Vec<Incident>, ApiError> {
        let url = format!("{}/v1/incidents?status={status}&limit={limit}", self.base_url);
        let resp = self.http.get(&url).bearer_auth(&self.token).send().await?;
        match resp.status().as_u16() {
            200 => Ok(resp.json().await?),
            401 | 403 => Err(ApiError::Unauthorized),
            code => Err(ApiError::Unexpected { code, body: resp.text().await.unwrap_or_default() }),
        }
    }
}
```

Поруч: `api/error.rs` — `thiserror` enum (`Network(#[from] reqwest::Error)`, `Unauthorized`, `Unexpected { code, body }`); `api/types.rs` — `Incident { id, title, severity, status, created_at }` із `serde`.

## Step 5 — `commands/`, `output/`, tests

- `commands/mod.rs` — `dispatch(args)`: матч на `Command::List` / `Command::Add` → виклик відповідного файла команди (parse → api → output).
- `output/mod.rs` — TTY-детекція (`std::io::IsTerminal`), вибір table/json/tsv/csv.
- `tests/fixtures.rs` — анонімні дані (`alice`, `acme-org`, `test-token-000`); `tests/integration/list.rs` — wiremock-сервер віддає 2 інциденти, `assert_cmd` запускає бінарник, перевіряє JSON-вивід і exit code; insta-снапшот `--help`.

Після кожного кроку — pre-flight із [quality-gates.md](quality-gates.md).

## First queue — W0-mvp

Queue-driven процес керує побудовою з першого коміту. Структура (всередині репозиторію інструмента):

```
queue/
├── RULES.md                 # конвенції queue: статуси, формат задач, definition of done
└── W0-mvp/
    ├── P0-skeleton.md
    ├── P1-config.md
    └── P2-first-command.md
```

### `queue/W0-mvp/P0-skeleton.md`

```markdown
# P0-skeleton — compiling project skeleton

Status: todo

## Goal
Каркас за project-layout.md: main.rs + порожні модулі cli/config/api/commands/output,
Cargo.toml з core deps, CI workflow (fmt+clippy+test+release).

## Acceptance
- `cargo build --release` зелений; `incident-cli --help` друкує usage
- CI проходить на чистому клоні
- pre-flight gates зелені

## Surface
incident-cli --help
incident-cli --version

## Result
(заповнюється після виконання: вивід gates + smoke)
```

### `queue/W0-mvp/P1-config.md`

```markdown
# P1-config — profiles and config resolution

Status: todo
Depends: P0-skeleton

## Goal
config.rs за conventions.md: flag > env > active profile > default;
~/.incident-cli/{config.toml, profiles/<name>/secret.json}; atomic write; 0600.

## Acceptance
- unit-тести резолюції (tempfile-HOME) покривають усі 4 рівні пріоритету
- secret.json створюється з mode 0600; обрив запису не псує існуючий файл

## Surface
incident-cli auth login --token <token> [--profile <name>]
incident-cli auth switch <profile>
incident-cli auth status

## Result
```

### `queue/W0-mvp/P2-first-command.md`

```markdown
# P2-first-command — incidents list + add

Status: todo
Depends: P1-config

## Goal
Перша корисна вертикаль: api/client.rs + api/incidents DTO + commands/{list,add} +
output table/json з TTY-детекцією.

## Acceptance
- інтеграційні тести (wiremock + assert_cmd): happy path list/add, 401, мережна помилка
- insta-снапшоти --help для list і add
- pipe → JSON, TTY → таблиця (ручний smoke у ## Result)

## Surface
incident-cli list [--status open|closed|all] [--limit N] [--format table|json|tsv|csv]
incident-cli add --title <text> [--severity low|medium|high]
Exit codes: 0 ok, 2 invalid args, 3 API error

## Result
```

### How the methodologies link

- Кожна P-задача = **один коміт** (quality-gates: one task = one commit); git-історія W0 — рівно три коміти.
- `## Surface` у задачі пишеться **до** коду і переноситься в `src/cli.rs` 1:1; insta-снапшот фіксує відповідність.
- `## Result` заповнюється виводом gates + ручного smoke — задача без доказів не закривається.
- Наступні хвилі (W1-output-formats, W2-offline-cache, ...) додаються тим самим патерном: wave = звʼязна група задач з наскрізною метою, phase = одна задача-коміт.
