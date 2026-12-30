# Подключение к VK Cloud через сеть Cloud Direct Connect {params[number=1;position=prefix;anchor=directconnect-dc-advanced-router]}


Cloud Direct Connect позволяет организовать разные [варианты подключения](/ru/networks/vnet/concepts/onpremise-connect#vnet-onpremise-connect) сети, которая находится в вашей локальной инфраструктуре, к виртуальным сетям VK Cloud. В этом примере подключение будет создано с помощью выделенного канала связи Cloud Direct Connect и продвинутого маршрутизатора с динамической маршрутизацией по протоколу [BGP](https://datatracker.ietf.org/doc/html/rfc1163).

<info>


Использовать протокол BGP для такого варианта подключения не обязательно. Ваша схема подключения может отличаться от той, что используется в этом руководстве.

</info>

В этой конфигурации продвинутый маршрутизатор является единственным маршрутизатором в проекте и выступает в роли шлюза для виртуальных машин в подключенной к нему сети. Это наиболее простой способ организации сетевой связности с вашей локальной инфраструктурой и подойдет для тестирования или размещения в облаке приложения, не требующего отказоустойчивой сетевой связности.

Схема организации сетевой связности выглядит следующим образом:

<img src="/ru/networks/directconnect/how-to-guides/dc-advanced-router/assets/cdc_p1.png" alt="Схема организации сетевой связности" class="pp-img--align-left pp-img-noBorder" />

Ограничения конфигурации:

- Нельзя использовать [Floating IP-адрес](/ru/networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip). В качестве альтернативы может быть настроена трансляция DNAT (Destination NAT).
- Нельзя подключить [PaaS-сервисы](/ru/start/concepts/architecture#architecture), так как их развертывание требует доступа в интернет через [публичные IP-адреса](/ru/networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-internet-address-pool) VK Cloud.
- Доступно только на проектах с SDN Sprut.

<info>


VK Cloud позволяет настроить разные [варианты подключения](/ru/networks/vnet/concepts/onpremise-connect#vnet-onpremise-connect) к удаленной инфраструктуре. Выбор варианта зависит от SDN проекта, доступа к интернету из удаленной инфраструктуры и требований к отказоустойчивости соединения.

</info>

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=directconnect-dc-advanced-router-prep]}

1. [Активируйте доступ по API](/ru/tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate), если этого еще не сделано.
1. Убедитесь, что клиент OpenStack [установлен](/ru/tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](/ru/tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Убедитесь, что на вашем компьютере установлены пакеты [curl](https://curl.se/docs) и [jq](https://jqlang.org).
1. Выберите или создайте сеть в вашей локальной инфраструктуре. Сеть может не иметь доступа к интернету, но должна быть подключена к маршрутизатору, который:

   - поддерживает соединение по BGP-протоколу;
   - (опционально) поддерживает BFD-протокол: это позволит сократить время восстановления маршрутизации в случае сбоя;
   - может быть устройством или виртуальной машиной в клиентской сети.

   Запишите следующую информацию:

   - имя и IP-адрес подсети;
   - имя сети, в которой находится подсеть;
   - IP-адрес машины в подсети, которая будет использоваться для проверки связи между сетями;
   - имя BGP-маршрутизатора.

   Для примера будет использована сеть с виртуальной машиной Router OS 7.10 (MikroTik), выполняющей функции BGP-маршрутизатора.

1. Выберите или [создайте](/ru/networks/vnet/instructions/net#vnet-net-add) виртуальную сеть в вашем проекте в VK Cloud. Сеть не должна быть подключена к маршрутизатору.

   Запишите следующую информацию:

   - имя и IP-адрес подсети;
   - имя сети, в которой находится подсеть.

1. [Создайте виртуальную машину](/ru/computing/iaas/instructions/vm/vm-create#iaas-vm-create) в выбранной сети.

   Запишите IP-адрес ВМ.
1. [Подключитесь](/ru/networks/directconnect/connect#directconnect-connect) к сервису Cloud Direct Connect, если этого еще не сделано.
1. Узнайте UUID подключенной сети:

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](/ru/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
   1. Перейдите в раздел **Виртуальные сети** → **Сети**.
   1. В списке сетей найдите сеть с именем `external-vni-10XXX`. Здесь `XXX` — индивидуальный порядковый номер вашего подключения.
   1. Сохраните UUID этой сети. В этом примере UUID сетевого стыка `b2b8468e-aaaa-bbbb-cccc-327c8c2670d4`.

1. Убедитесь, что собраны все сведения, необходимые для дальнейшей работы.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Объект</th>
<th class="tableblock halign-left valign-top">Клиентская сеть</th>
<th class="tableblock halign-left valign-top">Виртуальная сеть</th>
<th class="tableblock halign-left valign-top">Сеть Cloud Direct Connect</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сеть</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`customer-net`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vkcloud-net`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`external-vni-10XXX`, `b2b8468e-aaaa-bbbb-cccc-327c8c2670d4`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Подсеть</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`customer-subnet`, `10.0.0.0/24`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vkcloud-subnet`, `172.17.0.0/24`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Виртуальная машина</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`10.0.0.5`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`172.17.0.8`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">BGP-маршрутизатор</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`MikroTik`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

После выполнения описанных ниже действий итоговая схема организации сетевой связности с учетом адресации должна выглядеть следующим образом:

<img src="/ru/networks/directconnect/how-to-guides/dc-advanced-router/assets/cdc-p1address.png" alt="Схема организации сетевой связности с адресацией" class="pp-img--align-left pp-img-noBorder" />

## 1. Добавьте подсеть для Cloud Direct Connect {params[number=1.2;position=prefix;anchor=directconnect-dc-advanced-router-add-subnet]}

В сеть Cloud Direct Connect [добавьте](/ru/networks/vnet/how-to-guides/custom-subnet#vnet-custom-subnet) подсеть с маской `/30`. При добавлении переменных окружения укажите параметр `N_ID="<UUID_СЕТЕВОГО_СТЫКА>"`.

Запишите имя и CIDR подсети. В этом примере: `dc-subnet`, `192.168.0.0/30`.

## 2. Добавьте продвинутый маршрутизатор {params[number=1.3;position=prefix;anchor=directconnect-dc-advanced-router-add-advanced-router]}

[Создайте](/ru/networks/vnet/instructions/advanced-router/manage-advanced-routers#vnet-manage-advanced-routers-add) продвинутый маршрутизатор со следующими параметрами:

- **Название**: в этом примере `Advanced router`;
- **SNAT**: опция выключена.

## 3. Настройте сетевые интерфейсы продвинутого маршрутизатора {params[number=1.4;position=prefix;anchor=directconnect-dc-advanced-router-network-configure]}

1. [Добавьте](/ru/networks/vnet/instructions/advanced-router/manage-interfaces#vnet-manage-interfaces-add) интерфейс продвинутого маршрутизатора, направленный в виртуальную сеть:

   - **Название**: `vkcloud-net-iface`;
   - **Подсеть**: `vkcloud-subnet`;
   - **IP-адрес интерфейса**: `172.17.0.100`.
1. Добавьте интерфейс продвинутого маршрутизатора, направленный в сеть Cloud Direct Connect:

   - **Название**: `dc-iface`;
   - **Подсеть**: `dc-subnet`;
   - **IP-адрес интерфейса**: `192.168.0.1`.

## 4. Настройте сетевые интерфейсы BGP-маршрутизатора клиентской сети {params[number=1.5;position=prefix;anchor=directconnect-dc-advanced-router-client-configure]}

1. Добавьте сетевые интерфейсы:

   - Направленный в сеть Cloud Direct Connect — `dc-subnet`. Этот интерфейс поможет организовать связность между VK Cloud и клиентской сетью.
   - Направленный в клиентскую сеть, где расположен BGP-маршрутизатор. Эти интерфейсы используются для подключения к ресурсам внутри сети. Количество таких интерфейсов зависит от структуры сети.

   В этом примере:

   - `192.168.0.2` — интерфейс в подсеть `dc-subnet`;
   - `10.0.0.15` — интерфейс в клиентскую сеть до виртуальной машины `10.0.0.5`.

1. Настройте интерфейсы с использованием DHCP.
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

## 5. Настройте eBGP-соседство для продвинутого маршрутизатора {params[number=1.6;position=prefix;anchor=directconnect-dc-advanced-router-ebgp-router]}

Чтобы настроить связь по BGP-протоколу, нужно добавить динамические маршруты и указать BGP-соседей. Для настройки динамической маршрутизации требуются номера автономных сетей — ASN. Настройку следует выполнять с использованием приватных номеров ASN из диапазона `64512`–`65534`, при этом номер ASN на маршрутизаторах в VK Cloud и на стороне удаленной инфраструктуры должны отличаться. В примере будут использованы следующие номера:

- `65512` для сети `customer-net`;
- `64512` для сети `vkcloud-net`.

Чтобы настроить динамические маршруты на продвинутом маршрутизаторе:

1. В [личном кабинете](https://msk.cloud.vk.ru/app/) перейдите в раздел **Виртуальные сети** → **Маршрутизаторы**.
1. Откройте добавленный продвинутый маршрутизатор и перейдите на вкладку **Динамическая маршрутизация**.
1. Нажмите кнопку **Добавить BGP маршрутизатор**.
1. Укажите параметры BGP-маршрутизатора:

   - **Название**: `to-MikroTik`;
   - **Router ID**: `192.168.0.1`;
   - **ASN**: `64512`.

1. Нажмите кнопку **Создать**.
1. Откройте добавленный BGP-маршрутизатор и перейдите на вкладку **BGP соседи**.
1. Добавьте BGP-соседа. Укажите параметры:

   - **Название**: `MikroTik`;
   - **Remote neighbor**: `192.168.0.2`;
   - **Remote ASN**: `65512`.

1. Нажмите кнопку **Создать**.

Убедитесь, что маршрутизатор установил связь с соседом: маркер рядом с названием зеленый. Если вы используете BFD, убедитесь, что маркер BFD также горит зеленым.

Продвинутый маршрутизатор начнет передавать BGP-анонсы своему соседу сразу после успешного согласования BGP-соседства. Перейдите на вкладку **BGP анонсы** и убедитесь, что маршрутизатор передает анонсы всех сетей, в которые направлены его интерфейсы:

- `172.17.0.0/24`;
- `192.168.0.0/30`.

Оба анонса должны иметь зеленые маркеры.

## 6. Настройте BGP-соседство для маршрутизатора клиентской сети {params[number=1.7;position=prefix;anchor=directconnect-dc-advanced-router-bgp-client]}

1. Подключитесь к маршрутизатору в вашей локальной сети.
1. Укажите параметры для подключения по BGP-протоколу:

   - ASN локальной сети: `65512`;
   - ID маршрутизатора: `192.168.0.2`;
   - ASN внешней сети: `64512`;
   - ID BGP-соседа: `192.168.0.1`;
   - использовать BFD.

1. (Опционально) Проверьте, что установлена связь по BFD-протоколу.
1. Проверьте, что установлена связь с BGP-соседом. Если BGP соединение установлено, в ответе должны прийти значения `keepalive-time` и `uptime`, отличные от нуля.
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

## 7. Настройте статические маршруты между сетями {params[number=1.8;position=prefix;anchor=directconnect-dc-advanced-router-static-routs]}

1. Настройте статический маршрут от виртуальной сети `vkcloud-net` до клиентской сети `customer-net` через продвинутый маршрутизатор:

   1. В [личном кабинете](https://msk.cloud.vk.ru/app/) перейдите в раздел **Виртуальные сети** → **Сети**.
   1. Выберите сеть `vkcloud-net` и откройте свойства подсети.
   1. Выберите **Показывать поле статических маршрутов**.
   1. Укажите маршрут: `10.0.0.0/24 - 172.17.0.100`.
   1. Нажмите кнопку **Сохранить**.

1. Настройте статический маршрут от клиентской сети `customer-net` до виртуальной сети `vkcloud-net` через BGP-маршрутизатор клиентской сети. Маршрут должен быть к `172.17.0.0/24` через `10.0.0.15`.
1. Перезагрузите машины `172.17.0.8` и `10.0.0.5`, чтобы маршруты попали в их маршрутную сеть.
1. Проверьте, что статические маршруты прописаны на ВМ `172.17.0.8`, которая находится в виртуальной сети `vkcloud-net`:

   1. Откройте сессию терминала с ВМ `vkcloud-vm`.
   1. Выполните команду:

       ```console
       ip route
       ```

      В списке маршрутов должны быть указаны сети `10.0.0.0/24` и `192.168.0.0/30`.

1. Проверьте список маршрутов для машины `10.0.0.5`, которая находится в клиентской сети `customer-net`. В списке маршрутов должны быть указаны сети `172.17.0.0/24` и `192.168.0.0/30`.

## 8. Проверьте работоспособность {params[number=1.9;position=prefix;anchor=directconnect-dc-advanced-router-check]}

Для проверки отправьте `ping` или `traceout` до машины в противоположной сети. Если из другой сети приходит ответ, то настройка связности сетей выполнена правильно.

Например, выполните пинг с машины `172.17.0.8` в виртуальной сети до машины `10.0.0.5` в клиентской сети:

1. Откройте сессию терминала с ВМ `vkcloud-vm`.
1. Выполните пинг внутреннего IP-адреса машины в клиентской сети:

   ```console
   ping 10.0.0.5
   ```

IP-адрес должен отвечать на пинг.

## Удалите неиспользуемые ресурсы {params[number=1.10;position=prefix;anchor=directconnect-dc-advanced-router-delete]}

Если созданные ресурсы вам больше не нужны, удалите их:

1. [Удалите](/ru/computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete) виртуальную машину.
1. [Удалите](/ru/networks/vnet/instructions/router#vnet-router-delete) маршрутизаторы.
1. Удалите [подсеть](/ru/networks/vnet/instructions/net#vnet-net-subnet-delete) и [сеть](/ru/networks/vnet/instructions/net#vnet-net-delete), в которой была размещена ВМ.

