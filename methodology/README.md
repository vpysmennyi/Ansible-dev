# Methodology — методики масштабування підходу

Самодостатній набір методик для команд, які будують власні інструменти
з AI-агентами і масштабують підхід «процес у git». Не залежить від жодної
зовнішньої організації чи приватного репозиторію — все потрібне є тут.

Дві основи:

- **process-in-the-core** — процес проєкту живе в git як черга (`queue/`):
  хвилі → фази → задачі, рішення й правила поряд із кодом.
- **company-in-the-code** — знання та правила команди живуть у репозиторії;
  людина й агент читають ті самі файли.

## Розділи

| Розділ | Що всередині | Починати з |
|---|---|---|
| [`queue-anatomy/`](queue-anatomy/) | Анатомія черги: специфікація, шаблон RULES, еволюція практик, порожні заготовки | `README.md` → `anatomy.md` |
| [`cli-tools/`](cli-tools/) | CLI-інструменти на Rust: структура, конвенції (профілі, формати, секрети), quality gates, стартовий проєкт, self-hosted git CLI (gh-аналог) | `README.md` |
| [`desktop-apps/`](desktop-apps/) | Десктоп: Tauri 2 + Rust + React + Vite + **harness API** — HTTP control plane, через який агенти керують GUI | `README.md` → `harness-api.md` |
| [`web-projects/`](web-projects/) | Веб: Drupal/WordPress + React + Vite — ddev, JSON:API контракт, IIFE-бандл, верифікація | `README.md` |
| [`agent-environment/`](agent-environment/) | Робота з агентами (Claude Code / Antigravity): AI-як-партнер, три рівні правил, делегування (+ deep research), економія токенів (+ правило 500 рядків), resume сесії, worktrees, чеклист розгортання, запити до repo-як-інтелекту | `README.md` → `replication-checklist.md` |
| [`rust-projects/`](rust-projects/) | Загальні практики Rust: структура crate/workspace, два рівні помилок, fmt+clippy+test перед кожним комітом, реліз і дистрибуція | `README.md` |
| [`python-projects/`](python-projects/) | Python: venv завжди, requirements, ruff/pytest, патерни сервісів (graceful shutdown, retry, systemd), чеклист до навчального бота | `README.md` |
| [`php-projects/`](php-projects/) | PHP: composer-дисципліна, phpcs/phpstan, якість Drupal-модулів, нотатки WordPress | `README.md` |
| [`node-typescript/`](node-typescript/) | Node/TS: package.json/lockfile дисципліна, tsconfig strict, патерн «тонка нода — товсте ядро» для інтеграцій | `README.md` |
| [`firmware-embedded/`](firmware-embedded/) | Прошивки: межа generated/власний код, верифікація на залізі як definition of done, ESPHome-шлях | `README.md` |
| [`hardware-pcb/`](hardware-pcb/) | Плати-як-код: KiCad у git, DRC/ERC-gate, fab/procurement-черга з артефактами | `README.md` |
| [`other-stacks.md`](other-stacks.md) | Огляд інших типів проєктів (config-as-code, workflow-автоматизації, 3D/CAD) з позначками зрілості практик | — |

## Як цим користуватись

1. **Новий проєкт** → скопіюй заготовки з `queue-anatomy/templates/`, обери
   стекову методику (cli / desktop / web), розгорни середовище за
   `agent-environment/replication-checklist.md`.
2. **Нова команда** → почни з `agent-environment/`, потім `queue-anatomy/`,
   стекові розділи — за потребою.
3. **Покращив практику** → онови відповідний файл методики **в тому ж коміті**,
   що й проєктний урок (див. update discipline у `queue-anatomy/rules-template.md`).
   Так методики не дрейфують від реальності.

Кожен стековий розділ завершується `starter-template.md` — гіпотетичним
проєктом із його першою чергою, що показує звʼязку методики зі щоденною роботою.
