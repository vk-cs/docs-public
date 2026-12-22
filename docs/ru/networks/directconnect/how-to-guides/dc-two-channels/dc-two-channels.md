# Подключение к VK Cloud через два канала Cloud Direct Connect {params[number=1;position=prefix;anchor=directconnect-dc-two-channels]}

Cloud Direct Connect позволяет подключать сети вашей локальной инфраструктуры к виртуальным сетям VK Cloud. Далее будет показано как создать подключение с помощью:

- двух выделенных каналов связи Cloud Direct Connect;
- продвинутого маршрутизатора с динамической маршрутизацией по протоколу [BGP](https://datatracker.ietf.org/doc/html/rfc1163);
- дополнительного стандартного маршрутизатора.

Два выделенных канала связи Cloud Direct Connect проложены независимыми кабелями до двух независимых ЦОД VK Cloud и образуют отказоустойчивую конфигурацию.

Продвинутый маршрутизатор в этом примере отвечает за интеграцию и обеспечивает связь с удаленной инфраструктурой. Сеть, где размещаются виртуальные машины, обслуживается стандартным маршрутизатором VK Cloud.

Рассматриваемый вариант подключения предполагает использование четырех виртуальных сетей:

- две независимые сети сетевого стыка (Cloud Direct Connect);
- сеть для подключения стандартного маршрутизатора к продвинутому маршрутизатору (транзитная сеть);
- сеть для размещения виртуальных машин.

Схема организации сетевой связности выглядит следующим образом:

<img src="../../../../networks/directconnect/how-to-guides/dc-two-channels/assets/cdc-p3.png" alt="Схема организации сетевой связности" class="pp-img--align-left pp-img-noBorder" />

<info>


VK Cloud позволяет настроить разные [варианты подключения](../../../../networks/vnet/concepts/onpremise-connect#vnet-onpremise-connect) к удаленной инфраструктуре. Выбор варианта зависит от SDN проекта, доступа к интернету из удаленной инфраструктуры и требований к отказоустойчивости соединения.

</info>

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=directconnect-dc-two-channels-prep]}

1. [Активируйте доступ по API](../../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate), если этого еще не сделано.
1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Убедитесь, что на вашем компьютере установлены пакеты [curl](https://curl.se/docs) и [jq](https://jqlang.org).
1. Выберите или [создайте](../../../../networks/vnet/instructions/net#vnet-net-add) сеть в вашей локальной инфраструктуре. Сеть может не иметь доступа к интернету, но должна быть подключена к двум маршрутизаторам, которые:

   - поддерживают соединение по BGP-протоколу;
   - (опционально) поддерживают BFD-протокол: это позволит сократить время восстановления маршрутизации в случае сбоя;
   - могут быть устройством или виртуальной машиной в клиентской сети;
   - взаимодействуют друг с другом с помощью iBGP-протокола.

   Запишите следующую информацию:

   - имя и IP-адрес подсети;
   - имя сети, в которой находится подсеть;
   - IP-адрес машины в подсети, которая будет использоваться для проверки связи между сетями;
   - имя BGP-маршрутизаторов.

   Для примера будет использована сеть с двумя виртуальными машинами Router OS 7.10 (MikroTik), выполняющими функции BGP-маршрутизаторов.

1. Выберите или [создайте](../../../../networks/vnet/instructions/net#vnet-net-add) виртуальную сеть в вашем проекте в VK Cloud. Сеть не должна быть подключена к маршрутизатору.

   Запишите следующую информацию:

   - имя и IP-адрес подсети;
   - имя сети, в которой находится подсеть.

1. [Создайте виртуальную машину](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create) в выбранной сети. Запишите IP-адрес созданной ВМ.
1. [Создайте](../../../../networks/vnet/instructions/net#vnet-net-add) транзитную виртуальную сеть в вашем проекте в VK Cloud. Сеть не должна быть подключена к маршрутизатору.
1. [Узнайте UUID](../../../../networks/vnet/instructions/net#vnet-net-view) транзитной сети. В этом примере: `323d97cf-aaaa-bbbb-cccc-deaa6a11ab25`.
1. [Подключитесь](../../../../networks/directconnect/connect#directconnect-connect) к сервису Cloud Direct Connect, если этого еще не сделано.
1. Узнайте UUID подключенных сетей сетевого стыка Cloud direct Connect:

   1. В [личном кабинете](https://msk.cloud.vk.ru/app/) перейдите в раздел **Виртуальные сети** → **Сети**.
   1. В списке сетей найдите две сети сетевого стыка с именами вида `external-vni-10XXX`. Здесь `XXX` — индивидуальный порядковый номер вашего подключения.
   1. Сохраните UUID этих сетей. В этом примере UUID сетей сетевого стыка:
      - первая сеть стыка `external-vni-10XX1`: `b2b8468e-aaaa-bbbb-cccc-327c8c2670d4`;
      - вторая сеть стыка `external-vni-10XX2`: `a2b8967e-aaaa-bbbb-cccc-327f9a2670e5`.
1. Убедитесь, что собраны все сведения, необходимые для дальнейшей работы. Далее в качестве примера используются следующие данные:

   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 20%;">
   <col style="width: 20%;">
   <col style="width: 20%;">
   <col style="width: 20%;">
   <col style="width: 20%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Объект</th>
   <th class="tableblock halign-left valign-top">Клиентская сеть</th>
   <th class="tableblock halign-left valign-top">Виртуальная сеть</th>
   <th class="tableblock halign-left valign-top">Транзитная сеть</th>
   <th class="tableblock halign-left valign-top">Сеть Cloud Direct Connect</th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Сеть</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`customer-net`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`vkcloud-net`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`transit-net`, `323d97cf-aaaa-bbbb-cccc-deaa6a11ab25`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`external-vni-10XX1`, `b2b8468e-aaaa-bbbb-cccc-327c8c2670d4`
   `external-vni-10XX2`, `a2b8967e-aaaa-bbbb-cccc-327f9a2670e5`</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Подсеть</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`customer-subnet`, `10.0.0.0/24`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`vkcloud-subnet`, `172.17.0.0/24`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Виртуальная машина</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`client-vm`, `10.0.0.5`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`vkcloud-vm`, `172.17.0.8`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">BGP-маршрутизатор</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`MikroTik`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
   </tr>
   </tbody>
   </table>

<info>


Далее в примере будет рассматриваться вариант, в котором для сетевого стыка и транзитной сети используются подсети с маской `/30`. Вы можете также [создать](../../../../networks/vnet/instructions/net#vnet-net-subnet-add) стандартные подсети с маской `/24`.

</info>

## 1. Добавьте подсети для Cloud Direct Connect {params[number=1.2;position=prefix;anchor=directconnect-dc-two-channels-add-cdc-subnets]}

1. В сеть сетевого стыка Cloud Direct Connect `external-vni-10XX1` добавьте [подсеть с маской `/30`](../../../../networks/vnet/how-to-guides/custom-subnet#vnet-custom-subnet).
При добавлении переменных окружения укажите параметры:

   - `N_CIDR="192.168.0.0/30"`;
   - `N_ID="<UUID_СЕТЕВОГО_СТЫКА_1>"`.

   Запишите имя и CIDR подсети.

   В этом примере для сети `external-vni-10XX1`:

   - имя подсети: `dc-subnet1`;
   - CIDR: `192.168.0.0/30`;
   - UUID: `b2b8468e-aaaa-bbbb-cccc-327c8c2670d4`.

1. В сеть сетевого стыка Cloud Direct Connect `external-vni-10XX2` добавьте [подсеть с маской `/30`](../../../../networks/vnet/how-to-guides/custom-subnet#vnet-custom-subnet).
При добавлении переменных окружения укажите параметры:

   - `N_CIDR="192.168.1.0/30"`;
   - `N_ID="<UUID_СЕТЕВОГО_СТЫКА_2>"`.

   Запишите имя и CIDR подсети.

   В этом примере для сети `external-vni-10XX2`:

   - имя подсети: `dc-subnet2`;
   - CIDR: `192.168.1.0/30`;
   - UUID: `a2b8967e-aaaa-bbbb-cccc-327f9a2670e5`.

## 2. Добавьте подсеть для транзитной сети {params[number=1.3;position=prefix;anchor=directconnect-dc-two-channels-add-transit-subnet]}

В транзитную сеть добавьте [подсеть с маской `/30`](../../../../networks/vnet/how-to-guides/custom-subnet#vnet-custom-subnet).
При добавлении переменных окружения укажите параметры:

- `N_CIDR="192.168.2.0/30"`;
- `N_ID="<UUID_ТРАНЗИТНОЙ_СЕТИ>"`.

При создании подсети через API передайте параметр `"gateway_ip": <IP-АДРЕС_ШЛЮЗА_ДЛЯ_СТАНДАРТНОГО_МАРШРУТИЗАТОРА>`.
В подсети Cloud Direct Connect этот параметр определен как `null`.

Запишите имя и CIDR подсети. В этом примере: `transit-subnet`, `192.168.2.0/30`.

## 3. Добавьте стандартный маршрутизатор {params[number=1.4;position=prefix;anchor=directconnect-dc-two-channels-add-standart-router]}

[Создайте](../../../../networks/vnet/instructions/router#vnet-router-add) стандартный маршрутизатор со следующими параметрами:

- **SDN**: `Sprut`. Поле отображается, если к проекту подключены SDN Sprut и Neutron.
- **Название**: в этом примере `Standard router`.
- **Подключение к внешней сети**: опция включена.

## 4. Добавьте продвинутый маршрутизатор {params[number=1.5;position=prefix;anchor=directconnect-dc-two-channels-add-advanced-router]}

[Создайте](../../../../networks/vnet/instructions/advanced-router/manage-advanced-routers#vnet-manage-advanced-routers-add) продвинутый маршрутизатор со следующими параметрами:

- **Название**: в этом примере `Advanced router`.
- **SNAT**: опция выключена.

## 5. Настройте сетевые интерфейсы продвинутого маршрутизатора {params[number=1.6;position=prefix;anchor=directconnect-dc-two-channels-advanced-network-configure]}

1. [Добавьте](../../../../networks/vnet/instructions/advanced-router/manage-interfaces#vnet-manage-interfaces-add) интерфейс продвинутого маршрутизатора, направленный в виртуальную сеть:

   - **Название**: `transit-net-iface`;
   - **Подсеть**: `transit-subnet`;
   - **IP-адрес интерфейса**: `192.168.2.1`.

1. [Добавьте](../../../../networks/vnet/instructions/advanced-router/manage-interfaces#vnet-manage-interfaces-add) интерфейс продвинутого маршрутизатора, направленный в сеть Cloud Direct Connect `external-vni-10XX1`:

   - **Название**: `dc-iface1`;
   - **Подсеть**: `dc-subnet1`;
   - **IP-адрес интерфейса**: `192.168.0.1`.

1. [Добавьте](../../../../networks/vnet/instructions/advanced-router/manage-interfaces#vnet-manage-interfaces-add) интерфейс продвинутого маршрутизатора, направленный в сеть Cloud Direct Connect `external-vni-10XX1`:

   - **Название**: `dc-iface2`;
   - **Подсеть**: `dc-subnet2`;
   - **IP-адрес интерфейса**: `192.168.1.1`.

## 6. Настройте сетевые интерфейсы BGP-маршрутизаторов клиентской сети {params[number=1.7;position=prefix;anchor=directconnect-dc-two-channels-client-network-configure]}

1. Добавьте сетевые интерфейсы для первого маршрутизатора:

   - Направленный в сети Cloud Direct Connect `dc-subnet1`. Этот интерфейс поможет организовать связность между VK Cloud и клиентской сетью.
   - Направленный в клиентскую сеть, где расположен BGP-маршрутизатор. Этот интерфейс используется для подключения к ресурсам внутри сети. Количество таких интерфейсов зависит от структуры сети.

   В этом примере:

   - `192.168.0.2` — интерфейс в подсеть `dc-subnet1`;
   - `10.0.0.15` — интерфейс в клиентскую сеть до виртуальной машины `10.0.0.5`.

1. Настройте интерфейсы первого маршрутизатора с использованием DHCP.

1. Настройте системный идентификатор (System ID).

1. Подготовьте список сетей для BGP-анонса.

1. (Опционально) Если маршрутизатор поддерживает BFD, настройте BFD-протокол.

   <details>
   <summary>Пример настройки для MikroTik</summary>


   1. Для добавления сетевых интерфейсов подключитесь к MikroTik по SSH и выполните команду:

      ```console
      /ip address add address=192.168.0.2/30 interface ether1
      /ip address add address=10.0.0.15/24 interface ether2
      ```

   1. Настройте интерфейсы с использованием DHCP:

      ```console
      /ip dhcp-client
      add add-default-route=no interface=ether1
      add add-default-route=no interface=ether2
      ```

   1. Настройте системный идентификатор (System ID):

      ```console
      /system identity
      set name=bgp-customer
      ```

   1. Подготовьте список сетей для BGP-анонса:

      ```console
      /ip firewall address-list
      add address=10.0.0.0/24 list=bgp_networks
      ```

   1. Настройте BFD-протокол:

      ```console
      /routing bfd configuration
      add disabled=no interfaces=ether1
      ```

   
   </details>

1. Добавьте сетевые интерфейсы для второго маршрутизатора:

   - Направленный в сети Cloud Direct Connect `dc-subnet2`. Этот интерфейс поможет организовать связность между VK Cloud и клиентской сетью.
   - Направленный в клиентскую сеть, где расположен BGP-маршрутизатор. Этот интерфейс используется для подключения к ресурсам внутри сети. Количество таких интерфейсов зависит от структуры сети.

   В этом примере:

   - `192.168.1.2` — интерфейс в подсеть `dc-subnet2`;
   - `10.0.0.16` — интерфейс в клиентскую сеть до виртуальной машины `10.0.0.5`.

1. Настройте интерфейсы второго маршрутизатора с использованием DHCP.

1. Настройте системный идентификатор (System ID).

1. Подготовьте список сетей для BGP-анонса.

1. (Опционально) Если маршрутизатор поддерживает BFD, настройте BFD-протокол.

   <details>
   <summary>Пример настройки для MikroTik</summary>


   1. Для добавления сетевых интерфейсов подключитесь к MikroTik по SSH и выполните команду:

      ```console
      /ip address add address=192.168.1.2/30 interface ether1
      /ip address add address=10.0.0.16/24 interface ether2
      ```

   1. Настройте интерфейсы с использованием DHCP:

      ```console
      /ip dhcp-client
      add add-default-route=no interface=ether1
      add add-default-route=no interface=ether2
      ```

   1. Настройте системный идентификатор (System ID):

      ```console
      /system identity
      set name=bgp-customer
      ```

   1. Подготовьте список сетей для BGP-анонса:

      ```console
      /ip firewall address-list
      add address=10.0.0.0/24 list=bgp_networks
      ```

   1. Настройте BFD-протокол:

      ```console
      /routing bfd configuration
      add disabled=no interfaces=ether1
      ```

   
   </details>

## 7. Подключите транзитную сеть к стандартному маршрутизатору {params[number=1.8;position=prefix;anchor=directconnect-dc-two-channels-connect-transit-network]}

1. В [личном кабинете](https://msk.cloud.vk.ru/app) перейдите в раздел **Виртуальные сети** → **Сети**.
1. Нажмите на имя транзитной сети `transit-net` и перейдите на вкладку **Настройка сети**.
1. Выберите стандартный маршрутизатор `Standard router`.
1. Включите опцию **Доступ в интернет**.
1. Нажмите кнопку **Сохранить изменения**.
1. Проверьте регистрацию шлюза для подсети:

   1. В [личном кабинете](https://msk.cloud.vk.ru/app) перейдите в раздел **Виртуальные сети** → **Сети**.
   1. Нажмите на имя транзитной сети `transit-net`, затем на имя подсети `transit-subnet` и перейдите на вкладку **Порты**.
   1. Убедитесь, что порт с IP-адресом шлюза зарегистрирован в подсети и имеет статус **Подключен**.

## 8. Настройте eBGP-соседство для продвинутого маршрутизатора через первую сеть стыка {params[number=1.9;position=prefix;anchor=directconnect-dc-two-channels-ebgp-advanced-first]}

Чтобы настроить связь по BGP-протоколу, нужно добавить динамические маршруты и указать BGP-соседей. Для настройки динамической маршрутизации используйте приватные номера автономных сетей (ASN) из диапазона `64512`–`65534`.  Номера ASN на маршрутизаторах в VK Cloud и на стороне удаленной инфраструктуры должны отличаться. В примере будут использованы следующие номера:

- `65512` для сети `customer-net`;
- `64512` для сети `vkcloud-net`.

Чтобы настроить динамические маршруты на продвинутом маршрутизаторе через сеть стыка `external-vni-10XX1`:

1. В [личном кабинете](https://msk.cloud.vk.ru/app/) перейдите в раздел **Виртуальные сети** → **Маршрутизаторы**.
1. Откройте добавленный продвинутый маршрутизатор и перейдите на вкладку **Динамическая маршрутизация**.
1. Нажмите кнопку **Добавить BGP маршрутизатор**.
1. Укажите параметры BGP-маршрутизатора:

   - **Название**: `to-MikroTik1`;
   - **Router ID**: `192.168.0.1`;
   - **ASN**: `64512`.

1. Нажмите кнопку **Создать**.
1. Откройте добавленный BGP-маршрутизатор и перейдите на вкладку **BGP соседи**.
1. Добавьте BGP-соседа. Укажите параметры:

   - **Название**: `MikroTik1`;
   - **Remote neighbor**: `192.168.0.2`;
   - **Remote ASN**: `65512`.

1. Нажмите кнопку **Создать**.

Убедитесь, что маршрутизатор установил связь с соседом: маркер рядом с названием зеленый. Если вы используете BFD, убедитесь, что маркер BFD также горит зеленым.

Продвинутый маршрутизатор начнет передавать BGP-анонсы своему соседу сразу после успешного согласования BGP-соседства. Перейдите на вкладку **BGP анонсы** и убедитесь, что маршрутизатор передает анонсы всех сетей, в которые направлены его интерфейсы:

- `172.17.0.0/24`;
- `192.168.0.0/30`;
- `192.168.2.0/30`.

Все анонсы должны иметь зеленые маркеры.

## 9. Настройте eBGP-соседство для продвинутого маршрутизатора через вторую сеть стыка {params[number=1.10;position=prefix;anchor=directconnect-dc-two-channels-ebgp-advanced-second]}

Чтобы настроить связь по BGP-протоколу, нужно добавить динамические маршруты и указать BGP-соседей. Для настройки динамической маршрутизации используйте приватные номера автономных сетей (ASN) из диапазона `64512`–`65534`.  Номера ASN на маршрутизаторах в VK Cloud и на стороне удаленной инфраструктуры должны отличаться. В примере будут использованы следующие номера:

- `65512` для сети `customer-net`;
- `64512` для сети `vkcloud-net`.

Чтобы настроить динамические маршруты на продвинутом маршрутизаторе через сеть стыка `external-vni-10XX2`:

1. В [личном кабинете](https://msk.cloud.vk.ru/app/) перейдите в раздел **Виртуальные сети** → **Маршрутизаторы**.
1. Откройте добавленный продвинутый маршрутизатор и перейдите на вкладку **Динамическая маршрутизация**.
1. Нажмите кнопку **Добавить BGP маршрутизатор**.
1. Укажите параметры BGP-маршрутизатора:

   - **Название**: `to-MikroTik2`;
   - **Router ID**: `192.168.1.1`;
   - **ASN**: `64512`.

1. Нажмите кнопку **Создать**.
1. Откройте добавленный BGP-маршрутизатор и перейдите на вкладку **BGP соседи**.
1. Добавьте BGP-соседа. Укажите параметры:

   - **Название**: `MikroTik`;
   - **Remote neighbor**: `192.168.1.2`;
   - **Remote ASN**: `65512`.

1. Нажмите кнопку **Создать**.

Убедитесь, что маршрутизатор установил связь с соседом: маркер рядом с названием зеленый. Если вы используете BFD, убедитесь, что маркер BFD также горит зеленым.

Продвинутый маршрутизатор начнет передавать BGP-анонсы своему соседу сразу после успешного согласования BGP-соседства. Перейдите на вкладку **BGP анонсы** и убедитесь, что маршрутизатор передает анонсы всех сетей, в которые направлены его интерфейсы:

- `172.17.0.0/24`;
- `192.168.1.0/30`;
- `192.168.2.0/30`.

Все анонсы должны иметь зеленые маркеры.

## 10. Настройте BGP-соседство для маршрутизатора клиентской сети через первую сеть стыка {params[number=1.11;position=prefix;anchor=directconnect-dc-two-channels-bgp-client-first]}

1. Подключитесь к маршрутизатору в вашей локальной сети.
1. Укажите параметры для подключения по BGP-протоколу через сеть `external-vni-10XX1`:

   - ASN локальной сети: `65512`;
   - ID маршрутизатора: `192.168.0.2`;
   - ASN внешней сети: `64512`;
   - ID BGP-соседа: `192.168.0.1`;
   - использовать BFD.

1. (Опционально) Проверьте, что установлена связь по BFD-протоколу.
1. Проверьте, что установлена связь с BGP-соседом. Если BGP-соединение установлено, в ответе должны прийти значения `keepalive-time` и `uptime`, отличные от нуля.
1. Просмотрите все доступные BGP-маршруты. В списке маршрутов должны быть указаны сети `172.17.0.0/24` и `192.168.0.0/30`.

<details>
<summary>Пример настройки для MikroTik</summary>


1. Подключитесь к MikroTik по SSH и выполните команду:

    ```console
    /routing bgp connection
    add address-families=ip as=65512 local.address=192.168.0.2 .role=ebgp name=bgp-customer output.network=bgp_networks remote.address=192.168.0.1 .as=64512 router-id=192.168.0.2 use-bfd=yes
    ```
1. Проверьте, что установлена связь по BFD-протоколу. Выполните команду:

   ```console
   /routing bfd session print
   ```

   Пример ответа:

   ```console
      Flags: U - up, I - inactive 
   0 U multihop=no vrf=main remote-address=192.168.0.1%ether1 local-address=192.168.0.2 state=up state-changes=1 uptime=3h27m12s desired-tx-interval=200ms actual-tx-interval=100ms 
     required-min-rx=200ms remote-min-rx=10ms multiplier=5 hold-time=1s packets-rx=75343 packets-tx=72203
   ```

1. Проверьте, что установлена связь с BGP-соседом на стороне MikroTik. Выполните команду:

   ```console
   /routing bgp session print
   ```

   Пример ответа:

   ```console
      Flags: E - established
   0 E name="tw-bgp-mikrotik-1"
        remote.address=192.168.0.1 .as=64512 .id=192.168.0.1 .capabilities=mp,rr,gr,as4,ap,err,llgr .hold-time=4m
       .messages=5 .bytes=131 .gr-time=120 .eor=ip
      local.address=192.168.0.2 .as=65512 .id=192.168.0.2 .capabilities=mp,rr,gr,as4 .messages=4 .bytes=105 .eor=""
        output.procid=20 .network=bgp_networks
       input.procid=20 ebgp
      hold-time=3m keepalive-time=1m uptime=2m51s380ms last-started=aug/28/2023 07:27:15
   ```
1. Выполните команду, чтобы посмотреть все маршруты MikroTik:

   ```console
   /ip route print where bgp
   ```

   Пример ответа:

   ```console
   Flags: D - DYNAMIC; A - ACTIVE; b, y - BGP-MPLS-VPN
   Columns: DST-ADDRESS, GATEWAY, DISTANCE
       DST-ADDRESS    GATEWAY       DISTANCE
   DAb 172.17.0.0/24  192.168.0.1        20
   D b 192.168.0.0/30 192.168.0.1        20
   ```
</details>

## 11. Настройте BGP-соседство для маршрутизатора клиентской сети через вторую сеть стыка {params[number=1.12;position=prefix;anchor=directconnect-dc-two-channels-bgp-client-second]}

1. Подключитесь к маршрутизатору в вашей локальной сети.
1. Укажите параметры для подключения по BGP-протоколу через сеть `external-vni-10XX2`:

   - ASN локальной сети: `65512`;
   - ID маршрутизатора: `192.168.1.2`;
   - ASN внешней сети: `64512`;
   - ID BGP-соседа: `192.168.1.1`;
   - использовать BFD.

1. (Опционально) Проверьте, что установлена связь по BFD-протоколу.
1. Проверьте, что установлена связь с BGP-соседом. Если BGP-соединение установлено, в ответе должны прийти значения `keepalive-time` и `uptime`, отличные от нуля.
1. Просмотрите все доступные BGP-маршруты. В списке маршрутов должны быть указаны сети `172.17.0.0/24` и `192.168.0.0/30`.

<details>
<summary>Пример настройки для MikroTik</summary>


1. Подключитесь к MikroTik по SSH и выполните команду:

    ```console
    /routing bgp connection
    add address-families=ip as=65512 local.address=192.168.1.2 .role=ebgp name=bgp-customer output.network=bgp_networks remote.address=192.168.1.1 .as=64512 router-id=192.168.1.2 use-bfd=yes
    ```

1. Проверьте, что установлена связь по BFD-протоколу. Выполните команду:

   ```console
   /routing bfd session print
   ```

   Пример ответа:

   ```console
      Flags: U - up, I - inactive 
   0 U multihop=no vrf=main remote-address=192.168.1.1%ether1 local-address=192.168.1.2 state=up state-changes=1 uptime=3h27m12s desired-tx-interval=200ms actual-tx-interval=100ms 
     required-min-rx=200ms remote-min-rx=10ms multiplier=5 hold-time=1s packets-rx=75343 packets-tx=72203
   ```

1. Проверьте, что установлена связь с BGP-соседом на стороне MikroTik. Выполните команду:

   ```console
   /routing bgp session print
   ```

   Пример ответа:

   ```console
      Flags: E - established
   0 E name="tw-bgp-mikrotik-1"
        remote.address=192.168.1.1 .as=64512 .id=192.168.1.1 .capabilities=mp,rr,gr,as4,ap,err,llgr .hold-time=4m
       .messages=5 .bytes=131 .gr-time=120 .eor=ip
      local.address=192.168.1.2 .as=65512 .id=192.168.1.2 .capabilities=mp,rr,gr,as4 .messages=4 .bytes=105 .eor=""
        output.procid=20 .network=bgp_networks
       input.procid=20 ebgp
      hold-time=3m keepalive-time=1m uptime=2m51s380ms last-started=aug/28/2023 07:27:15
   ```

1. Выполните команду, чтобы посмотреть все маршруты MikroTik:

   ```console
   /ip route print where bgp
   ```

   Пример ответа:

   ```console
   Flags: D - DYNAMIC; A - ACTIVE; b, y - BGP-MPLS-VPN
   Columns: DST-ADDRESS, GATEWAY, DISTANCE
       DST-ADDRESS    GATEWAY       DISTANCE
   DAb 172.17.0.0/24  192.168.1.1        20
   D b 192.168.1.0/30 192.168.1.1        20
   ```
</details>

## 12. Настройте статические маршруты в клиентскую сеть на стандартном маршрутизаторе {params[number=1.13;position=prefix;anchor=directconnect-dc-two-channels-standart-static-routs]}

1. В [личном кабинете](https://msk.cloud.vk.ru/app/) перейдите в раздел **Виртуальные сети** → **Маршрутизаторы**.
1. Нажмите на имя стандартного маршрутизатора `Standard router` и перейдите на вкладку **Статические маршруты**.
1. Нажмите кнопку **Добавить статический маршрут**.
1. Укажите сеть назначения: адресный префикс клиентской сети, в этом примере `10.0.0.0/24`.
1. Укажите промежуточный узел (Next HOP): IP-адрес продвинутого маршрутизатора.
1. Нажмите кнопку **Добавить маршрут**.

## 13. Настройте статические маршруты в сеть виртуальных машин на продвинутом маршрутизаторе {params[number=1.14;position=prefix;anchor=directconnect-dc-two-channels-advanced-static-routs]}

1. В [личном кабинете](https://msk.cloud.vk.ru/app/) перейдите в раздел **Виртуальные сети** → **Маршрутизаторы**.
1. Нажмите на имя продвинутого маршрутизатора `Advanced router` и перейдите на вкладку **Статические маршруты**.
1. Нажмите кнопку **Добавить статический маршрут**.
1. Укажите сеть назначения: адресный префикс сети виртуальных машин, в этом примере `172.17.0.0/24`.
1. Укажите промежуточный узел (Next HOP): IP-адрес стандартного маршрутизатора.
1. Нажмите кнопку **Добавить**.

## 14. Добавьте статический маршрут в сеть виртуальных машин в BGP-анонс {params[number=1.15;position=prefix;anchor=directconnect-dc-two-channels-bgp-static-route]}

1. В [личном кабинете](https://msk.cloud.vk.ru/app/) перейдите в раздел **Виртуальные сети** → **Маршрутизаторы**.
1. Нажмите на имя продвинутого маршрутизатора `Advanced router` и перейдите на вкладку **Динамическая маршрутизация**.
1. Нажмите на созданную ранее настройку BGP и перейдите на вкладку **BGP анонсы**.
1. Нажмите кнопку **Добавить новый анонс**.
1. Укажите параметры:

    - **Тип анонса**: статический.
    - **Сеть назначения**: адресный префикс сети виртуальных машин, в этом примере `172.17.0.0/24`.
    - **Шлюз по умолчанию**: IP-адрес стандартного маршрутизатора.
1. Нажмите кнопку **Добавить**.
1. Перезагрузите машины `172.17.0.8` и `10.0.0.5`, чтобы маршруты попали в их маршрутную сеть.

## 15. Проверьте работоспособность {params[number=1.16;position=prefix;anchor=directconnect-dc-two-channels-check]}

Отправьте `ping` или `traceroute` из одной сети до машины в подключенной сети. Если из другой сети приходит ответ, то настройка связности сетей выполнена правильно.

Например, выполните пинг с машины `172.17.0.8` в виртуальной сети до машины `10.0.0.5` в клиентской сети:

1. Откройте сессию терминала с ВМ `vkcloud-vm`.
1. Выполните пинг внутреннего IP-адреса машины в клиентской сети:

   ```console
   ping 10.0.0.5
   ```

IP-адрес должен отвечать на пинг.

## Удалите неиспользуемые ресурсы {params[number=1.17;position=prefix;anchor=directconnect-dc-two-channels-delete]}

Если созданные ресурсы вам больше не нужны, удалите их:

1. [Удалите](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete) виртуальную машину.
1. [Удалите](../../../../networks/vnet/instructions/router#vnet-router-delete) маршрутизаторы.
1. Удалите [подсети](../../../../networks/vnet/instructions/net#vnet-net-subnet-delete) и [сети](../../../../networks/vnet/instructions/net#vnet-net-delete): транзитную и для размещения виртуальных машин.
