# Группы безопасности {params[number=1;position=prefix;anchor=vnet-secgroups]}

Группа безопасности — это набор настраиваемых разрешающих правил прохождения трафика, которые возможно назначать на порты инстансов.

## Просмотр списка групп безопасности и информации о них {params[number=1.1;position=prefix;anchor=vnet-secgroups-view]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Настройки firewall**.

   Будет отображен список групп безопасности.

1. Нажмите на имя группы безопасности.

   Откроется страница с подробной информацией о ней.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Чтобы посмотреть список групп безопасности, выполните команду:

   ```console
   openstack security group list
   ```

1. Чтобы посмотреть детальную информацию о группе безопасности, выполните команду:

   ```console
   openstack security group show <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
   ```

1. Чтобы просмотреть правила группы безопасности:

   ```console
   openstack security group rule list --long <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
   ```

</tabpanel>
</tabs>


## Создание группы безопасности {params[number=1.2;position=prefix;anchor=vnet-secgroups-add]}

<warn>


Идентификатор группы отображается не во всех сервисах платформы. Создавайте группы с уникальными именами, чтобы в дальнейшем их было просто идентифицировать.

</warn>

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Настройки firewall**.
1. Нажмите кнопку **Добавить**.
1. Введите имя группы безопасности.
1. Добавьте описание.
1. Нажмите **Создать группу**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Просмотрите группы безопасности в проекте:

   ```console
   openstack security group list
   ```

1. Получите информацию о группе безопасности:

   ```console
   openstack security group show <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
   ```

1. Создайте группу безопасности:

   ```console
   openstack security group create --description <ОПИСАНИЕ_ГРУППЫ> <НАЗВАНИЕ_НОВОЙ_ГРУППЫ>
   ```

</tabpanel>
</tabs>

## Редактирование имени и описания группы безопасности {params[number=1.3;position=prefix;anchor=vnet-secgroups-edit]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Настройки firewall**.
1. Нажмите на имя группы безопасности.

   Откроется страница с подробной информацией о ней.

1. Нажмите на значок карандаша рядом с именем группы безопасности.

   Отредактируйте имя и (при необходимости) описание группы безопасности.

1. Нажмите кнопку **Сохранить**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.

1. Чтобы изменить описание и название группы безопасности, выполните команду:

   ```console
   openstack security group set --description <ОПИСАНИЕ_ГРУППЫ_БЕЗОПАСНОСТИ> --name <ИМЯ_ГРУППЫ_БЕЗОПАСНОСТИ> <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
   ```

</tabpanel>
</tabs>

## Добавление правила {params[number=1.4;position=prefix;anchor=vnet-secgroups-add-rule]}

Правило группы безопасности — это набор параметров, определяющих условия прохождения трафика. Правила добавляются к группам безопасности, которые в свою очередь применяются для портов инстансов.

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Настройки firewall**.
1. Нажмите на имя группы безопасности.
1. В блоке **Входящий трафик** и **Исходящий трафик** нажмите **+ Добавить правило**.
1. Выберите тип трафика (SSH, HTTP, HTTPS и т.д). При выборе некоторых типов, остальные параметры правила будут преднастроены или недоступны.
1. Укажите нужный протокол.
1. Укажите порт, через который будет разрешен трафик.
1. В разделе **Удаленный адрес** укажите адрес, для которого выбранный тип трафика будет разрешен:

   <tabs>
   <tablist>
   <tab>Все IP-адреса</tab>
   <tab>Диапазон IP-адресов</tab>
   <tab>Группа безопасности</tab>
   </tablist>
   <tabpanel>
   
   
      
   Правило будет разрешать трафик для всех IP-адресов.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   Правило будет разрешать трафик только для указанного IP-адреса:

   1. В появившемся поле укажите IP-адрес узла или подсети с маской в формате `0.0.0.0/0`.
   1. (Опционально) Чтобы разрешить трафик для вашего устройства, нажмите **Использовать мой IP**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   Правило будет разрешать обмен трафиком с узлами, для которых назначена указанная группа безопасности.

   В появившемся поле выберите группу безопасности.

   
   
   </tabpanel>
   </tabs>

1. (Опционально) Нажмите **Добавить описание** и в появившимся поле опишите новое правило.
1. Нажмите **Сохранить правило**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Просмотрите список правил группы:

   ```console
   openstack security group rule list --long <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
   ```

1. Создайте правило:

   ```console
   openstack security group rule create <АРГУМЕНТЫ> <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
   ```

   Доступные аргументы команды создания правила:

   - `--remote-ip` — указывает адрес, с которого может осуществляться подключения (в формате CIDR).
   - `--remote-group` — указывает группу, инстансы которой могут быть источником трафика.
   - `--dst-port` — порт назначения, требуется для TCP и UDP протоколов.
   - `--protocol` — протокол, возможно указание названия, номера или разрешение всех протоколов (any).
   - `--description` — произвольное описание.
   - `--icmp-type` — тип ICMP.
   - `--icmp-code` — код ICMP.
   - `--ingress` — применить правило для входящего трафика.
   - `--egress` — применить правило для исходящего трафика.
   - `--ethertype` — тип протокола сетевого уровня, поддерживается только `--ethertype IPv4`.

</tabpanel>
</tabs>

## Удаление правила {params[number=1.5;position=prefix;anchor=vnet-secgroups-delete-rule]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Настройки firewall**.
1. Нажмите на имя группы безопасности.
1. Нажмите на значок корзины в строке с ВМ, на которые назначено нужное правило.
1. Нажмите кнопку **Подтвердить**.
1. Нажмите ![ ](../../../../assets/more-icon.svg "inline") для правила, которое требуется удалить, и выберите пункт **Удалить**.
1. Нажмите кнопку **Подтвердить**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Чтобы посмотреть детальную информацию для правила, выполните команду:

   ```console
   openstack security group rule show <ID_ПРАВИЛА>
   ```

1. Чтобы удалить правило, выполните команду:

   ```console
   openstack security group rule delete <ID_ПРАВИЛА>
   ```

</tabpanel>
</tabs>

## Назначение группы на инстанс {params[number=1.6;position=prefix;anchor=vnet-secgroups-instance-add-sg]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Настройки firewall**.
1. Нажмите на имя группы безопасности.
1. В разделе **Виртуальные машины с группой правил** нажмите **Добавить виртуальную машину**.
1. Выберите инстансы, к которым будет добавлена группа.
1. Нажмите **Добавить группу правил**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Выполните команду:

   ```console
   openstack server add security group <ID_ИНСТАНСА> <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
   ```

</tabpanel>
</tabs>

## Назначение группы на порт {params[number=1.7;position=prefix;anchor=vnet-secgroups-port-set-sg]}


<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. [Получите имя или идентификатор](../../../../networks/vnet/instructions/ports#vnet-ports-view) нужного порта.
1. [Получите имя или идентификатор](../../../../networks/vnet/instructions/secgroups#vnet-secgroups-view) нужной группы безопасности.
1. Назначьте группу безопасности на порт:

   ```console
   openstack port set --security-group <ИМЯ_ИЛИ_ID_ГРУППЫ> <ИМЯ_ИЛИ_ID_ПОРТА>
   ```

</tabpanel>
</tabs>


## Отвязка группы от инстанса {params[number=1.8;position=prefix;anchor=vnet-secgroups-instance-remove-sg]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Настройки firewall**.
1. Нажмите на имя группы безопасности.
1. В разделе **Виртуальные машины с группой правил** наведите мышь на строку инстанса.
1. Нажмите значок корзины.
1. Нажмите кнопку **Подтвердить**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Выполните команду:

   ```console
   openstack server remove security group <ID_ИНСТАНСА> <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
   ```

</tabpanel>
</tabs>

## Отвязка группы от порта {params[number=1.9;position=prefix;anchor=vnet-secgroups-port-unset-sg]}


<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. [Получите имя или идентификатор](../../../../networks/vnet/instructions/ports#vnet-ports-view) нужного порта.
1. [Получите имя или идентификатор](../../../../networks/vnet/instructions/secgroups#vnet-secgroups-view) нужной группы безопасности.
1. Отвяжите от порта:

   <tabs>
   <tablist>
   <tab>Одну группу безопасности</tab>
   <tab>Все группы безопасности</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack port unset --security-group <ИМЯ_ИЛИ_ID_ГРУППЫ> <ИМЯ_ИЛИ_ID_ПОРТА>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack port set --no-security-group <ИМЯ_ИЛИ_ID_ПОРТА>
   ```

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>


## Удаление группы безопасности {params[number=1.10;position=prefix;anchor=vnet-secgroups-delete]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



<warn>


Группа не может быть удалена до тех пор, пока есть порты, которые используют эту группу. Также не может быть удалена группа безопасности `default` и другие преднастроенные группы.

</warn>

Это групповая операция: при необходимости можно удалить сразу несколько групп безопасности, выбрав их с помощью флажков.

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Настройки firewall**.
1. Нажмите ![ ](../../../../assets/more-icon.svg "inline") для группы безопасности, которую требуется удалить, и выберите пункт **Удалить**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Выполните команду:

   ```console
   openstack security group delete <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
   ```

</tabpanel>
</tabs>
