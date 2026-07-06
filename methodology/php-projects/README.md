# PHP Projects Methodology

Дисципліна роботи з PHP як мовою та з PHP-проєктами як кодовими базами:
залежності, стандарти коду, статичний аналіз, якість Drupal-модулів, нотатки по WordPress.

Останнє оновлення: 2026-06-12.

---

## Where PHP Lives in Our Stack

PHP — це бекенд-шар веб-проєктів:

- **Drupal 11** — основна CMS/фреймворк: сайти, портали, headless-бекенди з JSON:API;
- **WordPress** — зустрічається рідше (успадковані сайти, маркетингові лендінги);
- **Інтеграційні модулі** — кастомний PHP-код, що з'єднує CMS із зовнішніми
  системами (API-клієнти, синхронізації, Drush-команди, чергові обробники);
- **Бібліотеки** — окремі composer-пакети, які перевикористовуються між проєктами.

## Scope: This Section vs `web-projects/`

Розділи навмисно не перетинаються:

| Питання | Де читати |
|---|---|
| Як Drupal інтегрується з React/Vite (JSON:API, IIFE-бандл, лібрарі) | [`../web-projects/`](../web-projects/README.md) |
| ddev-команди, config workflow (`cex`/`cim`), структура модуля з бандлом | [`../web-projects/drupal-conventions.md`](../web-projects/drupal-conventions.md) |
| Контракт JSON:API ↔ React, Vite-налаштування | [`../web-projects/jsonapi-react.md`](../web-projects/jsonapi-react.md) |
| **Дисципліна composer (lock, semver, patches, прод-install)** | [composer-discipline.md](composer-discipline.md) |
| **Стандарти PHP-коду, phpcs/phpstan, типізація 8.x, xdebug** | [code-standards.md](code-standards.md) |
| **Якість Drupal-модуля: DI, config schema, кеш, безпека, тести** | [drupal-module-quality.md](drupal-module-quality.md) |
| **WordPress-специфіка (коротко)** | [wordpress-notes.md](wordpress-notes.md) |

Коротке правило: `web-projects/` — про **інтеграцію шарів** (CMS + фронтенд),
`php-projects/` — про **сам PHP-код і його гігієну**, незалежно від того,
чи є у проєкті React взагалі.

## Documents

| Файл | Призначення |
|---|---|
| [composer-discipline.md](composer-discipline.md) | composer.json/lock: правила, конфлікти, semver, patches, прод |
| [code-standards.md](code-standards.md) | PSR-12 + Drupal coding standards, phpcs/phpstan, типізація PHP 8.x |
| [drupal-module-quality.md](drupal-module-quality.md) | Що відрізняє якісний Drupal 11 модуль від «працює і ладно» |
| [wordpress-notes.md](wordpress-notes.md) | Мінімальна дисципліна для WordPress-проєктів |

## Core Principles

1. **Lock-файл — джерело правди про залежності.** Конфлікт у `composer.lock`
   ніколи не розв'язується автоматично — тільки людиною.
2. **Стандарти перевіряє машина, не рев'юер.** phpcs + phpstan у CI;
   людина на рев'ю дивиться на архітектуру, а не на пробіли.
3. **Усе виконується всередині контейнера** (ddev): composer, drush, phpunit,
   phpcs, phpstan. Хостовий PHP не існує як середовище виконання.
4. **Новий код — суворо типізований.** PHP 8.x дає typed properties, enums,
   readonly, union types — користуємось усім; `declare(strict_types=1)` за замовчуванням.
5. **Безпека не «потім».** Sanitization, render arrays, permissions —
   частина визначення «готово», а не окремий етап.
