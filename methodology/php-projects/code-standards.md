# PHP Code Standards

Стандарт коду перевіряє машина, а не рев'юер. Людина на code review дивиться
на архітектуру й логіку; пробіли, порядок use-statement-ів і типи аргументів —
робота phpcs та phpstan у CI.

Останнє оновлення: 2026-06-12.

---

## Baseline: PSR-12 + Drupal Coding Standards

- **Загальний PHP-код** (бібліотеки, скрипти, не-Drupal проєкти) — **PSR-12**.
- **Drupal-код** (модулі, теми) — **Drupal coding standards**: вони суворіші
  за PSR-12 і місцями інші (2 пробіли відступу замість 4, обов'язкові
  docblock-и, свої правила іменування hook-ів). У Drupal-проєкті діє Drupal
  standard, не PSR-12 — змішувати не можна.

Стандарт фіксується конфігом у репозиторії, а не усною домовленістю.

## phpcs: drupal/coder Ruleset

Встановлення (dev-залежність проєкту):

```bash
ddev composer require --dev drupal/coder dealerdirect/phpcodesniffer-composer-installer
```

`phpcs.xml.dist` у корені проєкту:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ruleset name="project">
  <description>PHP CodeSniffer for custom code.</description>

  <file>web/modules/custom</file>
  <file>web/themes/custom</file>

  <arg name="extensions" value="php,module,install,theme,inc,yml"/>
  <arg name="colors"/>
  <arg value="p"/>

  <rule ref="Drupal"/>
  <rule ref="DrupalPractice"/>

  <exclude-pattern>*/node_modules/*</exclude-pattern>
  <exclude-pattern>*/vendor/*</exclude-pattern>
  <exclude-pattern>*/dist/*</exclude-pattern>
</ruleset>
```

Запуск — усередині ddev:

```bash
ddev exec vendor/bin/phpcs              # перевірка
ddev exec vendor/bin/phpcbf             # автофікс того, що фіксується механічно
```

Правила:

- перевіряємо **тільки custom-код** (`modules/custom`, `themes/custom`) —
  contrib і core не наша зона відповідальності;
- `DrupalPractice` додатково до `Drupal`: ловить не лише стиль,
  а й сумнівні практики (глобальні виклики, неправильні t()-плейсхолдери);
- `phpcbf` перед комітом — рев'ю не має бачити стильові правки.

## phpstan: Static Analysis for Drupal

phpstan з розширенням **phpstan-drupal** (розуміє контейнер сервісів,
entity-типи, магію hook-ів) + deprecation rules для майбутніх апгрейдів:

```bash
ddev composer require --dev phpstan/phpstan mglaman/phpstan-drupal \
  phpstan/extension-installer phpstan/phpstan-deprecation-rules
```

`phpstan.neon.dist` у корені:

```neon
parameters:
    level: 6
    paths:
        - web/modules/custom
        - web/themes/custom
    drupal:
        drupal_root: web
```

```bash
ddev exec vendor/bin/phpstan analyse
```

Рівні:

- **новий проєкт / новий модуль — level 6 мінімум** (типи параметрів і
  повернень перевіряються); підвищувати поступово до 8, коли база чиста;
- нижче за level 5 для нового коду не опускатися — це вже не аналіз, а ритуал.

### Baseline for Legacy

Успадкований код із сотнями помилок не блокує впровадження phpstan.
Існуючі помилки заморожуються у baseline, **нові** — забороняються:

```bash
ddev exec vendor/bin/phpstan analyse --generate-baseline
```

Дисципліна baseline:

- `phpstan-baseline.neon` комітиться; CI ганяє phpstan з ним —
  падає лише на нових помилках;
- baseline — **техборг із трендом вниз**: правиш файл — прибери з baseline
  помилки цього файла; розмір baseline ніколи не росте;
- генерувати baseline повторно «щоб CI позеленів» — заборонено:
  це легалізація нових помилок.

## CI Wiring

Обидва інструменти — обов'язкові кроки CI поряд із тестами:

```bash
composer validate --strict
vendor/bin/phpcs
vendor/bin/phpstan analyse
vendor/bin/phpunit
```

Червоний phpcs/phpstan = червоний PR. Винятків «потім поправимо» немає —
саме так baseline-и розповзаються.

## PHP 8.x Typing Discipline

Новий код пише типи скрізь, де мова дозволяє:

```php
<?php

declare(strict_types=1);

namespace Drupal\report_portal\Service;

enum ReportStatus: string {
  case Draft = 'draft';
  case Published = 'published';
}

final class ReportFetcher {

  public function __construct(
    private readonly ClientInterface $httpClient,   // promoted + readonly
    private readonly LoggerInterface $logger,
  ) {}

  public function fetch(int $id): ?Report {         // nullable return, не mixed
    // ...
  }

}
```

- **`declare(strict_types=1)`** — перший рядок кожного нового файла:
  без нього PHP мовчки приводить `'5'` до `5` у типізованих сигнатурах;
- **typed properties** завжди; `mixed` — це відсутність рішення, не тип;
- **enums** замість класів-констант для закритих наборів значень
  (статуси, типи) — phpstan тоді перевіряє повноту `match`;
- **readonly** для всього, що не мутує після конструктора —
  сервіси з DI практично завжди readonly;
- **constructor promotion** — менше шаблонного коду, типи видно в одному місці;
- union types (`int|string`) — чесніше за docblock; nullable (`?Report`)
  замість «поверне false якщо не знайдено».

Обмеження Drupal: процедурні файли (`*.module`, hook-и) historically
не типізовані core-ом — там дотримуємось сигнатур core; вся бізнес-логіка
живе в класах `src/`, де типізація повна
(див. [drupal-module-quality.md](drupal-module-quality.md)).

## Debugging: xdebug in ddev

ddev постачає xdebug вимкненим (він уповільнює все):

```bash
ddev xdebug on       # увімкнути на час дебаг-сесії
ddev xdebug off      # вимкнути одразу після
ddev xdebug status
```

- IDE слухає порт 9003; ddev сам прокидає з'єднання з контейнера на хост;
- xdebug — для покрокового розбору складного стану; для «що тут у змінній»
  швидше дописати тест або `dump()` у тесті;
- увімкнений xdebug у щоденній роботі — головна причина «чомусь усе повільне».

## Checklist

- [ ] `phpcs.xml.dist` + `phpstan.neon.dist` у корені, в git
- [ ] phpcs = `Drupal` + `DrupalPractice`, тільки custom-код
- [ ] phpstan level ≥6 для нового коду, phpstan-drupal підключений
- [ ] Легасі — через baseline; baseline тільки зменшується
- [ ] Обидва інструменти в CI, червоні = блок мерджу
- [ ] Новий файл: `strict_types`, typed properties, readonly DI, enums
- [ ] Усе виконується через `ddev exec` / `ddev composer`, не на хості
