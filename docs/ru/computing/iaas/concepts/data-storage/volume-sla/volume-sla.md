# Производительность дисков блочного хранения {params[number=1;position=prefix;anchor=iaas-volume-sla]}

В системе хранения данных на VK Cloud используются диски различных типов:

- HDD;
- SSD;
- High-IOPS SSD;
- High-IOPS HA SSD;
- Low Latency NVMe.

Подробнее — в разделе о [дисках блочного хранения](../../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types) в VK Cloud.

Для каждого типа диска в таблице приведены ожидаемые характеристики производительности. Квоты и лимиты на количество и размер дисков приведены в статье [Квоты и лимиты](../../../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits).

<info>


Значения задержки (latency) для всех типов дисков являются ожидаемыми и указаны для справки.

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
<th class="tableblock halign-left valign-top">Тип диска<br/>(название в API)</th>
<th class="tableblock halign-left valign-top">Чтение, IOPS<br/>мин.—макс.</th>
<th class="tableblock halign-left valign-top">Чтение,<br/>IOPS/ГБ</th>
<th class="tableblock halign-left valign-top">Запись, IOPS <br/>мин.—макс.</th>
<th class="tableblock halign-left valign-top">Запись,<br/>IOPS/ГБ</th>
<th class="tableblock halign-left valign-top">Задержка, мс<br/>макс.</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сетевой HDD-диск<br/>(ceph-hdd)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300–2400</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">150–800</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">20</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сетевой SSD-диск<br/>(ceph-ssd)</p></td>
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


Производительность диска зависит от его объема. В некоторых случаях для увеличения скорости обработки данных достаточно увеличить размер диска.

</info>

## Сетевой HDD-диск {params[number=1.1;position=prefix;anchor=iaas-volume-sla-hdd]}

Ниже даны ожидаемые характеристики производительности для сетевых HDD-дисков разного объема.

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
<th class="tableblock halign-left valign-top">Размер, ГБ</th>
<th class="tableblock halign-left valign-top">Чтение, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Чтение, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
<th class="tableblock halign-left valign-top">Запись, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Запись, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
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

Здесь `bs` и `iodepth` — параметры [тестирования производительности](#iaas-volume-sla-volume-test).

## Сетевой SSD-диск {params[number=1.2;position=prefix;anchor=iaas-volume-sla-ssd]}

Ниже даны ожидаемые характеристики производительности для сетевых SDD-дисков разного объема.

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
<th class="tableblock halign-left valign-top">Размер, ГБ</th>
<th class="tableblock halign-left valign-top">Чтение, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Чтение, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
<th class="tableblock halign-left valign-top">Запись, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Запись, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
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

Здесь `bs` и `iodepth` — параметры [тестирования производительности](#iaas-volume-sla-volume-test).

## High-IOPS SSD {params[number=1.3;position=prefix;anchor=iaas-volume-sla-high-iops-ssd]}

Ниже даны ожидаемые характеристики производительности для сетевых дисков High-IOPS SSD разного объема.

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
<th class="tableblock halign-left valign-top">Размер, ГБ</th>
<th class="tableblock halign-left valign-top">Чтение, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Чтение, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
<th class="tableblock halign-left valign-top">Запись, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Запись, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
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

Здесь `bs` и `iodepth` — параметры [тестирования производительности](#iaas-volume-sla-volume-test).

## High-IOPS HA SSD {params[number=1.4;position=prefix;anchor=iaas-volume-sla-high-iops-ha-ssd]}

Ниже даны ожидаемые характеристики производительности для сетевых дисков High-IOPS HA SSD разного объема.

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
<th class="tableblock halign-left valign-top">Размер, ГБ</th>
<th class="tableblock halign-left valign-top">Чтение, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Чтение, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
<th class="tableblock halign-left valign-top">Запись, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Запись, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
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

Здесь `bs` и `iodepth` — параметры [тестирования производительности](#iaas-volume-sla-volume-test).

## Low Latency NVMe {params[number=1.5;position=prefix;anchor=iaas-volume-sla-llnvme]}

Ниже даны подробные ожидаемые характеристики производительности для локальных дисков Low Latency NVMe разного объема.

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
<th class="tableblock halign-left valign-top">Размер, ГБ</th>
<th class="tableblock halign-left valign-top">Чтение, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Чтение, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
<th class="tableblock halign-left valign-top">Запись, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Запись, МБ/с<br/>bs=1M,<br/>iodepth=16</th>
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

Здесь `bs` и `iodepth` — параметры [тестирования производительности](#iaas-volume-sla-volume-test).

## Тестирование производительности дисков {params[number=1.6;position=prefix;anchor=iaas-volume-sla-volume-test]}

1. Перед тестированием убедитесь, что выполняются условия:

   - диск является [незагрузочным](../../../../../computing/iaas/instructions/vm/vm-root-replace#iaas-vm-root-replace);
   - отсутствует нагрузка на диск со стороны операционной системы.

   При выполнении этих условий ожидаемые результаты измерений IOPS:

   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 60%;">
   <col style="width: 40%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Тип тестирования</th>
   <th class="tableblock halign-left valign-top">Результат, IOPS</th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Чтение и запись блоками по 4 КБ в 32 потока</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Соответствует целевой производительности</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Чтение и запись блоками по 8 КБ в 32 потока</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Не менее 75% от целевой производительности</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Чтение и запись блоками по 16 КБ в 32 потока</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Не менее 50% от целевой производительности</p></td>
   </tr>
   </tbody>
   </table>

1. Протестируйте диск.

   <tabs>
   <tablist>
   <tab>Windows</tab>
   <tab>Linux</tab>
   </tablist>
   <tabpanel>
   
   
      
   Чтобы измерить IOPS при чтении и записи, используйте утилиты DiskSpd или FIO.

   <info>

   
   Результаты измерений, полученные с помощью DiskSpd и FIO, могут отличаться. DiskSpd — утилита, созданная и рекомендованная Microsoft для тестирования дисков в ОС Windows.
   

   </info>

   **DiskSpd**

   1. Запустите командную строку от имени администратора.
   1. Создайте директорию `temp` и пустой файл размером не менее 10 ГБ:

      ```console
      md C:\temp
      fsutil file createnew C:\temp\test.bin 10485760000
      ```

   1. [Загрузите утилиту](https://github.com/microsoft/diskspd/releases/latest) и распакуйте в нужную директорию.
   1. Перейдите в директорию `amd64` распакованной утилиты.
   1. Выполните команду `diskspd` с параметрами, соответствующими типу теста:

      - `-w` — процент операций записи, `-w0` для теста чтения, `-w100` для теста записи;
      - `-b` — размер блока в байтах.

      Подробное описание всех параметров команды `diskspd` — в [официальной документации](https://github.com/Microsoft/diskspd/wiki/Command-line-and-parameters).

      - Тест случайной записи блоками по 4 КБ:

        ```console
        diskspd -Suw -b4K -o1 -t32 -r -w100 C:\temp\test.bin > C:\temp\random_write_results.txt
        ```

      - Тест случайного чтения блоками по 4 КБ:

        ```console
        diskspd -Suw -b4K -o1 -t32 -r -w0 C:\temp\test.bin > C:\temp\random_read_results.txt
        ```

   **FIO**

   1. [Скачайте](https://bsdio.com/fio/) и установите FIO.
   1. Выполните команду `fio` с параметрами, соответствующими типу теста:

      - `--rw` — `randread` или `randwrite`.
      - `--bs` — размер блока.
      - `--filename` — имя тестового файла.
      - `--rate_iops` — целевое значение IOPS (опционально). Используйте этот параметр, чтобы при тестировании целевого значения IOPS получить более точную величину задержки (latency).

      Подробное описание всех параметров команды — в [документации FIO](https://fio.readthedocs.io/en/latest/fio_doc.html#command-line-options).

      - Тест случайной записи блоками по 4 КБ:

        <err>

        
        Не указывайте в параметре `filename` имя файла с нужными данными! При тестах записи содержимое этого файла будет перезаписано.
        

        </err>

        <tabs>
        <tablist>
        <tab>PowerShell</tab>
        <tab>Командная строка</tab>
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

      - Тест случайного чтения блоками по 4 КБ:

        <tabs>
        <tablist>
        <tab>PowerShell</tab>
        <tab>Командная строка</tab>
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
   
   
   
   Чтобы измерить IOPS при чтении и записи, используйте утилиту FIO.

   <info>

   
   Эта методика применима только для тестирования разделов с файловой системой `ext2`, `ext3`, `ext4` или `xfs`.
   

   </info>

   1. Обновите список пакетов:

      ```console
      sudo apt update
      ```

   1. Установите FIO:

      ```console
      sudo apt install fio
      ```

   1. Выполните команду `fio` с параметрами, соответствующими типу теста:

      - `--rw` — `randread` или `randwrite`.
      - `--bs` — размер блока.
      - `--filename` — имя тестового файла. У пользователя должны быть права на чтение и запись в `filename` для запуска тестов.
      - `--rate_iops` — целевое значение IOPS (опционально). Используйте этот параметр, чтобы при тестировании целевого значения IOPS получить более точную величину задержки (latency).

      Подробное описание всех параметров команды — в [документации FIO](https://fio.readthedocs.io/en/latest/fio_doc.html#command-line-options).

      - Тест случайной записи блоками по 4 КБ:

        <err>

        
        Не указывайте в параметре `filename` имя файла с нужными данными! При тестах записи содержимое этого файла будет перезаписано.
        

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

      - Тест случайного чтения блоками по 4 КБ:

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

1. Если при выполнении всех условий результаты теста не соответствуют указанным значениям, обратитесь в [техническую поддержку](/ru/contacts).
1. После завершения тестирования и обработки результатов удалите тестовые файлы большого размера, чтобы освободить место на диске. Квоты и лимиты на использование ресурсов VK Cloud приведены в статье [Квоты и лимиты](../../../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits).
