# INDEX

<!-- Навігаційний хаб queue. Оновлюється тим самим комітом, що змінює будь-який статус. -->

## Waves

| wave | slug | goal | status |
|---|---|---|---|
| W0 | scope | Визначити структуру Ansible-проєкту (inventory, ролі, fake-дані) без доступу до реального середовища | in-progress |
| W1 | foundation | Inventories dev/prod + роль `common` (netplan, base tools, users/sudo tiers) для Ubuntu 26.04 LTS | in-progress |

## Phases

### W0-scope

| phase | goal | status |
|---|---|---|
| P1-requirements | Зафіксувати вимоги проєкту: різні сервери зі схожою OS, різні застосунки, політика fake-даних на цьому етапі | in-progress |

### W1-foundation

| phase | goal | status |
|---|---|---|
| P1-inventory-common-role | Inventories dev/prod + роль `common`: netplan, chrony/net-tools/zabbix-agent, users з трьома рівнями доступу | in-progress |

## Epics

| epic | goal | status |
|---|---|---|
| — | немає активних епіків | — |

## Counts

<!-- Лічильники задач за статусами; звіряти з inventory.tsv. -->

| status | count |
|---|---|
| done | 0 |
| in-progress | 2 |
| ready | 0 |
| pending | 0 |
| blocked | 0 |
| deferred | 0 |

## Known gaps

<!-- Чесний список того, чого в queue ще нема або що відомо як недопрацьоване. -->

- Реальне середовище (IP, users, паролі, hostnames) не надано — усі приклади й фікстури fake до явної заміни.
- Перелік цільових серверів і застосунків ще не визначено повністю (per-app ролі — наступні фази).
- Ansible Vault — файли не створені, реальних секретів ще немає (див. `W1-foundation/DECISIONS.md` Open items).
- zabbix-agent: адреса сервера моніторингу невідома, лишена unset.
