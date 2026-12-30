# Работа с сетью {params[number=1;position=prefix;anchor=dbaas-network]}

## Использование балансировщика нагрузки {params[number=1.1;position=prefix;anchor=dbaas-network-using]}

Для каждого кластера PG/MySQL создается TCP-балансировщик, который имеет 3 порта. Они указывают на:

- мастер;
- синхронную реплику;
- асинхронную реплику.

## Настройка групп безопасности {params[number=1.2;position=prefix;anchor=dbaas-network-sg-settings]}

Вы можете настроить группы безопасности как при [создании](../../instructions/create#dbaas-create) инстанса БД, так и после его развертывания через [раздел](../../../../networks/vnet/instructions/secgroups#vnet-secgroups) **Виртуальные сети** → **Настройки firewall**.