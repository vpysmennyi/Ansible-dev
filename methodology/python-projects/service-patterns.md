# Service Patterns: Long-Running Processes, sqlite, systemd

Дата актуальності: 2026-06-12.

Бот або демон відрізняється від скрипта одним: він має пережити ніч.
Падіння мережі, повільний LLM, перезавантаження хоста — все це штатні
події, а не катастрофи. Цей розділ — чотири патерни, які перетворюють
«скрипт, що крутиться в tmux» на службу.

## Long-Running Process: Graceful Shutdown

Демон має завершуватися передбачувано: на SIGTERM (його шле systemd при
stop/restart) — дописати поточну транзакцію, закрити зʼєднання, вийти з
кодом 0. Інакше кожен `systemctl restart` — це лотерея «чи встигла БД
закомітитись».

Фреймворки ботів зазвичай уже вміють це (наприклад,
`Application.run_polling()` у python-telegram-bot перехоплює SIGINT/SIGTERM
і коректно зупиняє job queue) — **не ламайте це власним `while True`
навколо**. Для самописних демонів — мінімальний каркас:

```python
import signal

shutdown = False

def _stop(signum, frame):
    global shutdown
    shutdown = True

signal.signal(signal.SIGTERM, _stop)
signal.signal(signal.SIGINT, _stop)

while not shutdown:
    do_one_cycle()       # одна ітерація — атомарна одиниця роботи
finalize()               # flush, close, log "clean shutdown"
```

Правило: стан, який шкода втратити, комітиться **в кінці кожної ітерації**,
а не «колись при виході».

## External APIs: Timeouts Mandatory, Retry with Backoff

Два залізні правила для будь-якого зовнішнього виклику (HTTP до LLM,
RSS-фід, чужий API):

**1. Таймаут — завжди і осмислений.** `requests` без `timeout=` висить
вічно; таймаут на годину (`timeout=3600`, як у навчальному боті) — це той
самий «вічно» з погляду користувача, який чекає відповіді. Осмислені
порядки: секунди для health-чеків, десятки секунд для звичайних API,
хвилини — лише для свідомо довгих операцій (LLM-генерація), і тоді
таймаут має бути узгоджений з тим, скільки реально готовий чекати
споживач.

**2. Retry з exponential backoff — на транзієнтні помилки.** Мережа
блимає; перша реакція на помилку — не зламатися і не довбати сервіс у
циклі, а почекати і повторити:

```python
import time
import requests

def post_with_retry(url, payload, attempts=3, timeout=60):
    for attempt in range(attempts):
        try:
            resp = requests.post(url, json=payload, timeout=timeout)
            resp.raise_for_status()
            return resp.json()
        except (requests.ConnectionError, requests.Timeout) as exc:
            if attempt == attempts - 1:
                raise
            delay = 2 ** attempt          # 1s, 2s, 4s...
            log.warning("attempt %d failed (%s), retry in %ds",
                        attempt + 1, exc, delay)
            time.sleep(delay)
```

Що **не** ретраїться: 4xx (це баг у запиті, повтор не допоможе) і помилки
парсингу відповіді. Ретраїться: ConnectionError, Timeout, 5xx, 429
(з повагою до `Retry-After`).

Окремий випадок — **цикл по багатьох джерелах** (опитування списку
RSS-фідів): помилка одного джерела не має зривати решту. Кожне джерело —
у власному try/except з логуванням `ERROR` і продовженням циклу; джерело,
що падає постійно, має бути видно в логах як патерн, а не губитися.

## sqlite: Context Managers and a Single Access Point

Два анти-патерни, які множаться в ботах: (1) `sqlite3.connect(...)` +
ручний `close()` розкидані по кожній функції, (2) імʼя файлу БД
захардкоджене в кількох місцях.

Як треба — одна точка доступу і контекст-менеджери:

```python
import sqlite3
from contextlib import contextmanager

@contextmanager
def get_db(db_path: str):
    conn = sqlite3.connect(db_path)
    try:
        yield conn
        conn.commit()
    finally:
        conn.close()

def mark_as_seen(db_path: str, urls: list[str]) -> None:
    with get_db(db_path) as conn:
        conn.executemany(
            "INSERT OR IGNORE INTO seen_urls (url) VALUES (?)",
            [(u,) for u in urls],
        )
```

Що це дає:

- `commit`/`close` гарантовані навіть при винятку — БД не лишається
  у підвішеному стані;
- шлях до БД — параметр (з конфігу/env), тому тести підставляють
  `tmp_path` (див. [code-quality.md](code-quality.md));
- схема ініціалізується в одному місці (`CREATE TABLE IF NOT EXISTS` при
  старті), а не «десь колись».

Для асинхронних ботів память: sqlite-виклики блокуючі — у async-обробниках
загортайте їх у `asyncio.to_thread(...)`, або тримайте операції настільки
короткими, щоб блокування було невідчутним.

## systemd Unit for Deployment

Служба деплоїться як systemd unit — не tmux, не nohup, не crontab з
`@reboot`. Мінімальний unit для Python-демона:

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My Python service
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=myapp
WorkingDirectory=/opt/myapp
EnvironmentFile=/etc/myapp/env
ExecStart=/opt/myapp/venv/bin/python /opt/myapp/src/service.py
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Ключові рядки і чому вони такі:

- **`ExecStart` вказує на python з venv** — `/opt/myapp/venv/bin/python`,
  не системний `python3`. Правило «venv завжди» діє і на проді
  (див. [environment.md](environment.md)); активація не потрібна — шлях
  до інтерпретатора всередині venv достатній.
- **`EnvironmentFile=/etc/myapp/env`** — секрети живуть у файлі поза
  репозиторієм, з правами `600`, власник root або службовий користувач.
  Формат — `KEY=value` по рядку, ті самі ключі, що в `.env.example`.
- **`Restart=on-failure` + `RestartSec=5`** — впав → перезапустився через
  5 секунд. Разом із retry/backoff усередині процесу це два рівні
  стійкості: дрібні збої гасить процес, фатальні — systemd.
- **окремий `User=`** — служба не працює від root; їй належить лише
  `WorkingDirectory` і файл БД.
- Якщо служба залежить від локального LLM —
  `After=ollama.service` у `[Unit]` (узагальнено: перелічуйте локальні
  залежності явно).

Керування:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
systemctl status myapp
```

## Logging to journald

Під systemd демон **пише в stdout/stderr** — journald збирає сам, файли
логів і logrotate не потрібні:

```bash
journalctl -u myapp -f              # хвіст у реальному часі
journalctl -u myapp --since today   # за сьогодні
journalctl -u myapp -p err          # лише ERROR і вище
```

Передумова — `logging` з рівнями замість `print`
(див. [code-quality.md](code-quality.md)): тоді `-p err` фільтрує осмислено.
Таймстемп у форматі логера можна навіть прибрати — journald додає власний;
але якщо той самий код запускається і поза systemd, лишайте.

Що логувати в демоні обовʼязково: старт із версією/конфігом (без
секретів!), кожен цикл опитування (на DEBUG/INFO), кожну помилку
зовнішнього виклику з назвою джерела, clean shutdown. Лог, у якому видно
«служба жива і що вона робила останню годину», — це і є мінімальний
моніторинг.
