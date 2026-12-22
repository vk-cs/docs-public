# Шардирование инстанса БД {params[number=1;position=prefix;anchor=dbaas-db-sharding]}

<warn>


Управление шардами доступно только в [конфигурации](../../concepts/work-configs#dbaas-work-configs) **Кластер** для СУБД ClickHouse и MongoDB.

</warn>

## Добавление шарда {params[number=1.1;position=prefix;anchor=dbaas-db-sharding-add]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный инстанс БД.
1. Перейдите в раздел **Базы данных** → **Инстансы баз данных**.
1. Нажмите ![](../../../../assets/more-icon.svg "inline") для нужного инстанса БД и выберите пункт **Добавить шард**.
1. Задайте для добавляемого шарда:

   - название шарда;
   - количество реплик в шарде;
   - тип виртуальной машины;
   - зону доступности;
   - тип диска;
   - размер диска.

1. При необходимости:

   - Только для ClickHouse: включите мониторинг.
   - Включите и настройте автомасштабирование диска.

1. Нажмите кнопку **Расширить кластер**.

</tabpanel>
</tabs>

## Масштабирование шарда {params[number=1.2;position=prefix;anchor=dbaas-db-sharding-scaling]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный инстанс БД.
1. Перейдите в раздел **Базы данных** → **Инстансы баз данных**.
1. Нажмите ![](../../../../assets/more-icon.svg "inline") для нужного шарда инстанса БД и выберите пункт **Масштабировать шард**.
1. Задайте количество хостов в шарде в параметре **Количество узлов**.
1. Нажмите кнопку **Подтвердить**.

</tabpanel>
</tabs>

## Удаление хоста из шарда {params[number=1.3;position=prefix;anchor=dbaas-db-sharding-delete-host]}

Операция доступна только для ClickHouse.

<info>


Единственный хост шарда удалить невозможно.

</info>

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный инстанс БД.
1. Перейдите в раздел **Базы данных** → **Инстансы баз данных**.
1. Нажмите ![](../../../../assets/more-icon.svg "inline") для нужного хоста шарда инстанса БД и выберите пункт **Удалить инстанс**.
1. Нажмите кнопку **Подтвердить**.

</tabpanel>
</tabs>

## Удаление шарда {params[number=1.4;position=prefix;anchor=dbaas-db-sharding-delete-shard]}

Операция доступна только для ClickHouse.

<warn>


Шард будет удален вместе со всеми хостами, входящими в него.

</warn>

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный инстанс БД.
1. Перейдите в раздел **Базы данных** → **Инстансы баз данных**.
1. Нажмите ![](../../../../assets/more-icon.svg "inline") для нужного шарда инстанса БД и выберите пункт **Удалить шард**.
1. Нажмите кнопку **Подтвердить**.

</tabpanel>
</tabs>