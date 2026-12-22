# ВМ дисктерінің резервтік көшірмелерін VK Cloud сыртына тасымалдау {params[number=1;position=prefix;anchor=backup-download-features]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Cloud Backup жүйесіндегі ВМ дисктерінің резервтік көшірме файлдарын жүктеп алып, VK Cloud платформасының сыртында сақтауға болады. Бұл сіздің компанияңыздың ережелері деректерді сервистен тыс сақтауды талап етсе немесе оларды басқа платформада қалпына келтіруді жоспарласаңыз, пайдалы болуы мүмкін.

Көшірме файлдарын екі тәсілмен жүктеп алуға болады:

- [жеке кабинет арқылы](../../instructions/download-backup/download-backup-lk#backup-download-lk);
- [OpenStack CLI және API арқылы](../../instructions/download-backup/download-backup-cli-api#backup-download-cli-api).

ВМ резервтік көшірмелеудің әрбір іске қосылуы қалпына келтіру нүктесін (checkpoint) жасайды. Онда ВМ-нің әрбір дискіне бір резервтік көшірме сақталады. Егер ВМ-де бірнеше диск болса, әр дисктің өз көшірмесі және өз көшірмелер тізбегі болады, ал әр диск жеке RAW-файлға жинақталады.

<err>


Жүктеп алғаннан кейін Cloud Backup жүйесінен резервтік көшірмелерді өшірмеңіз.

Резервтік көшірмелер сақталатын VK Object Storage сервисі [деректердің қосарланған репликациясын](../../../../start/concepts/architecture#architecture-fault-tolerance) қамтамасыз етеді. Бұл инфраструктураның жұмысында сыни ақаулар орын алған жағдайда да деректердің сақтығына кепілдік береді. Жүктеп алынған файлдарды қосымша сақтық шарасы ретінде пайдаланыңыз, бірақ оларды Cloud Backup сервісінің толық алмастырушысы деп қарамаңыз.

</err>

## Резервтік көшірме ненен тұрады {params[number=1.1;position=prefix;anchor=backup-download-features-content]}

Дисктің әрбір резервтік көшірмесі — бұл `volumebackups-<ID_ПРОЕКТА>` жүйелік [бакетіндегі](../../../../storage/s3/concepts/about#s3-concepts-about-bucket) `<ID_КОПИИ>/` префиксі бар объектілер. Көшірме бес файлдан тұрады. Дискті жинақтау үшін бесеуі де қолданылады:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Файл</th>
<th class="tableblock halign-left valign-top"> Мақсаты</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `content`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Диск деректері: 16 МБ-ға дейінгі сегменттер, олардың әрқайсысы LZ4 алгоритмімен сығылған. Егер сығу өлшемін азайтпаса, сегмент өз күйінде сақталады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `object_segments`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Әрбір сығылған сегменттің `content` ішінде қай жерде орналасқанын сипаттайтын карта (`object_offset`, `object_length`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volume_segments`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Ашылған сегментті дискке қай жерге жазу керектігін сипаттайтын карта (`volume_offset`, `volume_length`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `sha_list`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Бүкіл диск үшін 64 КБ блоктардың SHA-256 бақылау сомалары. Инкременттік көшірмелер және жинақтауды тексеру үшін қолданылады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volume_metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Диск пен көшірменің қасиеттері: өлшем, ID</p></td>
</tr>
</tbody>
</table>

Резервтік көшірмелер екі түрге бөлінеді:

- Толық көшірме дисктің барлық деректерін қамтиды, жинақтау үшін оның бес файлы жеткілікті.
- Инкременттік көшірме алдыңғы көшірмеден кейін өзгерген диск бөліктерін ғана қамтиды: оның `object_segments` және `volume_segments` файлдары осы бөліктерді сипаттайды. Дискті жинақтау үшін тізбектің толығы қажет: базалық толық көшірме және одан кейінгі қажетті күнге дейінгі барлық инкременттік көшірмелер, қажетті күнді қоса. Тізбектегі кез келген көшірме болмаса, дискті жинақтау мүмкін емес.

Инкременттік көшірмелердің болуы [резервтік көшірмелеу жоспарының баптауларына](../../instructions/create-backup-plan#backup-plan-create) байланысты. [Қолмен жасалған көшірмелер](../../instructions/create-backup-copy#backup-copy-create) әрқашан толық болады.

## Көшірмелердің сақтаудағы сақтығы {params[number=1.2;position=prefix;anchor=backup-download-features-lost]}

Көшірмелер екі түрлі [деректерді өңдеу орталығында (ДӨО)](../../../../computing/iaas/concepts/avail-zone#iaas-avail-zone) сақталады, сондықтан VK Cloud сақтауындағы көшірме деректерінің жоғалуы үшін екі ДӨО-ның да бір мезгілде істен шығуы қажет. Егер бұл орын алса, қалпына келтіру көшірме жазбасының Cloud Backup жүйесінде сақталған-сақталмауына байланысты:

- Сервистегі көшірме жазбасы сақталған және сізде жүктеп алынған файлдар бар. Көшірме жазбасы және оның метадеректері өшірілгенше, техникалық қолдау мамандары файлдарды жүйелік бакетке қайтарады, содан кейін көшірме ВМ параметрлері мен желілерімен бірге штатты түрде қалпына келтіріледі. Бұл үшін [техникалық қолдауға](/kz/contacts) жүгініңіз.
- Көшірме сервисте де, сақтауда да өшірілген (мысалы, сіз оны жүктеп алғаннан кейін өзіңіз өшірген). Жүктеп алынған файлдардан ВМ-ні параметрлері мен желілерімен бірге қалпына келтіру мүмкін емес.

## Шектеулер {params[number=1.3;position=prefix;anchor=backup-download-features-limits]}

- Резервтік көшірмеден дискті жинақтау және бұлттың сыртында орналастыру — сіздің өзіңіз VK Cloud сыртында орындайтын қолмен жасалатын процедура.
- ВМ параметрлері (мысалы, конфигурация шаблоны, желілер, кілттер) көшірме файлдарында сақталмайды. VK Cloud сыртында орналастыру кезінде оларды қайта сипаттаңыз.
- Жүктеп алынған файлдарды сақтауға кері жүктеу сервисте көшірме жазбасын жасамайды: ол жеке кабинетте пайда болмайды және мұндай көшірмеден ВМ-ді қалпына келтіру мүмкін болмайды.