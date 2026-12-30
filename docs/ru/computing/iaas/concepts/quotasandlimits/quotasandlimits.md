# Квоты и лимиты {params[number=1;position=prefix;anchor=iaas-concepts-quotasandlimits]}


Квоты — это применяемые к проекту ограничения:

- на использование виртуальных вычислительных ресурсов платформы;
- на создание объектов в конкретных сервисах.

Технические лимиты — это ограничения, обусловленные особенностями архитектуры VK Cloud, которые невозможно превысить.

Подробнее о том, что такое квоты и лимиты в проекте и как их увеличить, — в разделе [Квоты и лимиты](/ru/tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) проекта.

<!-- Контейнеры Kubernetes -->


<!--Сети-->




<!--Cloud Backup-->


<!--S3-->


Ниже приведен список квот и лимитов на ресурсы в сервисе CLoud Servers.



## Виртуальные машины {params[number=1.1;position=prefix;anchor=include-quotasandlimits-vm]}

### Общее количество ВМ и vCPU {params[number=1.1.1;position=prefix;anchor=include-quotasandlimits-vm-vcpu]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Квота в CLI</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
<th class="tableblock halign-left valign-top"> Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество инстансов в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Виртуальные машины**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`instances`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1000 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество vCPU в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **vCPU**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `cores`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 16 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 40 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем оперативной памяти в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **RAM**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `ram`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 64 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 160 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> HEAVY агрегаты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Лимит на количество инстансов в проекте можно превысить, если [увеличить](/ru/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) соответствующую квоту.

<info>


В личном кабинете может отображаться не более 1000 виртуальных машин.

</info>

### Лимиты без квот {params[number=1.1.2;position=prefix;anchor=include-quotasandlimits-vm-no-quotas-limits]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
<th class="tableblock halign-left valign-top"> Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество vCPU у одного инстанса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 32 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество High-Freq vCPU у одного инстанса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 24 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество GPU у одного инстанса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 шт.

(8 шт. для [Tesla H200](/ru/computing/gpu/concepts/about#gpu-about-flavors))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Объем RAM у одного инстанса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Лимиты на количество процессоров (vCPU и High-Freq vCPU) и оперативной памяти связаны с ограничениями стандартных гипервизоров. Если вам необходимо большее количество vCPU или High-Freq vCPU, согласуйте увеличение квот с менеджером по электронной почте [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru) и закажите выделенный гипервизор с нужными характеристиками.

Лимит GPU у одного инстанса связан с ограничением технологии KVM, которая не позволяет подключить к одной виртуальной машине большее количество видеокарт.

## Диски и образы {params[number=1.2;position=prefix;anchor=include-quotasandlimits-images-volumes]}

### Объем дисков {params[number=1.2.1;position=prefix;anchor=include-quotasandlimits-images-volumes-size]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 10%;">
<col style="width: 10%;">
<col style="width: 10%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Квота в CLI</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем дисков в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Размер дисков**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем дисков High-IOPS SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Размер High-IOPS SSD**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем дисков High-IOPS HA SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Размер High-IOPS HA SSD**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_high-iops-ha`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем дисков High-IOPS SSD в [зоне доступности](/ru/start/concepts/architecture#architecture-az) GZ1 (legacy)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Размер High-IOPS SSD в зоне - (DP1)**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_dp1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем дисков High-IOPS SSD в [зоне доступности](/ru/start/concepts/architecture#architecture-az) MS1 (legacy)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Размер High-IOPS SSD в зоне Москва (MS1)**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_ko1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
</tbody>
</table>

Общий объем дисков Low Latency NVMe не квотируется и не ограничивается лимитами.

Квоты на общий объем дисков в проекте учитывают диски всех типов, в том числе High-IOPS SSD. Квоты на общий объем дисков High-IOPS SSD учитывают диски, созданные в обеих зонах доступности. Если вы [запрашиваете](/ru/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) увеличение квоты, включенной в другую квоту, квота более высокого уровня будет увеличена пропорционально.

### Количество дисков {params[number=1.2.2;position=prefix;anchor=include-quotasandlimits-iv-number]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 10%;">
<col style="width: 10%;">
<col style="width: 10%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Квота в CLI</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество дисков в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Диски**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество дисков High-IOPS SSD в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Диски High-IOPS SSD**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество дисков High-IOPS HA SSD в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Диски High-IOPS HA SSD**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_high-iops-ha`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество дисков High-IOPS SSD в [зоне доступности](/ru/start/concepts/architecture#architecture-az) GZ1 (legacy)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Диски High-IOPS SSD в зоне - (DP1)**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_dp1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество дисков High-IOPS SSD в [зоне доступности](/ru/start/concepts/architecture#architecture-az) MS1 (legacy)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Диски High-IOPS SSD в зоне Москва (MS1)**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_ko1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
</tbody>
</table>

Количество дисков Low Latency NVMe не квотируется и не ограничивается лимитами.

Квоты на общее количество дисков в проекте учитывают диски всех типов, в том числе High-IOPS SSD. Квоты на общее количество дисков High-IOPS SSD учитывают диски, созданные в обеих зонах доступности. Если вы [запрашиваете](/ru/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) увеличение квоты, включенной в другую квоту, квота более высокого уровня будет увеличена пропорционально.

### Лимиты без квот {params[number=1.2.3;position=prefix;anchor=include-quotasandlimits-iv-no-quotas-limits]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 37.5%;">
<col style="width: 12.5%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Лимит</th>
<th class="tableblock halign-left valign-top">Комментарий</th>
<th class="tableblock halign-left valign-top">Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество дисков у одного инстанса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">25 шт. при подключенном конфигурационном диске.

26 шт., если конфигурационный диск отключен</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Лимит связан с ограничениями шины PCI.

Если при [создании виртуальной машины](/ru/computing/iaas/instructions/vm/vm-create#iaas-vm-create) в личном кабинете включена опция **Использовать конфигурационный диск** или в OpenStack CLI задействован параметр `--use-config-drive`, то максимальное количество дисков — 25 штук. Используйте конфигурационный диск в сетях без [DHCP-сервера](/ru/networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-network-addressing).

Если опция **Использовать конфигурационный диск** отключена или параметр `--use-config-drive` не задействован, то максимальное количество дисков — 26 штук</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер одного диска HDD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5 ТБ через личный кабинет

100 ТБ при помощи OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">В некоторых сервисах VK Cloud на размер дисков могут быть установлены собственные ограничения.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер одного диска SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5 ТБ через личный кабинет

100 ТБ при помощи OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">В некоторых сервисах VK Cloud на размер дисков могут быть установлены собственные ограничения.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер одного диска High-IOPS SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 ТБ через личный кабинет

10 ТБ при помощи OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск, созданный с превышением лимита (10 ТБ), ничем не отличается по производительности, но восстановление или миграция такого диска займут значительное время и будут сопряжены с рисками. Лимит можно превысить, обратившись к менеджеру по электронной почте [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).

В некоторых сервисах VK Cloud на размер дисков могут быть установлены собственные ограничения</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер одного диска High-IOPS HA SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 ТБ через личный кабинет

10 ТБ при помощи OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск, созданный с превышением лимита (10 ТБ), ничем не отличается по производительности, но восстановление или миграция такого диска займут значительное время и будут сопряжены с рисками. Лимит можно превысить, обратившись к менеджеру по электронной почте [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).

В некоторых сервисах VK Cloud на размер дисков могут быть установлены собственные ограничения</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер одного диска Low Latency NVMe</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 ТБ через личный кабинет

10 ТБ при помощи OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Лимит (10 ТБ) можно превысить, обратившись к менеджеру по электронной почте [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).

В некоторых сервисах VK Cloud на размер дисков могут быть установлены собственные ограничения</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер одного образа</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100 ГБ через личный кабинет.

 500 ГБ при помощи OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Лимит является жестким для сервиса Glance.

Если вам необходимо загрузить образ большего размера, воспользуйтесь [инструкцией](/ru/storage/s3/how-to-guides/load-large-image)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Общий объем образов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Лимит можно превысить, обратившись к менеджеру по электронной почте [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Общее количество снимков дисков</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">200 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Лимит можно превысить, обратившись к менеджеру по электронной почте [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

## Файловые хранилища {params[number=1.3;position=prefix;anchor=include-quotasandlimits-fs]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 22.2222%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1112%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
<th class="tableblock halign-left valign-top"> Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество файловых хранилищ в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Файловые хранилища NFS/CIFS**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем всех файловых хранилищ в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Размер файловых хранилищ NFS/CIFS**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем снимков файловых хранилищ в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Размер снимков файловых хранилищ NFS/CIFS**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество сетей файловых хранилищ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Сети файловых хранилищ NFS/CIFS**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Размер одного файлового хранилища</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

Квота на количество сетей файловых хранилищ (**Сети файловых хранилищ NFS/CIFS**) является квотой для внутреннего использования.

