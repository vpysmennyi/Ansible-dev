# Self-Hosted Git: Gogs/Gitea + gh-аналог CLI для закритих репозиторіїв

> Інфраструктурна практика (kickoff 2026-06-15). Для завдань, що вимагають
> високого рівня безпеки і не можуть жити в хмарі GitHub, репозиторій
> розгортають in-house, а агенти працюють з ним через gh-подібний CLI.

## Idea

Частина роботи не може потрапляти на хмарні сервери (GitHub/Microsoft) з міркувань
безпеки. Рішення — **self-hosted Git** на open-source рушії родини **Gogs/Gitea**
(in-house сервер). Щоб AI-агенти взаємодіяли із закритою системою так само
безперешкодно, як із хмарною, потрібен консольний клієнт із **gh-паритетом**:
ті самі дієслова й формати виводу, змінюється лише хост.

## gh-аналог: `gx` (gogs-cli)

`gx` — клієнт для self-hosted **Gogs**, побудований за принципом GitHub CLI
(`gh`). Концептуально: `gx` для Gogs = `gh` для GitHub = `glab` для GitLab.

| GitHub (`gh`) | Self-hosted (`gx`) | Дія |
|---|---|---|
| `gh auth login\|status` | `gx auth login\|status` | автентифікація (PAT через keyring) |
| `gh repo list\|view\|create\|clone` | `gx repo list\|view\|create\|clone` | репозиторії |
| `gh pr list\|view\|create\|merge\|diff` | `gx pr list\|view\|create\|merge\|diff` | pull requests |
| `gh issue list\|view\|create\|comment` | `gx issue …` | задачі |
| `gh release create\|upload\|download` | `gx release …` | релізи |
| `gh api <path>` | `gx api <path>` | сирий passthrough |

Додатково в `gx` (немає в `gh`): `gx bulk import` (міграція/дзеркалення репо з
GitHub у Gogs), `gx admin {user,org} create`.

Конфіг дзеркалить `gh`: `~/.config/gx/hosts.yml` (PAT по хостах) +
`config.yml` (`default_host`); вибір хоста: `--host` → `GX_HOST` → `default_host`.
Вивід: TTY → таблиця, pipe → JSON-lines (`--json k1,k2` для вибору полів).

## Коли застосовувати

- Закриті/чутливі репозиторії, які не можна тримати у хмарі.
- Однаковий агентний workflow (PR-flow, `api`-запити) незалежно від того, де
  хоститься repo — змінюється лише CLI-бінарник і хост.

> Provenance: `gx` (`gogs-cli`) — окремий проєкт, репо `ITCare-Company/gogs-cli`.
> Тут описано як приклад gh-аналога; деталі контракту — у власному repo інструмента.
> Джерело практики: kickoff 2026-06-15 (SOURCES #11).
