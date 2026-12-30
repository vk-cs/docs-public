# Қызмет туралы {params[number=1;position=prefix;anchor=s3-cyber-backup-about]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

S3 шлюзі [Кибер Бэкап Облачный](../../../../applications-and-services/marketplace/initial-configuration/cyber-backup-quick-start) сервисіне резервтік көшірмелерді сақтау үшін жария бұлттық [VK Object Storage](../../../../storage/s3) сервисін пайдалануға мүмкіндік береді. Бұл резервтік көшірмелерге интернет арқылы қол жеткізу мүмкіндігін қамтамасыз етеді.

VK Cloud инфрақұрылымында «Кибер Бэкап Облачный» үшін S3 шлюзін қосқанда резервтік көшірмелерді сақтауға арналған кластер құрылады, ол келесі элементтерден тұрады:

- Виртуалды машиналар. Шлюзді баптау және қосу кезінде ВМ-де кемінде бір сервер өрістетіледі. Істен шығуға төзімділікке қол жеткізу үшін бірнеше ВМ-ден тұратын кластер құрылады.
- Виртуалды дискілер.
- Резервтік көшірмелерді сақтауға арналған VK Object Storage бакеті.
- ВМ арасында жүктемені таратуға арналған сыртқы IP-мекенжайы бар желілік жүктеме теңгергіші (істен шығуға төзімді конфигурация үшін).

Қызмет архитектурасы:

<img src="./assets/cyber-s3.png" alt="Қызмет архитектурасы" class="pp-img--align-left pp-img-noBorder" />

Жария бұлтқа жүктеуге арналған деректер алдымен жергілікті түрде сақталады, содан кейін ғана тағайындалған орынға жіберіледі.

<err>


Аралық көшірмелерді сақтау үшін тұрақты жергілікті сақтау орнын пайдаланыңыз. Уақытша дискілерді пайдалану деректердің жоғалуына әкелуі мүмкін.

</err>

Жергілікті сақтау кластерінде жеткілікті логикалық кеңістік болуы керек. Мысалы, күнделікті резервтік көшіру кезінде орын бір күнге ғана емес, кемінде бір жарым күнге жететін резервтік көшірмелерге жеткілікті болуы керек.

Резервтік көшірмелер сирек қатынайтын, бірақ сұратылған кезде бірден қолжетімді болуы тиіс, арнайы қатынау сызбасы бар суық деректер болып табылады. [VK Object Storage](../../../../storage/s3) жүйесінде резервтік көшірмелерді сақтау үшін Hotbox және Icebox сақтау класы бар бакеттер қолданылады.

Кестеде сақтау кластерін құруға арналған ВМ ең төменгі конфигурациялары көрсетілген.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Ресурстар</th>
<th class="tableblock halign-left valign-top">Бір сервер</th>
<th class="tableblock halign-left valign-top">Үш сервер (істен шығуға төзімді конфигурация)</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">vCPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">12</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">RAM (ГБ)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">8</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">SSD (ГБ)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">120</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">360</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ түрі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Standart-4-8</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Standart-4-8</p></td>
</tr>
</tbody>
</table>

Шлюзді баптауға арналған серверлер саны резервтік көшірмелерді бұлтқа беру кезіндегі өнімділікке тікелей әсер етеді. Деректер көлемі мен инфрақұрылымы үлкен ірі жобалар үшін істен шығуға төзімді кластер құру ұсынылады.

«Кибер Бэкап Облачный» үшін S3 шлюзін қосу және баптау үшін [практикалық нұсқаулықты](../../how-to-guides/s3-gateway#s3-cyber-backup-s3-gateway) пайдаланыңыз: онда басқару сервері рөлін атқаратын үш түйіннен тұратын істен шығуға төзімді конфигурациядағы сақтау кластері құрылады. Сондай-ақ сіз басқару үшін де, сақтау үшін де пайдаланылатын бір түйінді кластер құра аласыз. Бұл жағдайда бағыныңқы түйіндерді құруға және жоғары қолжетімділікті баптауға қатысты нұсқаулық қадамдарын өткізіп жіберіңіз.

Шлюзді баптау мүмкін болмаса, [техникалық қолдауға](/kz/contacts) хабарласыңыз. Өтінішіңізде резервтік көшірмесі орындалуы тиіс инфрақұрылым (ВМ) мен деректер (ГБ) көлемі туралы ақпарат беріңіз. Шлюзді өрістетуге өтінім бір жұмыс аптасының ішінде қаралады.

Шлюзді өрістетпес бұрын жобада [квоталардың](../../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) жеткілікті екеніне көз жеткізіңіз.

Шлюзді өрістету барысында сіздің VK Cloud жобаңызда қажетті бұлттық ресурстар құрылады, сондай-ақ есептік жазбалар мен тенанттар бапталады.

Өрістетуден кейін басқару үшін Кибер Бэкап Облачный сервисінің панелі пайдаланылады.
