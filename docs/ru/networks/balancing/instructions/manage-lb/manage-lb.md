# Управление балансировщиками нагрузки {params[number=1;position=prefix;anchor=balancing-manage-lb]}

Вы можете управлять балансировщиками нагрузки: просматривать, редактировать и удалять их, манипулировать публичными IP-адресами.

## Просмотр списка балансировщиков нагрузки и информации о них {params[number=1.1;position=prefix;anchor=balancing-manage-lb-list]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Балансировщики нагрузки**.

   Будет отображен список балансировщиков.

1. Нажмите на имя нужного балансировщика.

   Откроется страница с подробной информацией о нем. На этой странице можно также [редактировать](#balancing-manage-lb-edit) параметры балансировщика.

</tabpanel>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Чтобы посмотреть список балансировщиков нагрузки и их идентификаторы, выполните команду:

   ```console
   openstack loadbalancer list
   ```

1. Чтобы посмотреть детальную информацию о балансировщике нагрузки, выполните команду:

   ```console
   openstack loadbalancer show <ID_БАЛАНСИРОВЩИКА>
   ```

   Будет выведена общая информация о балансировщике нагрузки и идентификаторы:

   - `vip_port_id` — идентификатор порта, который используется в качестве виртуального IP-адреса на балансировщике нагрузки. На этот порт можно назначить Floating IP-адрес.
   - `listeners` — список идентификаторов прослушивателей (listener). Эти объекты слушают входящие соединения к балансировщику нагрузки и служат точкой входа для трафика.
   - `pools` — список идентификаторов пулов (pools). Эти объекты служат для группировки конечных потребителей трафика. Потребители выступают участниками (members) пула. Трафик от прослушивателей балансируется между несколькими участниками, входящими в пул, сконфигурированный для прослушивателя.

1. Чтобы посмотреть настройки прослушивателей и их связь с пулами, выполните команду:

   ```console
   openstack loadbalancer listener show <ID_ПРОСЛУШИВАТЕЛЯ>
   ```

1. Чтобы посмотреть настройки пула и список участников этого пула, выполните команду:

   ```console
   openstack loadbalancer pool show <ID_ПУЛА>
   ```

1. Чтобы посмотреть настройки отдельного участника из пула, выполните команду:

   ```console
   openstack loadbalancer member show <ID_ПУЛА> <ID_УЧАСТНИКА>
   ```

   Для участника будет выведена информация, в том числе порт назначения трафика.

</tabpanel>
</tabs>

## Просмотр статусов балансировщиков нагрузки {params[number=1.2;position=prefix;anchor=balancing-manage-lb-statuses]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Балансировщики нагрузки**.

   Отобразится список балансировщиков со [статусами развертывания](../../concepts/lb-statuses#balancing-lb-statuses-provisioning) и [основными статусами состояния](../../concepts/lb-statuses#balancing-lb-statuses-operating-common).

</tabpanel>
<tabpanel>


1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   2. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.
1. Получите список пулов балансировки с их идентификаторами:

   ```console
   openstack loadbalancer pool list
   ```

1. Скопируйте ID нужного пула.
1. Получите информацию о нужном пуле балансировки:

   ```console
   openstack loadbalancer member list <ID_ПУЛА>
   ```
   [Cтатус развертывания](../../concepts/lb-statuses#balancing-lb-statuses-provisioning) находится в столбце `provisioning_status`, а [статус состояния](../../concepts/lb-statuses#balancing-lb-statuses-operating) — в столбце `operating_status`.

</tabpanel>
</tabs>

## Добавление балансировщика нагрузки {params[number=1.3;position=prefix;anchor=balancing-manage-lb-add]}


<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Балансировщики нагрузки**.
1. Нажмите кнопку **Добавить балансировщик** или **Добавить**.
1. Задайте параметры балансировщика:

   - **Название балансировщика**.
   - **Сеть**: сеть и подсеть, в которой будет размещаться балансировщик.

     Балансировщик будет распределять входящий трафик на выбранные сервисы, которые размещены в этой подсети.

     <warn>

     
     Изменить этот параметр позднее невозможно.
     

     </warn>

   - **Зона доступности**: выберите [зону доступности](../../../../start/concepts/architecture#architecture-az) в списке. Для оптимизации и ускорения подключения ВМ к балансировщику размещайте их в одной зоне.
   - **DNS-имя**: (опционально) DNS-имя для балансировщика.
   - **Назначить внешний IP**: если эта опция выбрана, то балансировщику будет назначен публичный IP-адрес, через который он будет доступен из интернета. В противном случае балансировщик будет выступать в качестве внутреннего балансировщика нагрузки. Такой IP-адрес можно [назначить позднее](#balancing-manage-lb-assign-ip).

     Выберите эту опцию, если планируется размещать за балансировщиком сервисы, которые должны быть доступны из интернета.
     Опцию можно выбрать только при условии, что сеть, выбранная ранее, находится за маршрутизатором, который имеет доступ в интернет.

1. Задайте правила балансировки.
1. Нажмите кнопку **Добавить балансировщик**.

</tabpanel>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Выберите сеть и подсеть, в которых будет размещен балансировщик. [Получите идентификатор](../../../../networks/vnet/instructions/net#vnet-net-view) подсети.
1. Выберите [зону доступности](../../../../start/concepts/architecture#architecture-az), в которой будет размещен балансировщик. Чтобы получить список зон доступности, используйте команду:

   ```console
   openstack availability zone list
   ```

   Для оптимизации и ускорения подключения ВМ к балансировщику размещайте их в одной зоне доступности.

1. Создайте балансировщик:

   ```console
   openstack loadbalancer create --name <ИМЯ_БАЛАНСИРОВЩИКА> --vip-subnet-id <ID_ПОДСЕТИ> --availability-zone <ЗОНА_ДОСТУПНОСТИ>
   ```

1. (Опционально) [Назначьте балансировщику внешний IP-адрес](#balancing-manage-lb-assign-ip). Через этот адрес он будет доступен из интернета. В противном случае балансировщик будет выступать в качестве внутреннего балансировщика нагрузки.

   Адрес требуется назначить, если планируется размещать за балансировщиком сервисы, которые должны быть доступны из интернета. Назначить адрес можно только при условии, что сеть для подсети, выбранной ранее, находится за маршрутизатором, который имеет доступ в интернет.

</tabpanel>
</tabs>

## Редактирование имени балансировщика нагрузки {params[number=1.4;position=prefix;anchor=balancing-manage-lb-edit]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Балансировщики нагрузки**.
1. Выполните одно из действий для балансировщика, который нужно отредактировать:

   - Нажмите на имя балансировщика.
   - Нажмите ![ ](../../../../assets/more-icon.svg "inline") для балансировщика и выберите пункт **Редактировать**.

   Откроется страница с подробной информацией о балансировщике.

1. Чтобы изменить имя:

   1. Нажмите на значок карандаша рядом с текущим именем балансирощика.
   1. Задайте новое имя.
   1. Нажмите кнопку **Переименовать**.

</tabpanel>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. [Получите идентификатор](#balancing-manage-lb-list) нужного балансировщика нагрузки.
1. Измените имя балансировщика:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer <ID_БАЛАНСИРОВЩИКА> \
     --name <НОВОЕ_ИМЯ>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer <ID_БАЛАНСИРОВЩИКА> `
     --name <НОВОЕ_ИМЯ>
   ```

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Управление публичными IP-адресами {params[number=1.5;position=prefix;anchor=balancing-manage-lb-ip]}

### Назначить публичный IP-адрес {params[number=1.5.1;position=prefix;anchor=balancing-manage-lb-assign-ip]}

Если сеть балансировщика подключена к маршрутизатору с доступом в интернет, то можно назначить балансировщику публичный (внешний) IP-адрес.

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Балансировщики нагрузки**.
1. Выполните одно из действий:

   - Нажмите на имя нужного балансировщика.

     На странице с подробной информацией о балансировщике нажмите **Назначить внешний IP** в блоке **IP-адреса** → **Внешний**.

   - Нажмите ![ ](../../../../assets/more-icon.svg "inline") для нужного балансировщика и выберите пункт **Назначить внешний IP**.

1. Выберите нужный публичный IP-адрес из списка либо создайте новый.
1. Нажмите кнопку **Подтвердить**.

</tabpanel>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. [Получите идентификатор порта](../../../../networks/vnet/instructions/ports#vnet-ports-view) с Virtual IP для нужного балансировщика нагрузки.
1. [Отвяжите Floating IP-адрес](../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-disassociate) от порта с этим идентификатором.

</tabpanel>
</tabs>

### Отвязать публичный IP-адрес {params[number=1.5.2;position=prefix;anchor=balancing-manage-lb-unlink-ip]}

Если сеть балансировщика подключена к маршрутизатору с доступом в интернет, и балансировщику назначен публичный (внешний) IP-адрес, то этот адрес можно отвязать.

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Балансировщики нагрузки**.
1. Выполните одно из действий:

   - Нажмите на имя нужного балансировщика.

     На странице с подробной информацией о балансировщике нажмите символ **x** рядом с IP-адресом в секции **IP-адреса** → **Внешний**.

   - Нажмите ![ ](../../../../assets/more-icon.svg "inline") для нужного балансировщика и выберите пункт **Отвязать внешний IP**.

1. Нажмите кнопку **Подтвердить**.

</tabpanel>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. [Получите идентификатор порта](../../../../networks/vnet/instructions/ports#vnet-ports-view) с Virtual IP для нужного балансировщика нагрузки.
1. [Отвяжите Floating IP-адрес](../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-disassociate) от порта с этим идентификатором.

</tabpanel>
</tabs>

## Удаление балансировщика нагрузки {params[number=1.6;position=prefix;anchor=balancing-manage-lb-delete]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



Это групповая операция: при необходимости можно удалить сразу несколько балансировщиков нагрузки, выбрав их с помощью флажков.

Для удаления балансировщика:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный балансировщик.
1. Перейдите в раздел **Виртуальные сети** → **Балансировщики нагрузки**.
1. Выполните одно из действий для нужного балансировщика:

   - Выберите с помощью флажка балансировщик, затем нажмите кнопку **Удалить**.
   - Нажмите ![ ](../../../../assets/more-icon.svg "inline") для балансировщика и выберите пункт **Удалить балансировщик**.

1. Подтвердите удаление балансировщика.

</tabpanel>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. [Получите идентификатор](#balancing-manage-lb-list) балансировщика нагрузки.
1. Удалите балансировщик:

   ```console
   openstack loadbalancer delete <ID_БАЛАНСИРОВЩИКА>
   ```

</tabpanel>
</tabs>
