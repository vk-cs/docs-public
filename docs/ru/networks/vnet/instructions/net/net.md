# Сети и подсети {params[number=1;position=prefix;anchor=vnet-net]}

Помимо облачной сети вы можете создавать подсети. По умолчанию в проекте уже создана одна сеть с несколькими подсетями. После создания сети и подсети становятся доступны сразу для всех виртуальных машин проекта.

<warn>


[Общими сетями](../../../../networks/vnet/concepts/net-types#vnet-net-types) можно управлять только из проекта-владельца.

</warn>

## Просмотр списка сетей и подсетей, а также информации о них {params[number=1.1;position=prefix;anchor=vnet-net-view]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Сети**.

   Будет отображен список сетей.

1. Нажмите на имя нужной сети.

   Откроется страница с подробной информацией о ней. В том числе будет отображен список подсетей в этой сети.

1. Нажмите на имя нужной подсети.

   Откроется страница с подробной информацией о ней.

</tabpanel>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Чтобы посмотреть список сетей и их идентификаторы, выполните команду:

   ```console
   openstack network list
   ```

1. Чтобы посмотреть подробную информацию о сети, выполните команду:

   ```console
   openstack network show <ID_СЕТИ>
   ```

1. Чтобы посмотреть список всех подсетей и их идентификаторы, выполните команду:

   ```console
   openstack subnet list
   ```

1. Чтобы посмотреть список всех подсетей, принадлежащих конкретной сети, и их идентификаторы, выполните команду:

   ```console
   openstack subnet list --network <ID_СЕТИ>
   ```

1. Чтобы посмотреть подробную информацию о подсети, выполните команду:

   ```console
   openstack subnet show <ID_ПОДСЕТИ>
   ```

</tabpanel>
</tabs>

## Создание сети {params[number=1.2;position=prefix;anchor=vnet-net-add]}


<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Сети**.
1. Нажмите кнопку **Создать**.
1. Задайте имя сети.
1. Выберите SDN: `Sprut` (по умолчанию) или `Neutron`. Выбор доступен для проектов, в которых подключены оба [типа SDN](/ru/networks/vnet/concepts/sdn).

   <info>

   
   SDN Neutron в VK Cloud выводится из эксплуатации и не подключается для новых проектов. Также SDN Neutron не используется в [зоне доступности](/ru/start/concepts/architecture#architecture-az) `PA2`.
   

   </info>

1. (Опционально) Включите опцию **Доступ в интернет**, чтобы к ВМ в сети был доступ из интернета. Доступ в интернет является обязательным для VPN, SNAT.
1. (Опционально) Включите опцию **Доступ к сервисам VK Cloud**, чтобы подключить [Shadow port](../../concepts/ips-and-inet#vnet-ips-and-inet-shadow-port) к сети. Опция позволяет размещать кластеры Kubernetes в приватных сетях без доступа в интернет. Опция доступна, если Shadow port добавлен в проект и для сети отключен доступ в интернет.

   <info>

   
   Чтобы подключить Shadow port в ваш проект, обратитесь в [техническую поддержку](/ru/contacts).
   

   </info>

1. Выберите [маршрутизатор](../../concepts/router#vnet-router) из списка. Если включена опция **Доступ в интернет**, то в списке будут только маршрутизаторы, подключенные к [внешней сети](../../concepts/net-types#vnet-net-types-external-net).
1. Укажите [зону](../../../dns/instructions/private-dns#dns-private-dns) для приватного DNS.
1. По умолчанию подсеть уже создана, но вы можете добавить еще. Если нужно добавить подсети позже, пропустите этот шаг.
1. Нажмите **Добавить сеть**.


После создания сети она появится в общем списке сетей.

</tabpanel>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Выполните команду:

   ```console
   openstack network create <ИМЯ_СЕТИ>
   ```

</tabpanel>
</tabs>

## Редактирование сети {params[number=1.3;position=prefix;anchor=vnet-net-edit]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Сети**.
1. Нажмите на имя облачной сети.
1. Перейдите в раздел **Настройка сети**.
1. Внесите нужные изменения.
1. Нажмите кнопку **Сохранить изменения**.

</tabpanel>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. [Получите идентификатор](#vnet-net-view) сети, которую нужно отредактировать.
1. Познакомьтесь со справкой команды.

   ```console
   openstack network set --help
   ```

   Далее приведены только основные аргументы команды.

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack network set <ID_СЕТИ> \
     --name <НОВОЕ_ИМЯ_СЕТИ> \
     --dns-domain <НОВЫЙ_DNS-ДОМЕН>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack network set <ID_СЕТИ> `
     --name <НОВОЕ_ИМЯ_СЕТИ> `
     --dns-domain <НОВЫЙ_DNS-ДОМЕН>
   ```

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Удаление сети {params[number=1.4;position=prefix;anchor=vnet-net-delete]}

<warn>


Вместе с сетью будут удалены все подсети и порты.

</warn>

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>




1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети → Сети**.
1. Удалите сеть одним из способов:

   - Нажмите ![more-icon](../../../../assets/more-icon.svg "inline") для сети и выберите пункт ![trash-icon](../../../../assets/trash-icon.svg "inline") **Удалить**.
   - Выберите нужную сеть с помощью флажка, затем нажмите кнопку ![trash-icon](../../../../assets/trash-icon.svg "inline") **Удалить** над таблицей.

1. Подтвердите удаление.

</tabpanel>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. [Получите идентификатор](#vnet-net-view) сети, которую нужно удалить.
1. Выполните команду:

   ```console
   openstack network delete <ID_СЕТИ>
   ```

</tabpanel>
</tabs>

## Создание подсети {params[number=1.5;position=prefix;anchor=vnet-net-subnet-add]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Сети**.
1. Нажмите на имя облачной сети.
1. Нажмите кнопку **Добавить подсеть**.
1. Укажите название подсети.
1. Введите IP-адрес и шлюз подсети.
1. (Опционально) Отключите DHCP, если необходимо. Отключение DHCP приведет к тому, что IP-адреса, выданные DHCP-сервисом, перестанут обслуживаться. Это может привести к недоступности виртуальных машин. При включенной опции адреса, выданные DHCP-сервером, будут оставаться постоянными.
1. Укажите пул DHCP IP-адресов.
1. (Опционально) Отключите опцию **Приватный DNS**, если необходимо. В случае отключения укажите DNS-серверы.

   <info>

   
   После создания подсети изменить адреса [приватных DNS-серверов](../../../dns/concepts/about#dns-about-private) можно, создав новую подсеть.

   [Отредактировать](#vnet-net-subnet-edit) адреса указанных вручную DNS-серверов можно с помощью OpenStack CLI.
   

   </info>

1. (Опционально) Включите опцию **Показать поле статических маршрутов**, чтобы указать статические маршруты.
1. Нажмите кнопку **Создать подсеть**.

</tabpanel>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. [Получите идентификатор](#vnet-net-view) сети, в которой нужно создать подсеть.
1. Познакомьтесь со справкой команды.

   ```console
   openstack subnet create --help
   ```

   Далее приведены только основные аргументы команды.

1. Выполните команду:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack subnet create <ИМЯ_ПОДСЕТИ> \
     --subnet-range <АДРЕС_ПОДСЕТИ> \
     --network <ID_СЕТИ> \
     --dns-nameserver <АДРЕС_DNS-СЕРВЕРА> \
     --gateway <АДРЕС_ШЛЮЗА>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack subnet create <ИМЯ_ПОДСЕТИ> `
     --subnet-range <АДРЕС_ПОДСЕТИ> `
     --network <ID_СЕТИ> `
     --dns-nameserver <АДРЕС_DNS-СЕРВЕРА> `
     --gateway <АДРЕС_ШЛЮЗА>
   ```

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Редактирование подсети {params[number=1.6;position=prefix;anchor=vnet-net-subnet-edit]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Сети**.
1. Нажмите на имя облачной сети, в которой находится подсеть.
1. Нажмите ![ ](../../../../assets/more-icon.svg "inline") для подсети, которую требуется изменить, и выберите пункт **Редактировать подсеть**.
1. Внесите нужные изменения.
1. Нажмите кнопку **Сохранить**.

</tabpanel>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. [Получите идентификатор](#vnet-net-view) подсети, которую нужно отредактировать.
1. Чтобы применить нужные настройки к подсети или отменить их:

   1. Познакомьтесь со справкой команд.

      ```console
      openstack subnet set --help
      ```

      ```console
      openstack subnet unset --help
      ```

      Далее приведен пример редактирования подсети с изменением пула адресов для DHCP, адреса DNS-сервера и статического маршрута.

      <warn>

      
      Изменение настроек DNS может привести к сбоям в работе PaaS-сервисов.
      

      </warn>

   1. Выполните команду:

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      

      ```console
      openstack subnet <ДЕЙСТВИЕ> <ID_ПОДСЕТИ> \
        --allocation-pool start=<НАЧАЛЬНЫЙ_IP_ДЛЯ_DHCP>,end=<КОНЕЧНЫЙ_IP_ДЛЯ_DHCP> \
        --dns-nameserver <АДРЕС_DNS> \
        --host-route destination=<АДРЕС_СЕТИ_НАЗНАЧЕНИЯ>,gateway=<АДРЕС_ШЛЮЗА>
      ```
      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      openstack subnet <ДЕЙСТВИЕ> <ID_ПОДСЕТИ> `
        --allocation-pool start=<НАЧАЛЬНЫЙ_IP_ДЛЯ_DHCP>,end=<КОНЕЧНЫЙ_IP_ДЛЯ_DHCP> `
        --dns-nameserver <АДРЕС_DNS> `
        --host-route destination=<АДРЕС_СЕТИ_НАЗНАЧЕНИЯ>,gateway=<АДРЕС_ШЛЮЗА>
      ```

      
      
      </tabpanel>
      </tabs>

      Здесь:

      - `<ДЕЙСТВИЕ>` — команда, чтобы применить (`set`) нужные настройки к подсети или отменить их (`unset`).
      - `<ID_ПОДСЕТИ>` — идентификатор подсети, которую вы хотите отредактировать.
      - `<НАЧАЛЬНЫЙ_IP_ДЛЯ_DHCP>` — начальный IP-адрес пула адресов для DHCP.
      - `<КОНЕЧНЫЙ_IP_ДЛЯ_DHCP>` — конечный IP-адрес пула адресов для DHCP.
      - `<АДРЕС_DNS>` — адрес DNS-сервера.
      - `<АДРЕС_СЕТИ_НАЗНАЧЕНИЯ>` — адрес сети назначения статического маршрута.
      - `<АДРЕС_ШЛЮЗА>` — адрес шлюза статического маршрута.

</tabpanel>
</tabs>

## Удаление подсети {params[number=1.7;position=prefix;anchor=vnet-net-subnet-delete]}

<warn>


В облачной сети должна быть хотя бы одна подсеть.
После удаления подсеть невозможно восстановить.

</warn>

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Сети**.
1. Нажмите на имя облачной сети, в которой находится подсеть.
1. Нажмите ![ ](../../../../assets/more-icon.svg "inline") для подсети, которую требуется удалить, и выберите пункт **Удалить подсеть**.
1. В открывшемся окне нажмите кнопку **Подтвердить**.

</tabpanel>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. [Получите идентификатор](#vnet-net-view) подсети, которую нужно удалить.
1. Выполните команду:

   ```console
   openstack subnet delete <ID_ПОДСЕТИ>
   ```

</tabpanel>
</tabs>
