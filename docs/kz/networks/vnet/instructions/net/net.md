# Желілер мен ішкі желілер {params[number=1;position=prefix;anchor=vnet-net]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Бұлттық желіден бөлек, сіз ішкі желілерді де жасай аласыз. Әдепкі бойынша жобада бірнеше ішкі желісі бар бір желі әлдеқашан жасалған. Желіні және ішкі желіні жасағаннан кейін олар жобаға тиесілі барлық виртуалды машиналар үшін бірден қолжетімді болады.

<warn>



[Ортақ желілерді](/kz/networks/vnet/concepts/net-types) тек иесі болып табылатын жобадан басқаруға болады.

</warn>

## Желілер мен ішкі желілер тізімін, сондай-ақ олар туралы ақпаратты қарау {params[number=1.1;position=prefix;anchor=vnet-net-view]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Желі орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер → Желілер** бөліміне өтіңіз.

   Желілер тізімі көрсетіледі.

1. Қажетті желінің атауын басыңыз.

   Ол туралы толық ақпарат бар бет ашылады. Соның ішінде осы желідегі ішкі желілер тізімі де көрсетіледі.

1. Қажетті ішкі желінің атауын басыңыз.

   Ол туралы толық ақпарат бар бет ашылады.

</tabpanel>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

    1. OpenStack CLI [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
    1. Сіз OpenStack CLI-де [авторлана аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Желілер тізімін және олардың идентификаторларын көру үшін пәрменді орындаңыз:

   ```console
   openstack network list
   ```

1. Желі туралы толық ақпаратты көру үшін пәрменді орындаңыз:

   ```console
   openstack network show <ID_СЕТИ>
   ```

1. Барлық ішкі желілер тізімін және олардың идентификаторларын көру үшін пәрменді орындаңыз:

   ```console
   openstack subnet list
   ```

1. Белгілі бір желіге тиесілі барлық ішкі желілер тізімін және олардың идентификаторларын көру үшін пәрменді орындаңыз:

   ```console
   openstack subnet list --network <ID_СЕТИ>
   ```

1. Ішкі желі туралы толық ақпаратты көру үшін пәрменді орындаңыз:

   ```console
   openstack subnet show <ID_ПОДСЕТИ>
   ```

</tabpanel>
</tabs>

## Желі жасау {params[number=1.2;position=prefix;anchor=vnet-net-add]}


<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Желі орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер → Желілер** бөліміне өтіңіз.
1. **Создать** түймесін басыңыз.
1. Желі атауын орнатыңыз.
1. SDN таңдаңыз: `Sprut` (әдепкі бойынша) немесе `Neutron`. Таңдау екі [SDN түрі](/kz/networks/vnet/concepts/sdn) де қосылған жобалар үшін қолжетімді.

   <info>

   

   VK Cloud-тағы SDN Neutron пайдаланудан шығарылуда және жаңа жобалар үшін қосылмайды. Сондай-ақ SDN Neutron `PA2` [қолжетімділік аймағында](/kz/start/concepts/architecture#architecture-az) қолданылмайды.

   

   </info>

1. (Қалауыңызша) Желідегі ВМ интернеттен қолжетімді болуы үшін **Доступ в интернет** опциясын қосыңыз. Интернетке қолжетімділік VPN және SNAT үшін міндетті.
1. (Қалауыңызша) Желiге [Shadow port](../../concepts/ips-and-inet#vnet-ips-and-inet-shadow-port) қосу үшін **Доступ к сервисам VK Cloud** опциясын қосыңыз. Бұл опция Kubernetes кластерлерін интернетке қолжетімділігі жоқ жекеменшік желілерде орналастыруға мүмкіндік береді. Опция Shadow port жобаға қосылған және желі үшін интернетке қолжетімділік өшірілген жағдайда қолжетімді.

   <info>

   
   Shadow port-ты жобаңызға қосу үшін [техникалық қолдауға](/kz/contacts) жүгініңіз.
   

   </info>
   

1. Тізімнен [маршрутизаторды](../../concepts/router#vnet-router) таңдаңыз. Егер **Доступ в интернет** опциясы қосылған болса, тізімде тек [сыртқы желіге](../../concepts/net-types#vnet-net-types-external-net) қосылған маршрутизаторлар ғана болады.
1. Жекеменшік DNS үшін [аймақты](../../../dns/instructions/private-dns#dns-private-dns) көрсетіңіз.
1. Әдепкі бойынша ішкі желі әлдеқашан жасалған, бірақ сіз тағы біреуін қоса аласыз. Егер ішкі желілерді кейін қосу керек болса, бұл қадамды өткізіп жіберіңіз.
1. **Добавить сеть** түймесін басыңыз.

Желі жасалғаннан кейін ол желілердің жалпы тізімінде пайда болады.

</tabpanel>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

    1. OpenStack CLI [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
    1. Сіз OpenStack CLI-де [авторлана аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Пәрменді орындаңыз:

   ```console
   openstack network create <ИМЯ_СЕТИ>
   ```

</tabpanel>
</tabs>

## Желіні өңдеу {params[number=1.3;position=prefix;anchor=vnet-net-edit]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Желі орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер → Желілер** бөліміне өтіңіз.
1. Бұлттық желінің атауын басыңыз.
1. **Настройка сети** бөліміне өтіңіз.
1. Қажетті өзгерістерді енгізіңіз.
1. **Сохранить изменения** түймесін басыңыз.

</tabpanel>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

    1. OpenStack CLI [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
    1. Сіз OpenStack CLI-де [авторлана аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Өңделуі керек желінің [идентификаторын алыңыз](#vnet-net-view).

1. Пәрмен анықтамасымен танысыңыз.

   ```console
   openstack network set --help
   ```

   Төменде пәрменнің тек негізгі аргументтері берілген.

1. Желiге қажетті баптауларды қолдану үшін пәрменді орындаңыз:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack network set <ID_СЕТИ>      --name <НОВОЕ_ИМЯ_СЕТИ>      --dns-domain <НОВЫЙ_DNS-ДОМЕН>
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

## Желіні жою {params[number=1.4;position=prefix;anchor=vnet-net-delete]}

<warn>


Желімен бірге барлық ішкі желілер мен порттар жойылады.

</warn>

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>




1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Желі орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер → Желілер** бөліміне өтіңіз.
1. Желіні келесі тәсілдердің бірімен жойыңыз:

   - Желі үшін ![more-icon](../../../../assets/more-icon.svg "inline") белгішесін басып, ![trash-icon](../../../../assets/trash-icon.svg "inline") **Жою** тармағын таңдаңыз.
   - Қажетті желіні жалауша арқылы таңдап, содан кейін кестенің үстіндегі ![trash-icon](../../../../assets/trash-icon.svg "inline") **Жою** батырмасын басыңыз.

1. Жоюды растаңыз.

</tabpanel>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

    1. OpenStack CLI [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
    1. Сіз OpenStack CLI-де [авторлана аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Жойылуы керек желінің [идентификаторын алыңыз](#vnet-net-view).

1. Пәрменді орындаңыз:

   ```console
   openstack network delete <ID_СЕТИ>
   ```

</tabpanel>
</tabs>

## Ішкі желіні жасау {params[number=1.5;position=prefix;anchor=vnet-net-subnet-add]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Желі орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер → Желілер** бөліміне өтіңіз..
1. Бұлттық желінің атауын басыңыз.
1. **Добавить подсеть** түймесін басыңыз.
1. Ішкі желінің атауын көрсетіңіз.
1. Ішкі желінің IP-мекенжайын және шлюзін енгізіңіз.
1. (Қалауыңызша) Қажет болса, DHCP-ті өшіріңіз. DHCP-ті өшіру DHCP сервисі берген IP-мекенжайлардың қызмет көрсетілуін тоқтатуға әкеледі. Бұл виртуалды машиналардың қолжетімсіз болуына әкелуі мүмкін. Опция қосылып тұрған кезде DHCP сервері берген мекенжайлар тұрақты болып қалады.
1. DHCP IP-мекенжайлар пулын көрсетіңіз.
1. (Қалауыңызша) Қажет болса, **Приватный DNS** опциясын өшіріңіз. Өшірілген жағдайда DNS серверлерін көрсетіңіз.

   <info>

   
   Ішкі желіні жасағаннан кейін [жеке DNS-серверлердің](../../../dns/concepts/about#dns-about-private) мекенжайларын тек жаңа ішкі желі құру арқылы ғана өзгертуге болады.

   Қолмен көрсетілген DNS-серверлердің мекенжайларын OpenStack CLI көмегімен [өңдеуге](#vnet-net-subnet-edit) болады.
   

   </info>

1. (Қалауыңызша) Статикалық маршруттарды көрсету үшін **Показать поле статических маршрутов** опциясын қосыңыз.
1. **Создать подсеть** түймесін басыңыз.

</tabpanel>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

    1. OpenStack CLI [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
    1. Сіз OpenStack CLI-де [авторлана аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Ішкі желі жасалуы керек желінің [идентификаторын алыңыз](#vnet-net-view).

1. Пәрмен анықтамасымен танысыңыз.

   ```console
   openstack subnet create --help
   ```

   Төменде пәрменнің тек негізгі аргументтері берілген.

1. Пәрменді орындаңыз:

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

## Ішкі желіні өңдеу {params[number=1.6;position=prefix;anchor=vnet-net-subnet-edit]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Желі орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер → Желілер** бөліміне өтіңіз.
1. Ішкі желі орналасқан бұлттық желінің атауын басыңыз.
1. Өзгерту қажет ішкі желі үшін ![ ](../../../../assets/more-icon.svg "inline") басып, **Редактировать подсеть** тармағын таңдаңыз.
1. Қажетті өзгерістерді енгізіңіз.
1. **Сохранить** түймесін басыңыз.

</tabpanel>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

    1. OpenStack CLI [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
    1. Сіз OpenStack CLI-де [авторлана аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Өңделуі керек ішкі желінің [идентификаторын алыңыз](#vnet-net-view).

1. Ішкі желіге қажетті баптауларды қолдану немесе олардан бас тарту үшін:

    1. Пәрмендер анықтамасымен танысыңыз.

       ```console
       openstack subnet set --help
       ```

       ```console
       openstack subnet unset --help
       ```

       Төменде DHCP үшін мекенжайлар пулын, DNS серверінің мекенжайын және статикалық маршрутты өзгерте отырып, ішкі желіні өңдеудің мысалы келтірілген.

       <warn>

       
       DNS параметрлерін өзгерту PaaS қызметтерінде мәселелер тудыруы мүмкін.
       

       </warn>

    1. Пәрменді орындаңыз:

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

       Мұнда:

        - `<ДЕЙСТВИЕ>` — ішкі желіге қажетті баптауларды қолдану (`set`) немесе олардан бас тарту (`unset`) үшін қолданылатын пәрмен.
        - `<ID_ПОДСЕТИ>` — өңдегіңіз келетін ішкі желінің идентификаторы.
        - `<НАЧАЛЬНЫЙ_IP_ДЛЯ_DHCP>` — DHCP үшін мекенжайлар пулының бастапқы IP-мекенжайы.
        - `<КОНЕЧНЫЙ_IP_ДЛЯ_DHCP>` — DHCP үшін мекенжайлар пулының соңғы IP-мекенжайы.
        - `<АДРЕС_DNS>` — DNS серверінің мекенжайы.
        - `<АДРЕС_СЕТИ_НАЗНАЧЕНИЯ>` — статикалық маршруттың тағайындалу желісінің мекенжайы.
        - `<АДРЕС_ШЛЮЗА>` — статикалық маршрут шлюзінің мекенжайы.

</tabpanel>
</tabs>

## Ішкі желіні жою {params[number=1.7;position=prefix;anchor=vnet-net-subnet-delete]}

<warn>


Бұлттық желіде кемінде бір ішкі желі болуы керек.
Ішкі желі жойылғаннан кейін оны қалпына келтіру мүмкін емес.

</warn>

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Желі орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер → Желілер** бөліміне өтіңіз.
1. Ішкі желі орналасқан бұлттық желінің атауын басыңыз.
1. Жойылуы керек ішкі желі үшін ![ ](../../../../assets/more-icon.svg "inline") басып, **Удалить подсеть** тармағын таңдаңыз.
1. Ашылған терезеде **Подтвердить** түймесін басыңыз.

</tabpanel>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

    1. OpenStack CLI [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
    1. Сіз OpenStack CLI-де [авторлана аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Жойылуы керек ішкі желінің [идентификаторын алыңыз](#vnet-net-view).

1. Пәрменді орындаңыз:

   ```console
   openstack subnet delete <ID_ПОДСЕТИ>
   ```

</tabpanel>
</tabs>
