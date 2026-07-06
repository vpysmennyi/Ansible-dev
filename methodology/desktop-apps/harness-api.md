# Harness API

Harness — локальний HTTP control plane усередині Tauri-застосунку. Це міст,
через який зовнішні процеси (CLI, AI-агенти, тести) керують webview: виконують
JS у DOM, читають URL/заголовок/HTML, знімають геометрію елементів, читають
консоль. GUI лишається для людини; harness робить той самий застосунок
скриптованим.

## Why

Без harness десктопний GUI — глухий кут для автоматизації: агент бачить лише
пікселі. З harness:

- `myapp-cli sessions list` стає можливим поверх **будь-якого** GUI — CLI
  просто шле `POST /eval` з JS, який витягує дані зі сторінки;
- AI-агент читає стан, тисне кнопки, витягує структуровані дані через
  звичайний HTTP — без скріншотів, без OCR, без vendor-специфічних драйверів;
- інтеграційні тести власного UI (Pattern A) ганяються тим самим каналом.

## Bootstrap: Port, Token, Discovery File

Сервер axum піднімається на `127.0.0.1:0` — **ефемерний порт**, ОС видає
вільний. Жодних хардкоднутих портів → жодних конфліктів між інстансами.

При старті генерується **32-байтовий випадковий Bearer-токен** (hex, 64
символи). Пара `{port, token}` пишеться у discovery-файл
`<app_config_dir>/harness.json` з правами **0600** (тільки власник):

```json
{ "port": 49731, "token": "f3a9...64hex...c1" }
```

`app_config_dir` — стандартний шлях Tauri, напр.
`~/Library/Application Support/com.example.myapp/` (macOS) чи
`~/.config/myapp/` (Linux). Клієнти не вгадують порт — вони читають цей файл.

```rust
// src-tauri/src/harness.rs — bootstrap (скорочено)
let token: String = {
    use rand::RngCore;
    let mut b = [0u8; 32];
    rand::thread_rng().fill_bytes(&mut b);
    b.iter().map(|x| format!("{x:02x}")).collect()
};

let listener = tokio::net::TcpListener::bind("127.0.0.1:0").await?;
let port = listener.local_addr()?.port();

let path = app.path().app_config_dir()?.join("harness.json");
std::fs::write(&path, serde_json::json!({ "port": port, "token": token }).to_string())?;
#[cfg(unix)]
{
    use std::os::unix::fs::PermissionsExt;
    std::fs::set_permissions(&path, std::fs::Permissions::from_mode(0o600))?;
}
```

## Gate: Debug Always, Release Opt-In

| Збірка | Harness |
|---|---|
| debug (`tauri dev`, `cargo build`) | **завжди увімкнено** — dev-цикл і агенти працюють out of the box |
| release | **вимкнено**, якщо не виставлено `MYAPP_HARNESS=1` |

```rust
fn harness_enabled() -> bool {
    cfg!(debug_assertions) || std::env::var("MYAPP_HARNESS").as_deref() == Ok("1")
}
```

Це захист від випадкової експозиції: користувацька release-копія не тримає
відкритий eval-сервер. Хочеш ганяти агентів проти release-бінарника — запускай
його явно з env-змінною.

## Auth Layer

Два незалежні бар'єри на кожен запит (крім, за бажанням, `/healthz`):

1. **Bearer-токен**: `Authorization: Bearer <token>` має дослівно збігатися
   з токеном із `harness.json`. Порівняння — constant-time або принаймні повне.
2. **Host check**: заголовок `Host` має бути `127.0.0.1[:port]` або
   `localhost[:port]`. Це **анти-DNS-rebinding**: сторінка в чужому браузері
   може змусити його сходити на `attacker.example.com`, який резолвиться у
   `127.0.0.1`, — але `Host` тоді буде `attacker.example.com`, і ми відмовляємо.

```rust
async fn auth(req: Request, next: Next) -> Result<Response, StatusCode> {
    let host = req.headers().get(axum::http::header::HOST)
        .and_then(|v| v.to_str().ok()).unwrap_or("");
    let host_ok = host.split(':').next()
        .map(|h| h == "127.0.0.1" || h == "localhost").unwrap_or(false);

    let token_ok = req.headers().get(axum::http::header::AUTHORIZATION)
        .and_then(|v| v.to_str().ok())
        .and_then(|v| v.strip_prefix("Bearer "))
        .map(|t| t == expected_token()).unwrap_or(false);

    if host_ok && token_ok { Ok(next.run(req).await) } else { Err(StatusCode::UNAUTHORIZED) }
}
```

Слухаємо тільки loopback, тож третій бар'єр — сама ОС: з мережі сервер
недосяжний.

## Endpoints

| Method & Path | Призначення |
|---|---|
| `GET /healthz` | liveness: `200 {"ok":true}` — «процес живий, сервер слухає» |
| `POST /eval` | тіло `{"js": "...", "timeout_ms": 5000}` → виконати JS у webview, повернути JSON-результат (повний reply-протокол, див. нижче) |
| `POST /raweval` | fire-and-forget: впорснути JS без очікування результату (навігація, кліки, де відповідь не потрібна) |
| `GET /url` | поточний URL webview |
| `GET /title` | заголовок сторінки (`document.title`) |
| `GET /html?selector=.foo` | `outerHTML` першого елемента за селектором; без `selector` — увесь документ |
| `POST /rects` | тіло `{"selector": ".a"}` (один селектор) → bounding boxes усіх збігів (`getBoundingClientRect`) — для кліків за координатами та скріншот-анотацій |
| `GET /console?level=&limit=` | буфер перехоплених `console.*` повідомлень (фільтр за рівнем, обмеження кількості) |
| `POST /console/clear` | очистити консольний буфер |

`/url`, `/title`, `/html`, `/rects` — це зручні обгортки навколо того самого
eval-механізму з готовим JS усередині.

Приклади:

```bash
CONF=~/.config/myapp/harness.json
PORT=$(jq -r .port "$CONF"); TOKEN=$(jq -r .token "$CONF")
H="Authorization: Bearer $TOKEN"
BASE="http://127.0.0.1:$PORT"

curl -s -H "$H" "$BASE/healthz"   # auth-шар покриває всі маршрути, healthz включно
curl -s -H "$H" "$BASE/title"
curl -s -H "$H" -X POST "$BASE/eval" \
  -H 'Content-Type: application/json' \
  -d '{"js":"document.querySelectorAll(\"li.session\").length","timeout_ms":5000}'
```

## Eval Protocol via location.hash

Головна проблема: сторінка у webview — це **HTTPS** (Pattern B: чужий сайт),
а harness — **HTTP на localhost**. Прямий `fetch()` зі сторінки до harness
заблокує mixed-content-політика браузера; CORS зовнішнього сайту ми теж не
контролюємо. Тому результат повертається не мережею, а через **URL-фрагмент**.

Потік одного `POST /eval`:

1. Rust генерує випадковий id запиту й обгортає користувацький JS:

   ```js
   (async () => {
     try {
       const r = await (async () => { /* користувацький js */ })();
       location.hash = "__REPLY__<id>__" + encodeURIComponent(JSON.stringify({ ok: true, value: r }));
     } catch (e) {
       location.hash = "__REPLY__<id>__" + encodeURIComponent(JSON.stringify({ ok: false, error: String(e) }));
     }
   })();
   ```

2. Обгорнутий скрипт впорскується у webview (`webview.eval(...)`).
3. Rust **полить** `webview.url()` кожні **40 мс**, шукаючи у fragment маркер
   `__REPLY__<id>__`. Id гарантує, що ми не зчитаємо відповідь сусіднього
   запиту.
4. Знайшли → декодуємо JSON після маркера, це і є HTTP-відповідь `/eval`.
5. Одразу **відновлюємо hash**: впорскуємо
   `history.replaceState(null, "", "<original_hash_or_path>")` — сторінка
   повертається у вихідний стан, SPA-роутери на hash-базі не збиті.
6. Немає відповіді за `timeout_ms` (default **5000 мс**, максимум **60 000 мс**)
   → HTTP **504 Gateway Timeout**.

**Чому це працює.** Зміна `location.hash` — це навігація «всередині
документа»: сторінка не перезавантажується, ніяких мережевих запитів немає,
тож mixed-content і CORS незастосовні в принципі. А Rust-бік читає URL webview
через нативний API Tauri — повз будь-які браузерні політики. Hash — легальний
односторонній канал «сторінка → хост-процес», що працює на будь-якому сайті
без його згоди.

Обмеження, які треба знати:

- результат має пережити `JSON.stringify` (DOM-вузли — ні; повертайте
  тексти/атрибути/масиви простих обʼєктів);
- URL-фрагмент не безрозмірний — великі вибірки ріжте на сторінки або
  повертайте частинами;
- одночасні eval серіалізуйте (один hash на вікно) — у harness тримайте
  мʼютекс на eval.

## Console Capture

Опційна функція (окрема змінна, напр. `MYAPP_HARNESS_CONSOLE=1`): у сторінку
один раз впорскується хук, що обгортає `console.log/warn/error/...` і надсилає
записи в harness напряму через `fetch POST /console/push` (внутрішній
endpoint); агент вичитує буфер через `GET /console`. Це очі агента на
JS-помилки сторінки.
