# Диски блочного хранения {params[number=1;position=prefix;anchor=iaas-disk-types]}

Диск в VK Cloud — блочное устройство хранения данных, которое подключается к ВМ. От размера и типа диска зависит объем хранимых данных и скорость доступа к ним.

В дисковой подсистеме VK Cloud используются локальные и сетевые диски:

- Локальный диск — физический диск, который находится на том же сервере СХД (системы хранения данных), что и ВМ.

  В VK Cloud локальные диски типа [Low Latency NVMe](#iaas-disk-types-list) доступны в высокопроизводительных конфигурациях. Для создания такой конфигурации обратитесь в [техническую поддержку](/ru/contacts).
  
  
- Сетевой диск — виртуальный диск, который подключается к ВМ по сети. При прочих равных условиях сетевой диск может быть медленнее локального из-за сетевых задержек, однако имеет ряд преимуществ:

  - Сетевой диск не привязан к конкретной ВМ. Его можно отключить от одной ВМ и подключить к другой или оставить неподключенным.
  - К одной ВМ можно подключать множество сетевых дисков.
  - Размер сетевого диска можно менять в любую сторону, не прерывая работу ВМ, к которой он подключен. Также можно изменить тип диска и зону его доступности. Диск можно клонировать или удалить. Загрузочный диск можно сделать незагрузочным и наоборот.

Для всех дисков в VK Cloud обеспечивается репликация данных, т.е. поддержка нескольких идентичных копий диска на одном или разных устройствах в сети. Уровень отказоустойчивости зависит от типа диска: копии могут находиться на разных серверах СХД (системы хранения данных) или на одном сервере. VK Cloud предоставляет диски с двойной и тройной репликацией. Подробнее — в таблице ниже.


<warn>


Диски High-IOPS SSD не обеспечивают отказоустойчивость: обе реплики находятся на одном сервере СХД. При сбое сервера ожидаемое время восстановления — до 10 ч 57 мин, доступность диска не гарантируется. Для нагрузок, требующих высокой доступности, используйте High-IOPS HA SSD или сетевые SSD.

</warn>

К виртуальной машине может быть подключено несколько дисков одного или разных типов, но хотя бы один из них должен быть загрузочным и содержать установленную операционную систему.

## Типы дисков блочного хранения {params[number=1.1;position=prefix;anchor=iaas-disk-types-list]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 28.5714%;">
<col style="width: 28.5715%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Тип диска</th>
<th class="tableblock halign-left valign-top">Название в API</th>
<th class="tableblock halign-left valign-top">Зоны доступности</th>
<th class="tableblock halign-left valign-top">Репликация</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сетевой </br>HDD-диск</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ceph-hdd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1, GZ1, ME1, PA2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3 реплики на разных серверах СХД</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Подходит для хранения больших объемов информации</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сетевой </br>SSD-диск</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ceph-ssd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1, GZ1, ME1, PA2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3 реплики на разных серверах СХД</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Производительность, скорость считывания и записи информации выше, чем у HDD-диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сетевой </br>High-IOPS </br>SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">high-iops</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1, GZ1, ME1, PA2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 реплики: обе находятся на одном сервере СХД.

В случае сбоя сервера СХД потребуется подготовка нового сервера и перенос в новый сервер физических дисков с данными пользователей. Ожидаемое время восстановления — до 10 ч 57 мин. Гарантии доступности для данного типа диска не предоставляются</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">SSD-диск с повышенной скоростью работы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сетевой </br>High-IOPS </br>HA SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">high-iops-ha</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1, ME1, PA2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 реплики на разных серверах СХД. Время переключения при сбое сервера СХД от 30 с до 5 мин.

По протоколу ISCSI ожидание диска при потере доступности — 300 с. За это время операционная система ВМ переключится на резервный сервер СХД. Проведите дополнительное тестирование с эмуляцией отказа диска, если будете использовать диск для размещения высоконагруженных СУБД</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">SSD-диск с повышенной скоростью работы и надежностью хранения данных</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Локальный </br>Low Latency </br>NVMe</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ef-nvme</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1, GZ1, ME1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 реплики: обе находятся на одном гипервизоре</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Высокоскоростной NVMe-диск, который находится на одном гипервизоре с ВМ. С высокой скоростью работы и быстрым откликом</p></td>
</tr>
</tbody>
</table>

<details>
<summary>Информация об устаревших названиях ресурсов</summary>


Некоторые названия типов дисков и зон доступности являются устаревшими, но отображаются в выводе команд.

Соответствие устаревших и актуальных названий:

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
<th class="tableblock halign-left valign-top">Тип диска</th>
<th class="tableblock halign-left valign-top">Устаревшее<br/>название в API</th>
<th class="tableblock halign-left valign-top">Зона<br/>доступности</th>
<th class="tableblock halign-left valign-top">Актуальное<br/>название в API</th>
<th class="tableblock halign-left valign-top">Актуальная зона<br/>доступности</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">Сетевой HDD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">dp1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DP1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ceph-hdd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GZ1</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ms1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ceph-hdd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">Сетевой SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">dp1-ssd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DP1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ceph-ssd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GZ1</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ko1-ssd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ceph-ssd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">Сетевой High-IOPS SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">dp1-high-iops</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DP1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">high-iops</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GZ1</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ko1-high-iops</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">high-iops</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1</p></td>
</tr>
</tbody>
</table>

Недоступные типы дисков:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Тип диска</th>
<th class="tableblock halign-left valign-top">Название в API</th>
<th class="tableblock halign-left valign-top">Зона доступности</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сетевой HDD с георепликацией</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ceph</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">nova</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сетевой SSD с георепликацией</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ssd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">nova</p></td>
</tr>
</tbody>
</table>
</details>


## Загрузочный и root-диски {params[number=1.2;position=prefix;anchor=iaas-disk-types-root-boot]}

Root-диск — основной диск виртуальной машины, с которого запускается операционная система при старте ВМ. Такой диск создается и монтируется к виртуальной машине автоматически при ее создании, но его можно [заменить](../../../../../computing/iaas/instructions/vm/vm-root-replace#iaas-vm-root-replace).

Загрузочный диск — диск, который содержит компоненты и системные файлы, необходимые для запуска и работы операционной системы виртуальной машины.

Диск автоматически становится загрузочным, если подключается к ВМ в качестве root-диска.

К виртуальной машине может быть подключено несколько загрузочных дисков, но запуск операционной системы при старте ВМ происходит только с root-диска.