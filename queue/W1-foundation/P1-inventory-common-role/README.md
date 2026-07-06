## Goal

Dev/prod inventories існують і роль `common` для Ubuntu 26.04 LTS покриває
мережу (netplan), базові інструменти (chrony+TZ, net-tools, zabbix-agent)
і трирівневий доступ користувачів (admin/user/service_admin) — з fake-даними
замість реального середовища.

## Inputs

- `queue/W1-foundation/DECISIONS.md` — зафіксовані архітектурні рішення.
- `queue/RULES.md` — security-правила (fake-фікстури, без секретів).
- `methodology/queue-anatomy/anatomy.md` — формат фази.

## Activities

- Створити `inventories/dev/` і `inventories/prod/`: `hosts.yml`,
  `group_vars/all.yml` (users, system_timezone), `host_vars/*.yml`
  (fake IP/gateway/DNS/routes у RFC5737-діапазонах).
- Роль `roles/common/`: `defaults`, `handlers`, `tasks/{main,network,packages,users}.yml`,
  `templates/netplan.yaml.j2` + sudoers-шаблони.
- Кореневі файли: `ansible.cfg`, `requirements.yml`, `site.yml`.
- `ansible-lint` + `--syntax-check` як перевірка.

## Deliverables

- Робочий скелет інвентарів і ролі `common`, що проходить `--syntax-check`
  і `ansible-lint` без помилок.
- Усі креденшіали/IP у прикладах — очевидно fake.

## Status

in-progress

## Out of scope

- Ansible Vault-файли (немає реальних секретів — див. Open items у DECISIONS.md).
- Ролі для конкретних застосунків (по одному додатку на сервер) — наступні фази.
- Реальні дані середовища (IP, hostname, ключі, DNS/zabbix-адреси).
- Netplan VLAN-тегування — VLAN вважається вже налаштованим на рівні мережі.
