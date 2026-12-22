# Bare Metal желілері {params[number=1;position=prefix;anchor=bare-metal-network]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Бір [жобаның](../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects) барлық Bare Metal серверлері жеке L2 желісінде орналасады және оған [желілік интерфейстер](#bare-metal-network-nic-and-lag) арқылы қосылады. Осы желінің үстінде жеке логикалық сегменттер — [VLAN](#bare-metal-network-vlan) құрылады.

<info>


Bare Metal желісінде [қауіпсіздік топтары](../../../../networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-secgroups) қолдау көрсетілмейді.

</info>

## Желілік интерфейстер және арналарды агрегациялау {params[number=1.1;position=prefix;anchor=bare-metal-network-nic-and-lag]}

_Желілік интерфейстер_ — физикалық Ethernet порттары. Олардың саны сервер конфигурациясындағы желілік карталардың санына байланысты. Желілік интерфейстер туралы ақпаратты сервер бетіндегі **Желі** қойындысынан [алуға](../../instructions/manage-server#bare-metal-server-get-info) болады. Желілік интерфейс не желінің дербес қатысушысы болуы, не агрегацияланған интерфейстің құрамына кіруі мүмкін.

_Агрегацияланған интерфейс_ (Link Aggregation Group, LAG — арналарды агрегациялау) 2 немесе одан көп желілік интерфейсті бір логикалық интерфейске біріктіреді. Бұл қосылымның жалпы өткізу қабілетін арттыруға, сондай-ақ L2 арна деңгейінде желіні резервтеуді қамтамасыз етуге мүмкіндік береді, өйткені арналарды агрегациялауға қатысатын әрбір желілік интерфейс екі түрлі коммутаторға қосылады. Желілік интерфейстер бір логикалық интерфейске біріктірілген кезде оларды бөлек пайдалануға болмайды.

Интерфейстерді агрегациялау екі жақта бапталады:

- VK Cloud Bare Metal желілік инфрақұрылымы жағында: сервер қосылған тәуелсіз коммутаторлардың порттары LACP (Link Aggregation Control Protocol) қолдауымен бір арнаға біріктіріледі.
- Bare Metal сервері жағындағы ОЖ-да: осы арнаны пайдалану үшін физикалық желілік интерфейстерді де бір логикалық интерфейске біріктіру қажет. Linux-та ол `bond` деп аталады және ол үшін де LACP (Link Aggregation Control Protocol) арқылы жұмыс істеуге қолдау көрсетіледі. Оның көмегімен сервер мен коммутаторлар ортақ арнаның жұмысын автоматты түрде келіседі және жеке линктердің күйін бақылайды. ОЖ-да баптау болмаса, интерфейстер бөлек жұмысын жалғастырады, ал агрегацияланған интерфейс жұмыс істемейді.

Әрбір желілік интерфейсті, оның ішінде агрегацияланғанын, бір немесе бірнеше VLAN-ға қосуға болады.

## VLAN {params[number=1.2;position=prefix;anchor=bare-metal-network-vlan]}

_VLAN_ (Virtual Local Area Network, [IEEE 802.1Q](https://www.ieee802.org/1/pages/802.1Q-2014.html) стандарты) — желілік инфрақұрылымның әртүрлі физикалық сегменттеріне, мысалы, әртүрлі коммутаторларға қосылғандай тәуелсіз және оқшауланған L2 желілерін құруға мүмкіндік беретін технология. Бір VLAN шеңберіндегі құрылғылар басқа VLAN трафигін, оның ішінде кең таралымды сұрауларды да көрмейді. Осылайша, трафик әртүрлі VLAN бойынша сегменттеледі, бұл әртүрлі мақсаттағы желілермен бөлек жұмыс істеуге мүмкіндік береді. Мысалы, клиенттік (production) және сынақ (development, stage) инфрақұрылымын бөлуге немесе әртүрлі жобалардың хосттар топтарын оқшаулауға болады.

Әрбір VLAN-ның `2`-ден `3999`-ға дейінгі VLAN ID мәні бар, ол VK Cloud жобасы шеңберінде бірегей.

VLAN трафигі желілік интерфейс арқылы екі тәсілдің бірімен беріледі:

- Тегпен (tagged): Ethernet-кадрға VLAN ID бар тег қосылады, құрылғылар кадрдың қай VLAN-ға жататынын сол арқылы анықтайды.
- Тегсіз (untagged): Ethernet-кадр VLAN ID қамтымайды, ал қабылдаушы жақ оны Native VLAN-ға жатқызады.

    _Native VLAN_ — трафигі интерфейс арқылы тегсіз берілетін VLAN. Ол [желіні баптау](../../instructions/manage-net#bare-metal-network-config-nic-or-bond), жаңа серверге [тапсырыс беру](../../instructions/manage-service#bare-metal-manage-service-order) немесе ОЖ [орнату](../../instructions/os-setup#bare-metal-os-setup) кезінде беріледі. Native VLAN міндетті түрде тағайындалады және әрбір желілік интерфейсте тек біреу ғана болады.

VK Cloud Bare Metal желісіндегі VLAN екі түрлі болады: `Sprut` және `L2Only`.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 37.5%;">
<col style="width: 37.5%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Sprut</th>
<th class="tableblock halign-left valign-top">L2Only</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бұлттық желіге байлау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VLAN [SDN Sprut](../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut) ішіндегі белгілі бір [Cloud Networks желісіне](../../../../networks/vnet/concepts/net-types#vnet-net-types) байланған. Бір желіні бірнеше VLAN-да пайдалануға болмайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бұлттық желіге байланбаған</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Адрестеу</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бұлттық желінің ішкі желілері пайдаланылады, жеке IP-мекенжайлар статикалық түрде немесе бұлттық желінің DHCP-сервері арқылы тағайындалады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Мекенжайлар пулы бекітілмеген, жеке пул ([RFC 1918](https://www.rfc-editor.org/info/rfc1918/)) шеңберінде кез келген адрестеуді пайдалануға болады. IP-мекенжайларды автоматты түрде тағайындау үшін өзіңіздің DHCP-серверіңіз қажет</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Серверлер кіммен трафик алмасады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Cloud Networks желісіне](../../../../networks/vnet/concepts/net-types#vnet-net-types) қосылған VK Cloud сервистерімен</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тек бір жобаның Bare Metal серверлері арасында жеке L2 желісінде</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Интернетке қолжетімділік</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Жетілдірілген маршрутизатордың](../../how-to-guides/configure-public-access#bare-metal-configure-public-access) көмегімен баптауға болады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоқ, `Sprut` түріндегі VLAN-ға қосылған болса, басқа Bare Metal сервері арқылы бапталуы мүмкін</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ОЖ-да желіні автоматты баптау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[cloud-init](https://cloud-init.io/) арқылы қолдау көрсетіледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімсіз, желі қолмен бапталады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Не үшін пайдаланылады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Басқа VK Cloud бұлттық сервистеріне және интернетке желілік қолжетімділік қажет болған кездегі гибридтік желілік инфрақұрылым</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қажетті адрестеу мен маршрутизациямен жергілікті L2 желісінің үстінде өзіндік желілік инфрақұрылым құру. Мысалы, өзіндік виртуализация платформасы</p></td>
</tr>
</tbody>
</table>
