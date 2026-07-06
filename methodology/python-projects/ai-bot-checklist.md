# ai-bot Checklist: Methodology Violations Map

Дата актуальності: 2026-06-12.

Місток між цією методикою і навчальним проєктом: що саме `src/ai_bot.py`
порушує з [environment.md](environment.md), [code-quality.md](code-quality.md)
і [service-patterns.md](service-patterns.md) — і в якій фазі черги це
виправляється.

**Важливо: цей файл нічого не виправляє.** Баги в `src/ai_bot.py` —
навмисний навчальний матеріал (W1–W2); правити їх можна лише у відповідних
фазах черги, через повний cascade BRD → HLD → LLD → код і окремий PR на
кожен фікс (див. `CLAUDE.md` репозиторію та `queue/RULES.md`).

## Violations Map

| # | Порушення | Де в `ai_bot.py` | Розділ методики | Фаза черги, що фіксить |
|---|---|---|---|---|
| 1 | Немає venv — залежності стоять «десь у системі», версії невідомі | проєкт загалом (немає `venv/`, інструкцій) | [environment.md](environment.md) — Rule Zero | `W0-P1` (середовище учасника); закріплення дисципліни — наскрізно |
| 2 | Немає `requirements.txt` — середовище невідтворюване | проєкт загалом | [environment.md](environment.md) — requirements.txt | `W3-P2-requirements-tests` |
| 3 | Немає тестів — `get_unseen_news` / `mark_as_seen` ніколи не перевірялися автоматично | проєкт загалом (немає `tests/`) | [code-quality.md](code-quality.md) — pytest | `W3-P2-requirements-tests` (pytest + tmp_path-фікстура для sqlite) |
| 4 | Секрет у коді: токен бота — рядковий літерал; chat id — теж у коді | рядки ~13–14 (`TOKEN = "..."`, `ALLOWED_CHAT_ID`) | [code-quality.md](code-quality.md) — Config and Secrets | мінімальний env-фікс — `W2-P3-implement-fixes` (проблема (c)); повний `.env`-workflow + `.gitignore` + перевірка історії git — `W3-P1-config-env` |
| 5 | `parse_mode="Markdown"` на неконтрольованому тексті LLM — незакритий `*`/`_` у відповіді валить відправку повідомлення | відправки у `check_rss_job` та обробнику системних команд | [code-quality.md](code-quality.md) — загальний принцип «не довіряй зовнішньому виводу» | `W2-P3-implement-fixes` (проблема (d)) |
| 6 | Обробка помилок фідів: список `RSS_FEEDS` містить склеєні без коми URL (Python тихо конкатенує сусідні літерали) — одне джерело зникає, інше стає невалідним; помилка не видна | список `RSS_FEEDS` (околиці `isc.sans.edu` + наступний рядок) | [code-quality.md](code-quality.md) — ruff (`ISC`-правила ловлять implicit concatenation); [service-patterns.md](service-patterns.md) — «помилка одного джерела не зриває решту» | `W2-P3-implement-fixes` (проблема (a)); smoke-перевірка: лог показує опитування всіх фідів |
| 7 | Файл взагалі не запускається: порожнє присвоєння (`ALLOWED_CHAT_ID =` без значення) — SyntaxError на старті | рядок ~14 | базова гігієна: `python3 -m py_compile` перед комітом ([code-quality.md](code-quality.md) — Minimal Cycle) | `W2-P3-implement-fixes` (проблема (b)) — мерджиться **першою**, без неї решту не перевірити запуском |

## Secondary Observations (Beyond the Canonical Bug List)

Це не «еталонні» баги (a)–(e) з W1-P2, але учасник, який звіряє код з
методикою, помітить і їх — гарний матеріал для обговорення на W1-P3
(code review basics) і кандидати в задачі пізніших хвиль:

- **sqlite без контекст-менеджерів і без єдиної точки доступу** — кожна
  функція сама відкриває/закриває зʼєднання, шлях `cti_memory.db`
  захардкоджений у трьох місцях ([service-patterns.md](service-patterns.md)
  — sqlite). Конфігурований `DB_PATH` зʼявляється у `W3-P1`, без нього
  неможливі тести `W3-P2`.
- **`timeout=3600` на HTTP-виклику до LLM** — таймаут «на годину» —
  це фактично його відсутність ([service-patterns.md](service-patterns.md)
  — Timeouts Mandatory). Кандидат на обговорення в `W4-P2`
  (monitoring/logs) або `W5` mini-projects.
- **немає retry/backoff** на виклики LLM та фідів — одне моргання мережі
  = пропущений цикл ([service-patterns.md](service-patterns.md) — Retry).
- **`subprocess` із `shell=True`** для системних команд — працює лише
  завдяки жорсткому whitelist; тема для `W4-P3-security-hardening`.
- **глобальний мутабельний стан** (`chat_history` як module-level список)
  — переживе рівно до першого рестарту і ламає тестованість.

## How to Use This Checklist

1. **Учасник W1** — спершу самостійне полювання на баги (`W1-P2`), цей
   файл відкривається **після** спільної звірки знахідок, як підтвердження
   мапи «баг → методика → фаза».
2. **Ведучий** — перевірка повноти: кожен пункт таблиці має відповідати
   рядку в `queue/inventory.tsv`; якщо зʼявився новий навчальний баг —
   спершу фаза в черзі, потім рядок тут.
3. **Команда поза навчанням** — таблиця як шаблон: візьміть свій
   «скрипт за вечір», пройдіться розділами методики і складіть таку саму
   мапу порушень із прив'язкою до фаз власної черги
   (анатомія — [../queue-anatomy/README.md](../queue-anatomy/README.md)).
