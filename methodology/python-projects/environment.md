# Environment: venv, Dependencies, Reproducibility

Дата актуальності: 2026-06-12.

## Rule Zero: venv ALWAYS

Домашнє правило, без винятків: **кожен Python-проєкт живе у власному venv,
жоден пакет не ставиться глобально.**

```bash
python3 -m venv venv
source venv/bin/activate    # перед БУДЬ-ЯКИМ запуском python/pip у проєкті
pip install -r requirements.txt
```

Чому це правило нульове:

- глобальний `pip install` ламає системний Python і сусідні проєкти
  (конфлікти версій неможливо розплутати постфактум);
- venv — це і є відповідь на «в мене працює, а в тебе ні»: середовище
  стає артефактом, який можна знести і відтворити;
- деактивація — `deactivate`; перевірка, що ви всередині —
  `which python3` має вказувати на `<project>/venv/bin/python3`.

Анти-патерн з навчального проєкту: `src/ai_bot.py` запускався без venv
взагалі — залежності (`python-telegram-bot`, `feedparser`, `requests`)
жили десь у системі, і ніхто не знав, які саме версії.

## requirements.txt — for Applications

Для застосунків (боти, сервіси, скрипти) — `requirements.txt` з **пінованими
версіями** (`==`, не `>=`): сервіс має поводитися однаково сьогодні і через
пів року.

```
# requirements.txt — runtime, версії піновані
python-telegram-bot==21.10
feedparser==6.0.11
requests==2.32.3
python-dotenv==1.0.1
```

Залежності розробки — окремим файлом, щоб продакшн-хост не тягнув pytest:

```
# requirements-dev.txt
-r requirements.txt
pytest==8.3.4
ruff==0.9.2
mypy==1.14.1
```

Як отримати піни чесно: поставити пакети у чистий venv, потім
`pip freeze | grep -iE "telegram|feedparser|requests|dotenv"` — і перенести
тільки прямі залежності (повний `pip freeze` у requirements.txt — шум,
який ускладнює оновлення).

## pyproject.toml — for Packages

Якщо проєкт — встановлюваний пакет або CLI-інструмент (має entry point,
ставиться через `pip install .`), замість requirements.txt — `pyproject.toml`:

```toml
[build-system]
requires = ["setuptools>=68.0"]
build-backend = "setuptools.build_meta"

[project]
name = "my-tool"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = [
    "requests>=2.32",
]

[project.optional-dependencies]
dev = ["pytest>=8.0", "ruff>=0.9"]

[project.scripts]
my-tool = "my_tool.cli:main"
```

Зверніть увагу на різницю: у пакетах допустимі діапазони (`>=`) — пакет
живе в чужих середовищах; у застосунках — піни (`==`) — застосунок живе
у своєму. Для навчального бота правильний вибір — requirements.txt:
це сервіс, не пакет.

## Reproducibility Check

Критерій «середовище зафіксоване правильно» — один, і він виконується руками:

```bash
python3 -m venv venv-clean
source venv-clean/bin/activate
pip install -r requirements.txt
python3 -m py_compile src/ai_bot.py   # або pytest, якщо тести вже є
```

Чистий venv → `pip install -r` → проєкт працює. Якщо на цьому шляху
потрібен хоч один недокументований крок («а, ще треба поставити X») —
середовище не відтворюване, файл залежностей бреше.

## .gitignore

Мінімальний `.gitignore` Python-проєкту — з першого коміту:

```gitignore
venv/
__pycache__/
*.pyc
.env
```

Плюс локальні артефакти конкретного проєкту — для бота це база
`cti_memory.db`. Правило просте: у git живе те, що відтворює середовище
(requirements.txt, .env.example), а не саме середовище (venv/) і не його
наслідки (кеші, бази, секрети).
