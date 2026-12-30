


<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Миграция не берілген

Бұлттық желілік инфрақұрылымның сенімділігі мен қолжетімділігін арттыру үшін жобаларды [Sprut](/kz/networks/vnet/concepts/sdn#vnet-sdn-sprut) — VK Cloud-дың меншікті әзірлемесі болып табылатын SDN-ға көшіру ұсынылады, ол үлкен масштабтарда желілердің және осы желілер үстіндегі желілік функциялардың тұрақты жұмысын қамтамасыз етеді.

SDN Sprut бұрын пайдаланылған [SDN Neutron](/kz/networks/vnet/concepts/sdn#vnet-sdn-neutron) мүмкіндіктерін кеңейту мақсатында әзірленді. SDN Neutron шағын желілермен жұмыс істеу кезінде тиімді, бірақ ірі желілермен (мыңдаған және он мыңдаған порттар) жұмыс істеу кезінде шектеулерге ие. SDN барлық виртуалды желілер мен сервистердің негізі болғандықтан, бұл шектеулер пайдаланушы жобаларына да, бүкіл платформаға да тұрақтылыққа, масштабталуға және дамуына айтарлықтай әсер етті.

SDN Sprut Openstack Neutron API-мен толық үйлесімді және SDN Neutron-мен салыстырғанда бірқатар артықшылықтары бар:

- оңай масштабталады және кез келген өлшемдегі желілерге жарамды;
- VK Cloud сервистерімен және үшінші тарап сервистерімен еркін интеграциялануға мүмкіндік береді;
- өнімділігі жоғары;
- SDN Neutron-да қолжетімсіз сервистері бар;
- OpenStack-тан тәуелсіз.

Қазіргі уақытта Sprut — барлық жаңа жобалар үшін негізгі SDN, ал ескі жобалар SDN Neutron-ды пайдаланады. Өз жобаларыңызды SDN Sprut-қа өз бетінше көшіре аласыз. Жеке кабинетте [жобаңыз қай SDN-ға қосылғанын](/kz/tools-for-using-services/account/instructions/project-settings/manage#project-sdn-view) білуге болады.

<warn>


SDN Neutron қолдауы 2025 жылдың соңында тоқтатылады. Осыдан кейін SDN Neutron пайдаланушылары қауіпсіздік мәселелеріне және жаңартулардың болмауына тап болуы мүмкін.

</warn>

Өз жобаларыңызды SDN Sprut-қа өз бетінше көшіре аласыз.

Миграцияның функционалдық артықшылықтары:

- BGP протоколы бойынша динамикалық маршрутизацияны қолдайтын және ақауға төзімді маршрутизация схемаларын құруға арналған [Жетілдірілген маршрутизатор](/kz/networks/vnet/concepts/router#vnet-router-advanced).
- [Cloud Direct Connect](https://cloud.vk.ru/direct-connect) — компанияның жергілікті желісі мен VK Cloud арасындағы арналған қосылымдар.
- Бір өңірдегі жобаларды біріктіруге арналған [Ортақ желілер](/kz/networks/vnet/concepts/net-types#vnet-net-types-shared-net).
- Ақауға төзімділікті арттыру үшін орталықтандырылмаған DHCP-сервис.
- PaaS-сервистер аясында әртүрлі жобалар арасындағы оқшауланған трафик.
- Бұлт ішіндегі орталықтандырылмаған және ақауға төзімді [жеке DNS-сервис](/kz/networks/dns/instructions/private-dns).

Миграцияның функционалдық емес артықшылықтары:
- Платформа сервистерімен немесе үшінші тарап сервистерімен интеграцияланудың REST API және басқа механизмдері.
- SDN Neutron-мен салыстырғанда өнімділіктің 34%-ға дейін артуы.
- API және UI жауап беру уақытының қысқаруы.
- SDN-компоненттерінің горизонтальді масштабталуына дайындық.
- Желілік нысандардың жұмысқа қабілеттілігін автоматты қалпына келтіру.
- Жүйенің нақты уақыт режиміндегі оқиғаларға реакциясы есебінен ақауға төзімділіктің жақсаруы.
- Желілік инфрақұрылымды автоматты конфигурациялау және мониторингтеу мүмкіндігі.

## Миграция реттілігі {params[anchor=migration_sequence]}

Схемада SDN Sprut-қа көшу кезіндегі әрекеттер реттілігі көрсетілген:

<img src="../../sprut-migration/assets/migration_algorithm.png" alt="Миграция реттілігі SDN Sprut-қа" class="pp-img--align-left pp-img-noBorder" />

Барлық әрекеттер төрт кезеңге бөлінген:

1. Ағымдағы инфрақұрылымды дайындау және талдау.
2. [Желілік инфрақұрылымды көшіру](../iaas) (IaaS).
3. [Платформалық сервистерді көшіру](../paas) (PaaS).
4. Көшіруден кейінгі тестілеу және оңтайландыру.

## Қандай сервистерді көшіруге болады {params[anchor=services_to_migrate]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 50%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Сервис</th>
<th class="tableblock halign-left valign-top">Көшіру мүмкіндігі</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Желі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top" rowspan="6"><p class="tableblock">[Желілік инфрақұрылымды көшіру](../iaas)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Маршрутизатор</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Floating IP-мекенжай</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Floating IP-мекенжайды көшіру мүмкін емес, SDN Sprut-та жаңасын жасап, оны ВМ-ге байланыстыру қажет</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Виртуалды машина</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қауіпсіздік тобы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">VPN (IPsec)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жүктеме теңгергіші</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top" rowspan="4"><p class="tableblock">Платформалық сервистерді көшіру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Файлдық қойма (NFS)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әзірленуде</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дерекқор</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әзірленуде</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Kubernetes</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әзірленуде</p></td>
</tr>
</tbody>
</table>

## Көшіру құралдары {params[anchor=migration_instruments]}

Жобаңызды SDN Sprut-қа мына құралдардың көмегімен өз бетіңізше көшіре аласыз:

- Terraform: көшірудің ең қарапайым тәсілі, бірақ үлкенірек техникалық терезені (сервис жұмыс істемейтін уақытты) талап етеді.
- Жеке кабинет және Openstack CLI: көшіруді дайындауға көбірек уақыт қажет етеді, бірақ техникалық терезе қысқарақ болады.

Жобаларды көшіру кезінде мына скрипттер пайдаланылады:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Скрипт</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[copy-router-and-networks.sh](https://github.com/vk-cs/neutron-2-sprut/blob/guide_v3/copy-router-and-networks.sh)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Скрипт SDN Neutron-дағы маршрутизаторлар мен оларға қосылған желілер мен ішкі желілердің конфигурацияларын көшіріп, SDN Sprut-та соған ұқсас конфигурациялар жасайды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[copy-ipsec.sh](https://github.com/vk-cs/neutron-2-sprut/blob/guide_v3/copy-ipsec.sh)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Скрипт SDN Neutron-дағы IPsec-туннельдер конфигурацияларын көшіріп, SDN Sprut-та соған ұқсас конфигурациялар жасайды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[copy-loadbalancer.sh](https://github.com/vk-cs/neutron-2-sprut/blob/guide_v3/copy-loadbalancer.sh)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Скрипт SDN Neutron-дағы теңгергіштер конфигурацияларын көшіріп, SDN Sprut-та соған ұқсас конфигурациялар жасайды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[copy-security-group.sh](https://github.com/vk-cs/neutron-2-sprut/blob/guide_v3/copy-security-group.sh)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Скрипт SDN Neutron-дағы қауіпсіздік топтарын көшіріп, SDN Sprut-та соған ұқсас топтар жасайды, олардың атауына `-sprut` қосады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[check-if-all-sprut-sg-present.sh](https://github.com/vk-cs/neutron-2-sprut/blob/guide_v3/check-if-all-sprut-sg-present.sh)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Скрипт SDN Neutron-да көшірілетін әрбір ВМ-ге қандай қауіпсіздік топтары тағайындалғанын тексереді, содан кейін сол атаумен және `-sprut` жұрнағымен топтардың бар-жоғын тексереді. `default`, `all`, `ssh+www` топтары екі SDN үшін де базалық болғандықтан еленбейді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[migrator.sh](https://github.com/vk-cs/neutron-2-sprut/blob/guide_v3/migrator.sh)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Скрипт ВМ желілік интерфейсін SDN Neutron-нан SDN Sprut-қа ауыстырады. Порттың MAC немесе IP-мекенжайын сақтап немесе сақтамай ауыстыру мүмкін. Скрипт іске қосылғанға дейін ВМ белсенді болуы тиіс</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[migrator-multiple.sh](https://github.com/vk-cs/neutron-2-sprut/blob/guide_v3/migrator-multiple.sh)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Скрипт бірнеше ВМ-нің желілік интерфейстерін SDN Neutron-нан SDN Sprut-қа ауыстырады. ВМ-дер белсенді болуы және тек бір желілік интерфейсі болуы тиіс</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[modify-terraform-state.sh](https://github.com/vk-cs/neutron-2-sprut/blob/guide_v3/modify-terraform-state.sh)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Скрипт Terraform арқылы көшіру кезінде `terraform.tfstate` файлындағы әрбір ВМ-нің күйін өзгертеді</p></td>
</tr>
</tbody>
</table>

