# Блоктық сақтау дисктерінің өнімділігі {params[number=1;position=prefix;anchor=iaas-volume-sla]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Cloud деректерді сақтау жүйесінде әртүрлі типтегі дисктер қолданылады:

- HDD;
- SSD;
- High-IOPS SSD;
- High-IOPS HA SSD;
- Low Latency NVMe.

Толығырақ — VK Cloud қызметіндегі [блоктық сақтау дисктері](../../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types) туралы бөлімде.

Дисктің әрбір түрі үшін кестеде күтілетін өнімділік сипаттамалары келтірілген. Дисктердің саны мен өлшемі бойынша квоталар мен шектеулер [Квоталар мен шектеулер](../../../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) мақаласында келтірілген.

<info>


Барлық диск түрлері үшін кешігу (latency) мәндері күтілетін мәндер болып табылады және анықтама ретінде көрсетілген.

</info>

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2858%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Диск түрі<br/>(API-дегі атауы)</th>
<th class="tableblock halign-left valign-top">Оқу, IOPS<br/>мин.—макс.</th>
<th class="tableblock halign-left valign-top">Оқу,<br/>IOPS/ГБ</th>
<th class="tableblock halign-left valign-top">Жазу, IOPS <br/>мин.—макс.</th>
<th class="tableblock halign-left valign-top">Жазу,<br/>IOPS/ГБ</th>
<th class="tableblock halign-left valign-top">Кешігу, мс<br/>макс.</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Желілік HDD-диск<br/>(ceph-hdd)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300–2000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">150–800</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">20</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Желілік SSD-диск<br/>(ceph-ssd)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1000–16000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">30</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500–8000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">15</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">High-IOPS SSD<br/>(high-iops)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10000–45000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">30</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000–30000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">25</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">High-IOPS HA SSD<br/>(high-iops-ha)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">7500–35000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">25</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2000–12000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">15</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Low Latency NVMe<br/>(ef-nvme)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10000–75000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">75</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000–50000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">35</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0,5</p></td>
</tr>
</tbody>
</table>

<info>


Дисктің өнімділігі оның көлеміне байланысты. Кейбір жағдайларда деректерді өңдеу жылдамдығын арттыру үшін дисктің өлшемін үлкейту жеткілікті.

</info>

## Желілік HDD-диск {params[number=1.1;position=prefix;anchor=iaas-volume-sla-hdd]}

Төменде әртүрлі көлемдегі желілік HDD-дисктер үшін күтілетін өнімділік сипаттамалары берілген.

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
<th class="tableblock halign-left valign-top">Өлшемі, ГБ</th>
<th class="tableblock halign-left valign-top">Оқу, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Оқу, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
<th class="tableblock halign-left valign-top">Жазу, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Жазу, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">10</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">38</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">150</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">19</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">50</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">38</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">150</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">19</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">128</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">38</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">150</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">19</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">256</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">38</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">250</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">31</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">512</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">63</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">63</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1024</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">125</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">800</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1540</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">188</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">800</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">2048</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">250</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">800</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100</p></td>
</tr>
</tbody>
</table>

Мұнда `bs` және `iodepth` — [өнімділікті тестілеу](#iaas-volume-sla-volume-test) параметрлері.

## Желілік SSD-диск {params[number=1.2;position=prefix;anchor=iaas-volume-sla-ssd]}

Төменде әртүрлі көлемдегі желілік SDD-дисктер үшін күтілетін өнімділік сипаттамалары берілген.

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
<th class="tableblock halign-left valign-top">Өлшемі, ГБ</th>
<th class="tableblock halign-left valign-top">Оқу, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Оқу, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
<th class="tableblock halign-left valign-top">Жазу, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Жазу, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">10</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">125</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">63</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">50</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">188</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">750</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">94</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">128</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">375</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">188</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">256</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">7500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3750</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">512</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">15000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">7500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1024</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">16000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">8000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1540</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">16000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">8000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">2048</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">16000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">8000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
</tr>
</tbody>
</table>

Мұнда `bs` және `iodepth` — [өнімділікті тестілеу](#iaas-volume-sla-volume-test) параметрлері.

## High-IOPS SSD {params[number=1.3;position=prefix;anchor=iaas-volume-sla-high-iops-ssd]}

Төменде әртүрлі көлемдегі High-IOPS SSD желілік дисктері үшін күтілетін өнімділік сипаттамалары берілген.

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
<th class="tableblock halign-left valign-top">Өлшемі, ГБ</th>
<th class="tableblock halign-left valign-top">Оқу, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Оқу, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
<th class="tableblock halign-left valign-top">Жазу, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Жазу, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">10</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">50</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">128</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">256</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">6250</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">512</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">15000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">12500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1024</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">30000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">25000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1540</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">45000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">30000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">2048</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">45000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">30000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
</tbody>
</table>

Мұнда `bs` және `iodepth` — [өнімділікті тестілеу](#iaas-volume-sla-volume-test) параметрлері.

## High-IOPS HA SSD {params[number=1.4;position=prefix;anchor=iaas-volume-sla-high-iops-ha-ssd]}

Төменде әртүрлі көлемдегі High-IOPS HA SSD желілік дисктері үшін күтілетін өнімділік сипаттамалары берілген.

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
<th class="tableblock halign-left valign-top">Өлшемі, ГБ</th>
<th class="tableblock halign-left valign-top">Оқу, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Оқу, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
<th class="tableblock halign-left valign-top">Жазу, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Жазу, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">10</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">7500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">375</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">250</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">50</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">7500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">375</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">250</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">128</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">7500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">375</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">250</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">256</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">7500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">375</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3750</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">512</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">12500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">375</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">7500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1024</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">25000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">375</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">12000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1540</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">35000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">375</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">12000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">2048</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">35000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">375</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">12000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300</p></td>
</tr>
</tbody>
</table>

Мұнда `bs` және `iodepth` — [өнімділікті тестілеу](#iaas-volume-sla-volume-test) параметрлері.

## Low Latency NVMe {params[number=1.5;position=prefix;anchor=iaas-volume-sla-llnvme]}

Төменде әртүрлі көлемдегі Low Latency NVMe локальды дисктері үшін толық күтілетін өнімділік сипаттамалары берілген.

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
<th class="tableblock halign-left valign-top">Өлшемі, ГБ</th>
<th class="tableblock halign-left valign-top">Оқу, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Оқу, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
<th class="tableblock halign-left valign-top">Жазу, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Жазу, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">10</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">50</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">128</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">256</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">18750</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">586</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">8750</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">512</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">37500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1172</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">17500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">547</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1024</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">75000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">35000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">900</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1540</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">75000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">900</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">2048</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">75000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">900</p></td>
</tr>
</tbody>
</table>

Мұнда `bs` және `iodepth` — [өнімділікті тестілеу](#iaas-volume-sla-volume-test) параметрлері.

## Дисктердің өнімділігін тестілеу {params[number=1.6;position=prefix;anchor=iaas-volume-sla-volume-test]}

1. Тестілеуден бұрын мына шарттардың орындалатынын тексеріңіз:

   - диск [жүктелмейтін](../../../../../computing/iaas/instructions/vm/vm-root-replace#iaas-vm-root-replace) диск болуы керек;
   - дискке операциялық жүйе тарапынан жүктеме түспеуі керек.

   Осы шарттар орындалған кезде IOPS өлшеудің күтілетін нәтижелері:

   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 60%;">
   <col style="width: 40%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Тестілеу түрі</th>
   <th class="tableblock halign-left valign-top">Нәтиже, IOPS</th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">4 КБ блоктармен 32 ағында оқу және жазу</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Мақсатты өнімділікке сәйкес</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">8 КБ блоктармен 32 ағында оқу және жазу</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Мақсатты өнімділіктің кемінде 75%-ы</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">16 КБ блоктармен 32 ағында оқу және жазу</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Мақсатты өнімділіктің кемінде 50%-ы</p></td>
   </tr>
   </tbody>
   </table>

1. Дискті тестілеңіз.

   <tabs>
   <tablist>
   <tab>Windows</tab>
   <tab>Linux</tab>
   </tablist>
   <tabpanel>
   
   

   Оқу және жазу кезіндегі IOPS өлшеу үшін DiskSpd немесе FIO утилиталарын қолданыңыз.

   <info>

   
   DiskSpd және FIO көмегімен алынған өлшеу нәтижелері әртүрлі болуы мүмкін. DiskSpd — Windows ОС-нда дисктерді тестілеуге арналған Microsoft жасаған және ұсынған утилита.
   

   </info>

   **DiskSpd**

   1. Командалық жолды администратор атынан іске қосыңыз.
   1. `temp` каталогын және кемінде 10 ГБ өлшемді бос файл жасаңыз:

      ```console
      md C:\temp
      fsutil file createnew C:\temp\test.bin 10485760000
      ```

   1. [Утилитаны жүктеп алыңыз](https://github.com/microsoft/diskspd/releases/latest) және қажетті каталогқа тарқатыңыз.
   1. Тарқатылған утилитаның `amd64` каталогына өтіңіз.
   1. `diskspd` командасын тест түріне сәйкес параметрлермен орындаңыз:

      - `-w` — жазу операцияларының пайызы, оқу тесті үшін `-w0`, жазу тесті үшін `-w100`;
      - `-b` — блок өлшемі байтпен.

      `diskspd` командасының барлық параметрлерінің толық сипаттамасы — [ресми құжаттамада](https://github.com/Microsoft/diskspd/wiki/Command-line-and-parameters).

      - 4 КБ блоктармен кездейсоқ жазу тесті:

        ```console
        diskspd -Suw -b4K -o1 -t32 -r -w100 C:\temp\test.bin > C:\temp\random_write_results.txt
        ```

      - 4 КБ блоктармен кездейсоқ оқу тесті:

        ```console
        diskspd -Suw -b4K -o1 -t32 -r -w0 C:\temp\test.bin > C:\temp\random_read_results.txt
        ```

   **FIO**

   1. FIO қызметін [жүктеп алыңыз](https://bsdio.com/fio/) және орнатыңыз.
   1. `fio` командасын тест түріне сәйкес параметрлермен орындаңыз:

      - `--rw` — `randread` немесе `randwrite`.
      - `--bs` — блок өлшемі.
      - `--filename` — тестілік файл атауы.
      - `--rate_iops` — мақсатты IOPS мәні (міндетті емес). Бұл параметрді мақсатты IOPS мәнін тестілеу кезінде кешігу (latency) дәлірек мәнін алу үшін қолданыңыз.

      Команданың барлық параметрлерінің толық сипаттамасы — [FIO құжаттамасында](https://fio.readthedocs.io/en/latest/fio_doc.html#command-line-options).

      - 4 КБ блоктармен кездейсоқ жазу тесті:

        <err>

        
        `filename` параметріне қажетті деректері бар файлдың атауын көрсетпеңіз! Жазу тесттерінде бұл файлдың мазмұны қайта жазылады.
        

        </err>

        <tabs>
        <tablist>
        <tab>PowerShell</tab>
        <tab>Командалық жол</tab>
        </tablist>
        <tabpanel>
        
        

        ```console
        fio `
           --name=randwrite `
           --iodepth=32 `
           --rw=randwrite `
           --bs=4k `
           --direct=1 `
           --size=10G `
           --numjobs=1 `
           --runtime=240 `
           --group_reporting `
           --filename=C:\Users\ADMIN\test
        ```

        
        
        </tabpanel>
        <tabpanel>
        
        

        ```console
        fio ^
           --name=randwrite ^
           --iodepth=32 ^
           --rw=randwrite ^
           --bs=4k ^
           --direct=1 ^
           --size=10G ^
           --numjobs=1 ^
           --runtime=240 ^
           --group_reporting ^
           --filename=C:\Users\ADMIN\test
        ```

        
        
        </tabpanel>
        </tabs>

      - 4 КБ блоктармен кездейсоқ оқу тесті:

        <tabs>
        <tablist>
        <tab>PowerShell</tab>
        <tab>Командалық жол</tab>
        </tablist>
        <tabpanel>
        
        

        ```console
        fio `
           --name=randread `
           --iodepth=32 `
           --rw=randread `
           --bs=4k `
           --direct=1 `
           --size=10G `
           --numjobs=1 `
           --runtime=240 `
           --group_reporting `
           --filename=C:\Users\ADMIN\test
        ```

        
        
        </tabpanel>
        <tabpanel>
        
        

        ```console
        fio ^
           --name=randread ^
           --iodepth=32 ^
           --rw=randread ^
           --bs=4k ^
           --direct=1 ^
           --size=10G ^
           --numjobs=1 ^
           --runtime=240 ^
           --group_reporting ^
           --filename=C:\Users\ADMIN\test
        ```

        
        
        </tabpanel>
        </tabs>

   
   
   </tabpanel>
   <tabpanel>
   
   

   Оқу және жазу кезіндегі IOPS өлшеу үшін FIO утилитасын қолданыңыз.

   <info>

   
   Бұл әдістеме тек `ext2`, `ext3`, `ext4` немесе `xfs` файлдық жүйесі бар бөлімдерді тестілеу үшін қолданылады.
   

   </info>

   1. Пакеттер тізімін жаңартыңыз:

      ```console
      sudo apt update
      ```

   1. FIO қызметін орнатыңыз:

      ```console
      sudo apt install fio
      ```

   1. `fio` командасын тест түріне сәйкес параметрлермен орындаңыз:

      - `--rw` — `randread` немесе `randwrite`.
      - `--bs` — блок өлшемі.
      - `--filename` — тестілік файл атауы. Пайдаланушыда тесттерді іске қосу үшін `filename` файлына оқу және жазу құқықтары болуы керек.
      - `--rate_iops` — мақсатты IOPS мәні (міндетті емес). Бұл параметрді мақсатты IOPS мәнін тестілеу кезінде кешігу (latency) дәлірек мәнін алу үшін қолданыңыз.

      Команданың барлық параметрлерінің толық сипаттамасы — [FIO құжаттамасында](https://fio.readthedocs.io/en/latest/fio_doc.html#command-line-options).

      - 4 КБ блоктармен кездейсоқ жазу тесті:

        <err>

        
        `filename` параметріне қажетті деректері бар файлдың атауын көрсетпеңіз! Жазу тесттерінде бұл файлдың мазмұны қайта жазылады.
        

        </err>

        ```console
        fio \
           --name=randwrite \
           --ioengine=libaio \
           --iodepth=32 \
           --rw=randwrite \
           --bs=4k \
           --direct=1 \
           --size=512M \
           --numjobs=1 \
           --runtime=240 \
           --group_reporting \
           --filename=/home/user/test
        ```

      - 4 КБ блоктармен кездейсоқ оқу тесті:

        ```console
        fio \
           --name=randread \
           --ioengine=libaio \
           --iodepth=32 \
           --rw=randread \
           --bs=4k \
           --direct=1 \
           --size=512M \
           --numjobs=1 \
           --runtime=240 \
           --group_reporting \
           --filename=/home/user/test
        ```

   
   
   </tabpanel>
   </tabs>

1. Барлық шарттар орындалған кезде тест нәтижелері көрсетілген мәндерге сәйкес келмесе, [техникалық қолдау көрсету қызметіне](/kz/contacts) хабарласыңыз.
1. Тестілеу аяқталғаннан және нәтижелер өңделгеннен кейін дисктегі орынды босату үшін үлкен өлшемді тестілік файлдарды жойыңыз. VK Cloud ресурстарын пайдалану бойынша квоталар мен шектеулер [Квоталар мен шектеулер](../../../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) мақаласында келтірілген.
