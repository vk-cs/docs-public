# Қашықтағы инфрақұрылымға қосылу нұсқалары {params[number=1;position=prefix;anchor=vnet-onpremise-connect]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Cloud VPN-туннелін пайдалана отырып, қашықтағы инфрақұрылымға қосылудың әртүрлі нұсқаларын баптауға мүмкіндік береді. Қосылу нұсқасын таңдау келесі факторларға байланысты:

- жоба [SDN түріне](../../../../networks/vnet/concepts/sdn#vnet-sdn);
- қашықтағы инфрақұрылымнан интернетке қолжетімділіктің болуына;
- қосылымның істен шығуға төзімділігіне қойылатын талаптарға.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 50%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Қосылу</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
<th class="tableblock halign-left valign-top">Шектеулер</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Стандартты маршрутизатор арқылы](../../../../networks/vnet/how-to-guides/onpremise-connect/vpn-tunnel#vnet-vpn-tunnel)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қашықтағы инфрақұрылым VK Cloud желісіне [стандартты маршрутизатор](../../../../networks/vnet/concepts/router#vnet-router-standard) негізіндегі VPN-туннель арқылы қосылады. Бұл нұсқа қарапайым сценарийлерге жарамды: бұлт пен шағын қашықтағы желі арасындағы байланыс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 
* Тек SDN Neutron ішінде.
* BGP-маршруттауға және Direct Connect-ке қолдау жоқ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Cloud Direct Connect арқылы](../../../../networks/vnet/how-to-guides/onpremise-connect/dc-advanced-router#vnet-dc-advanced-router)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қашықтағы инфрақұрылым VK Cloud желісіне BGP хаттамасы бойынша Cloud Direct Connect желісі арқылы қосылады. VPN-туннель [кеңейтілген маршрутизатор](../../../../networks/vnet/concepts/router#vnet-router-advanced) негізінде құрылады, оған бұлттағы жоба инфрақұрылымы бар желі қосылады. Қашықтағы инфрақұрылымда интернетке қолжетімділік болмауы мүмкін.

Бұл нұсқа бұлтта желілік байланыстылығы бойынша істен шығуға төзімділікті талап етпейтін қолданбаны орналастыру үшін, сондай-ақ жабық Оn-premises инфрақұрылымынан интернетке шығу үшін пайдаланылады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 
* Тек SDN Sprut ішінде.
* Қашықтағы желіден Floating IP-адрестерге және PaaS-сервистеріне қолжетімділікті қамтамасыз етпейді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Cloud Direct Connect және стандартты маршрутизатор арқылы](../../../../networks/directconnect/how-to-guides/dc-standard-router#directconnect-dc-standard-router)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қашықтағы инфрақұрылым VK Cloud желісіне BGP хаттамасы бойынша Cloud Direct Connect желісі арқылы қосылады. VPN-туннель кеңейтілген маршрутизатор негізінде құрылады. Жобаның бұлттық инфрақұрылымы кеңейтілген маршрутизатормен статикалық маршруттар арқылы байланысқан стандартты маршрутизаторға қосылған желіде орналасады. Қашықтағы инфрақұрылымда интернетке қолжетімділік болмауы мүмкін.

Бұл нұсқа Оn-premises инфрақұрылымын бар VK Cloud жобасына, сондай-ақ Floating IP-адрестері мен PaaS-сервистері бар жобаларға қосуға мүмкіндік береді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тек SDN Sprut ішінде</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Екі Direct Connect арнасы арқылы істен шығуға төзімді қосылу](../../../../networks/directconnect/how-to-guides/dc-two-channels#directconnect-dc-two-channels)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қашықтағы инфрақұрылым VK Cloud желісіне BGP хаттамасы бойынша екі түрлі қолжетімділік аймағына дейін тартылған екі тәуелсіз Cloud Direct Connect байланыс арнасы арқылы қосылады. Кеңейтілген маршрутизатор екі арнаға да және VK Cloud ішіндегі жоба объектілеріне дейін трафикті бағыттайтын стандартты маршрутизаторға да қосылады. Қашықтағы инфрақұрылымда интернетке қолжетімділік болмауы мүмкін.

Бұл нұсқа байланыс арналары арасында ауысқан кезде ең аз тоқтап қалу уақытымен қашықтағы инфрақұрылым мен VK Cloud ішіндегі жоба арасында істен шығуға төзімді желілік байланыстылықты қамтамасыз етеді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тек SDN Sprut ішінде</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Екі Direct Connect арнасы және VRRP арқылы істен шығуға төзімді қосылу](../../../directconnect/how-to-guides/dc-vrrp#directconnect-dc-vrrp)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қашықтағы инфрақұрылым VK Cloud желісіне BGP хаттамасы бойынша екі түрлі қолжетімділік аймағына дейін тартылған екі тәуелсіз Cloud Direct Connect байланыс арнасы арқылы қосылады. Байланыс арналарының әрқайсысына жоба стандартты маршрутизаторымен VRRP (виртуалды IP-мекенжай) арқылы байланысқан жеке кеңейтілген маршрутизаторлар қосылады. Қашықтағы инфрақұрылымда интернетке қолжетімділік болмауы мүмкін.

Бұл нұсқа қашықтағы инфрақұрылымның VK Cloud ішіндегі жобамен үзіліссіз істен шығуға төзімді желілік байланыстылығын қамтамасыз етеді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тек SDN Sprut ішінде</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[IPsec және кеңейтілген маршрутизатор арқылы](../../how-to-guides/onpremise-connect/site-to-site-vpn#vnet-site-to-site-vpn)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қашықтағы инфрақұрылым VK Cloud желісіне IPsec хаттамасы бойынша VPN арқылы қосылады. VPN-туннель бұлттағы жоба инфрақұрылымы бар желі қосылатын кеңейтілген маршрутизатор негізінде құрылады. Қашықтағы инфрақұрылымда интернетке қолжетімділік болуы тиіс.

Бұл нұсқа Cloud Direct Connect технологиясынсыз Оn-premises инфрақұрылымынан VK Cloud желісіне қорғалған қолжетімділікті қамтамасыз етеді.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
* Тек SDN Sprut ішінде.
* Floating IP-адрестеріне және PaaS-сервистеріне қосылу үшін пайдаланылмайды.
* Оn-premises инфрақұрылымынан интернетке қолжетімділік талап етіледі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**IPsec, кеңейтілген және стандартты маршрутизатор арқылы**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қашықтағы инфрақұрылым VK Cloud желісіне IPsec хаттамасы бойынша VPN арқылы қосылады. VPN-туннель кеңейтілген маршрутизатор негізінде құрылады. Жобаның бұлттық инфрақұрылымы кеңейтілген маршрутизатормен статикалық маршруттар арқылы байланысқан стандартты маршрутизаторға қосылған желіде орналасады. Қашықтағы инфрақұрылымда интернетке қолжетімділік болуы тиіс.

Бұл нұсқа Оn-premises инфрақұрылымын бар VK Cloud жобасына, сондай-ақ Cloud Direct Connect технологиясынсыз Floating IP-адрестері мен PaaS-сервистері бар жобаларға қосуға мүмкіндік береді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
* Тек SDN Sprut ішінде.
* Оn-premises инфрақұрылымынан интернетке қолжетімділік талап етіледі</p></td>
</tr>
</tbody>
</table>
