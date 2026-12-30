# Квоталар және шектер {params[number=1;position=prefix;anchor=iaas-concepts-quotasandlimits]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


Квоталар — жобаға қолданылатын шектеулер:

- платформаның виртуалды есептеу ресурстарын пайдалану бойынша;
- нақты сервистерде нысандар жасау бойынша.

Техникалық шектер — VK Cloud архитектурасының ерекшеліктеріне байланысты асуға болмайтын шектеулер.

Жобадағы квоталар мен шектердің не екені және оларды қалай арттыруға болатыны туралы толығырақ — жобаның [Квоталар және шектер](/kz/tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) бөлімінде.

<!-- Контейнеры Kubernetes -->


<!--Сети-->




<!--Cloud Backup-->


<!--S3-->


Төменде CLoud Servers сервісіндегі ресурстарға арналған квоталар мен шектердің тізімі келтірілген.



## Виртуалды машиналар {params[number=1.1;position=prefix;anchor=include-quotasandlimits-vm]}

### ВМ мен vCPU-дің жалпы саны {params[number=1.1.1;position=prefix;anchor=include-quotasandlimits-vm-vcpu]}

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
<th class="tableblock halign-left valign-top"> ЖК-дағы квота</th>
<th class="tableblock halign-left valign-top"> CLI-дегі квота</th>
<th class="tableblock halign-left valign-top"> Базалық деңгей</th>
<th class="tableblock halign-left valign-top"> Жоғарылатылған деңгей</th>
<th class="tableblock halign-left valign-top"> Шек</th>
<th class="tableblock halign-left valign-top"> Қатаң</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы инстанстар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Виртуалды машиналар**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`instances`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1000 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы vCPU саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **vCPU**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `cores`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 16 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 40 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы жедел жадтың жалпы көлемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **RAM**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `ram`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 64 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 160 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> HEAVY агрегаттар</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Сәйкес квотаны [арттырсаңыз](/kz/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota), жобадағы инстанстар санының шегінен асуға болады.

<info>


Жеке кабинетте 1000-нан аспайтын виртуалды машина көрсетілуі мүмкін.

</info>

### Квотасыз шектер {params[number=1.1.2;position=prefix;anchor=include-quotasandlimits-vm-no-quotas-limits]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Шек</th>
<th class="tableblock halign-left valign-top"> Қатаң</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Бір инстанстағы vCPU саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 32 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Бір инстанстағы High-Freq vCPU саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 24 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Бір инстанстағы GPU саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 дана

([Tesla H200](/kz/computing/gpu/concepts/about#gpu-about-flavors) үшін — 8 дана)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Бір инстанстағы RAM көлемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Процессорлар (vCPU және High-Freq vCPU) мен жедел жад саны бойынша шектер стандартты гипервизорлардың шектеулерімен байланысты. Егер сізге көбірек vCPU немесе High-Freq vCPU қажет болса, квоталарды арттыруды менеджермен электрондық пошта арқылы [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru) келісіп, қажетті сипаттамалары бар бөлінген гипервизорға тапсырыс беріңіз.

Бір инстанстағы GPU лимиті бір виртуалды машинаға көбірек видеокарта қосуға мүмкіндік бермейтін KVM технологиясының шектеуімен байланысты.

## Дискілер мен образдар {params[number=1.2;position=prefix;anchor=include-quotasandlimits-images-volumes]}

### Дискілер көлемі {params[number=1.2.1;position=prefix;anchor=include-quotasandlimits-images-volumes-size]}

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
<th class="tableblock halign-left valign-top"> ЖК-дағы квота</th>
<th class="tableblock halign-left valign-top"> CLI-дегі квота</th>
<th class="tableblock halign-left valign-top"> Базалық деңгей</th>
<th class="tableblock halign-left valign-top"> Жоғарылатылған деңгей</th>
<th class="tableblock halign-left valign-top"> Шек</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы дискілердің жалпы көлемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Дискілер өлшемі**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1000 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> High-IOPS SSD дискілерінің жалпы көлемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS SSD өлшемі**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1000 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> High-IOPS HA SSD дискілерінің жалпы көлемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS HA SSD өлшемі**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_high-iops-ha`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1000 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [GZ1 (legacy) қолжетімділік аймағындағы](/kz/start/concepts/architecture#architecture-az) High-IOPS SSD дискілерінің жалпы көлемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS SSD өлшемі аймақта - (DP1)**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_dp1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1000 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [MS1 (legacy) қолжетімділік аймағындағы](/kz/start/concepts/architecture#architecture-az) High-IOPS SSD дискілерінің жалпы көлемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS SSD өлшемі Мәскеу аймағында (MS1)**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_ko1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1000 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
</tbody>
</table>

Low Latency NVMe дискілерінің жалпы көлемі квотаға жатпайды және шектермен шектелмейді.

Жобадағы дискілердің жалпы көлемі бойынша квоталар барлық түрдегі дискілерді, оның ішінде High-IOPS SSD дискілерін де ескереді. High-IOPS SSD дискілерінің жалпы көлемі бойынша квоталар екі қолжетімділік аймағында да жасалған дискілерді ескереді. Егер сіз басқа квотаға кіретін квотаны арттыруды [сұрасаңыз](/kz/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota), жоғары деңгейдегі квота пропорционалды түрде арттырылады.

### Дискілер саны {params[number=1.2.2;position=prefix;anchor=include-quotasandlimits-iv-number]}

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
<th class="tableblock halign-left valign-top"> ЖК-дағы квота</th>
<th class="tableblock halign-left valign-top"> CLI-дегі квота</th>
<th class="tableblock halign-left valign-top"> Базалық деңгей</th>
<th class="tableblock halign-left valign-top"> Жоғарылатылған деңгей</th>
<th class="tableblock halign-left valign-top"> Шек</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы дискілер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Дискілер**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы High-IOPS SSD дискілерінің саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS SSD дискілер**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы High-IOPS HA SSD дискілерінің саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS HA SSD дискілер**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_high-iops-ha`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [GZ1 (legacy) қолжетімділік аймағындағы](/kz/start/concepts/architecture#architecture-az) High-IOPS SSD дискілерінің саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS SSD дискілер аймақта - (DP1)**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_dp1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [MS1 (legacy) қолжетімділік аймағындағы](/kz/start/concepts/architecture#architecture-az) High-IOPS SSD дискілерінің саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS SSD дискілер Мәскеу аймағында (MS1)**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_ko1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
</tbody>
</table>

Low Latency NVMe дискілерінің саны квотаға жатпайды және шектермен шектелмейді.

Жобадағы дискілердің жалпы саны бойынша квоталар барлық түрдегі дискілерді, оның ішінде High-IOPS SSD дискілерін де ескереді. High-IOPS SSD дискілерінің жалпы саны бойынша квоталар екі қолжетімділік аймағында да жасалған дискілерді ескереді. Егер сіз басқа квотаға кіретін квотаны арттыруды [сұрасаңыз](/kz/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota), жоғары деңгейдегі квота пропорционалды түрде арттырылады.

### Квотасыз шектер {params[number=1.2.3;position=prefix;anchor=include-quotasandlimits-iv-no-quotas-limits]}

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
<th class="tableblock halign-left valign-top">Шек</th>
<th class="tableblock halign-left valign-top">Түсініктеме</th>
<th class="tableblock halign-left valign-top">Қатаң</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бір инстанстағы дискілер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Конфигурациялық диск қосылған кезде — 25 дана.

Конфигурациялық диск сөндірілген болса — 26 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шек PCI шинасының шектеулерімен байланысты.

Егер [виртуалды машина жасау](/kz/computing/iaas/instructions/vm/vm-create#iaas-vm-create) кезінде жеке кабинетте **Конфигурациялық дискіні пайдалану** опциясы қосылса немесе OpenStack CLI-де `--use-config-drive` параметрі қолданылса, дискілердің максималды саны — 25 дана. Конфигурациялық дискіні [DHCP-сервері](/kz/networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-network-addressing) жоқ желілерде пайдаланыңыз.

Егер **Конфигурациялық дискіні пайдалану** опциясы сөндірілген немесе `--use-config-drive` параметрі қолданылмаса, дискілердің максималды саны — 26 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бір HDD дискінің өлшемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жеке кабинет арқылы — 5 ТБ

OpenStack CLI көмегімен — 100 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VK Cloud кейбір сервистерінде дискілер өлшеміне меншікті шектеулер қойылуы мүмкін.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бір SSD дискінің өлшемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жеке кабинет арқылы — 5 ТБ

OpenStack CLI көмегімен — 100 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VK Cloud кейбір сервистерінде дискілер өлшеміне меншікті шектеулер қойылуы мүмкін.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бір High-IOPS SSD дискінің өлшемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жеке кабинет арқылы — 2 ТБ

OpenStack CLI көмегімен — 10 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шектен (10 ТБ) асырып жасалған диск өнімділігі бойынша ешнәрседен ерекшеленбейді, бірақ мұндай дискіні қалпына келтіру немесе тасымалдау айтарлықтай уақытты алады және тәуекелдермен байланысты болады. Шектен [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru) электрондық поштасы арқылы менеджерге хабарласып асуға болады.

VK Cloud кейбір сервистерінде дискілер өлшеміне меншікті шектеулер қойылуы мүмкін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бір High-IOPS HA SSD дискінің өлшемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жеке кабинет арқылы — 2 ТБ

OpenStack CLI көмегімен — 10 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шектен (10 ТБ) асырып жасалған диск өнімділігі бойынша ешнәрседен ерекшеленбейді, бірақ мұндай дискіні қалпына келтіру немесе тасымалдау айтарлықтай уақытты алады және тәуекелдермен байланысты болады. Шектен [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru) электрондық поштасы арқылы менеджерге хабарласып асуға болады.

VK Cloud кейбір сервистерінде дискілер өлшеміне меншікті шектеулер қойылуы мүмкін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бір Low Latency NVMe дискінің өлшемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жеке кабинет арқылы — 2 ТБ

OpenStack CLI көмегімен — 10 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шектен (10 ТБ) [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru) электрондық поштасы арқылы менеджерге хабарласып асуға болады.

VK Cloud кейбір сервистерінде дискілер өлшеміне меншікті шектеулер қойылуы мүмкін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бір образдың өлшемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жеке кабинет арқылы — 100 ГБ.

OpenStack CLI көмегімен — 500 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шек Glance сервисі үшін қатаң болып табылады.

Үлкенірек өлшемдегі образды жүктеу қажет болса, [нұсқаулықты](/kz/storage/s3/how-to-guides/load-large-image) пайдаланыңыз</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Образдардың жалпы көлемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шектен [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru) электрондық поштасы арқылы менеджерге хабарласып асуға болады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск снимоктарының жалпы саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">200 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шектен [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru) электрондық поштасы арқылы менеджерге хабарласып асуға болады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

## Файлдық қоймалар {params[number=1.3;position=prefix;anchor=include-quotasandlimits-fs]}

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
<th class="tableblock halign-left valign-top"> ЖК-дағы квота</th>
<th class="tableblock halign-left valign-top"> Базалық деңгей</th>
<th class="tableblock halign-left valign-top"> Жоғарылатылған деңгей</th>
<th class="tableblock halign-left valign-top"> Шек</th>
<th class="tableblock halign-left valign-top"> Қатаң</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы файлдық қоймалар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **NFS/CIFS файлдық қоймалары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы барлық файлдық қоймалардың жалпы көлемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **NFS/CIFS файлдық қоймаларының өлшемі**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы файлдық қоймалар снимоктарының жалпы көлемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **NFS/CIFS файлдық қоймалары снимоктарының өлшемі**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Файлдық қоймалар желілерінің саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **NFS/CIFS файлдық қоймаларының желілері**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Бір файлдық қойманың өлшемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

Файлдық қоймалар желілерінің саны бойынша квота (**NFS/CIFS файлдық қоймаларының желілері**) ішкі пайдалануға арналған квота болып табылады.