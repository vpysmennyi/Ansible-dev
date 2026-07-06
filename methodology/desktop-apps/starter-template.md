# Starter Template: myapp

Мінімальний робочий скелет застосунку з harness API. Мета — від порожнього
каталогу до «агент виконав перший `/eval`» за один день.

## Scaffold

```bash
# будь-який із двох еквівалентних шляхів:
cargo create-tauri-app myapp     # інтерактивно: React + TypeScript + Vite
# або
npm create tauri-app@latest myapp -- --template react-ts

cd myapp
npm install
cargo install tauri-cli cargo-watch   # разово на машину
```

Pattern B: фронтенд-шаблон можна лишити (він не заважає), а вікно
переключити на зовнішній сайт у `tauri.conf.json` →
`app.windows[0].url = "https://app.example.com/"`.

Далі — додаємо harness. Повний контекст полів конфігів — у
[project-layout.md](project-layout.md), протокол — у [harness-api.md](harness-api.md).

## src-tauri/src/main.rs

```rust
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]

fn main() {
    myapp_lib::run()
}
```

## src-tauri/src/lib.rs

Завдання файла: зібрати Builder, зареєструвати команду `harness_reply`
(службовий місток, якщо фронтенд Pattern A хоче відповідати harness'у через
IPC замість hash) і заспавнити harness-сервер після старту застосунку.

```rust
mod harness;

use tauri::Manager;

/// Службова команда: дозволяє JS (Pattern A, локальний контент) віддати
/// результат eval напряму через IPC, без hash-каналу.
#[tauri::command]
fn harness_reply(id: String, payload: String) {
    harness::accept_reply(id, payload);
}

pub fn run() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![harness_reply])
        .setup(|app| {
            if harness::enabled() {
                let handle = app.handle().clone();
                tauri::async_runtime::spawn(async move {
                    if let Err(e) = harness::serve(handle).await {
                        eprintln!("harness failed to start: {e}");
                    }
                });
            }
            Ok(())
        })
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

## src-tauri/src/harness.rs (скорочений скелет)

```rust
use axum::{
    extract::State,
    http::{header, Request, StatusCode},
    middleware::{self, Next},
    response::Response,
    routing::{get, post},
    Json, Router,
};
use rand::RngCore;
use std::sync::Arc;
use tauri::{AppHandle, Manager};

pub fn enabled() -> bool {
    cfg!(debug_assertions) || std::env::var("MYAPP_HARNESS").as_deref() == Ok("1")
}

struct Ctx {
    app: AppHandle,
    token: String,
}

pub async fn serve(app: AppHandle) -> anyhow::Result<()> {
    // 1. Токен: 32 випадкових байти → hex
    let mut buf = [0u8; 32];
    rand::thread_rng().fill_bytes(&mut buf);
    let token: String = buf.iter().map(|b| format!("{b:02x}")).collect();

    // 2. Ефемерний порт на loopback
    let listener = tokio::net::TcpListener::bind("127.0.0.1:0").await?;
    let port = listener.local_addr()?.port();

    // 3. Discovery-файл з правами 0600
    let dir = app.path().app_config_dir()?;
    std::fs::create_dir_all(&dir)?;
    let path = dir.join("harness.json");
    std::fs::write(&path, serde_json::json!({"port": port, "token": &token}).to_string())?;
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        std::fs::set_permissions(&path, std::fs::Permissions::from_mode(0o600))?;
    }

    // 4. Router + auth layer
    let ctx = Arc::new(Ctx { app, token });
    let api = Router::new()
        .route("/eval", post(eval))
        .route("/url", get(current_url))
        // TODO: /raweval, /title, /html, /rects, /console, /console/clear
        .layer(middleware::from_fn_with_state(ctx.clone(), auth))
        .with_state(ctx.clone());
    let router = Router::new()
        .route("/healthz", get(|| async { Json(serde_json::json!({"ok": true})) }))
        .merge(api);

    axum::serve(listener, router).await?;
    Ok(())
}

async fn auth(
    State(ctx): State<Arc<Ctx>>,
    req: Request<axum::body::Body>,
    next: Next,
) -> Result<Response, StatusCode> {
    let host_ok = req.headers().get(header::HOST)
        .and_then(|v| v.to_str().ok())
        .and_then(|h| h.split(':').next())
        .map(|h| h == "127.0.0.1" || h == "localhost")
        .unwrap_or(false);
    let token_ok = req.headers().get(header::AUTHORIZATION)
        .and_then(|v| v.to_str().ok())
        .and_then(|v| v.strip_prefix("Bearer "))
        .map(|t| t == ctx.token)
        .unwrap_or(false);
    if host_ok && token_ok { Ok(next.run(req).await) } else { Err(StatusCode::UNAUTHORIZED) }
}

#[derive(serde::Deserialize)]
struct EvalReq {
    js: String,
    #[serde(default)]
    timeout_ms: Option<u64>,
}

async fn eval(
    State(ctx): State<Arc<Ctx>>,
    Json(req): Json<EvalReq>,
) -> Result<Json<serde_json::Value>, StatusCode> {
    let timeout = req.timeout_ms.unwrap_or(5_000).min(60_000);
    let id = format!("{:08x}", rand::thread_rng().next_u32());
    let marker = format!("__REPLY__{id}__");

    // Обгортка: результат → JSON → location.hash з маркером
    let wrapped = format!(
        r#"(async () => {{
            try {{
                const r = await (async () => {{ {js} }})();
                location.hash = {m:?} + encodeURIComponent(JSON.stringify({{ok: true, value: r ?? null}}));
            }} catch (e) {{
                location.hash = {m:?} + encodeURIComponent(JSON.stringify({{ok: false, error: String(e)}}));
            }}
        }})();"#,
        js = req.js, m = marker,
    );

    let webview = ctx.app.webview_windows().values().next()
        .cloned().ok_or(StatusCode::SERVICE_UNAVAILABLE)?;
    webview.eval(&wrapped).map_err(|_| StatusCode::INTERNAL_SERVER_ERROR)?;

    // Полінг fragment кожні 40 мс до timeout
    let deadline = std::time::Instant::now() + std::time::Duration::from_millis(timeout);
    loop {
        tokio::time::sleep(std::time::Duration::from_millis(40)).await;
        if let Ok(url) = webview.url() {
            if let Some(frag) = url.fragment() {
                if let Some(payload) = frag.strip_prefix(marker.as_str()) {
                    let decoded = urlencoding::decode(payload).unwrap_or_default().into_owned();
                    // Прибрати наш hash, повернути сторінці вихідний стан
                    let _ = webview.eval("history.replaceState(null, '', location.pathname + location.search);");
                    let v = serde_json::from_str(&decoded)
                        .unwrap_or(serde_json::json!({"ok": false, "error": "bad reply json"}));
                    return Ok(Json(v));
                }
            }
        }
        if std::time::Instant::now() >= deadline {
            return Err(StatusCode::GATEWAY_TIMEOUT); // 504
        }
    }
}

async fn current_url(State(ctx): State<Arc<Ctx>>) -> Result<Json<serde_json::Value>, StatusCode> {
    let webview = ctx.app.webview_windows().values().next()
        .cloned().ok_or(StatusCode::SERVICE_UNAVAILABLE)?;
    let url = webview.url().map_err(|_| StatusCode::INTERNAL_SERVER_ERROR)?;
    Ok(Json(serde_json::json!({"url": url.to_string()})))
}

// Місток для IPC-відповідей (Pattern A) — заглушка на старті
pub fn accept_reply(_id: String, _payload: String) {}
```

Додаткові залежності скелета понад базовий список: `anyhow = "1"`,
`urlencoding = "2"` (декодування hash-payload).

Скелет свідомо неповний (`/title`, `/html`, `/rects`, `/console` — TODO):
вони всі — варіації `eval` із готовим JS, додаються у фазі P2–P3. Eval-запити
у продуктовій версії серіалізуйте мʼютексом (один hash-канал на вікно).

## src-tauri/capabilities/harness.json

Для Pattern B Tauri 2 вимагає явно дозволити IPC/eval для **remote** URL —
без цього `webview.eval` у вікно з зовнішнім сайтом не працюватиме:

```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "harness",
  "description": "Allow harness-driven eval on the remote app window",
  "remote": { "urls": ["https://app.example.com/*"] },
  "windows": ["main"],
  "permissions": ["core:default"]
}
```

`capabilities/default.json` лишається стандартним для основного вікна
(Pattern A — дозволи на свої команди, зокрема `harness_reply`).

## scripts/dev.sh

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
export MYAPP_HARNESS=1
export RUST_LOG=${RUST_LOG:-info}
cargo watch -w src-tauri/src -x "tauri dev"
```

## First Queue: W0-shell

Перша хвиля робіт — чотири фази, кожна закінчується перевіреним критерієм,
а не «код написаний»:

| Phase | Зміст | Acceptance |
|---|---|---|
| **P0-app-skeleton** | scaffold, `tauri.conf.json` під обраний патерн (A: Vite-порт; B: зовнішній url), вікно відкривається | `tauri dev` показує вікно з цільовим контентом |
| **P1-harness-healthz** | `harness.rs`: токен, ефемерний порт, `harness.json` 0600, auth layer, `GET /healthz`, `GET /url` | `curl` з токеном із `harness.json` → `/healthz` 200, `/url` віддає реальний URL; без токена → 401 |
| **P2-eval-protocol** | `POST /eval` з hash-reply-протоколом: маркер, полінг 40 мс, відновлення hash, 504 на timeout | `curl /eval -d '{"js":"document.title"}'` повертає заголовок сторінки; свідомо вічний JS → 504 за `timeout_ms` |
| **P3-first-cli-command** | мінімальний `myapp-cli` (читає `harness.json`, шле `/eval`), перша корисна команда, перші записи в `docs/dom-selectors.md` + `docs/harness-api.md` | `myapp-cli sessions list` друкує реальні дані з GUI; селектори команди — у каталозі |

Після W0 застосунок уже придатний для агентів — далі хвилі ростуть від
реальних потреб (`/console`, `/rects`, нові CLI-команди), а не за списком
«усе, що могло б знадобитися».
