# Project Layout

Еталонна структура репозиторію Tauri-застосунку «myapp». Pattern A використовує
все дерево; Pattern B (webview-драйвер) пропускає `src/` — фронтенду немає.

## Directory Tree

```
myapp/
├── src-tauri/                      # Rust-частина (бекенд + конфіг Tauri)
│   ├── src/
│   │   ├── main.rs                 # тонка точка входу: викликає myapp_lib::run()
│   │   ├── lib.rs                  # Builder, реєстрація commands, спавн harness
│   │   └── harness.rs              # harness API: axum router, auth, eval-протокол
│   ├── tauri.conf.json             # вікна, URL, frontendDist, CSP, bundle
│   ├── Cargo.toml
│   └── capabilities/
│       ├── default.json            # дозволи для основного вікна
│       └── harness.json            # дозволи harness (зокрема remote urls для Pattern B)
├── src/                            # React + Vite фронтенд — ТІЛЬКИ Pattern A
│   ├── main.tsx                    # точка входу React
│   └── ...                         # компоненти, сторінки
├── package.json                    # фронтенд-залежності + tauri CLI скрипти
├── vite.config.ts                  # dev-сервер на фіксованому порту (див. нижче)
├── scripts/
│   └── dev.sh                      # cargo watch + env для dev-циклу
└── docs/
    ├── harness-api.md              # контракт harness API (endpoints, приклади curl)
    ├── dom-selectors.md            # каталог DOM-селекторів (Pattern B) — живий документ
    └── env-vars.md                 # усі змінні середовища: імʼя, ефект, default
```

Правила:

- `main.rs` — мінімальний (`fn main() { myapp_lib::run() }`); уся логіка в
  `lib.rs`, щоб її могли використовувати тести та (на мобільних цілях) entry-points Tauri.
- `harness.rs` — окремий модуль, його можна вирізати з білда feature-флагом, якщо потрібно.
- `docs/` — частина definition of done: новий endpoint → оновлений
  `harness-api.md`; новий селектор → оновлений `dom-selectors.md`.

## Cargo.toml (src-tauri)

```toml
[package]
name = "myapp"
version = "0.1.0"
edition = "2021"

[lib]
name = "myapp_lib"
crate-type = ["staticlib", "cdylib", "rlib"]

[build-dependencies]
tauri-build = { version = "2", features = [] }

[dependencies]
tauri = { version = "2", features = [] }
axum = "0.7"                                    # harness HTTP-сервер
tokio = { version = "1", features = ["full"] }  # async runtime для axum
serde = { version = "1", features = ["derive"] }
serde_json = "1"
rand = "0.8"                                    # генерація Bearer-токена
```

Pattern A зазвичай додає ще `rusqlite`/`sqlx` (SQLite), `oauth2`, `keyring` —
за потребою задачі, не «про запас».

## tauri.conf.json — Key Fields

```jsonc
{
  "productName": "myapp",
  "identifier": "com.example.myapp",
  "build": {
    // Pattern A: dev-сервер Vite; має збігатися з портом у vite.config.ts
    "devUrl": "http://localhost:1420",
    "beforeDevCommand": "npm run dev",
    "beforeBuildCommand": "npm run build",
    // Pattern A: куди Vite кладе production-збірку
    "frontendDist": "../dist"
  },
  "app": {
    "windows": [
      {
        "title": "myapp",
        "width": 1280,
        "height": 800,
        // Pattern A: локальний контент → "index.html" (devUrl підхоплюється у dev)
        // Pattern B: зовнішній сайт напряму:
        "url": "https://app.example.com/"
      }
    ],
    "security": {
      // Pattern A: жорсткий CSP для власного контенту
      "csp": "default-src 'self'; connect-src 'self' https://api.example.com"
      // Pattern B: CSP контролює сам зовнішній сайт; поле лишається null,
      // а доступ до remote-URL гейтиться через capabilities/harness.json
    }
  }
}
```

Звʼязки, які найчастіше ламають збірку:

| Поле | Має збігатися з |
|---|---|
| `build.devUrl` | `server.port` у `vite.config.ts` (зафіксувати, напр. 1420, `strictPort: true`) |
| `build.frontendDist` | `build.outDir` Vite (типово `../dist` відносно `src-tauri/`) |
| `app.windows[].url` | Pattern B: точний origin сайту; той самий origin — у `capabilities/harness.json` |

## vite.config.ts (Pattern A)

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  clearScreen: false,
  server: { port: 1420, strictPort: true }, // = build.devUrl у tauri.conf.json
});
```

## scripts/dev.sh

```bash
#!/usr/bin/env bash
# Dev-цикл: автоперезбірка Rust при змінах + harness увімкнено явно.
set -euo pipefail
cd "$(dirname "$0")/.."

export MYAPP_HARNESS=1        # у debug і так on, але явність документує намір
export RUST_LOG=${RUST_LOG:-info}

# cargo watch перезапускає застосунок на кожну зміну в src-tauri/
cargo watch -w src-tauri/src -x "tauri dev"
```

(`cargo install cargo-watch tauri-cli` — разова підготовка машини; для
Pattern A `tauri dev` сам підніме Vite через `beforeDevCommand`.)
