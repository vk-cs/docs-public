# VK Cloud жүйесіне Cloud Direct Connect желісі және қосымша стандартты маршрутизатор арқылы қосылу {params[number=1;position=prefix;anchor=directconnect-dc-standard-router]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Cloud Direct Connect сіздің жергілікті инфрақұрылымыңыздағы желіні VK Cloud виртуалды желілеріне қосудың әртүрлі [нұсқаларын](../../../../networks/vnet/concepts/onpremise-connect#vnet-onpremise-connect) ұйымдастыруға мүмкіндік береді. Бұл мысалда қосылу Cloud Direct Connect бөлінген байланыс арнасы, [BGP](https://datatracker.ietf.org/doc/html/rfc1163) протоколы бойынша динамикалық маршруттауы бар жетілдірілген маршрутизатор және қосымша стандартты маршрутизатор көмегімен жасалады.

Бұл мысалда жетілдірілген маршрутизатор интеграцияға жауап береді және қашықтағы инфрақұрылыммен байланысты қамтамасыз етеді. Виртуалды машиналар орналастырылған желіге VK Cloud стандартты маршрутизаторы қызмет көрсетеді.

<info>


Мұндай қосылу нұсқасы үшін BGP протоколын пайдалану міндетті емес. Сіздің қосылу схемаңыз осы нұсқаулықта қолданылған схемадан өзгеше болуы мүмкін.

</info>

Қарастырылып отырған қосылу нұсқасы үш виртуалды желіні пайдалануды болжайды:

- желілік түйісу желісі (Cloud Direct Connect);
- стандартты маршрутизаторды жетілдірілген маршрутизаторға қосуға арналған желі (транзиттік желі);
- виртуалды машиналарды орналастыруға арналған желі.

BGP протоколын пайдаланатын нұсқа үшін желілік байланыстылықты ұйымдастыру схемасы мынадай түрде көрінеді:

<img src="../../../../networks/directconnect/how-to-guides/dc-standard-router/assets/cdc-p2.png" alt="Желілік байланыстылықты ұйымдастыру схемасы" class="pp-img--align-left pp-img-noBorder" />

Стандартты және жетілдірілген маршрутизаторлардың комбинациясын пайдалану стандартты маршрутизаторды қолданбайтын [қосылу](../../../../networks/directconnect/how-to-guides/dc-advanced-router#directconnect-dc-advanced-router) шектеулерін айналып өтуге мүмкіндік береді.

<info>


VK Cloud қашықтағы инфрақұрылымға қосудың әртүрлі [нұсқаларын](../../../../networks/vnet/concepts/onpremise-connect#vnet-onpremise-connect) баптауға мүмкіндік береді. Нұсқаны таңдау жоба SDN-іне, қашықтағы инфрақұрылымнан интернетке қолжетімділікке және қосылымның ақауға төзімділігіне қойылатын талаптарға байланысты.

</info>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=directconnect-dc-standard-router-prep]}

1. Егер бұл әлі жасалмаса, [API арқылы қолжетімділікті белсендіріңіз](../../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate).
1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. Компьютеріңізде [curl](https://curl.se/docs) және [jq](https://jqlang.org) пакеттері орнатылғанына көз жеткізіңіз.
1. Жергілікті инфрақұрылымыңыздағы желіні таңдаңыз немесе жасаңыз. Желіде интернетке қолжетімділік болмауы мүмкін, бірақ ол мынадай маршрутизаторға қосылған болуы тиіс:

    - BGP протоколы бойынша қосылуды қолдайды;
    - (опционалды) BFD протоколын қолдайды: бұл ақау болған жағдайда маршруттауды қалпына келтіру уақытын қысқартуға мүмкіндік береді;
    - клиент желісіндегі құрылғы немесе виртуалды машина болуы мүмкін.

   Келесі ақпаратты жазып алыңыз:

    - ішкі желінің атауы мен IP мекенжайы;
    - ішкі желі орналасқан желінің атауы;
    - желілер арасындағы байланысты тексеру үшін пайдаланылатын ішкі желідегі машинаның IP мекенжайы;
    - BGP маршрутизаторының атауы.

   Мысал үшін BGP маршрутизаторы функцияларын орындайтын Router OS 7.10 (MikroTik) виртуалды машинасы бар желі пайдаланылады.

1. VK Cloud жүйесіндегі жобаңызда виртуалды желіні таңдаңыз немесе [жасаңыз](../../../../networks/vnet/instructions/net#vnet-net-add). Желі маршрутизаторға қосылмауы тиіс.

   Келесі ақпаратты жазып алыңыз:

    - ішкі желінің атауы мен IP мекенжайы;
    - ішкі желі орналасқан желінің атауы.

1. Таңдалған желіде [виртуалды машина жасаңыз](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create). Жасалған ВМ IP мекенжайын жазып алыңыз.
1. VK Cloud жүйесіндегі жобаңызда транзиттік виртуалды желіні [жасаңыз](../../../../networks/vnet/instructions/net#vnet-net-add). Желі маршрутизаторға қосылмауы тиіс.
1. Транзиттік желінің [UUID мәнін біліңіз](../../../../networks/vnet/instructions/net#vnet-net-view). Бұл мысалда: `323d97cf-aaaa-bbbb-cccc-deaa6a11ab25`.
1. Егер бұл әлі жасалмаса, [Cloud Direct Connect](/kz/networks/directconnect) сервисіне [қосылыңыз](../../../../networks/directconnect/connect#directconnect-connect).
1. Қосылған желілік түйісу желісінің (Cloud Direct Connect) UUID мәнін біліңіз:

    1. [Жеке кабинетте](https://kz.cloud.vk.kz/app/) **Виртуалды желілер** → **Желілер** бөліміне өтіңіз.
    1. Желілер тізімінен `external-vni-10XXX` атауы бар желілік түйісу желісін табыңыз. Мұндағы `XXX` — қосылымыңыздың жеке реттік нөмірі.
    1. Осы желінің UUID мәнін сақтаңыз. Бұл мысалда желілік түйісудің UUID мәні `b2b8468e-aaaa-bbbb-cccc-327c8c2670d4`.

1. Әрі қарай жұмыс істеу үшін қажет барлық мәлімет жиналғанына көз жеткізіңіз. Төменде мысал ретінде келесі деректер пайдаланылады:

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
   <td class="tableblock halign-left valign-top"><p class="tableblock">`external-vni-10XXX`, `b2b8468e-aaaa-bbbb-cccc-327c8c2670d4`</p></td>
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


Төмендегі мысалда желілік түйісу мен транзиттік желі үшін `/30` маскасы бар ішкі желілер пайдаланылатын нұсқа қарастырылады. Сондай-ақ `/24` маскасы бар стандартты ішкі желілерді де [жасай аласыз](../../../../networks/vnet/instructions/net#vnet-net-subnet-add).

</info>

## 1. Cloud Direct Connect үшін ішкі желі қосыңыз {params[number=1.2;position=prefix;anchor=directconnect-dc-standard-router-add-cdc-subnet]}

Cloud Direct Connect желілік түйісу желісіне [`/30` маскасы бар ішкі желіні](../../../../networks/vnet/how-to-guides/custom-subnet#vnet-custom-subnet) қосыңыз.
Қоршаған орта айнымалыларын қосқанда келесі параметрлерді көрсетіңіз:

- `N_CIDR="192.168.0.0/30"`;
- `N_ID="<UUID_СЕТЕВОГО_СТЫКА>"`.

Ішкі желінің атауы мен CIDR мәнін жазып алыңыз. Бұл мысалда: `dc-subnet`, `192.168.0.0/30`.

## 2. Транзиттік желі үшін ішкі желі қосыңыз {params[number=1.3;position=prefix;anchor=directconnect-dc-standard-router-add-transit-subnet]}

Транзиттік желіге [`/30` маскасы бар ішкі желіні](../../../../networks/vnet/how-to-guides/custom-subnet#vnet-custom-subnet) қосыңыз.
Қоршаған орта айнымалыларын қосқанда келесі параметрлерді көрсетіңіз:

- `N_CIDR="192.168.1.0/30"`;
- `N_ID="<UUID_ТРАНЗИТНОЙ_СЕТИ>"`.

Ішкі желіні API арқылы жасағанда `"gateway_ip": <IP_АДРЕС_ШЛЮЗА_ДЛЯ_СТАНДАРТНОГО_МАРШРУТИЗАТОРА>` параметрін беріңіз.
Cloud Direct Connect ішкі желісінде бұл параметр `null` ретінде анықталған.

Ішкі желінің атауы мен CIDR мәнін жазып алыңыз. Бұл мысалда: `transit-subnet`, `192.168.1.0/30`.

## 3. Стандартты маршрутизатор қосыңыз {params[number=1.4;position=prefix;anchor=directconnect-dc-standard-router-add-standart-router]}

[Келесі параметрлермен](../../../../networks/vnet/instructions/router#vnet-router-add) стандартты маршрутизаторды жасаңыз:

- **SDN**: `Sprut`. Өріс жобаға SDN Sprut пен Neutron қосылған болса көрсетіледі.
- **Атауы**: бұл мысалда `Standard router`.
- **Сыртқы желіге қосылу**: опция қосылған.

## 4. Жетілдірілген маршрутизатор қосыңыз {params[number=1.5;position=prefix;anchor=directconnect-dc-standard-router-add-advanced-router]}

[Келесі параметрлермен](../../../../networks/vnet/instructions/advanced-router/manage-advanced-routers#vnet-manage-advanced-routers-add) жетілдірілген маршрутизаторды жасаңыз:

- **Атауы**: бұл мысалда `Advanced router`.
- **SNAT**: опция өшірілген.

## 5. Жетілдірілген маршрутизатордың желілік интерфейстерін баптаңыз {params[number=1.6;position=prefix;anchor=directconnect-dc-standard-router-advanced-router-network-configure]}

1. [Виртуалды желіге бағытталған](../../../../networks/vnet/instructions/advanced-router/manage-interfaces#vnet-manage-interfaces-add) жетілдірілген маршрутизатор интерфейсін қосыңыз:

    - **Атауы**: `transit-net-iface`;
    - **Ішкі желі**: `transit-subnet`;
    - **Интерфейстің IP мекенжайы**: `192.168.1.1`.
1. [Cloud Direct Connect желісіне бағытталған](../../../../networks/vnet/instructions/advanced-router/manage-interfaces#vnet-manage-interfaces-add) жетілдірілген маршрутизатор интерфейсін қосыңыз:

    - **Атауы**: `dc-iface`;
    - **Ішкі желі**: `dc-subnet`;
    - **Интерфейстің IP мекенжайы**: `192.168.0.1`.

## 6. Клиент желісінің BGP маршрутизаторының желілік интерфейстерін баптаңыз {params[number=1.7;position=prefix;anchor=directconnect-dc-standard-router-client-network-configure]}

1. Желілік интерфейстерді қосыңыз:

    - Cloud Direct Connect желісіне бағытталған — `dc-subnet`. Бұл интерфейс VK Cloud пен клиент желісі арасындағы байланыстылықты ұйымдастыруға көмектеседі.
    - BGP маршрутизаторы орналасқан клиент желісіне бағытталған. Бұл интерфейс желі ішіндегі ресурстарға қосылу үшін пайдаланылады. Мұндай интерфейстер саны желі құрылымына байланысты.

   Бұл мысалда:

    - `192.168.0.2` — `dc-subnet` ішкі желісіне интерфейс;
    - `10.0.0.15` — `10.0.0.5` виртуалды машинасына дейінгі клиент желісіне интерфейс.

1. Интерфейстерді DHCP арқылы баптаңыз.

1. Жүйелік идентификаторды (System ID) баптаңыз.

1. BGP анонсына арналған желілер тізімін дайындаңыз.

1. (Опционалды) Егер маршрутизатор BFD қолдаса, BFD протоколын баптаңыз.

<details>
<summary>MikroTik үшін баптау мысалы</summary>


1. Желілік интерфейстерді қосу үшін MikroTik құрылғысына SSH арқылы қосылып, команданы орындаңыз:

   ```console
    /ip address add address=192.168.0.2/30 interface ether1
    /ip address add address=10.0.0.15/24 interface ether2
   ```

1. Интерфейстерді DHCP арқылы баптаңыз:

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

## 7. Транзиттік желіні стандартты маршрутизаторға қосыңыз {params[number=1.8;position=prefix;anchor=directconnect-dc-standard-router-connect-transit-network]}

1. [Жеке кабинетте](https://kz.cloud.vk.kz/app) **Виртуалды желілер** → **Желілер** бөліміне өтіңіз.
1. `transit-net` транзиттік желісінің атауын басып, **Желіні баптау** қойындысына өтіңіз.
1. `Standard router` стандартты маршрутизаторын таңдаңыз.
1. **Интернетке қолжетімділік** опциясын қосыңыз.
1. **Өзгерістерді сақтау** батырмасын басыңыз.
1. Ішкі желі үшін шлюздің тіркелуін тексеріңіз:

    1. Жеке кабинетте **Виртуалды желілер** → **Желілер** бөліміне өтіңіз.
    1. `transit-net` транзиттік желісінің атауын, содан кейін `transit-subnet` ішкі желісінің атауын басып, **Порттар** қойындысына өтіңіз.
    1. Шлюздің IP мекенжайы бар порттың ішкі желіде тіркелгеніне және **Қосылған** күйіне ие екеніне көз жеткізіңіз.

## 8. Жоғары деңгейлі маршрутизатор үшін eBGP-көршілестікті конфигурациялау {params[number=1.9;position=prefix;anchor=directconnect-dc-standard-router-bgp-advanced-router]}

BGP-хаттамасы бойынша байланысты конфигурациялау үшін динамикалық маршруттарды қосу және BGP-көршілерді көрсету қажет. Динамикалық маршрутизацияны конфигурациялау үшін `64512`–`65534` диапазонынан жеке автономды желілердің (ASN) нөмірлерін пайдаланыңыз. VK Cloud ішіндегі маршрутизаторлардағы ASN нөмірлері мен қашықтағы инфрақұрылым жағындағы ASN нөмірлері әр түрлі болуы тиіс. Мысалда келесі нөмірлер пайдаланылады:

- `customer-net` желісі үшін `65512`;
- `vkcloud-net` желісі үшін `64512`.

Жоғары деңгейлі маршрутизаторда динамикалық маршруттарды конфигурациялау үшін:

1. [Жеке кабинетте](https://kz.cloud.vk.kz/app/) **Виртуалды желілер** → **Маршрутизаторлар** бөліміне өтіңіз.
1. Қосылған жоғары деңгейлі маршрутизаторды ашып, **Динамикалық маршрутизация** қойындысына өтіңіз.
1. **BGP маршрутизатор қосу** түймесін басыңыз.
1. BGP-маршрутизатордың параметрлерін көрсетіңіз:

   - **Атауы**: `to-MikroTik`;
   - **Router ID**: `192.168.0.1`;
   - **ASN**: `64512`.

1. **Жасау** түймесін басыңыз.
1. Қосылған BGP-маршрутизаторды ашып, **BGP көршілер** қойындысына өтіңіз.
1. BGP-көріші қосыңыз. Параметрлерді көрсетіңіз:

   - **Атауы**: `MikroTik`;
   - **Remote neighbor**: `192.168.0.2`;
   - **Remote ASN**: `65512`.

1. **Жасау** түймесін басыңыз.

Маршрутизатордың көршімен байланыс орнатқанын тексеріңіз: атаудың жанындағы маркер жасыл болуы тиіс. BFD пайдалансаңыз, BFD маркерінің де жасыл жанып тұрғанын тексеріңіз.

Жоғары деңгейлі маршрутизатор BGP-көршілестік сәтті келісілгеннен кейін бірден BGP-анонсbards өз көршісіне жібере бастайды. **BGP анонстар** қойындысына өтіп, маршрутизатор өз интерфейстері бағытталған барлық желілердің анонстарын жіберіп тұрғанын тексеріңіз:

- `172.17.0.0/24`;
- `192.168.0.0/30`;
- `192.168.1.0/30`.

Барлық анонстардың жасыл маркерлері болуы тиіс.

## 9. Клиент желісінің маршрутизаторы үшін BGP көршілестігін баптаңыз {params[number=1.10;position=prefix;anchor=directconnect-dc-standard-router-bgp-client-network]}

1. Жергілікті желіңіздегі маршрутизаторға қосылыңыз.
1. BGP протоколы бойынша қосылу үшін параметрлерді көрсетіңіз:

    - жергілікті желінің ASN: `65512`;
    - маршрутизатор ID: `192.168.0.2`;
    - сыртқы желінің ASN: `64512`;
    - BGP көршісінің ID: `192.168.0.1`;
    - BFD пайдалану.

1. (Опционалды) BFD протоколы бойынша байланыс орнатылғанын тексеріңіз.
1. BGP көршісімен байланыс орнатылғанын тексеріңіз. Егер BGP қосылымы орнатылса, жауапта нөлден өзгеше `keepalive-time` және `uptime` мәндері келуі тиіс.
1. Барлық қолжетімді BGP маршруттарын қараңыз. Маршруттар тізімінде `172.17.0.0/24` және `192.168.0.0/30` желілері көрсетілуі тиіс.

<details>
<summary>MikroTik үшін баптау мысалы</summary>


1. MikroTik құрылғысына SSH арқылы қосылып, команданы орындаңыз:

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
1. MikroTik құрылғысындағы барлық маршруттарды көру үшін команданы орындаңыз:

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

## 10. Стандартты маршрутизаторда клиент желісіне статикалық маршруттарды баптаңыз {params[number=1.11;position=prefix;anchor=directconnect-dc-standard-router-standart-static-routs]}

1. [Жеке кабинетте](https://kz.cloud.vk.kz/app/) **Виртуалды желілер** → **Маршрутизаторлар** бөліміне өтіңіз.
1. `Standard router` стандартты маршрутизаторының атауын басып, **Статикалық маршруттар** қойындысына өтіңіз.
1. **Статикалық маршрутты қосу** батырмасын басыңыз.
1. Тағайындалған желіні көрсетіңіз: клиент желісінің мекенжай префиксі, бұл мысалда `10.0.0.0/24`.
1. Аралық торапты (Next HOP) көрсетіңіз: жетілдірілген маршрутизатордың IP мекенжайы.
1. **Маршрутты қосу** батырмасын басыңыз.

## 11. Жетілдірілген маршрутизаторда виртуалды машиналар желісіне статикалық маршруттарды баптаңыз {params[number=1.12;position=prefix;anchor=directconnect-dc-standard-router-advanced-static-routs]}

1. [Жеке кабинетте](https://kz.cloud.vk.kz/app/) **Виртуалды желілер** → **Маршрутизаторлар** бөліміне өтіңіз.
1. `Advanced router` жетілдірілген маршрутизаторының атауын басып, **Статикалық маршруттар** қойындысына өтіңіз.
1. **Статикалық маршрутты қосу** батырмасын басыңыз.
1. Тағайындалған желіні көрсетіңіз: виртуалды машиналар желісінің мекенжай префиксі, бұл мысалда `172.17.0.0/24`.
1. Аралық торапты (Next HOP) көрсетіңіз: стандартты маршрутизатордың IP мекенжайы.
1. **Қосу** батырмасын басыңыз.

## 12. Виртуалды машиналар желісіне BGP-анонста статикалық маршрут қосыңыз {params[number=1.13;position=prefix;anchor=directconnect-dc-standard-router-bgp-static-route]}

1. [Жеке кабинетте](https://kz.cloud.vk.kz/app/) **Виртуалды желілер** → **Маршрутизаторлар** бөліміне өтіңіз.
1. `Advanced router` кеңейтілген маршрутизаторының атауын басып, **Динамикалық маршрутизация** қойындысына өтіңіз.
1. Бұрыннан жасалған BGP баптауын басып, **BGP анонстар** қойындысына өтіңіз.
1. **BGP анонс қосу** түймесін басыңыз.
1. Параметрлерді көрсетіңіз:

   - **Анонс түрі**: статикалық.
   - **Мақсат желісі**: виртуалды машиналар желісінің адрестік префиксі, бұл мысалда `172.17.0.0/24`.
   - **Әдепкі шлюз**: стандартты маршрутизатордың IP-мекенжайы.

1. **Қосу** түймесін басыңыз.
1. Маршруттар олардың маршруттық желісіне түсуі үшін `172.17.0.8` және `10.0.0.5` машиналарын қайта жүктеңіз.

## 13. Жұмысқа қабілеттілікті тексеріңіз {params[number=1.14;position=prefix;anchor=directconnect-dc-standard-router-check]}

Тексеру үшін бір желіден қосылған желідегі машинаға дейін `ping` немесе `traceroute` жіберіңіз. Егер басқа желіден жауап келсе, онда желілер арасындағы байланыстылық дұрыс бапталған.

Мысалы, виртуалды желідегі `172.17.0.8` машинасынан клиент желісіндегі `10.0.0.5` машинасына пинг орындаңыз:

1. `vkcloud-vm` ВМ құрылғысымен терминал сессиясын ашыңыз.
1. Клиент желісіндегі машинаның ішкі IP мекенжайына пинг орындаңыз:

   ```console
   ping 10.0.0.5
   ```

IP мекенжайы пингке жауап беруі тиіс.

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.15;position=prefix;anchor=directconnect-dc-standard-router-delete]}

Егер жасалған ресурстар енді қажет болмаса, оларды жойыңыз:

1. [Виртуалды машинаны жойыңыз](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete).
1. [Маршрутизаторларды жойыңыз](../../../../networks/vnet/instructions/router#vnet-router-delete).
1. [ішкі желілерді](../../../../networks/vnet/instructions/net#vnet-net-subnet-delete) және [желілерді](../../../../networks/vnet/instructions/net#vnet-net-delete) жойыңыз: транзиттік желіні және виртуалды машиналарды орналастыруға арналған желіні.