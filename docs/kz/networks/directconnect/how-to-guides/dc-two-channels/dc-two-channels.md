# VK Cloud жүйесіне екі Cloud Direct Connect арнасы арқылы қосылу {params[number=1;position=prefix;anchor=directconnect-dc-two-channels]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Cloud Direct Connect жергілікті инфрақұрылымыңыздың желілерін VK Cloud виртуалды желілеріне қосуға мүмкіндік береді. Төменде келесілердің көмегімен қосылымды қалай жасау керектігі көрсетіледі:

- екі бөлінген Cloud Direct Connect байланыс арнасы;
- [BGP](https://datatracker.ietf.org/doc/html/rfc1163) протоколы бойынша динамикалық маршруттауы бар кеңейтілген маршрутизатор;
- қосымша стандартты маршрутизатор.

Екі бөлінген Cloud Direct Connect байланыс арнасы екі тәуелсіз VK Cloud ДОД-на тәуелсіз кабельдермен тартылған және ақауға төзімді конфигурацияны құрайды.

Бұл мысалда кеңейтілген маршрутизатор интеграцияға жауап береді және қашықтағы инфрақұрылыммен байланысты қамтамасыз етеді. Виртуалды машиналар орналастырылатын желіге VK Cloud стандартты маршрутизаторы қызмет көрсетеді.

Қарастырылып отырған қосылу нұсқасы төрт виртуалды желіні пайдалануды болжайды:

- желілік түйісудің екі тәуелсіз желісі (Cloud Direct Connect);
- стандартты маршрутизаторды кеңейтілген маршрутизаторға қосуға арналған желі (транзиттік желі);
- виртуалды машиналарды орналастыруға арналған желі.

Желілік байланысты ұйымдастыру сызбасы келесідей көрінеді:

<img src="../../../../networks/directconnect/how-to-guides/dc-two-channels/assets/cdc-p3.png" alt="Желілік байланысты ұйымдастыру сызбасы" class="pp-img--align-left pp-img-noBorder" />

<info>


VK Cloud қашықтағы инфрақұрылымға [қосылудың әртүрлі нұсқаларын](../../../../networks/vnet/concepts/onpremise-connect#vnet-onpremise-connect) баптауға мүмкіндік береді. Нұсқаны таңдау жоба SDN-іне, қашықтағы инфрақұрылымнан интернетке қолжетімділікке және қосылымның ақауға төзімділігіне қойылатын талаптарға байланысты.

</info>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=directconnect-dc-two-channels-prep]}

1. Егер мұны әлі жасамаған болсаңыз, [API арқылы қолжетімділікті белсендіріңіз](../../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate).
1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. Компьютеріңізде [curl](https://curl.se/docs) және [jq](https://jqlang.org) пакеттері орнатылғанына көз жеткізіңіз.
1. Жергілікті инфрақұрылымыңыздағы желіні таңдаңыз немесе жасаңыз. Желінің интернетке қолжетімділігі болмауы мүмкін, бірақ ол келесі талаптарға сай екі маршрутизаторға қосылған болуы керек:

    - BGP протоколы арқылы қосылымды қолдайды;
    - (міндетті емес) BFD протоколын қолдайды: бұл ақау болған жағдайда маршруттауды қалпына келтіру уақытын қысқартуға мүмкіндік береді;
    - клиент желісіндегі құрылғы немесе виртуалды машина болуы мүмкін;
    - бір-бірімен iBGP протоколы арқылы өзара әрекеттеседі.

   Келесі ақпаратты жазып алыңыз:

    - ішкі желінің атауы мен IP мекенжайы;
    - ішкі желі орналасқан желінің атауы;
    - желілер арасындағы байланысты тексеру үшін пайдаланылатын ішкі желідегі машинаның IP мекенжайы;
    - BGP маршрутизаторларының атаулары.

   Мысал ретінде BGP маршрутизаторларының функцияларын орындайтын Router OS 7.10 (MikroTik) жүйесіндегі екі виртуалды машинасы бар желі пайдаланылады.

1. Жобаңызда VK Cloud ішінде виртуалды желіні таңдаңыз немесе [жасаңыз](../../../../networks/vnet/instructions/net#vnet-net-add). Желіні маршрутизаторға қосуға болмайды.

   Келесі ақпаратты жазып алыңыз:

    - ішкі желінің атауы мен IP мекенжайы;
    - ішкі желі орналасқан желінің атауы.

1. Таңдалған желіде [виртуалды машина жасаңыз](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create). Жасалған ВМ IP мекенжайын жазып алыңыз.
1. Жобаңызда VK Cloud ішінде транзиттік виртуалды желіні [жасаңыз](../../../../networks/vnet/instructions/net#vnet-net-add). Желіні маршрутизаторға қосуға болмайды.
1. Транзиттік желінің [UUID мәнін біліңіз](../../../../networks/vnet/instructions/net#vnet-net-view). Бұл мысалда: `323d97cf-aaaa-bbbb-cccc-deaa6a11ab25`.
1. Егер мұны әлі жасамаған болсаңыз, Cloud Direct Connect сервисіне [қосылыңыз](../../../../networks/directconnect/connect#directconnect-connect).
1. Cloud direct Connect желілік түйісуіне қосылған желілердің UUID мәндерін біліңіз:

    1. [Жеке кабинетте](https://kz.cloud.vk.kz/app/) **Виртуалды желілер** → **Желілер** бөліміне өтіңіз.
    1. Желілер тізімінен атауы `external-vni-10XXX` түріндегі екі желілік түйісу желісін табыңыз. Мұндағы `XXX` — қосылымыңыздың жеке реттік нөмірі.
    1. Осы желілердің UUID мәндерін сақтаңыз. Бұл мысалда желілік түйісу желілерінің UUID мәндері:
        - бірінші түйісу желісі `external-vni-10XX1`: `b2b8468e-aaaa-bbbb-cccc-327c8c2670d4`;
        - екінші түйісу желісі `external-vni-10XX2`: `a2b8967e-aaaa-bbbb-cccc-327f9a2670e5`.
1. Әрі қарай жұмыс істеуге қажетті барлық мәлімет жиналғанына көз жеткізіңіз. Төменде мысал ретінде келесі деректер пайдаланылады:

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
   <th class="tableblock halign-left valign-top">Нысан</th>
   <th class="tableblock halign-left valign-top">Клиент желісі</th>
   <th class="tableblock halign-left valign-top">Виртуалды желі</th>
   <th class="tableblock halign-left valign-top">Транзиттік желі</th>
   <th class="tableblock halign-left valign-top">Cloud Direct Connect желісі</th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Желі</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`customer-net`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`vkcloud-net`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`transit-net`, `323d97cf-aaaa-bbbb-cccc-deaa6a11ab25`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`external-vni-10XX1`, `b2b8468e-aaaa-bbbb-cccc-327c8c2670d4`
   `external-vni-10XX2`, `a2b8967e-aaaa-bbbb-cccc-327f9a2670e5`</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Ішкі желі</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`customer-subnet`, `10.0.0.0/24`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`vkcloud-subnet`, `172.17.0.0/24`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Виртуалды машина</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`client-vm`, `10.0.0.5`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`vkcloud-vm`, `172.17.0.8`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">BGP маршрутизаторы</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`MikroTik`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
   </tr>
   </tbody>
   </table>

<info>


Төменде мысалда желілік түйісу мен транзиттік желі үшін `/30` маскасы бар ішкі желілер пайдаланылатын нұсқа қарастырылады. Сондай-ақ `/24` маскасы бар стандартты ішкі желілерді [жасай](../../../../networks/vnet/instructions/net#vnet-net-subnet-add) аласыз.

</info>

## 1. Cloud Direct Connect үшін ішкі желілерді қосыңыз {params[number=1.2;position=prefix;anchor=directconnect-dc-two-channels-add-cdc-subnets]}

1. Cloud Direct Connect желілік түйісуінің `external-vni-10XX1` желісіне [`/30` маскасы бар ішкі желіні](../../../../networks/vnet/how-to-guides/custom-subnet#vnet-custom-subnet) қосыңыз.
   Қоршаған орта айнымалыларын қосқанда келесі параметрлерді көрсетіңіз:

    - `N_CIDR="192.168.0.0/30"`;
    - `N_ID="<UUID_СЕТЕВОГО_СТЫКА_1>"`.

   Ішкі желінің атауы мен CIDR мәнін жазып алыңыз.

   Бұл мысалда `external-vni-10XX1` желісі үшін:

    - ішкі желі атауы: `dc-subnet1`;
    - CIDR: `192.168.0.0/30`;
    - UUID: `b2b8468e-aaaa-bbbb-cccc-327c8c2670d4`.

1. Cloud Direct Connect желілік түйісуінің `external-vni-10XX2` желісіне [`/30` маскасы бар ішкі желіні](../../../../networks/vnet/how-to-guides/custom-subnet#vnet-custom-subnet) қосыңыз.
   Қоршаған орта айнымалыларын қосқанда келесі параметрлерді көрсетіңіз:

    - `N_CIDR="192.168.1.0/30"`;
    - `N_ID="<UUID_СЕТЕВОГО_СТЫКА_2>"`.

   Ішкі желінің атауы мен CIDR мәнін жазып алыңыз.

   Бұл мысалда `external-vni-10XX2` желісі үшін:

    - ішкі желі атауы: `dc-subnet2`;
    - CIDR: `192.168.1.0/30`;
    - UUID: `a2b8967e-aaaa-bbbb-cccc-327f9a2670e5`.

## 2. Транзиттік желі үшін ішкі желіні қосыңыз {params[number=1.3;position=prefix;anchor=directconnect-dc-two-channels-add-transit-subnet]}

Транзиттік желіге [`/30` маскасы бар ішкі желіні](../../../../networks/vnet/how-to-guides/custom-subnet#vnet-custom-subnet) қосыңыз.
Қоршаған орта айнымалыларын қосқанда келесі параметрлерді көрсетіңіз:

- `N_CIDR="192.168.2.0/30"`;
- `N_ID="<UUID_ТРАНЗИТНОЙ_СЕТИ>"`.

Ішкі желіні API арқылы жасағанда `"gateway_ip": <IP-АДРЕС_ШЛЮЗА_ДЛЯ_СТАНДАРТНОГО_МАРШРУТИЗАТОРА>` параметрін жіберіңіз.
Cloud Direct Connect ішкі желісінде бұл параметр `null` ретінде анықталған.

Ішкі желінің атауы мен CIDR мәнін жазып алыңыз. Бұл мысалда: `transit-subnet`, `192.168.2.0/30`.

## 3. Стандартты маршрутизаторды қосыңыз {params[number=1.4;position=prefix;anchor=directconnect-dc-two-channels-add-standart-router]}

Келесі параметрлері бар стандартты маршрутизаторды [жасаңыз](../../../../networks/vnet/instructions/router#vnet-router-add):

- **SDN**: `Sprut`. Өріс жобаға SDN Sprut және Neutron қосылған болса көрсетіледі.
- **Атауы**: бұл мысалда `Standard router`.
- **Сыртқы желіге қосылу**: опция қосулы.

## 4. Кеңейтілген маршрутизаторды қосыңыз {params[number=1.5;position=prefix;anchor=directconnect-dc-two-channels-add-advanced-router]}

Келесі параметрлері бар кеңейтілген маршрутизаторды [жасаңыз](../../../../networks/vnet/instructions/advanced-router/manage-advanced-routers#vnet-manage-advanced-routers-add):

- **Атауы**: бұл мысалда `Advanced router`.
- **SNAT**: опция өшірулі.

## 5. Кеңейтілген маршрутизатордың желілік интерфейстерін баптаңыз {params[number=1.6;position=prefix;anchor=directconnect-dc-two-channels-advanced-network-configure]}

1. Виртуалды желіге бағытталған кеңейтілген маршрутизатор интерфейсін [қосыңыз](../../../../networks/vnet/instructions/advanced-router/manage-interfaces#vnet-manage-interfaces-add):

    - **Атауы**: `transit-net-iface`;
    - **Ішкі желі**: `transit-subnet`;
    - **Интерфейс IP мекенжайы**: `192.168.2.1`.

1. Cloud Direct Connect `external-vni-10XX1` желісіне бағытталған кеңейтілген маршрутизатор интерфейсін [қосыңыз](../../../../networks/vnet/instructions/advanced-router/manage-interfaces#vnet-manage-interfaces-add):

    - **Атауы**: `dc-iface1`;
    - **Ішкі желі**: `dc-subnet1`;
    - **Интерфейс IP мекенжайы**: `192.168.0.1`.

1. Cloud Direct Connect `external-vni-10XX1` желісіне бағытталған кеңейтілген маршрутизатор интерфейсін [қосыңыз](../../../../networks/vnet/instructions/advanced-router/manage-interfaces#vnet-manage-interfaces-add):

    - **Атауы**: `dc-iface2`;
    - **Ішкі желі**: `dc-subnet2`;
    - **Интерфейс IP мекенжайы**: `192.168.1.1`.

## 6. Клиент желісіндегі BGP маршрутизаторларының желілік интерфейстерін баптаңыз {params[number=1.7;position=prefix;anchor=directconnect-dc-two-channels-client-network-configure]}

1. Бірінші маршрутизатор үшін желілік интерфейстерді қосыңыз:

    - Cloud Direct Connect `dc-subnet1` желісіне бағытталған. Бұл интерфейс VK Cloud пен клиент желісі арасындағы байланысты ұйымдастыруға көмектеседі.
    - BGP маршрутизаторы орналасқан клиент желісіне бағытталған. Бұл интерфейс желі ішіндегі ресурстарға қосылу үшін пайдаланылады. Мұндай интерфейстер саны желі құрылымына байланысты.

   Бұл мысалда:

    - `192.168.0.2` — `dc-subnet1` ішкі желісіне интерфейс;
    - `10.0.0.15` — `10.0.0.5` виртуалды машинасына дейінгі клиент желісіне интерфейс.

1. Бірінші маршрутизатордың интерфейстерін DHCP пайдаланып баптаңыз.

1. Жүйелік идентификаторды (System ID) баптаңыз.

1. BGP анонсына арналған желілер тізімін дайындаңыз.

1. (Міндетті емес) Егер маршрутизатор BFD-ні қолдаса, BFD протоколын баптаңыз.

   <details>
   <summary>MikroTik үшін баптау мысалы</summary>


    1. Желілік интерфейстерді қосу үшін MikroTik-ке SSH арқылы қосылып, команданы орындаңыз:

       ```console
       /ip address add address=192.168.0.2/30 interface ether1
       /ip address add address=10.0.0.15/24 interface ether2
       ```

    1. Интерфейстерді DHCP пайдаланып баптаңыз:

       ```console
       /ip dhcp-client
       add add-default-route=no interface=ether1
       add add-default-route=no interface=ether2
       ```

    1. Жүйелік идентификаторды (System ID) баптаңыз:

       ```console
       /system identity
       set name=bgp-customer
       ```

    1. BGP анонсына арналған желілер тізімін дайындаңыз:

       ```console
       /ip firewall address-list
       add address=10.0.0.0/24 list=bgp_networks
       ```

    1. BFD протоколын баптаңыз:

       ```console
       /routing bfd configuration
       add disabled=no interfaces=ether1
       ```

   
   </details>

1. Екінші маршрутизатор үшін желілік интерфейстерді қосыңыз:

    - Cloud Direct Connect `dc-subnet2` желісіне бағытталған. Бұл интерфейс VK Cloud пен клиент желісі арасындағы байланысты ұйымдастыруға көмектеседі.
    - BGP маршрутизаторы орналасқан клиент желісіне бағытталған. Бұл интерфейс желі ішіндегі ресурстарға қосылу үшін пайдаланылады. Мұндай интерфейстер саны желі құрылымына байланысты.

   Бұл мысалда:

    - `192.168.1.2` — `dc-subnet2` ішкі желісіне интерфейс;
    - `10.0.0.16` — `10.0.0.5` виртуалды машинасына дейінгі клиент желісіне интерфейс.

1. Екінші маршрутизатордың интерфейстерін DHCP пайдаланып баптаңыз.

1. Жүйелік идентификаторды (System ID) баптаңыз.

1. BGP анонсына арналған желілер тізімін дайындаңыз.

1. (Міндетті емес) Егер маршрутизатор BFD-ні қолдаса, BFD протоколын баптаңыз.

   <details>
   <summary>MikroTik үшін баптау мысалы</summary>


    1. Желілік интерфейстерді қосу үшін MikroTik-ке SSH арқылы қосылып, команданы орындаңыз:

       ```console
       /ip address add address=192.168.1.2/30 interface ether1
       /ip address add address=10.0.0.16/24 interface ether2
       ```

    1. Интерфейстерді DHCP пайдаланып баптаңыз:

       ```console
       /ip dhcp-client
       add add-default-route=no interface=ether1
       add add-default-route=no interface=ether2
       ```

    1. Жүйелік идентификаторды (System ID) баптаңыз:

       ```console
       /system identity
       set name=bgp-customer
       ```

    1. BGP анонсына арналған желілер тізімін дайындаңыз:

       ```console
       /ip firewall address-list
       add address=10.0.0.0/24 list=bgp_networks
       ```

    1. BFD протоколын баптаңыз:

       ```console
       /routing bfd configuration
       add disabled=no interfaces=ether1
       ```

   
   </details>

## 7. Транзиттік желіні стандартты маршрутизаторға қосыңыз {params[number=1.8;position=prefix;anchor=directconnect-dc-two-channels-connect-transit-network]}

1. [Жеке кабинетте](https://kz.cloud.vk.kz/app) **Виртуалды желілер** → **Желілер** бөліміне өтіңіз.
1. `transit-net` транзиттік желісінің атауын басып, **Желіні баптау** қойындысына өтіңіз.
1. `Standard router` стандартты маршрутизаторын таңдаңыз.
1. **Интернетке қолжетімділік** опциясын қосыңыз.
1. **Өзгерістерді сақтау** түймесін басыңыз.
1. Ішкі желі үшін шлюздің тіркелуін тексеріңіз:

    1. [Жеке кабинетте](https://kz.cloud.vk.kz/app) **Виртуалды желілер** → **Желілер** бөліміне өтіңіз.
    1. `transit-net` транзиттік желісінің атауын, содан кейін `transit-subnet` ішкі желісінің атауын басып, **Порттар** қойындысына өтіңіз.
    1. Шлюздің IP мекенжайы бар порт ішкі желіде тіркелгеніне және **Қосылған** мәртебесіне ие екеніне көз жеткізіңіз.

## 8. Жетілдірілген маршрутизатор үшін бірінші стык желісі арқылы eBGP-көршілікті баптау {params[number=1.9;position=prefix;anchor=directconnect-dc-two-channels-ebgp-advanced-first]}

BGP-хаттамосы бойынша байланысты баптау үшін динамикалық маршруттарды қосу және BGP-көршілерді көрсету қажет. Динамикалық маршрутизацияны баптау үшін `64512`–`65534` диапазонындағы жеке автономды желілердің (ASN) нөмірлерін пайдаланыңыз. VK Cloud ішіндегі маршрутизаторлардағы ASN нөмірлері және қашықтағы инфрақұрылым жағындағылар әр түрлі болуы тиіс. Мысалда келесі нөмірлер пайдаланылады:

- `customer-net` желісі үшін `65512`;
- `vkcloud-net` желісі үшін `64512`.

Жетілдірілген маршрутизаторда `external-vni-10XX1` стык желісі арқылы динамикалық маршруттарды баптау үшін:

1. [Жеке кабинетте](https://kz.cloud.vk.kz/app/) **Виртуалды желілер** → **Маршрутизаторлар** бөліміне өтіңіз.
1. Қосылған жетілдірілген маршрутизаторды ашып, **Динамикалық маршрутизация** қойыншасына өтіңіз.
1. **BGP маршрутизатор қосу** түймесін басыңыз.
1. BGP-маршрутизатордың параметрлерін көрсетіңіз:

   - **Атауы**: `to-MikroTik1`;
   - **Router ID**: `192.168.0.1`;
   - **ASN**: `64512`.

1. **Жасау** түймесін басыңыз.
1. Қосылған BGP-маршрутизаторды ашып, **BGP көршілер** қойыншасына өтіңіз.
1. BGP-көршіні қосыңыз. Параметрлерді көрсетіңіз:

   - **Атауы**: `MikroTik1`;
   - **Remote neighbor**: `192.168.0.2`;
   - **Remote ASN**: `65512`.

1. **Жасау** түймесін басыңыз.

Маршрутизатор көршімен байланыс орнатқанын тексеріңіз: атауының жанындағы маркер жасыл түсті. BFD пайдалансаңыз, BFD маркерінің де жасыл жанғанын тексеріңіз.

Жетілдірілген маршрутизатор BGP-көршілік сәтті келісілгеннен кейін бірден өз көршісіне BGP-анонстарды жібере бастайды. **BGP анонстар** қойыншасына өтіп, маршрутизатор өз интерфейстері бағытталған барлық желілердің анонстарын жіберіп тұрғанын тексеріңіз:

- `172.17.0.0/24`;
- `192.168.0.0/30`;
- `192.168.2.0/30`.

Барлық анонстардың жасыл маркерлері болуы тиіс.

## 9. Жетілдірілген маршрутизатор үшін екінші стык желісі арқылы eBGP-көршілікті баптау {params[number=1.10;position=prefix;anchor=directconnect-dc-two-channels-ebgp-advanced-second]}

BGP-хаттамосы бойынша байланысты баптау үшін динамикалық маршруттарды қосу және BGP-көршілерді көрсету қажет. Динамикалық маршрутизацияны баптау үшін `64512`–`65534` диапазонындағы жеке автономды желілердің (ASN) нөмірлерін пайдаланыңыз. VK Cloud ішіндегі маршрутизаторлардағы ASN нөмірлері және қашықтағы инфрақұрылым жағындағылар әр түрлі болуы тиіс. Мысалда келесі нөмірлер пайдаланылады:

- `customer-net` желісі үшін `65512`;
- `vkcloud-net` желісі үшін `64512`.

Жетілдірілген маршрутизаторда `external-vni-10XX2` стык желісі арқылы динамикалық маршруттарды баптау үшін:

1. [Жеке кабинетте](https://kz.cloud.vk.kz/app/) **Виртуалды желілер** → **Маршрутизаторлар** бөліміне өтіңіз.
1. Қосылған жетілдірілген маршрутизаторды ашып, **Динамикалық маршрутизация** қойыншасына өтіңіз.
1. **BGP маршрутизатор қосу** түймесін басыңыз.
1. BGP-маршрутизатордың параметрлерін көрсетіңіз:

   - **Атауы**: `to-MikroTik2`;
   - **Router ID**: `192.168.1.1`;
   - **ASN**: `64512`.

1. **Жасау** түймесін басыңыз.
1. Қосылған BGP-маршрутизаторды ашып, **BGP көршілер** қойыншасына өтіңіз.
1. BGP-көршіні қосыңыз. Параметрлерді көрсетіңіз:

   - **Атауы**: `MikroTik`;
   - **Remote neighbor**: `192.168.1.2`;
   - **Remote ASN**: `65512`.

1. **Жасау** түймесін басыңыз.

Маршрутизатор көршімен байланыс орнатқанын тексеріңіз: атауының жанындағы маркер жасыл түсті. BFD пайдалансаңыз, BFD маркерінің де жасыл жанғанын тексеріңіз.

Жетілдірілген маршрутизатор BGP-көршілік сәтті келісілгеннен кейін бірден өз көршісіне BGP-анонстарды жібере бастайды. **BGP анонстар** қойыншасына өтіп, маршрутизатор өз интерфейстері бағытталған барлық желілердің анонстарын жіберіп тұрғанын тексеріңіз:

- `172.17.0.0/24`;
- `192.168.1.0/30`;
- `192.168.2.0/30`.

Барлық анонстардың жасыл маркерлері болуы тиіс.

## 10. Бірінші түйісу желісі арқылы клиент желісінің маршрутизаторы үшін BGP көршілігін баптаңыз {params[number=1.11;position=prefix;anchor=directconnect-dc-two-channels-bgp-client-first]}

1. Жергілікті желіңіздегі маршрутизаторға қосылыңыз.
1. `external-vni-10XX1` желісі арқылы BGP протоколы бойынша қосылу үшін параметрлерді көрсетіңіз:

    - жергілікті желінің ASN: `65512`;
    - маршрутизатор ID: `192.168.0.2`;
    - сыртқы желінің ASN: `64512`;
    - BGP көршісінің ID: `192.168.0.1`;
    - BFD пайдалану.

1. (Міндетті емес) BFD протоколы бойынша байланыс орнатылғанын тексеріңіз.
1. BGP көршісімен байланыс орнатылғанын тексеріңіз. Егер BGP қосылымы орнатылса, жауапта нөлден өзгеше `keepalive-time` және `uptime` мәндері келуі керек.
1. Қолжетімді барлық BGP маршруттарын қарап шығыңыз. Маршруттар тізімінде `172.17.0.0/24` және `192.168.0.0/30` желілері көрсетілуі керек.

<details>
<summary>MikroTik үшін баптау мысалы</summary>


1. MikroTik-ке SSH арқылы қосылып, команданы орындаңыз:

    ```console
    /routing bgp connection
    add address-families=ip as=65512 local.address=192.168.0.2 .role=ebgp name=bgp-customer output.network=bgp_networks remote.address=192.168.0.1 .as=64512 router-id=192.168.0.2 use-bfd=yes
    ```
1. BFD протоколы бойынша байланыс орнатылғанын тексеріңіз. Команданы орындаңыз:

   ```console
   /routing bfd session print
   ```

   Жауап мысалы:

   ```console
      Flags: U - up, I - inactive 
   0 U multihop=no vrf=main remote-address=192.168.0.1%ether1 local-address=192.168.0.2 state=up state-changes=1 uptime=3h27m12s desired-tx-interval=200ms actual-tx-interval=100ms 
     required-min-rx=200ms remote-min-rx=10ms multiplier=5 hold-time=1s packets-rx=75343 packets-tx=72203
   ```

1. MikroTik жағында BGP көршісімен байланыс орнатылғанын тексеріңіз. Команданы орындаңыз:

   ```console
   /routing bgp session print
   ```

   Жауап мысалы:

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
1. Барлық MikroTik маршруттарын көру үшін команданы орындаңыз:

   ```console
   /ip route print where bgp
   ```

   Жауап мысалы:

   ```console
   Flags: D - DYNAMIC; A - ACTIVE; b, y - BGP-MPLS-VPN
   Columns: DST-ADDRESS, GATEWAY, DISTANCE
       DST-ADDRESS    GATEWAY       DISTANCE
   DAb 172.17.0.0/24  192.168.0.1        20
   D b 192.168.0.0/30 192.168.0.1        20
   ```
</details>

## 11. Екінші түйісу желісі арқылы клиент желісінің маршрутизаторы үшін BGP көршілігін баптаңыз {params[number=1.12;position=prefix;anchor=directconnect-dc-two-channels-bgp-client-second]}

1. Жергілікті желіңіздегі маршрутизаторға қосылыңыз.
1. `external-vni-10XX2` желісі арқылы BGP протоколы бойынша қосылу үшін параметрлерді көрсетіңіз:

    - жергілікті желінің ASN: `65512`;
    - маршрутизатор ID: `192.168.1.2`;
    - сыртқы желінің ASN: `64512`;
    - BGP көршісінің ID: `192.168.1.1`;
    - BFD пайдалану.

1. (Міндетті емес) BFD протоколы бойынша байланыс орнатылғанын тексеріңіз.
1. BGP көршісімен байланыс орнатылғанын тексеріңіз. Егер BGP қосылымы орнатылса, жауапта нөлден өзгеше `keepalive-time` және `uptime` мәндері келуі керек.
1. Қолжетімді барлық BGP маршруттарын қарап шығыңыз. Маршруттар тізімінде `172.17.0.0/24` және `192.168.0.0/30` желілері көрсетілуі керек.

<details>
<summary>MikroTik үшін баптау мысалы</summary>


1. MikroTik-ке SSH арқылы қосылып, команданы орындаңыз:

    ```console
    /routing bgp connection
    add address-families=ip as=65512 local.address=192.168.1.2 .role=ebgp name=bgp-customer output.network=bgp_networks remote.address=192.168.1.1 .as=64512 router-id=192.168.1.2 use-bfd=yes
    ```

1. BFD протоколы бойынша байланыс орнатылғанын тексеріңіз. Команданы орындаңыз:

   ```console
   /routing bfd session print
   ```

   Жауап мысалы:

   ```console
      Flags: U - up, I - inactive 
   0 U multihop=no vrf=main remote-address=192.168.1.1%ether1 local-address=192.168.1.2 state=up state-changes=1 uptime=3h27m12s desired-tx-interval=200ms actual-tx-interval=100ms 
     required-min-rx=200ms remote-min-rx=10ms multiplier=5 hold-time=1s packets-rx=75343 packets-tx=72203
   ```

1. MikroTik жағында BGP көршісімен байланыс орнатылғанын тексеріңіз. Команданы орындаңыз:

   ```console
   /routing bgp session print
   ```

   Жауап мысалы:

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
1. Барлық MikroTik маршруттарын көру үшін команданы орындаңыз:

   ```console
   /ip route print where bgp
   ```

   Жауап мысалы:

   ```console
   Flags: D - DYNAMIC; A - ACTIVE; b, y - BGP-MPLS-VPN
   Columns: DST-ADDRESS, GATEWAY, DISTANCE
       DST-ADDRESS    GATEWAY       DISTANCE
   DAb 172.17.0.0/24  192.168.1.1        20
   D b 192.168.1.0/30 192.168.1.1        20
   ```
</details>

## 12. Стандартты маршрутизаторда клиент желісіне статикалық маршруттарды баптаңыз {params[number=1.13;position=prefix;anchor=directconnect-dc-two-channels-standart-static-routs]}

1. [Жеке кабинетте](https://kz.cloud.vk.kz/app/) **Виртуалды желілер** → **Маршрутизаторлар** бөліміне өтіңіз.
1. `Standard router` стандартты маршрутизаторының атауын басып, **Статикалық маршруттар** қойындысына өтіңіз.
1. **Статикалық маршрутты қосу** түймесін басыңыз.
1. Тағайындалған желіні көрсетіңіз: клиент желісінің адрестік префиксі, бұл мысалда `10.0.0.0/24`.
1. Аралық түйінді (Next HOP) көрсетіңіз: кеңейтілген маршрутизатордың IP мекенжайын.
1. **Маршрутты қосу** түймесін басыңыз.

## 13. Кеңейтілген маршрутизаторда виртуалды машиналар желісіне статикалық маршруттарды баптаңыз {params[number=1.14;position=prefix;anchor=directconnect-dc-two-channels-advanced-static-routs]}

1. [Жеке кабинетте](https://kz.cloud.vk.kz/app/) **Виртуалды желілер** → **Маршрутизаторлар** бөліміне өтіңіз.
1. `Advanced router` кеңейтілген маршрутизаторының атауын басып, **Статикалық маршруттар** қойындысына өтіңіз.
1. **Статикалық маршрутты қосу** түймесін басыңыз.
1. Тағайындалған желіні көрсетіңіз: виртуалды машиналар желісінің адрестік префиксі, бұл мысалда `172.17.0.0/24`.
1. Аралық түйінді (Next HOP) көрсетіңіз: стандартты маршрутизатордың IP мекенжайын.
1. **Қосу** түймесін басыңыз.

## 14. Виртуалды машиналар желісіне арналған статикалық маршрутты BGP анонсына қосыңыз {params[number=1.15;position=prefix;anchor=directconnect-dc-two-channels-bgp-static-route]}

1. [Жеке кабинетте](https://kz.cloud.vk.kz/app/) **Виртуалды желілер** → **Маршрутизаторлар** бөліміне өтіңіз.
1. `Advanced router` кеңейтілген маршрутизаторының атауын басып, **Динамикалық маршруттау** қойындысына өтіңіз.
1. Бұрын жасалған BGP баптауын басып, **BGP анонстары** қойындысына өтіңіз.
1. **Жаңа анонс қосу** түймесін басыңыз.
1. Параметрлерді көрсетіңіз:

    - **Анонс түрі**: статикалық.
    - **Тағайындалған желі**: виртуалды машиналар желісінің адрестік префиксі, бұл мысалда `172.17.0.0/24`.
    - **Әдепкі шлюз**: стандартты маршрутизатордың IP мекенжайы.
1. **Қосу** түймесін басыңыз.
1. `172.17.0.8` және `10.0.0.5` машиналарын маршруттар олардың маршруттау желісіне түсуі үшін қайта жүктеңіз.

## 15. Жұмысқа қабілеттілікті тексеріңіз {params[number=1.16;position=prefix;anchor=directconnect-dc-two-channels-check]}

Бір желіден қосылған желідегі машинаға дейін `ping` немесе `traceroute` жіберіңіз. Егер басқа желіден жауап келсе, онда желілердің байланысын баптау дұрыс орындалған.

Мысалы, виртуалды желідегі `172.17.0.8` машинасынан клиент желісіндегі `10.0.0.5` машинасына пинг орындаңыз:

1. `vkcloud-vm` ВМ үшін терминал сессиясын ашыңыз.
1. Клиент желісіндегі машинаның ішкі IP мекенжайына пинг орындаңыз:

   ```console
   ping 10.0.0.5
   ```

IP мекенжайы пингке жауап беруі керек.

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.17;position=prefix;anchor=directconnect-dc-two-channels-delete]}

Егер жасалған ресурстар енді қажет болмаса, оларды жойыңыз:

1. Виртуалды машинаны [жойыңыз](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete).
1. Маршрутизаторларды [жойыңыз](../../../../networks/vnet/instructions/router#vnet-router-delete).
1. Транзиттік және виртуалды машиналарды орналастыруға арналған [ішкі желілер мен](../../../../networks/vnet/instructions/net#vnet-net-subnet-delete) [желілерді](../../../../networks/vnet/instructions/net#vnet-net-delete) жойыңыз.