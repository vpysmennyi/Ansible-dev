# Drupal Conventions

Конвенції роботи з Drupal-проєктами (Drupal 11). Мета — щоб людина чи AI-агент,
відкривши проєкт уперше, працювали однаково передбачувано: одне середовище,
один config workflow, одна структура модуля.

---

## Local Environment: ddev

Локальне середовище — **ddev** (надбудова над Docker). Жодних локальних PHP/MySQL,
жодних «у мене працює»: усе всередині контейнерів.

### Base commands

```bash
ddev start                  # підняти проєкт
ddev stop                   # зупинити
ddev describe               # URL сайту, порти, версії
ddev ssh                    # shell усередині web-контейнера
```

### Drush (через ddev)

```bash
ddev drush en <module> -y   # увімкнути модуль
ddev drush cr               # cache rebuild — після будь-якої зміни коду/шаблонів
ddev drush cex -y           # config export — після будь-якої зміни в UI
ddev drush cim -y           # config import — після pull чужих змін
ddev drush uli              # одноразове посилання для входу адміністратором
```

### Composer (через ddev)

```bash
ddev composer require drupal/<module>
ddev composer install
ddev composer validate --strict
```

**Правило: `drush` і `composer` запускаються ТІЛЬКИ всередині ddev**
(`ddev drush ...`, `ddev composer ...` або з-під `ddev ssh`).
Запуск на хості дає іншу версію PHP, інші розширення й «плаваючі» баги,
які потім ніхто не може відтворити.

---

## Config Workflow

Drupal зберігає конфігурацію (типи контенту, поля, view, права, налаштування
модулів) у YAML-файлах каталогу `config/`. Це такий самий код, як PHP.

**Залізне правило:** будь-яка зміна в адмін-UI → **одразу** експорт:

```bash
ddev drush cex -y
```

- Каталог `config/` **комітиться разом із кодом**, у тому самому коміті,
  що й функціональність, якої ця конфігурація стосується.
- Перед комітом — обов'язково переглянути, що саме змінилося:

```bash
git diff config/
```

  Якщо у diff є зміни, яких ви не робили свідомо (чужий UUID, випадково
  зачеплене view, зміна мовних налаштувань) — розібратися **до** коміту,
  а не «закомітити, потім подивимось».

- Після `git pull`, якщо змінився `config/`:

```bash
ddev composer install
ddev drush cim -y
ddev drush cr
```

Несинхронізований config — головне джерело «привидів» у Drupal-проєктах:
локально працює, на стейджі ні, бо хтось наклацав у UI і не зробив `cex`.

---

## composer.lock Rules

- `composer.lock` — **ніколи не редагувати руками**. Цей файл генерується
  composer'ом; ручна правка ламає хеші й цілісність дерева залежностей.
- **Конфлікт у `composer.lock` при merge/rebase — ескалація людині.**
  Агент не «вирішує» такий конфлікт самостійно (ані ручним злиттям, ані
  сліпим `composer update`): рішення про те, чию версію залежностей брати
  й чи перегенеровувати lock, ухвалює людина.
- Після будь-якої зміни залежностей:

```bash
ddev composer validate --strict
```

  і переконатися, що команда завершилась без помилок, перед комітом.

---

## Prohibitions

Категоричні заборони — порушення кожної з них уже коштувало комусь
зламаного продакшену:

1. **Ніколи `composer update` на проді.** На прод-середовищі дозволено лише:

   ```bash
   composer install --no-dev --optimize-autoloader
   ```

   `update` змінює версії залежностей у момент деплою — отримуєте на проді
   код, якого ніхто не тестував.

2. **Не запускати dev-сервер за людину.** `npm run dev` / `vite dev` —
   відповідальність людини: процес займає термінал і вимагає бачити
   споживання ресурсів. Агент готує все для запуску і повідомляє команду,
   але не запускає її сам.

3. **У config-driven проєктах не запускати `drush updatedb` всередині
   `drush si` чи `drush deploy` без рішення людини.** Database updates можуть
   конфліктувати з імпортом конфігурації; порядок (updatedb до чи після cim,
   чи взагалі пропустити) — рішення людини для конкретного релізу.

---

## Drupal 11 Custom Module Structure

Кастомні модулі живуть у `web/modules/custom/<module_name>/`.
Еталонна структура (на прикладі модуля `report_portal`):

```
report_portal/
├── report_portal.info.yml          # метадані модуля: name, type, core_version_requirement
├── report_portal.module            # hook-реалізації (тільки hooks, без бізнес-логіки)
├── report_portal.routing.yml       # маршрути → контролери
├── report_portal.permissions.yml   # власні права доступу
├── report_portal.libraries.yml     # JS/CSS-бібліотеки (включно з React-бандлом)
├── drush.services.yml              # РЕЄСТРАЦІЯ Drush-команд — окремий файл!
├── src/
│   ├── Controller/                 # контролери маршрутів
│   ├── Form/                       # форми (Form API)
│   ├── Plugin/                     # блоки, поля, інші плагіни
│   ├── Access/                     # власні access checkers
│   └── Drush/
│       └── Commands/               # класи Drush-команд
├── templates/                      # Twig-шаблони (зокрема контейнер для React)
├── js/                             # ЗІБРАНИЙ Vite-бандл (артефакт збірки, комітиться)
└── css/                            # зібрані стилі бандла
```

Ключові домовленості:

- **Drush-команди — окремий `drush.services.yml`** (не загальний
  `*.services.yml`) + класи в `src/Drush/Commands/`. У Drupal 11 це
  обов'язкова конвенція для коректної реєстрації команд.
- `js/` і `css/` містять **зібраний** фронтенд-бандл і **комітяться** —
  деплой Drupal-модуля не повинен залежати від наявності Node.js на сервері.
  Сирці React живуть поруч (див. [starter-template.md](starter-template.md))
  і збираються Vite у ці каталоги.
- `.module`-файл — лише тонкі hook'и; логіка — у класах `src/`.
- Один коміт = код + зібраний бандл + `config/`, що до них належить
  (атомарність: checkout будь-якого коміту дає робочий стан).

---

## See Also

- [jsonapi-react.md](jsonapi-react.md) — як модуль віддає API і вбудовує React
- [verification.md](verification.md) — що перевірити перед комітом і merge
