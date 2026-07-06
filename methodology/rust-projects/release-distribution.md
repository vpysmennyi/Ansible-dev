# Release & Distribution

Як Rust-проєкт перетворюється з репозиторію на бінарник у користувача:
release-профіль, крос-платформні збірки, версіонування, changelog,
install-шляхи. Передумова будь-якого релізу — всі ворота з
[`quality-discipline.md`](quality-discipline.md) зелені, включно з
`cargo build --release` і `cargo deny check`.

## Release profile

Стандартний профіль команди — однаковий у всіх проєктах
(в workspace — **тільки** в кореневому `Cargo.toml`, у member-ах Cargo
профілі ігнорує):

```toml
[profile.release]
lto = "thin"           # link-time optimization: менший і швидший бінарник
codegen-units = 1      # повільніша збірка, краща оптимізація
strip = true           # без debug-символів; "symbols" — еквівалент
```

- `lto = "thin"` — баланс: майже весь виграш повного LTO за частку часу
  збірки; на `"fat"` переходити лише з виміряною причиною.
- `strip = true` ріже розмір бінарника в рази; для діагностики падінь у
  полі можна тримати окремий профіль `[profile.release-debug]` з
  `debug = true` — але дистрибутується stripped.
- Release-збірка — частина воріт перед релізом, бо оптимізатор інколи
  виявляє те, чого debug-збірка не бачить (а ще — гарантує, що артефакт
  взагалі збирається).

## Cross-platform binaries

Два шляхи, за зростанням церемонії:

**1. Ручні таргети** — поки споживачів мало (внутрішня команда):

```bash
rustup target add x86_64-unknown-linux-gnu aarch64-apple-darwin
cargo build --release --target aarch64-apple-darwin
cargo build --release --target x86_64-unknown-linux-gnu   # з macOS — через cross/zigbuild
```

- бінарник збирається на машині відповідної платформи або через
  [`cross`](https://github.com/cross-rs/cross) /
  `cargo-zigbuild`;
- для Linux-машин без свіжого glibc — таргет `*-unknown-linux-musl`
  (повністю статичний бінарник);
- ключова передумова самодостатності закладається ще в залежностях:
  `rustls-tls` замість системного OpenSSL
  (див. [`project-structure.md`](project-structure.md)) — інакше «один
  файл» раптом вимагає системних бібліотек.

**2. [`cargo-dist`](https://opensource.axo.dev/cargo-dist/)** — коли
зʼявляються зовнішні користувачі: одна команда `cargo dist init` генерує
GitHub Actions-пайплайн, який на git tag збирає матрицю платформ, пакує
архіви, створює GitHub Release з installer-скриптами. Брати, коли ручна
матриця починає зʼїдати час; не починати з нього.

Tauri-member дистрибутується власним механізмом (`tauri build` → платформні
бандли) — це частина desktop-методики
([`../desktop-apps/`](../desktop-apps/)); тут ідеться про чисті
Rust-бінарники.

## Versioning — semver + git tags

- Версія живе в **одному місці**: `[package].version`, а в workspace —
  `[workspace.package].version` з успадкуванням member-ами.
- **Semver чесний**: major — зламаний CLI/API-контракт (прибраний флаг,
  змінений JSON-вивід), minor — нові команди/поля, patch — виправлення.
  Для CLI контрактом є синтаксис команд і структура виводу — їх ламати
  без major не можна, на них завʼязані скрипти й агенти.
- Реліз = коміт підняття версії + анотований тег, що збігається з нею:

```bash
# version у Cargo.toml → 1.2.0, CHANGELOG.md оновлено — в одному коміті
git commit -m "chore(release): v1.2.0"
git tag -a v1.2.0 -m "v1.2.0"
git push origin main v1.2.0
```

- Тег — точка збірки артефактів (вручну або тригер cargo-dist).
  «Версія в Cargo.toml не збігається з тегом» — класична помилка релізу;
  перевірка збігу — частина реліз-чекліста.
- До `1.0.0` — поки контракт плаває; `1.0.0` — це обіцянка стабільності
  поверхні, дається усвідомлено.

## Changelog discipline

`CHANGELOG.md` у корені, формат [Keep a Changelog](https://keepachangelog.com/):

```markdown
# Changelog

## [Unreleased]

## [1.2.0] - 2026-06-12
### Added
- `tool export --format csv` — експорт у CSV для електронних таблиць.
### Fixed
- Падіння на порожній відповіді API при `list --limit 0`.

## [1.1.0] - 2026-05-02
...
```

- Пишеться **для користувача**, не для git-археолога: «що зміниться для
  мене», а не перелік комітів. Внутрішні рефакторинги без видимого
  ефекту в changelog не потрапляють.
- Секція `[Unreleased]` поповнюється разом з фічами (у тому ж PR);
  на релізі вона перейменовується у версію з датою. Так реліз-коміт —
  механічний, а не «згадати все за місяць».
- Кожен запис про зміну CLI-поверхні дзеркалить погоджену специфікацію
  команди (секція `## Surface` у
  [`../cli-tools/quality-gates.md`](../cli-tools/quality-gates.md)).

## Install paths

За зростанням аудиторії:

1. **`cargo install --path .`** — дефолт для розробників і внутрішньої
   команди: збирає release-бінарник у `~/.cargo/bin/` (вже в `PATH`
   у всіх, хто має Rust). Оновлення — `git pull && cargo install --path .`.
2. **Готовий бінарник** — для машин без Rust-тулчейна: артефакт з
   GitHub Release (або зібраний колегою під потрібний таргет) кладеться
   у `~/.local/bin/` чи `/usr/local/bin/`. Тут і окупається статична
   збірка: один файл, без залежностей.
3. **Homebrew formula** — опція для macOS-команди і зовнішніх
   користувачів: окремий tap-репозиторій (`org/homebrew-tools`) з
   формулою, що тягне артефакт релізу за тегом; `cargo-dist` вміє
   генерувати формулу автоматично. Заводити, коли «скачай бінарник»
   починає генерувати питання в підтримку, — не раніше.
4. **crates.io** — лише для свідомо публічних інструментів; внутрішні
   проєкти тримають `publish = false` у `Cargo.toml`, щоб виключити
   випадкову публікацію.

## Release checklist

```
[ ] усі ворота quality-discipline зелені (fmt, clippy, test)
[ ] cargo build --release — збирається; smoke зібраним бінарником
[ ] cargo deny check — без advisories/license-порушень
[ ] version у Cargo.toml піднято за semver, збігається з майбутнім тегом
[ ] CHANGELOG.md: [Unreleased] → [X.Y.Z] - дата
[ ] коміт chore(release) + анотований тег vX.Y.Z, пуш через PR-flow проєкту
[ ] артефакти зібрано під цільові платформи (вручну або cargo-dist)
```
