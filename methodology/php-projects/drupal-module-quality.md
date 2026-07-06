# Drupal Module Quality

Що відрізняє якісний Drupal 11 модуль від «працює і ладно»: dependency
injection, мінімум hook-ів, схема конфігурації, дисципліна update-хуків,
кешування, безпека, тести.

Останнє оновлення: 2026-06-12.

---

## Module Structure (recap)

Повна структура з прикладом — у
[`../web-projects/drupal-conventions.md`](../web-projects/drupal-conventions.md).
Коротко, скелет модуля `my_module`:

```
my_module/
├── my_module.info.yml           # name, type: module, core_version_requirement: ^11
├── my_module.module             # ТІЛЬКИ hook-реалізації, без бізнес-логіки
├── my_module.routing.yml        # маршрути → контролери
├── my_module.permissions.yml    # власні права
├── my_module.libraries.yml      # css/js-бібліотеки
├── my_module.services.yml       # сервіси модуля
├── drush.services.yml           # ОКРЕМО: тільки Drush-команди
├── my_module.install            # hook_install/hook_update_N
├── config/
│   ├── install/                 # конфіг, що ставиться з модулем
│   └── schema/                  # схема конфігу (обов'язково)
├── src/
│   ├── Controller/
│   ├── Form/
│   ├── Plugin/                  # Block, Field, QueueWorker...
│   ├── Service/                 # бізнес-логіка
│   └── Drush/Commands/
└── tests/src/
    ├── Unit/
    ├── Kernel/
    └── Functional/
```

**Drush-команди — окремий `drush.services.yml`**, не в основному
`*.services.yml`: основний контейнер не повинен залежати від класів Drush,
яких нема на проді після `--no-dev`.

## Dependency Injection over \Drupal::

У класах (`src/`) — **тільки конструкторна ін'єкція**. Статичний фасад
`\Drupal::service()` у класі — це прихована залежність: її не видно
в сигнатурі, її не підмінити в unit-тесті, phpstan її не перевірить.

```php
// ПОГАНО — у класі
$config = \Drupal::config('my_module.settings');

// ДОБРЕ
final class ReportController extends ControllerBase {

  public function __construct(
    private readonly ReportFetcher $fetcher,
    private readonly ConfigFactoryInterface $configFactory,
  ) {}

  public static function create(ContainerInterface $container): static {
    return new static(
      $container->get('my_module.report_fetcher'),
      $container->get('config.factory'),
    );
  }

}
```

- сервіси модуля — у `my_module.services.yml` з `autowire: true`
  де можливо;
- `\Drupal::` допустимий лише там, де контейнер недосяжний:
  процедурні hook-и в `.module`, `hook_update_N()` — і навіть звідти
  одразу делегувати в сервіс.

## Hooks: Thin and Few

`.module`-файл — клей, не логіка. Кожен hook — 1–5 рядків, що делегують
у сервіс:

```php
function my_module_entity_presave(EntityInterface $entity): void {
  \Drupal::service('my_module.report_stamper')->stamp($entity);
}
```

- перш ніж писати hook — перевірити, чи нема event-а, плагіна або сервісної
  декорації, що розв'язує задачу без hook-а;
- D11 поступово переводить hook-и на атрибути `#[Hook]` у класах
  (`src/Hook/`) — для нових модулів це кращий варіант: hook стає
  DI-сервісом і втрачає недоліки процедурного коду.

## Config Schema Is Not Optional

Кожен конфіг-об'єкт модуля має схему в `config/schema/my_module.schema.yml`:

```yaml
my_module.settings:
  type: config_object
  label: 'My module settings'
  mapping:
    api_endpoint:
      type: string
      label: 'API endpoint URL'
    items_per_page:
      type: integer
      label: 'Items per page'
```

Без схеми: конфіг не валідується, не перекладається, kernel-тести
з `strict config schema` падають, а помилки типу («рядок замість числа»)
випливають на проді. Схема пишеться **разом** із `config/install`, не потім.

## Update Hooks Discipline

`hook_update_N()` у `*.install` — одноразова міграція стану БД між релізами:

- номери послідовні (`my_module_update_110001`), **ніколи не редагувати
  вже зарелізений update** — у когось він уже виконався; помилку виправляє
  наступний `N+1`;
- update-хук працює з «голим» Drupal: не покладатися на сервіси свого ж
  модуля нової версії — API могло змінитися; писати максимально низькорівнево;
- довгі операції — через `&$sandbox` (batch), інакше timeout на великих базах;
- зміни **конфігурації** — це config workflow (`cex`/`cim`), не update-хук;
  update-хук — лише для того, що config import зробити не може
  (дані в таблицях, нові поля з даними);
- запуск `drush updatedb` — окреме свідоме рішення людини при деплої,
  не схований крок усередині `drush si`/`drush deploy`
  (див. правила в [`../web-projects/drupal-conventions.md`](../web-projects/drupal-conventions.md)).

## Cacheability: Tags, Contexts, Max-Age

Усе, що рендериться, декларує свою кешованість — інакше або стає
вічно-закешованим сміттям, або вбиває кеш сторінки:

```php
$build = [
  '#theme' => 'report_list',
  '#items' => $items,
  '#cache' => [
    'tags' => ['node_list:report'],        // інвалідація: коли перерахувати
    'contexts' => ['user.permissions'],    // варіація: для кого різний результат
    'max-age' => Cache::PERMANENT,
  ],
];
```

- дані з entity → `$entity->getCacheTags()` у tags;
- результат залежить від користувача/мови/URL → відповідний context,
  а не `max-age: 0`;
- `max-age: 0` — крайній захід, він пробиває діру в кеші всієї сторінки;
- кастомні сервіси, що агрегують дані, повертають
  `CacheableMetadata` разом із результатом, а не «хай викликач здогадається».

## Security Baseline

1. **Render arrays замість сирого HTML.** Жодних `$output .= '<div>' . $value`.
   Render-пайплайн і Twig автоекранують; рядок, зібраний руками, — ні.
   `#markup` фільтрується, `Markup::create()` — лише для вже довірено
   побудованого HTML і це red flag на рев'ю.
2. **Sanitization на вході, escaping на виході.** Текст користувача:
   `Xss::filter()` / text formats на вході там, де зберігаємо HTML;
   `@`/`%` плейсхолдери в `t()` і `$this->t()` на виході —
   ніколи не інтерполювати змінні в рядок перекладу.
3. **БД — тільки через API.** Entity Query / Database API з плейсхолдерами;
   конкатенація SQL заборонена повністю.
4. **Права — через `permissions.yml` + `_permission` у routing.**
   Кожен маршрут має явну вимогу доступу; `_access: 'TRUE'` — лише
   зі свідомим коментарем чому. У коді — `$account->hasPermission()`,
   не перевірка ролей за назвою.
5. **CSRF**: форми через Form API отримують токен автоматично;
   state-changing GET-маршрути — заборонені, або `_csrf_token: 'TRUE'`.

Чек безпеки — частина definition of done модуля, не окремий етап «потім».

## Tests: PHPUnit in ddev

| Тип | База | Що тестує | Швидкість |
|---|---|---|---|
| Unit | `UnitTestCase` | чиста логіка сервісів, без контейнера | мс |
| Kernel | `KernelTestBase` | сервіси + БД + конфіг-схема, без HTTP | секунди |
| Functional | `BrowserTestBase` | маршрути, форми, права — повний стек | десятки секунд |

Практика:

- **kernel-тести — робоча конячка** Drupal-модуля: реальний контейнер
  і БД, але без повільного інсталу сайту на кожен тест;
- functional — по одному на критичний user-facing сценарій
  (маршрут відкривається, право працює, форма зберігає);
- unit — для алгоритмічної логіки, яку винесено в чисті сервіси;
- запуск — усередині ddev:

```bash
ddev exec vendor/bin/phpunit -c web/core web/modules/custom/my_module
```

- kernel-тест із strict config schema безкоштовно перевіряє
  `config/schema` — ще одна причина її писати.

## Checklist

- [ ] Бізнес-логіка в `src/Service`, hook-и — тонкі делегати
- [ ] У класах DI через конструктор; `\Drupal::` тільки в процедурному коді
- [ ] `drush.services.yml` окремо від основного services.yml
- [ ] Кожен конфіг має схему в `config/schema/`
- [ ] Update-хуки: не редагуються після релізу, batch для довгих операцій
- [ ] Render arrays декларують tags/contexts; `max-age: 0` — виняток
- [ ] Маршрути з явними правами; жодного сирого HTML/SQL
- [ ] Kernel-тести на сервіси, ≥1 functional на критичний сценарій
