# Code Quality: ruff, Types, pytest, Logging, Secrets

Дата актуальності: 2026-06-12.

Якість Python-коду тримається не на ревʼюері-героєві, а на чотирьох
автоматах: лінтер/форматер (ruff), опційні типи (mypy), тести (pytest)
і дисципліна конфігурації (env vars замість констант у коді).

## Ruff: One Tool Instead of Two

`ruff` замінює одразу black (форматування) і flake8/isort (лінтинг) — один
швидкий бінарник, один конфіг. Реальні проєкти, які ми вивчали, вже
мігрували на ruff саме в такій ролі.

Конфіг — у `pyproject.toml` (навіть якщо залежності живуть у
requirements.txt, `pyproject.toml` цілком легально тримати лише для
конфігів інструментів):

```toml
[tool.ruff]
target-version = "py310"
line-length = 100

[tool.ruff.lint]
select = [
    "E", "W",   # pycodestyle
    "F",        # pyflakes
    "I",        # isort — порядок імпортів
    "B",        # bugbear — реальні баги (mutable defaults тощо)
    "UP",       # pyupgrade — сучасний синтаксис
    "S",        # bandit — security (ловить і hardcoded секрети, S105/S106)
]

[tool.ruff.lint.per-file-ignores]
"tests/*" = ["S101"]   # assert у тестах — норма
```

Цикл використання:

```bash
ruff format .          # форматування (роль black)
ruff check . --fix     # лінтинг з автофіксами (роль flake8+isort)
```

Корисний факт для навчального бота: правило `F` (pyflakes) **не зловить**
склеєні рядкові літерали без коми в списку — для цього є окреме правило
`ISC001`/`B033`-сімейство; додавайте `"ISC"` у select, якщо проєкт активно
працює зі списками URL.

## Type Hints + mypy (Optional but Cheap)

Type hints — документація, яку перевіряє машина. Для скриптів — на розсуд;
для сервісів, які живуть місяцями, — рекомендовано хоча б на публічних
функціях:

```python
def get_unseen_news(db_path: str) -> list[dict[str, str]]: ...
```

mypy — опційний крок, вмикається поступово:

```toml
[tool.mypy]
python_version = "3.10"
ignore_missing_imports = true   # старт; з часом звужувати
```

Правило прагматики: не блокуйте роботу на «100% typed» — почніть із
сигнатур функцій, які викликаються з інших модулів/тестів.

## pytest: Structure and Habits

Структура — тести поруч із кодом, у власній теці:

```
project/
├── src/
│   └── service.py
├── tests/
│   ├── test_db.py
│   └── test_feeds.py
└── requirements-dev.txt   # pytest тут, не в runtime-залежностях
```

### Fixture with tmp_path for Files and sqlite

Тести **ніколи** не чіпають робочу базу. Pytest дає `tmp_path` — свіжу
тимчасову теку на кожен тест:

```python
import sqlite3
import pytest

@pytest.fixture
def db_path(tmp_path):
    path = tmp_path / "test.db"
    conn = sqlite3.connect(path)
    conn.execute("CREATE TABLE seen_urls (url TEXT PRIMARY KEY)")
    conn.commit()
    conn.close()
    return str(path)

def test_mark_as_seen_is_idempotent(db_path):
    mark_as_seen(db_path, ["https://example.com/a"])
    mark_as_seen(db_path, ["https://example.com/a"])  # не падає
    assert is_seen(db_path, "https://example.com/a")
```

Передумова такого тесту — шлях до БД є **параметром** функції (або
конфігом з env), а не захардкодженим імʼям файлу всередині. Тестованість
і конфігурованість — одна й та сама властивість.

### Mocking HTTP

Зовнішні API в тестах не викликаються. Для `requests` — бібліотека
`responses`; для `httpx` — `pytest-httpx`:

```python
import responses

@responses.activate
def test_ask_llm_handles_error():
    responses.add(responses.POST, "http://localhost:11434/api/chat",
                  json={"message": {"content": "ok"}}, status=200)
    assert ask_llm([{"role": "user", "content": "hi"}]) == "ok"
```

RSS-фіди мокаються ще простіше: `feedparser.parse()` приймає рядок —
кладіть зразок XML у `tests/fixtures/` і парсіть його без мережі.

### Minimal Cycle

Мінімальна домовленість команди — **`pytest` перед кожним комітом**:

```bash
source venv/bin/activate
ruff format . && ruff check . && pytest -v
git commit ...
```

Це не CI (CI — окрема тема), це гігієна: червоний тест не їде в гілку.

## logging Instead of print

`print` не має рівнів, таймстемпів і не потрапляє в journald як structured
запис. Стандарт — `logging`, налаштований один раз у точці входу:

```python
import logging

logging.basicConfig(
    format="%(asctime)s %(name)s %(levelname)s %(message)s",
    level=logging.INFO,
)
log = logging.getLogger(__name__)

log.info("Feed poll started, %d sources", len(feeds))
log.error("Feed parse failed for %s: %s", url, exc)
```

Рівні: `DEBUG` — діагностика, `INFO` — нормальний хід, `WARNING` —
деградація без зупинки, `ERROR` — операція провалилась. Для демона під
systemd достатньо stdout — journald збере (див.
[service-patterns.md](service-patterns.md)).

## Config and Secrets: env vars Only

Залізне правило: **жодного секрета в коді — ніколи.** Токен, закомічений
у git, вважається витеклим; видалення з історії не скасовує витоку —
лише ротація.

Анти-патерн (саме так виглядає навчальний `src/ai_bot.py`):

```python
# ТАК НЕ МОЖНА — секрет у коді, поїде в git разом з файлом
TOKEN = "1234567890:AAH-real-bot-token-here"
ALLOWED_CHAT_ID = 123456789
```

Як треба — конфіг з environment variables, локально через `.env`
(`python-dotenv`), і **fail fast**, якщо обовʼязковий ключ відсутній:

```python
import os
from dotenv import load_dotenv

load_dotenv()  # читає .env, якщо є; на проді env ставить systemd

TOKEN = os.environ["TELEGRAM_TOKEN"]            # KeyError = зрозуміле падіння на старті
ALLOWED_CHAT_ID = int(os.environ["ALLOWED_CHAT_ID"])
OLLAMA_URL = os.environ.get("OLLAMA_URL", "http://localhost:11434/api/chat")
DB_PATH = os.environ.get("DB_PATH", "service.db")
```

Поруч — три файли:

- `.env` — реальні значення, у `.gitignore`, ніколи не комітиться;
- `.env.example` — усі ключі з плейсхолдерами
  (`TELEGRAM_TOKEN=your-token-here`) і коментарями, живе в git;
- `.gitignore` — містить `.env` з першого коміту
  (див. [environment.md](environment.md)).

Принцип розрізнення: секрети (токени, ключі) — лише env; середовищні
параметри (URL, шляхи, chat id) — env з дефолтами; константи поведінки
(ліміти, інтервали) можуть лишатися в коді, поки їх не треба міняти без
редеплою.
