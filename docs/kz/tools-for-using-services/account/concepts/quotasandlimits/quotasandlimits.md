# Квоталар және шектер {params[number=1;position=prefix;anchor=tools-account-concepts-quotasandlimits]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Cloud сервистерінде шектеулердің екі түрі қолданылуы мүмкін:

- Квоталар — тұтынуды бақылау үшін қажет ұйымдастырушылық шектеулер.

- Техникалық шектер — сервистің архитектуралық ерекшеліктеріне байланысты шектеулер.

## Квоталар {params[number=1.1;position=prefix;anchor=account-quotasandlimits-quotas]}

Квоталар — жобаға қолданылатын шектеулер:

- платформаның виртуалды есептеу ресурстарын пайдалану бойынша;
- нақты сервистерде [ресурстар](../resources#tools-account-concepts-resources) жасау бойынша.

Мысалы, қолжетімді квоталарды тексеру жаңа виртуалды машинаны (ВМ) жасағанда жүргізіледі. Егер квоталар тағы бір ВМ жасауға мүмкіндік берсе және оны жасауға есептеу ресурстары (vCPU, жад және диск кеңістігі) жеткілікті болса, ВМ сәтті жасалады.

Квоталар бір иеленушінің бірнеше жобасы арасында бөлінбейді және бір жоба екінші жобадан мұра етпейді.

Квоталар тізімі әртүрлі [өңірлер](../regions#tools-account-concepts-regions) үшін әртүрлі болады.

Сервистерді белсендіргеннен кейін жобаға _базалық квоталар_ қолжетімді болады. Олар үшін өңірдің барлық жаңа жобаларына қолданылатын әдепкі мәндер белгіленген. Бұл квоталарды тұтынудың белгілі бір деңгейіне жеткенде [арттыруға](#account-quotasandlimits-increase) болады.

Квоталарды [көруге](../../instructions/project-settings/quotas#project-view-quotas) болады:

- қысқаша тізім — жеке кабинетте;
- кеңейтілген тізім — OpenStack CLI арқылы.

Ешбір тәсілмен көруге болмайтын жасырын квоталар бар, олар жаңа нысан жасауға әрекет жасағанда қате туралы хабарламалар түрінде көрінеді. Жасырын квотаның мысалы — бір пайдаланушы жасай алатын [жобалар санының квотасы](#quotasandlimits-general).

Квоталар [техникалық шектермен](#account-quotasandlimits-tech-limits) тығыз байланысты.

## Техникалық шектер {params[number=1.2;position=prefix;anchor=account-quotasandlimits-tech-limits]}

Техникалық шектер — VK Cloud платформасы мен сервистері деңгейінде белгіленетін параметрлердің шекті мәндері. Шек квотаны қаншаға дейін арттыруға болатынын анықтайды. Шектер екі түрге бөлінеді:

- Қатаң — VK Cloud архитектурасының ерекшеліктеріне байланысты. Оларды өз бетінше де, сұраныс бойынша да асыруға болмайды.
- Қатаң емес — физикалық шектеулермен байланыссыз және сервистердің пайдалану талаптарына негізделеді. Мысалы, желілердің оңтайлы өнімділігі мен олардың тұрақты жұмысын қамтамасыз ету үшін [желілік шектеулер](#quotasandlimits-nets) енгізіледі. Мұндай шектерден асуға болады, бірақ бұл сервистердің жұмыс тұрақтылығына теріс әсер етуі мүмкін.

Кейбір техникалық шектерге сәйкес квоталар жоқ, яғни ресурс параметрлері тек шекпен шектеледі. Мұндай шектеудің мысалы — бір инстанстағы [есептеу ресурстарының санына шектер](#quotasandlimits-vm-no-quotas-limits).

Шектің түрі квоталар мен шектер кестелерінде көрсетілген.

## Квоталар мен шектерді арттыру {params[number=1.3;position=prefix;anchor=account-quotasandlimits-increase]}

Квоталарды техникалық шектер шегінде [арттыруға](../../instructions/project-settings/quotas#project-increase-quota) болады. Әдепкі бойынша квоталарды арттыру менеджермен электрондық пошта арқылы [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru) келісуді қажет етеді, бірақ мына міндетті шарттардың барлығы орындалғанда жаңа жоба үшін базалық квотаны арттыруға немесе квоталардың ағымдағы мәнінен 30%-ға дейін автоматты түрде қосуға болады:

- Жылдам арттыру шарттары:

   
   
   - Жоба бойынша төлемдер көлемі Мәскеу [өңірінде](/kz/tools-for-using-services/account/concepts/regions) 5000 рубльден немесе Қазақстан өңірінде 10000 теңгеден асады.
   - Жоба ең аз квоталары бар базалық деңгейде.
   
   
   

- Автоматты арттыру шарттары:

   
   
   - Қаржылық тұтыну бойынша шарттардың бірі орындалады:
   
      - Соңғы 3 айда жұмсалған қаражат сомасы Мәскеу [өңірінде](/kz/tools-for-using-services/account/concepts/regions) 10000 рубльден немесе Қазақстан өңірінде 65000 теңгеден асады.
      - Баланстағы қалдық Мәскеу өңірінде 8000 рубльден бастап немесе Қазақстан өңірінде 52000 теңгеден бастап құрайды.
   
   - Жобада тапсырыс берілген ресурстар саны: 4 [виртуалды машинадан](/kz/computing/iaas/concepts/vm) бастап немесе 2 [жүктеме теңгергішінен](/kz/networks/balancing/concepts/about) бастап.
   - Жоба үшін 50-ден аз [Floating IP-адрестер](/kz/networks/vnet/concepts/ips-and-inet#floating-ip) бөлінген.
   
   
   

### Қандай шектеулерді өзгертуге болады {params[number=1.3.1;position=prefix;anchor=account-quotasandlimits-increase-what]}

Шектеуді өзгерту мүмкіндігі параметрді нақты не шектейтініне байланысты:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Шектеу түрі</th>
<th class="tableblock halign-left valign-top"> Арттыруға бола ма</th>
<th class="tableblock halign-left valign-top"> Қалай арттыруға болады</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Мәні шектен аз квота</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Иә, шектің мәніне дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жеке кабинет немесе менеджер арқылы. Базалық деңгейден — тұтынудың белгілі бір мәніне жеткенде</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Мәні қатаң шекке тең квота</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жоқ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Квотаны арттыру мүмкін емес</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жасырын квота</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Параметрге байланысты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Квота жеке кабинетте және CLI-де көрінбейді. Нысан жасау кезінде қате пайда болса, техникалық қолдау қызметіне жүгініңіз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Қатаң емес шек</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Иә, бірақ ұсынылмайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Менеджер арқылы немесе сервис рұқсат етсе, өз бетінше. Жұмыс тұрақтылығына кепілдік берілмейді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Қатаң шек</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жоқ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Мәннен асу мүмкін емес</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Квотасы жоқ, тек шегі бар параметр</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Шек қатаң болса — жоқ. Шек қатаң емес болса — иә</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Шектің сәйкес түріндегідей</p></td>
</tr>
</tbody>
</table>

## Жалпы квоталар мен шектер {params[number=1.4;position=prefix;anchor=quotasandlimits-general]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6669%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Квота</th>
<th class="tableblock halign-left valign-top"> Базалық квота</th>
<th class="tableblock halign-left valign-top"> Шек</th>
<th class="tableblock halign-left valign-top"> Қатаң</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Пайдаланушыдағы жобалар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы әкімшілер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 адам</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 адам</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> SSH кілттер жұптарының саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> CLI-дегі `key-pairs`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 кілт жұбы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>



## Виртуалды машиналар {params[number=1.5;position=prefix;anchor=include-quotasandlimits-vm]}

### ВМ мен vCPU-дің жалпы саны {params[number=1.5.1;position=prefix;anchor=include-quotasandlimits-vm-vcpu]}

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

### Квотасыз шектер {params[number=1.5.2;position=prefix;anchor=include-quotasandlimits-vm-no-quotas-limits]}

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

## Дискілер мен образдар {params[number=1.6;position=prefix;anchor=include-quotasandlimits-images-volumes]}

### Дискілер көлемі {params[number=1.6.1;position=prefix;anchor=include-quotasandlimits-images-volumes-size]}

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

### Дискілер саны {params[number=1.6.2;position=prefix;anchor=include-quotasandlimits-iv-number]}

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

### Квотасыз шектер {params[number=1.6.3;position=prefix;anchor=include-quotasandlimits-iv-no-quotas-limits]}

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

## Файлдық қоймалар {params[number=1.7;position=prefix;anchor=include-quotasandlimits-fs]}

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

## Managed Containers (Kubernetes контейнерлері) {params[number=1.8;position=prefix;anchor=quotasandlimits-k8s]}



<!-- Контейнеры Kubernetes -->


### Бір жобаға арналған контейнер ресурстары {params[number=1.8.1;position=prefix;anchor=quotasandlimits-k8s-one-project]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 28.5714%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2858%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> ЖК-дағы квота</th>
<th class="tableblock halign-left valign-top"> Базалық деңгей</th>
<th class="tableblock halign-left valign-top"> Жоғарылатылған деңгей</th>
<th class="tableblock halign-left valign-top"> Шек</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Kubernetes кластерлерінің саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes кластерлері**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Түйіндердің](../../../../kubernetes/k8s/concepts/architecture#k8s-architecture-topology) саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes түйіндер**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Worker-түйіндер топтарының саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes түйін топтары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Барлық түйіндердің vCPU саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes vCPU**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 40 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Барлық түйіндердің жедел жадының жалпы көлемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes RAM**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Барлық түйіндердің дискілер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes дискілер**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Барлық түйіндердің дискілер көлемінің жалпы саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes дискілер өлшемі**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
</tbody>
</table>

### Квотасыз шектер {params[number=1.8.2;position=prefix;anchor=include-quotasandlimits-k8s-no-quotas-limits]}

Жоғарыда көрсетілген квоталардан басқа, Managed Containers сервисін пайдалану белгілі бір техникалық шектермен де шектеледі.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 60%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Шек</th>
<th class="tableblock halign-left valign-top">Қатаң</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Kubernetes кластерінің және түйіндер тобының атау ұзындығы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24 таңба</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Топтағы түйіндер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластердегі master-түйіндер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1, 3 немесе 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бір [қолжетімділік аймағындағы](../../../../start/concepts/architecture#architecture-az) түйіндер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">200 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластердегі түйін топтарының саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластердегі [подтар](../../../../kubernetes/k8s/reference/pods#k8s-pods) саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50000 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Түйіндегі подтар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">110 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластердегі сервистер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластердегі аттар кеңістіктерінің саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластердегі нысандар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100000 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[etcd](https://etcd.io/) дерекқорының көлемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">6 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бір түрдегі ресурстардың көлемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">800 МБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Қатаң емес шектерден менеджермен келіспей-ақ асуға болады. Бұл және басқа параметрлер бойынша ұсынымдар [Kubernetes ресми құжаттамасында](https://kubernetes.io/docs/setup/best-practices/cluster-large/) келтірілген. Топтағы түйіндер санының шегі Kubernetes талаптарымен байланысты емес, бұл шектеуді VK Cloud деңгейінде енгізеді.

<!--Сети-->




<!--Cloud Backup-->


<!--S3-->


## Желілер {params[number=1.9;position=prefix;anchor=quotasandlimits-nets]}

Осы бөлімдегі шектер пайдалану талаптарына байланысты, олар желілердің тұрақты жұмысын қамтамасыз ету үшін қолданылады. Сәйкес шектерден асатын квоталарды менеджер арқылы сұрау ұсынылмайды.



<!-- Контейнеры Kubernetes -->


<!--Сети-->


Осы бөлімдегі шектер пайдалану талаптарына байланысты, олар желілердің тұрақты жұмысын қамтамасыз ету үшін қолданылады. Сәйкес шектерден асатын квоталарды менеджер арқылы сұрау ұсынылмайды.

### Желілер, қосалқы желілер және IP-мекенжайлар {params[number=1.9.1;position=prefix;anchor=quotasandlimits-nets-subnets-ips]}

<tabs>
<tablist>
<tab>Sprut</tab>
<tab>Neutron</tab>
</tablist>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 18.1818%;">
<col style="width: 18.1818%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.091%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы желілер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut желілері**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `network`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы қосалқы желілер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut қосалқы желілері**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `subnet`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Floating IP-мекенжайлар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut IP-мекенжайлары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `floatingip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Anycast IP-мекенжайлар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `anycastip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 18.1818%;">
<col style="width: 18.1818%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.091%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы желілер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron желілері**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `network`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы қосалқы желілер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron қосалқы желілері**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `subnet`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Floating IP-мекенжайлар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron IP-мекенжайлары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `floatingip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>

Жобадағы қосалқы желілердің жалпы саны бойынша квота арттырылған болса да, бір желіде 20-дан астам қосалқы желі жасау ұсынылмайды.


### Теңгергіштер {params[number=1.9.2;position=prefix;anchor=quotasandlimits-nets-balancers]}

<tabs>
<tablist>
<tab>Octavia</tab>
</tablist>
<tabpanel>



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
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жүктеме теңгергіштерінің саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Octavia теңгергіштері**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `load_balancers`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Бір теңгергішке арналған теңгерімдеу ережелерінің саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ЖК арқылы — 10 дана, CLI арқылы — 30 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>

Бір теңгергішке арналған теңгерімдеу ережелерінің санының шегінен (10 дана) менеджермен келіспей-ақ асуға болады. Ол үшін ережелерді OpenStack CLI көмегімен жасаңыз. Тұрақты жұмыс үшін бір теңгергішке 30-дан астам ереже пайдалану ұсынылмайды.

Жеке кабинетте көрсетілетін **Neutron теңгергіштері** квотасы пайдаланылмайды.


### Басқа параметрлер {params[number=1.9.3;position=prefix;anchor=quotasandlimits-nets-other]}

<tabs>
<tablist>
<tab>Sprut</tab>
<tab>Neutron</tab>
</tablist>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 18.1818%;">
<col style="width: 18.1818%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.091%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock"> Маршрутизаторлар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut маршрутизаторлары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жетілдірілген маршрутизаторлар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut маршрутизаторлары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `dc_router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 3 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы қауіпсіздік топтарының саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut қауіпсіздік топтары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы қауіпсіздік ережелерінің саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut қауіпсіздік ережелері**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group_rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 120 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы порттар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut порттары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 30 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 75 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы сыртқы желідегі мекенжайлары бар порттар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut сыртқы желідегі порттары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `external_port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 12 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 18.1818%;">
<col style="width: 18.1818%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.091%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock"> Маршрутизаторлар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron маршрутизаторлары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жетілдірілген маршрутизаторлар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron маршрутизаторлары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `dc_router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 3 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы қауіпсіздік топтарының саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron қауіпсіздік топтары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы қауіпсіздік ережелерінің саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron қауіпсіздік ережелері**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group_rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 120 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы порттар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron порттары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 30 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 75 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы Neutron сыртқы желідегі мекенжайлары бар порттар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron сыртқы желідегі порттары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `external_port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 6 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>

<!--Cloud Backup-->


<!--S3-->


## Cloud Backup {params[number=1.10;position=prefix;anchor=quotasandlimits-backup]}



<!-- Контейнеры Kubernetes -->


<!--Сети-->




<!--Cloud Backup-->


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
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> CLI-дегі квота</th>
<th class="tableblock halign-left valign-top"> Базалық деңгей</th>
<th class="tableblock halign-left valign-top"> Жоғарылатылған деңгей</th>
<th class="tableblock halign-left valign-top"> Шек</th>
<th class="tableblock halign-left valign-top"> Қатаң</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Резервтік көшірмелер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Снимоктар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Бір резервтік көшірменің өлшемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 320 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Образдардың жалпы көлемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Резервтік көшірме өлшемінің шегі (320 ТБ) резервтік көшірмелерді сақтау үшін пайдаланылатын VK Object Storage сервисіндегі файл өлшемінің шегімен байланысты. Бұл шекті менеджерге электрондық пошта арқылы [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru) хабарласып арттыруға болады.

<!--S3-->

## VK Object Storage {params[number=1.11;position=prefix;anchor=quotasandlimits-s3]}



<!-- Контейнеры Kubernetes -->


<!--Сети-->




<!--Cloud Backup-->


<!--S3-->


VK Object Storage сервисі үшін квоталар қарастырылмаған. Бұл сервистерді пайдалану тек техникалық шектермен шектеледі.


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 10%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Лимит</th>
<th class="tableblock halign-left valign-top">Түсіндірме</th>
<th class="tableblock halign-left valign-top">Қатаң</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Аккаунттар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттегі объектілер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бір файлдың өлшемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">қалыпты файл үшін 32 ГБ, құрамдас жүктеу үшін 320 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бір бакеттің өлшемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Рейт-лимит: қалыпты сұраулар</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1000 сұрау/с</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">шектелмеген, барлық жобалар арасындағы ең жоғары белгілі мән: 9000 сұрау/с</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Рейт-лимит: листинг сұраулары</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">250 сұрау/с</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">шектелмеген, барлық жобалар арасындағы ең жоғары белгілі мән: 500 сұрау/с</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">lifecycle ережелерінің саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Рейт-лимиттерді менеджерге электрондық пошта арқылы [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru) хабарласып арттыруға болады.
