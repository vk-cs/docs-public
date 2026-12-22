# Блоктық сақтау дисктері {params[number=1;position=prefix;anchor=iaas-disk-types]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Cloud қызметіндегі диск — ВМ-ге қосылатын деректерді блоктық сақтау құрылғысы. Дискінің өлшемі мен түрі сақталатын деректердің көлеміне және оларға қолжетімділік жылдамдығына әсер етеді.

VK Cloud дискілік жүйесінде жергілікті және желілік дисктер қолданылады:

- Жергілікті диск — ВМ орналасқан СХД (деректерді сақтау жүйесі) серверінің өзінде орналасқан физикалық диск.

  VK Cloud қызметінде [Low Latency NVMe](#iaas-disk-types-list) жергілікті дисктері жоғары өнімді конфигурацияларда қолжетімді. Мұндай конфигурацияны жасау үшін [техникалық қолдау көрсету қызметіне](/kz/contacts) жүгініңіз.

- Желілік диск — желі арқылы ВМ-ге қосылатын виртуалды диск. Басқа шарттары бірдей жағдайда желілік диск желідегі кідірістер себебінен жергілікті дисктен баяу болуы мүмкін, алайда оның бірқатар артықшылықтары бар:

  - Желілік диск нақты бір ВМ-ге байланған емес. Оны бір ВМ-ден ажыратып, басқа ВМ-ге қосуға немесе жалғанама күйінде қалдыруға болады.
  - Бір ВМ-ге бірнеше желілік дискті қосуға болады.
  - Желілік дискінің өлшемін ол қосылған ВМ-нің жұмысын тоқтатпай, кез келген бағытта өзгертуге болады. Сондай-ақ дискінің түрін және оның қолжетімділік аймағын өзгертуге болады. Дискіні клондауға немесе жоюға болады. Жүктеу дискісін жүктеме дискіге, керісінше айналдыруға болады.

VK Cloud қызметіндегі барлық дисктер үшін деректерді репликациялау қамтамасыз етіледі, яғни желідегі бір немесе әртүрлі құрылғыларда дискінің бірнеше бірдей көшірмесінің болуы. Ақауға төзімділік деңгейі дискінің түріне байланысты: көшірмелер әртүрлі СХД серверлерінде немесе бір серверде орналасуы мүмкін. VK Cloud қосарланған және үш еселік репликациясы бар дисктерді ұсынады. Толығырақ — төмендегі кестеде.


<warn>


High-IOPS SSD дискілері ақауға төзімділікті қамтамасыз етпейді: екі реплика да бір ДСЖ серверінде орналасқан. Сервер істен шыққан жағдайда қалпына келтіру уақыты — 10 сағат 57 минуттан аспайды, дискінің қолжетімділігі кепілдік берілмейді. Жоғары қолжетімділікті қажет ететін жүктемелер үшін High-IOPS HA SSD немесе желілік SSD дискілерін пайдаланыңыз.

</warn>

Виртуалды машинаға бір немесе әртүрлі типтегі бірнеше дискті қосуға болады, алайда олардың кемінде біреуі жүктеу дискісі болып, оған орнатылған операциялық жүйе орналасуы тиіс.

## Блоктық сақтау дисктерінің түрлері {params[number=1.1;position=prefix;anchor=iaas-disk-types-list]}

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
<th class="tableblock halign-left valign-top">Дискінің түрі</th>
<th class="tableblock halign-left valign-top">API-дегі атауы</th>
<th class="tableblock halign-left valign-top">Қолжетімділік аймақтары</th>
<th class="tableblock halign-left valign-top">Репликация</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Желілік </br>HDD-диск</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ceph-hdd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1, GZ1, ME1, PA2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әртүрлі СХД серверлерінде 3 реплика</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Үлкен көлемдегі ақпаратты сақтауға жарамды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Желілік </br>SSD-диск</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ceph-ssd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1, GZ1, ME1, PA2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әртүрлі СХД серверлерінде 3 реплика</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Өнімділігі, ақпаратты оқу және жазу жылдамдығы HDD-дисктен жоғары</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Желілік </br>High-IOPS </br>SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">high-iops</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1, GZ1, ME1, PA2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 реплика: екеуі де бір СХД серверінде орналасқан.

СХД сервері істен шыққан жағдайда жаңа сервер дайындау және пайдаланушылардың деректері бар физикалық дисктерді жаңа серверге тасымалдау қажет болады. Күтілген қалпына келтіру уақыты — 10 сағ 57 мин-қа дейін. Бұл дискі түрі үшін қолжетімділік кепілдіктері ұсынылмайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жұмыс жылдамдығы жоғары SSD-диск</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Желілік </br>High-IOPS </br>HA SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> high-iops-ha</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> MS1, ME1, PA2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Әртүрлі ДСЖ серверлерінде 2 реплика. ДСЖ сервері істен шыққан кездегі ауысу уақыты 30 с-тан 5 мин-қа дейін.

ISCSI протоколы бойынша қолжетімділік жоғалған кездегі дискіні күту уақыты — 300 с. Осы уақыт ішінде ВМ операциялық жүйесі резервтік СХД серверіне ауысады. Дискіні жоғары жүктелетін СУБД орналастыру үшін пайдаланатын болсаңыз, дискінің істен шығуын эмуляциялаумен қосымша тестілеуден өткізіңіз</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жұмыс жылдамдығы мен деректерді сақтау сенімділігі жоғары SSD-диск</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жергілікті </br>Low Latency </br>NVMe</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ef-nvme</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1, GZ1, ME1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 реплика: екеуі де бір гипервизорда орналасқан</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ-мен бір гипервизорда орналасқан жоғары жылдамдықты NVMe-диск. Жұмыс жылдамдығы жоғары және жауап беруі жылдам</p></td>
</tr>
</tbody>
</table>

<details>
<summary>Ресурс атауларының ескірген нұсқалары туралы ақпарат</summary>


Дискілердің кейбір түрлерінің және қолжетімділік аймақтарының атаулары ескірген, алайда командалардың нәтижесінде көрсетіледі.

Ескірген және қолданыстағы атаулардың сәйкестігі:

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
<th class="tableblock halign-left valign-top">Дискінің түрі</th>
<th class="tableblock halign-left valign-top">API-дегі ескірген<br/>атауы</th>
<th class="tableblock halign-left valign-top">Қолжетімділік<br/>аймағы</th>
<th class="tableblock halign-left valign-top">Қолданыстағы<br/>атауы API-де</th>
<th class="tableblock halign-left valign-top">Қолданыстағы қолжетімділік<br/>аймағы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">Желілік HDD</p></td>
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
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">Желілік SSD</p></td>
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
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">Желілік High-IOPS SSD</p></td>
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

Қолжетімсіз дискі түрлері:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Дискінің түрі</th>
<th class="tableblock halign-left valign-top">API-дегі атауы</th>
<th class="tableblock halign-left valign-top">Қолжетімділік аймағы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Георепликациясы бар желілік HDD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ceph</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">nova</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Георепликациясы бар желілік SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ssd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">nova</p></td>
</tr>
</tbody>
</table>
</details>

{ifdef(private,private-pg,private-pdf,private-pg-pdf,private-cert)}
VK Cloud қызметінде мынадай дискі түрлері қолдау көрсетіледі:

- Желілік HDD (ceph) — қарапайым магнитті қатты диск. Үлкен көлемдегі ақпаратты сақтауға жарамды.
- Желілік High-IOPS SSD (high-iops) — сақтау құрылғысының жылдамдығына жоғары талаптар қойылатын қосымшаларға арналған диск. Диск георепликацияны қолдамайды.
- Жергілікті Low Latency NVMe (ef-nvme) — жұмыс жылдамдығы жоғары және жауап беруі жылдам NVMe-диск. ВМ-мен бір гипервизорда орналасады.
- Сыртқы диск (СХД) — деректерді сақтаудың кез келген жүйелерінің (СХД) дискілік кеңістігі.

<warn>


Қолжетімді дискі түрлерінің тізімі орнатылған VK Cloud конфигурациясына байланысты. Толық ақпарат алу үшін VK Cloud әкімшісіне жүгініңіз.

</warn>

## Жүктелетін және root-дискілер {params[number=1.2;position=prefix;anchor=iaas-root-boot-disk]}

Root-диск — ВМ іске қосылғанда операциялық жүйе жүктелетін виртуалды машинаның негізгі дискісі. Мұндай диск виртуалды машинаны жасау кезінде автоматты түрде жасалып, оған монталанады, бірақ оны [ауыстыруға](/kz/computing/iaas/instructions/vm/vm-root-replace) болады.

Жүктелетін диск — виртуалды машинаның операциялық жүйесін іске қосу және оның жұмыс істеуі үшін қажетті құрамдастар мен жүйелік файлдарды қамтитын диск.

Егер диск ВМ-ге root-диск ретінде қосылса, ол автоматты түрде жүктелетін дискке айналады.

Виртуалды машинаға бірнеше жүктелетін дискіні қосуға болады, бірақ ВМ іске қосылғанда операциялық жүйе тек root-дисктен ғана жүктеледі.
