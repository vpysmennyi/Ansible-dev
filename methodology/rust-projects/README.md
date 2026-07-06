# Rust Projects — загальна методика Rust-проєктів

Загальні практики для **будь-якого** Rust-проєкту команди: структура crate
і workspace, дисципліна якості, реліз та дистрибуція. Методика виведена з
кількох реальних внутрішніх інструментів (CLI для self-hosted git-сервісу,
календарний CLI, CLI + Tauri-компаньйон для notebook-сервісу) — тут зібрано
те, що в них спільне і стекового виду не залежить.

## When Rust

Rust — дефолтний вибір, коли інструмент має жити роками і запускатись тисячі
разів:

- **CLI-інструменти** — один самодостатній бінарник, без рантайму та
  системних залежностей (rustls замість OpenSSL), миттєвий старт.
- **Демони і фонові сервіси** — довгоживучі процеси, де borrow checker і
  типізовані помилки окупаються відсутністю нічних інцидентів.
- **Desktop-бекенд** — Rust-ядро за Tauri 2: webview малює UI, Rust тримає
  стан, локальний HTTP-harness і доступ до системи.
- **Перформанс-критичне** — парсинг великих обсягів, мережеві проксі,
  обчислення, де GC-пауза або інтерпретатор стають вузьким місцем.

Коли Rust **не** перший вибір: одноразові скрипти (bash/python швидше за
ітерацією), web-CMS-проєкти (див. [`../web-projects/`](../web-projects/)),
прототипи з невизначеним API, які переписуватимуться щотижня.

**Embedded Rust**: поки що не охоплено цією методикою — наявні embedded-проєкти
команди (STM32) написані на C через PlatformIO/CubeMX. Якщо зʼявиться
проєкт на embedded Rust (`no_std`, embassy/RTIC) — розділ буде розширено.

## Contents

| Файл | Про що |
|---|---|
| [`project-structure.md`](project-structure.md) | Бінарний crate vs workspace, Cargo.toml-дисципліна, два рівні error handling, `lib.rs` vs `main.rs` |
| [`quality-discipline.md`](quality-discipline.md) | Залізне правило fmt + clippy + test перед кожним комітом, типи тестів, анонімні фікстури, CI-скелет |
| [`release-distribution.md`](release-distribution.md) | Release-профіль, крос-платформні бінарники, semver + git tags, changelog, install-шляхи |

## Related sections

- [`../cli-tools/`](../cli-tools/) — **CLI-специфіка**: дерево команд clap,
  профілі та конфіги, формати виводу (table/json/tsv), секція `## Surface`,
  стартовий шаблон CLI-проєкту. Цей розділ її не дублює — тут лише те, що
  спільне для всіх Rust-проєктів.
- [`../desktop-apps/`](../desktop-apps/) — Tauri 2 + Rust + React:
  harness API, керування GUI агентами. Rust-частина Tauri-проєкту живе за
  правилами цього розділу (workspace member, ті самі quality gates).
- [`../queue-anatomy/`](../queue-anatomy/) — процесна рамка (черга, фази,
  RULES), у якій ведеться будь-який Rust-проєкт.
