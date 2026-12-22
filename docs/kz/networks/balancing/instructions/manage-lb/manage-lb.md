# Жүктеме теңгергіштерін басқару {params[number=1;position=prefix;anchor=balancing-manage-lb]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Таңдалған жүктеме теңгергіштерін басқара аласыз: оларды қарап шығу, өңдеу және жою, жария IP-мекенжайлармен әрекет жасау.

## Жүктеме теңгергіштерінің тізімін және олар туралы ақпаратты қарау {params[number=1.1;position=prefix;anchor=balancing-manage-lb-list]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Жүктеме теңгергіштері** бөліміне өтіңіз.

   Теңгергіштер тізімі көрсетіледі.

1. Қажетті теңгергіштің атауын басыңыз.

   Ол туралы толық ақпараты бар бет ашылады. Бұл бетте теңгергіш параметрлерін де [өңдеуге](#balancing-manage-lb-edit) болады.

</tabpanel>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге.
   1. OpenStack CLI ішінде [авторизациялана](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) аласыз.

1. Жүктеме теңгергіштерінің тізімін және олардың идентификаторларын көру үшін команданы орындаңыз:

   ```console
   openstack loadbalancer list
   ```

1. Жүктеме теңгергіші туралы толық ақпаратты көру үшін команданы орындаңыз:

   ```console
   openstack loadbalancer show <ID_БАЛАНСИРОВЩИКА>
   ```

   Жүктеме теңгергіші туралы жалпы ақпарат және келесі идентификаторлар шығарылады:

   - `vip_port_id` — жүктеме теңгергішінде виртуалды IP-мекенжай ретінде пайдаланылатын порттың идентификаторы. Осы портқа Floating IP-мекенжайын тағайындауға болады.

   - `listeners` — тыңдаушылар (listener) идентификаторларының тізімі. Бұл объектілер жүктеме теңгергішіне келетін кіріс қосылымдарды тыңдайды және трафик үшін кіру нүктесі ретінде қызмет етеді.

   - `pools` — пулдар (pools) идентификаторларының тізімі. Бұл объектілер трафиктің соңғы тұтынушыларын топтастыру үшін қызмет етеді. Тұтынушылар пулдың қатысушылары (members) болады. Тыңдаушылардан келетін трафик тыңдаушы үшін конфигурацияланған пулға кіретін бірнеше қатысушы арасында теңгеріледі.

1. Тыңдаушылардың баптауларын және олардың пулдармен байланысын көру үшін команданы орындаңыз:

   ```console
   openstack loadbalancer listener show <ID_ПРОСЛУШИВАТЕЛЯ>
   ```

1. Пулдың баптауларын және осы пул қатысушыларының тізімін көру үшін команданы орындаңыз:

   ```console
   openstack loadbalancer pool show <ID_ПУЛА>
   ```

1. Пулдан алынған жеке қатысушының баптауларын көру үшін команданы орындаңыз:

   ```console
   openstack loadbalancer member show <ID_ПУЛА> <ID_УЧАСТНИКА>
   ```

   Қатысушы үшін, соның ішінде трафиктің тағайындалу порты туралы ақпарат көрсетіледі.

</tabpanel>
</tabs>

## Жүктеме теңгергіштерінің күйлерін қарау {params[number=1.2;position=prefix;anchor=balancing-manage-lb-statuses]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Жүктеме теңгергіштері** бөліміне өтіңіз.

   [Орналастыру күйлері](../../concepts/lb-statuses#balancing-lb-statuses-provisioning) және [негізгі жұмыс күйі статустары](../../concepts/lb-statuses#balancing-lb-statuses-operating-common) бар теңгергіштер тізімі көрсетіледі.

</tabpanel>
<tabpanel>


1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) және [қосымша пакетпен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient` бірге.
   2. OpenStack CLI ішінде [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. Теңгерімдеу пулдарының тізімін олардың идентификаторларымен бірге алыңыз:

   ```console
   openstack loadbalancer pool list
   ```

1. Қажетті пулдың ID мәнін көшіріңіз.
1. Қажетті теңгерімдеу пулы туралы ақпаратты алыңыз:

   ```console
   openstack loadbalancer member list <ID_ПУЛА>
   ```
   [Орналастыру күйі](../../concepts/lb-statuses#balancing-lb-statuses-provisioning) `provisioning_status` бағанында, ал [жұмыс күйі статусы](../../concepts/lb-statuses#balancing-lb-statuses-operating) — `operating_status` бағанында орналасқан.

</tabpanel>
</tabs>

## Жүктеме теңгергішін қосу {params[number=1.3;position=prefix;anchor=balancing-manage-lb-add]}


<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Жүктеме теңгергіштері** бөліміне өтіңіз.
1. **Теңгергішті қосу** немесе **Қосу** батырмасын басыңыз.
1. Теңгергіш параметрлерін орнатыңыз:

   - **Теңгергіштің атауы**.
   - **Желі**: теңгергіш орналастырылатын желі мен ішкі желі.

     Теңгергіш осы ішкі желіде орналасқан таңдалған сервистерге кіріс трафикті бөледі.

     <warn>

     
     Бұл параметрді кейін өзгерту мүмкін емес.
     

     </warn>

   - **Қолжетімділік аймағы**: тізімнен [қолжетімділік аймағын](../../../../start/concepts/architecture#architecture-az) таңдаңыз. ВМ-ді теңгергішке қосу жұмысын оңтайландыру және жеделдету үшін оларды бір аймақта орналастырыңыз.
   - **DNS-атау**: (қосымша) теңгергіш үшін DNS-атау.
   - **Сыртқы IP тағайындау**: егер бұл опция таңдалса, теңгергішке интернеттен қолжетімді болатын жария IP-мекенжай тағайындалады. Әйтпесе, теңгергіш ішкі жүктеме теңгергіші ретінде жұмыс істейді. Мұндай IP-мекенжайды [кейін тағайындауға](#balancing-manage-lb-assign-ip) болады.

     Бұл опцияны теңгергіштің артына интернеттен қолжетімді болуы тиіс сервистерді орналастыру жоспарланса таңдаңыз.
     Опцияны тек бұрын таңдалған желі интернетке қолжетімді маршрутизатордың артында орналасқан жағдайда ғана таңдауға болады.

1. Теңгеру ережелерін орнатыңыз.
1. **Теңгергішті қосу** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге.
   1. OpenStack CLI ішінде [авторизациялана](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) аласыз.


1. Теңгергіш орналастырылатын желі мен ішкі желіні таңдаңыз. Ішкі желінің [идентификаторын алыңыз](../../../../networks/vnet/instructions/net#vnet-net-view).

1. Теңгергіш орналастырылатын [қолжетімділік аймағын](../../../../start/concepts/architecture#architecture-az) таңдаңыз. Қолжетімділік аймақтарының тізімін алу үшін команданы пайдаланыңыз:

   ```console
   openstack availability zone list
   ```

   ВМ-ді теңгергішке қосу жұмысын оңтайландыру және жеделдету үшін оларды бір қолжетімділік аймағына орналастырыңыз.

1. Теңгергішті жасаңыз:

   ```console
   openstack loadbalancer create --name <ИМЯ_БАЛАНСИРОВЩИКА> --vip-subnet-id <ID_ПОДСЕТИ> --availability-zone <ЗОНА_ДОСТУПНОСТИ>
   ```

1. (Қосымша) [Теңгергішке сыртқы IP-мекенжайын тағайындаңыз](#balancing-manage-lb-assign-ip). Осы мекенжай арқылы ол интернеттен қолжетімді болады. Әйтпесе, теңгергіш ішкі жүктеме теңгергіші ретінде жұмыс істейді.

   Егер теңгергіштің артына интернеттен қолжетімді болуы тиіс сервистерді орналастыру жоспарланса, мекенжайды тағайындау қажет. Мекенжайды тек бұрын таңдалған ішкі желіге арналған желі интернетке қолжетімді маршрутизатордың артында орналасқан жағдайда ғана тағайындауға болады.

</tabpanel>
</tabs>

## Жүктеме теңгергішінің атауын өңдеу {params[number=1.4;position=prefix;anchor=balancing-manage-lb-edit]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Жүктеме теңгергіштері** бөліміне өтіңіз.
1. Өңдеу қажет теңгергіш үшін әрекеттердің бірін орындаңыз:

   - Теңгергіш атауын басыңыз.
   - Теңгергіш үшін ![ ](../../../../assets/more-icon.svg "inline") белгішесін басып, **Өңдеу** тармағын таңдаңыз.

   Теңгергіш туралы толық ақпараты бар бет ашылады.

1. Атауын өзгерту үшін:

   1. Теңгергіштің ағымдағы атауының жанындағы қарындаш белгішесін басыңыз.
   1. Жаңа атауды орнатыңыз.
   1. **Қайта атау** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге.
   1. OpenStack CLI ішінде [авторизациялана](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) аласыз.

1. Қажетті жүктеме теңгергішінің [идентификаторын алыңыз](#balancing-manage-lb-list).

1. Теңгергіш атауын өзгертіңіз:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer <ID_БАЛАНСИРОВЩИКА>      --name <НОВОЕ_ИМЯ>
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

## Жария IP-мекенжайларын басқару {params[number=1.5;position=prefix;anchor=balancing-manage-lb-ip]}

### Жария IP-мекенжайын тағайындау {params[number=1.5.1;position=prefix;anchor=balancing-manage-lb-assign-ip]}

Егер теңгергіш желісі интернетке қолжетімді маршрутизаторға қосылған болса, теңгергішке жария (сыртқы) IP-мекенжайын тағайындауға болады.

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Жүктеме теңгергіштері** бөліміне өтіңіз.
1. Келесі әрекеттердің бірін орындаңыз:

   - Қажетті теңгергіштің атауын басыңыз.

     Теңгергіш туралы толық ақпараты бар бетте **IP-мекенжайлар** → **Сыртқы** блогында **Тағайындау** сілтемесін басыңыз.

   - Қажетті теңгергіш үшін ![ ](../../../../assets/more-icon.svg "inline") белгішесін басып, **Сыртқы IP тағайындау** тармағын таңдаңыз.

1. Тізімнен қажетті жария IP-мекенжайын таңдаңыз немесе жаңасын жасаңыз.
1. **Растау** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге.
   1. OpenStack CLI ішінде [авторизациялана](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) аласыз.

1. Қажетті жүктеме теңгергіші үшін Virtual IP бар порттың [идентификаторын алыңыз](../../../../networks/vnet/instructions/ports#vnet-net-view).
1. Осы идентификаторы бар порттан [Floating IP-мекенжайын ажыратыңыз](../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-disassociate).

</tabpanel>
</tabs>

### Жария IP-мекенжайын ажырату {params[number=1.5.2;position=prefix;anchor=balancing-manage-lb-unlink-ip]}

Егер теңгергіш желісі интернетке қолжетімді маршрутизаторға қосылған болса және теңгергішке жария (сыртқы) IP-мекенжайы тағайындалған болса, бұл мекенжайды ажыратуға болады.

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Жүктеме теңгергіштері** бөліміне өтіңіз.
1. Келесі әрекеттердің бірін орындаңыз:

   - Қажетті теңгергіштің атауын басыңыз.

     Теңгергіш туралы толық ақпараты бар бетте **IP-мекенжайлар** → **Сыртқы** бөліміндегі IP-мекенжайының жанындағы **x** таңбасын басыңыз.

   - Қажетті теңгергіш үшін ![ ](../../../../assets/more-icon.svg "inline") белгішесін басып, **Сыртқы IP ажырату** тармағын таңдаңыз.

1. **Растау** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге.
   1. OpenStack CLI ішінде [авторизациялана](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) аласыз.
1. Қажетті жүктеме теңгергіші үшін Virtual IP бар порттың [идентификаторын алыңыз](../../../../networks/vnet/instructions/ports#vnet-net-view).
1. Осы идентификаторы бар порттан [Floating IP-мекенжайын ажыратыңыз](../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-disassociate).

</tabpanel>
</tabs>

## Жүктеме теңгергішін жою {params[number=1.6;position=prefix;anchor=balancing-manage-lb-delete]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



Бұл топтық операция: қажет болса, жалаушалар арқылы бірден бірнеше жүктеме теңгергішін жоюға болады.

Теңгергішті жою үшін:

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті теңгергіш орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер** → **Жүктеме теңгергіштері** бөліміне өтіңіз.
1. Қажетті теңгергіш үшін келесі әрекеттердің бірін орындаңыз:

   - Жалауша арқылы теңгергішті таңдап, содан кейін **Жою** батырмасын басыңыз.
   - Теңгергіш үшін ![ ](../../../../assets/more-icon.svg "inline") белгішесін басып, **Теңгергішті жою** тармағын таңдаңыз.

1. Теңгергішті жоюды растаңыз.

</tabpanel>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге.
   1. OpenStack CLI ішінде [авторизациялана](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) аласыз.

1. Жүктеме теңгергішінің [идентификаторын алыңыз](#balancing-manage-lb-list).

1. Теңгергішті жойыңыз:

   ```console
   openstack loadbalancer delete <ID_БАЛАНСИРОВЩИКА>
   ```

</tabpanel>
</tabs>
