# Порты {params[number=1;position=prefix;anchor=vnet-ports]}

Вы можете управлять портами OpenStack: просматривать порты, добавлять, редактировать и удалять их.

<warn>


- Все перечисленные ниже операции недоступны во внешней сети.
- Нельзя управлять портами устройства `SNAT`.

</warn>

## Просмотр списка портов и информации о них {params[number=1.1;position=prefix;anchor=vnet-ports-view]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Сети**.
1. Нажмите на имя нужной сети, затем на имя нужной подсети.
1. Перейдите на вкладку **Порты**.

   Будет отображен список портов.

1. Нажмите на имя нужного порта.

   Будет отображена информация о нем.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.

1. Чтобы посмотреть список всех портов, выполните команду:

   ```console
   openstack port list
   ```

1. Чтобы посмотреть список всех портов в подсети:

   1. Выполните команду для получения идентификаторов и имен подсетей:

      ```console
      openstack subnet list
      ```

   1. Выполните команду:

      ```console
      openstack port list --fixed-ip subnet=<ИМЯ_ИЛИ_ID_ПОДСЕТИ>
      ```

1. Чтобы посмотреть подробную информацию о порте, выполните команду, подставив идентификатор или имя порта, полученные ранее:

   ```console
   openstack port show <ИМЯ_ИЛИ_ID_ПОРТА>
   ```

Для получения подробной информации о поддерживаемых параметрах воспользуйтесь одной из команд:

```console
openstack port list --help
```

```console
openstack subnet list --help
```

```console
openstack port show --help
```

</tabpanel>
</tabs>

## Добавление порта {params[number=1.2;position=prefix;anchor=vnet-ports-add]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Сети**.
1. Нажмите на имя нужной сети, затем на имя нужной подсети.
1. Перейдите на вкладку **Порты**.
1. Нажмите кнопку **Добавить порт**.
1. Задайте параметры порта:

   - имя порта,
   - (опционально) DNS-имя порта,
   - IP-адрес порта.

1. Нажмите кнопку **Создать порт**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.

1. Выполните команду:

   ```console
   openstack port create <ИМЯ_ПОРТА> --network <ИМЯ_ИЛИ_ID_СЕТИ> --mac-address <MAC-АДРЕС> --fixed-ip subnet=<ИМЯ_ИЛИ_ID_ПОДСЕТИ>,ip-address=<IP-АДРЕС_ПОРТА>
   ```

Для получения подробной информации о поддерживаемых параметрах воспользуйтесь командой:

```console
openstack port create --help
```

</tabpanel>
</tabs>

## Включение или отключение порта {params[number=1.3;position=prefix;anchor=vnet-ports-on-off]}

### Включение порта {params[number=1.3.1;position=prefix;anchor=vnet-ports-on]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



Это групповая операция: при необходимости можно включить сразу несколько выключенных портов, выбрав их с помощью флажков.

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Сети**.
1. Нажмите на имя нужной сети, затем на имя нужной подсети.
1. Перейдите на вкладку **Порты**.
1. Включите порт одним из способов:

   - С помощью флажков:

     1. Выберите с помощью флажка нужный порт.
     1. Нажмите кнопку **Включить порт**.
     1. Подтвердите выполнение операции.

   - С помощью меню:

     1. Нажмите ![ ](../../../../assets/more-icon.svg "inline") для нужного порта и выберите пункт **Включить порт**.
     1. Подтвердите выполнение операции.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.

1. [Получите имя или идентификатор](#vnet-ports-view) нужного порта.

1. Выполните команду:

   ```console
   openstack port set <ИМЯ_ИЛИ_ID_ПОРТА> --enable
   ```

Для получения подробной информации о поддерживаемых параметрах воспользуйтесь командой:

```console
openstack port set --help
```

</tabpanel>
</tabs>

### Отключение порта {params[number=1.3.2;position=prefix;anchor=vnet-ports-off]}

Отключенный порт не пропускает никакой трафик.

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



Это групповая операция: при необходимости можно отключить сразу несколько включенных портов, выбрав их с помощью флажков.

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Сети**.
1. Нажмите на имя нужной сети, затем на имя нужной подсети.
1. Перейдите на вкладку **Порты**.
1. Выключите порт одним из способов:

   - С помощью флажков:

     1. Выберите с помощью флажка нужный порт.
     1. Нажмите кнопку **Выключить порт**.
     1. Подтвердите выполнение операции.

   - С помощью меню:

     1. Нажмите ![ ](../../../../assets/more-icon.svg "inline") для нужного порта и выберите пункт **Выключить порт**.
     1. Подтвердите выполнение операции.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.

1. [Получите имя или идентификатор](#vnet-ports-view) нужного порта.

1. Выполните команду:

   ```console
   openstack port set <ИМЯ_ИЛИ_ID_ПОРТА> --disable
   ```

Для получения подробной информации о поддерживаемых параметрах воспользуйтесь командой:

```console
openstack port set --help
```

</tabpanel>
</tabs>

## Редактирование порта {params[number=1.4;position=prefix;anchor=vnet-ports-edit]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Сети**.
1. Нажмите на имя нужной сети, затем — на имя нужной подсети.
1. Перейдите на вкладку **Порты**.
1. Нажмите ![ ](../../../../assets/more-icon.svg "inline") для нужного порта и выберите пункт **Редактировать**.
1. Задайте параметры порта:

   - имя порта,
   - DNS-имя порта,
   - IP-адрес порта.

1. Нажмите кнопку **Сохранить изменения**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.

1. [Получите имя или идентификатор](#vnet-ports-view) нужного порта.

1. Измените параметры порта:

   - Имя порта:

     ```console
     openstack port set <ИМЯ_ИЛИ_ID_ПОРТА> --name <НОВОЕ_ИМЯ>
     ```

   - DNS-имя порта:

     ```console
     openstack port set <ИМЯ_ИЛИ_ID_ПОРТА> --dns-name <НОВОЕ_ДОМЕННОЕ_ИМЯ>
     ```

   - IP-адрес порта:

     ```console
     openstack port set <ИМЯ_ИЛИ_ID_ПОРТА> --no-fixed-ip --fixed-ip subnet=<ИМЯ_ИЛИ_ID_ПОДСЕТИ>,ip-address=<НОВЫЙ_IP-АДРЕС_ПОРТА>
     ```

Для получения подробной информации о поддерживаемых параметрах воспользуйтесь командой:

```console
openstack port set --help
```

</tabpanel>
</tabs>

## Настройка групп безопасности для порта {params[number=1.5;position=prefix;anchor=vnet-ports-sg-manage]}

### Назначение группы на порт {params[number=1.5.1;position=prefix;anchor=vnet-ports-sg-set]}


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


### Отвязка группы от порта {params[number=1.5.2;position=prefix;anchor=vnet-ports-sg-unset]}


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



## Настройка IP Source Guard для порта {params[number=1.6;position=prefix;anchor=vnet-ports-ip-source-guard-manage]}

Этот механизм позволяет разрешать выход с порта только того трафика, для которого IP-адрес источника содержится в списке `allowed-address`.

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.

1. [Получите имя или идентификатор](#vnet-ports-view) нужного порта.

1. Чтобы добавить один IP-адрес источника, выполните команду:

   ```console
   openstack port set <ИМЯ_ИЛИ_ID_ПОРТА> --allowed-address ip-address=<IP-АДРЕС>
   ```

   Если необходимо добавить еще несколько IP-адресов, повторите эту команду для каждого из них.

1. Чтобы удалить один IP-адрес источника, выполните команду:

   ```console
   openstack port unset <ИМЯ_ИЛИ_ID_ПОРТА> --allowed-address ip-address=<IP-АДРЕС>,mac-address=<MAC_АДРЕС>
   ```

   Если необходимо удалить еще несколько IP-адресов, повторите эту команду для каждого их них.

Для получения подробной информации о поддерживаемых параметрах воспользуйтесь одной из команд:

```console
openstack port set --help
```

```console
openstack port unset --help
```

</tabpanel>
</tabs>

## Удаление порта {params[number=1.7;position=prefix;anchor=vnet-ports-delete]}

<info>


Невозможно удалить порт, если он используется маршрутизатором.

</info>

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



Это групповая операция: при необходимости можно удалить сразу несколько портов, выбрав их с помощью флажков.

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Сети**.
1. Нажмите на имя нужной сети, затем на имя нужной подсети.
1. Перейдите на вкладку **Порты**.
1. Удалите порт одним из способов:

   - С помощью флажков:

     1. Выберите с помощью флажка нужный порт.
     1. Нажмите кнопку **Удалить порт**.
     1. Подтвердите выполнение операции.

   - С помощью меню:

     1. Нажмите ![ ](../../../../assets/more-icon.svg "inline") для нужного порта и выберите пункт **Удалить порт**.
     1. Подтвердите выполнение операции.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.

1. [Получите имя или идентификатор](#vnet-ports-view) нужного порта.

1. Выполните команду:

   ```console
   openstack port delete <ИМЯ_ИЛИ_ID_ПОРТА>
   ```

Для получения подробной информации о поддерживаемых параметрах воспользуйтесь командой:

```console
openstack port delete --help
```

</tabpanel>
</tabs>
