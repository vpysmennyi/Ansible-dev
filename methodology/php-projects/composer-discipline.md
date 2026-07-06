# Composer Discipline

Composer — єдиний механізм керування залежностями у PHP-проєктах.
Правила нижче — це різниця між відтворюваним білдом і «на проді чомусь інша версія».

Останнє оновлення: 2026-06-12.

---

## composer.json + composer.lock: Both in Git

- `composer.json` — **намір**: які пакети і в яких діапазонах версій потрібні.
- `composer.lock` — **факт**: точні версії, хеші та дерево залежностей,
  з якими проєкт реально працює і протестований.

Обидва файли завжди комітяться. Проєкт без `composer.lock` у git —
не проєкт, а лотерея: кожен `composer install` може дати інший набір версій.

```bash
# правильний цикл
composer require drupal/webform        # змінює composer.json + composer.lock
git add composer.json composer.lock    # обидва, завжди разом
```

Якщо в diff змінився лише один із двох файлів — це сигнал помилки:
або хтось редагував `composer.json` руками без `composer update`,
або lock згенеровано не з цього `composer.json`. Перевірка:

```bash
composer validate --strict     # схема json + чи lock синхронний з json
```

`composer validate --strict` — обов'язковий крок CI і pre-commit:
ловить розсинхрон lock/json, невалідні constraint-и та попередження схеми.

## Lock Conflicts: Never Auto-Resolve

**Конфлікт у `composer.lock` ніколи не розв'язується автоматично** —
ні вручну редагуванням файлу, ні `git checkout --theirs/--ours`, ні AI-агентом.
Це **ескалація людині**, без винятків.

Чому: lock — згенерований артефакт із внутрішнім `content-hash` і
взаємопов'язаним деревом залежностей. «Зшитий» руками lock може пройти
`composer install` локально і розвалити прод (несумісні транзитивні залежності,
невідповідний hash, пропущені пакети).

Єдиний коректний шлях розв'язання (виконує людина, що розуміє обидві гілки змін):

```bash
git checkout main -- composer.lock        # 1. взяти базовий lock як відправну точку
# 2. переконатися, що composer.json містить ОБИДВІ зміни (json мерджиться як текст)
ddev composer update --lock               # 3a. якщо змінювались лише метадані
ddev composer update vendor/package       # 3b. або точково перегенерувати потрібні пакети
composer validate --strict                # 4. перевірити синхронність
```

Агент, що зустрів конфлікт lock-файла: зупинитися, описати обидві сторони
конфлікту, передати людині. Це правило з категорії незворотних помилок.

## Version Constraints: ^ vs ~

| Constraint | Дозволяє | Коли вживати |
|---|---|---|
| `^2.3` | `>=2.3.0 <3.0.0` — будь-який minor/patch | **За замовчуванням** для бібліотек, що тримають semver |
| `~2.3` | `>=2.3 <3.0` (еквівалент `^2.3` для двох цифр) | рідко; легко сплутати з `~2.3.0` |
| `~2.3.0` | `>=2.3.0 <2.4.0` — лише patch | пакети, що ламають API в minor-релізах |
| `2.3.1` | рівно ця версія | тимчасовий пін через відомий регрес — з коментарем-причиною |
| `^4 \|\| ^5` | будь-який із мажорів | перехідні періоди (наприклад, `drush/drush: "^12 \|\| ^13"`) |

Правила:

- стандарт — caret (`^`): отримуємо security/bugfix-оновлення без зламу API;
- жорсткий пін (`11.0.13`, `3.0.3`) — лише свідомо: відомий баг новішої версії
  або вимога синхронності кількох пакетів; причина — коментарем у PR або
  в `DECISIONS.md`;
- `dev-*` гілки (`dev-main`, `dev-3.x as 1.31`) — крайній захід для ще не
  зрелізених фіксів; кожен такий запис — кандидат на заміну стабільним релізом,
  тримати їх список коротким і періодично ревізувати;
- alias (`dev-branch as 2.0`) — коли інший пакет вимагає версійний constraint
  від пакета, який ми беремо з гілки.

## Patches via cweagans/composer-patches

Правки до contrib-коду — **ніколи не в `vendor/` чи `web/modules/contrib/`
напряму** (зітреться наступним `composer install`). Тільки через патчі:

```json
{
    "require": {
        "cweagans/composer-patches": "^1.7 || ^2"
    },
    "extra": {
        "enable-patching": true,
        "patches": {
            "drupal/webform": {
                "Issue #3456789: Fix token replacement in email handler":
                    "https://www.drupal.org/files/issues/2026-05-01/webform-token-3456789-4.patch"
            }
        }
    }
}
```

Дисципліна патчів:

- ключ патча — людиночитний опис **із посиланням на issue** (номер у тексті);
- джерело — стабільний URL (drupal.org issue file) або локальний файл у
  `patches/` репозиторію — НЕ raw-лінк на чужу гілку, що може зникнути;
- кожен патч — техборг: при оновленні пакета перевіряти, чи патч уже влитий
  upstream, і прибирати;
- патч не наклався при install → білд **падає**, це правильно: мовчазно
  пропущений патч гірший за зламаний білд.

## Production Install

На проді та в CI-білді деплой-артефакта:

```bash
composer install --no-dev --optimize-autoloader --no-interaction
```

- `install`, не `update` — прод ставить рівно те, що в lock; `composer update`
  на проді заборонений;
- `--no-dev` — без dev-залежностей (phpunit, phpcs, phpstan, drush-dev-тулзи):
  менший артефакт, менша поверхня атаки;
- `--optimize-autoloader` — classmap-автолоадер замість динамічного пошуку
  файлів: відчутно швидше на великих кодових базах типу Drupal;
- `--no-interaction` — білд не повинен чекати відповіді на питання.

Наслідок для коду: **runtime-код не може залежати від dev-пакетів.**
Якщо клас із `require-dev` потрібен у проді — пакет переїжджає в `require`.

## Private Packages via repositories

Власні модулі/бібліотеки, що перевикористовуються між проєктами,
підключаються через секцію `repositories`:

```json
{
    "repositories": [
        { "type": "composer", "url": "https://packages.drupal.org/8" },
        { "type": "vcs", "url": "git@github.com:our-org/internal-library.git" },
        { "type": "path", "url": "../shared-modules/*", "options": { "symlink": true } }
    ]
}
```

- `vcs` — приватний git-репозиторій; доступ через SSH-ключі/deploy keys,
  **ніколи** токени в URL усередині `composer.json`;
- `path` — локальна розробка пакета поряд із проєктом (symlink);
  у CI/прод такий запис або відсутній, або вказує на реальну копію;
- порядок секції має значення: composer шукає пакети зверху вниз —
  приватні джерела вище за packagist;
- креденшіали — в `auth.json` поза git (`.gitignore`) або через
  `COMPOSER_AUTH` env у CI.

Drupal-специфіка: плагіни composer (installers, scaffold, patches) працюють
лише якщо явно дозволені в `config.allow-plugins` — нові плагіни додаються
туди свідомо, бо плагін виконує довільний код при install.

## Where Commands Run

`composer` виконується **тільки всередині ddev** (`ddev composer ...`):
версія PHP і розширення в контейнері збігаються з продом, хостові — ні.
Деталі середовища — у [`../web-projects/drupal-conventions.md`](../web-projects/drupal-conventions.md).

## Checklist

- [ ] `composer.json` + `composer.lock` комітяться разом, завжди
- [ ] `composer validate --strict` зелений у CI
- [ ] Конфлікт lock → ескалація людині, без автомерджу
- [ ] Constraints — `^` за замовчуванням; кожен пін має задокументовану причину
- [ ] Патчі — через composer-patches, з issue-лінком, періодична ревізія
- [ ] Прод: `install --no-dev --optimize-autoloader`, ніколи `update`
- [ ] Приватні repo — через SSH/`auth.json`, без токенів у `composer.json`
