# WordPress Notes

Мінімальна дисципліна для випадків, коли проєкт — на WordPress
(успадковані сайти, лендінги). Це не повна методика — лише те,
без чого WP-код стає неремонтопридатним. Інтеграція WP + React —
у [`../web-projects/README.md`](../web-projects/README.md).

Останнє оновлення: 2026-06-12.

---

## Plugin Structure

Кастомний код — у плагіні, не в `functions.php` теми (тема — про вигляд,
зміна теми не повинна ламати функціональність):

```
my-plugin/
├── my-plugin.php            # головний файл: header-коментар + bootstrap
├── includes/                # класи (PSR-4 через composer autoload)
│   ├── class-rest-routes.php
│   └── class-report-fetcher.php
├── assets/
│   ├── js/
│   └── css/
└── uninstall.php            # прибирання options/таблиць при видаленні
```

- головний файл — лише header, константи, реєстрація хуків; логіка в класах;
- свій неймспейс/префікс на всьому глобальному (функції, options,
  transients, hooks): у WP один глобальний простір імен на всі плагіни;
- активація/деактивація через `register_activation_hook()`;
  чистка за собою — в `uninstall.php`.

## Assets: wp_enqueue Only

Скрипти й стилі — **тільки** через `wp_enqueue_script()` /
`wp_enqueue_style()`, ніколи `<script src>` у шаблоні:

```php
add_action('wp_enqueue_scripts', function (): void {
  wp_enqueue_script(
    'my-plugin-app',
    plugins_url('assets/js/app.js', MY_PLUGIN_FILE),
    [],                 // залежності ('jquery', 'wp-element'...)
    MY_PLUGIN_VERSION,  // версія = cache busting
    ['in_footer' => true]
  );
  wp_localize_script('my-plugin-app', 'myPluginData', [
    'restUrl' => esc_url_raw(rest_url('my-plugin/v1/')),
    'nonce'   => wp_create_nonce('wp_rest'),
  ]);
});
```

Це дає дедуплікацію залежностей, версіонування і можливість іншим
плагінам/темі коректно взаємодіяти з вашими ассетами.

## Security: Nonces / Sanitize / Escape

Той самий принцип, що в Drupal (sanitize на вході, escape на виході),
але руками — WP не має render-пайплайна, який екранує за вас:

1. **Nonces + capability на кожній дії.** Будь-який обробник форми/AJAX/REST:

```php
if (!wp_verify_nonce($_POST['_wpnonce'] ?? '', 'my_plugin_action')
    || !current_user_can('manage_options')) {
  wp_die('Forbidden', 403);
}
```

   Nonce — захист від CSRF, capability — авторизація; потрібні **обидва**.

2. **Sanitize на вході:** `sanitize_text_field()`, `sanitize_email()`,
   `absint()`, `wp_kses_post()` для HTML — на кожному `$_POST`/`$_GET`.
3. **Escape на виході:** `esc_html()`, `esc_attr()`, `esc_url()` —
   у точці виводу, навіть для «своїх» даних.
4. **БД — `$wpdb->prepare()`** з плейсхолдерами; конкатенація SQL заборонена.

## Composer for WordPress

Стандартний WP composer не використовує — для проєктної дисципліни
(lock у git, версіоновані плагіни) беремо **roots/bedrock**:

- core, плагіни й теми — composer-залежності через wpackagist;
- структура: `web/app/plugins|themes`, конфіг через `.env`;
- вся дисципліна з [composer-discipline.md](composer-discipline.md)
  застосовується як є: lock у git, конфлікти — людині,
  `install --no-dev` на проді.

Якщо успадкований сайт без composer — мінімум: версії плагінів
зафіксовані в документі, оновлення через staging, кастомний код у git.

## Discipline Delta vs Drupal

| Аспект | Drupal | WordPress |
|---|---|---|
| Залежності | composer — стандарт | composer лише через bedrock; інакше — ручний облік |
| Конфіг у git | `cex`/`cim`, повний workflow | нема еквівалента; options живуть у БД — зміни документувати |
| Сервіси/DI | контейнер, services.yml | нема контейнера — DI руками через конструктори класів |
| Екранування | render arrays/Twig автоекранують | повністю ручне (`esc_*`) — більше місць для помилки |
| Стандарт коду | Drupal coding standards (phpcs) | WordPress Coding Standards (`wp-coding-standards/wpcs` для phpcs) |
| Тести | PHPUnit kernel/functional у core | `wp-env`/`wp-phpunit`, помітно менш зручно |
| Оновлення коду | update hooks, версіоновані | activation hooks + ручні міграції |

Висновок: у WP дисципліна тримається на самообмеженні розробника,
бо фреймворк її не нав'язує. Тому phpcs (WPCS) + phpstan
(рівень нижчий, ніж для Drupal — реалістично 4–5 через глобальну магію WP)
у CI — ще важливіші, ніж у Drupal.
