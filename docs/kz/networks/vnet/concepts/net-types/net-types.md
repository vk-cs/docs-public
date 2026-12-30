# Желі түрлері {params[number=1;position=prefix;anchor=vnet-net-types]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Cloud Networks сервисі желілердің бірнеше түрімен жұмыс істеуге мүмкіндік береді.

## Стандартты желі {params[number=1.1;position=prefix;anchor=vnet-net-types-standard-net]}

_Стандартты желі_ жеке IP-адрестері бар ішкі желілерге қол жеткізуді ұсынады және бір жоба шеңберінде болады.
[Басқаруға](../../instructions) стандартты желіні, оның ішкі желілері мен порттарын жеке кабинет, OpenStack CLI немесе Terraform арқылы болады.

## Ортақ желі {params[number=1.2;position=prefix;anchor=vnet-net-types-shared-net]}

_Ортақ желі_ (shared network) да жеке IP-адрестері бар ішкі желілерге қол жеткізуді ұсынады, бірақ бірнеше жоба шеңберінде болады.

Ортақ желіні жасау үшін алдымен бір жобада стандартты желі жасау, содан кейін оны басқа жобалармен бөлісу керек. Желіні бөлісу мүмкіндігі тек жоба иесінің [рөлі](../../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions) бар пайдаланушыда ғана бар (бұдан әрі — _желі иесі_).

Желі иесі бір [SDN](../../../../networks/vnet/concepts/sdn#vnet-sdn) шегінде желіні басқа жобалармен бөлісе алады:

- өзі де иесі болып табылатын жобалармен [бірегей идентификатор (PID)](../../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view) бойынша.
- кез келген басқа жобалармен OpenStack-тағы жоба ID-і бойынша ([Project ID](../../../../tools-for-using-services/api/rest-api/endpoints#rest-api-endpoints-get-project-id)).

Желімен бөліскен жобаның пайдаланушысы (бұдан әрі — _желі пайдаланушысы_) хабарлама алады және ортақ желіге шақыруды қабылдай немесе қабылдамай тастай алады. Пайдаланушының шешімі бүкіл жобаға таралады: егер бір пайдаланушы желіге кіру ұсынысын қабылдамаса, желі бүкіл жоба үшін қолжетімсіз болады.

Желі пайдаланушылары ондағы ішкі желілерді басқара алмайды, бірақ өз жобасында ресурстар жасай алады, сервистерді қоса алады және порттарды басқара алады. Кейбір ресурстарды, мысалы, жүктеме теңгергіштерін немесе жетілдірілген маршрутизаторларды қосқанда, желі иесінің жобасына тиесілі және желі пайдаланушыларына көрінбейтін сервистік порттар жасалады. Ортақ желі иесі мұндай порттарды басқара алмайды, олар тек сервис қосылғанда немесе ажыратылғанда ғана қосылады не ажыратылады. Байланыстырылған жобаның жүктеме теңгергіші алып тұрған портты жою үшін байланысты жобадағы жүктеме теңгергішін жою керек.

Жобаны желіден тек желі иесі ғана ажырата алады. Ажыратар алдында желі пайдаланушысы ортақ желіде орналастырылған жобаның барлық ВМ-ін және [PaaS-сервистерін](../../../../start/concepts/architecture#architecture) жоюы керек. Сондай-ақ ортақ желіге қосылған жобаның барлық файлдық қоймаларын, жүктеме теңгергіштерін және жетілдірілген маршрутизаторларын жою ұсынылады. Әйтпесе желі ажыратылған кезде олардың және желінің арасындағы желілік байланыс сақталады.

Ортақ желіні тек желі иесі ғана жоя алады. Жоймас бұрын барлық порттарды, соның ішінде тек желі иесі көретін сервистік порттарды ажырату керек. Сервистік порттарды ажырату үшін желі пайдаланушылары өз жобаларындағы оларға қосылған сервистерді жоюы керек.

Ортақ желілерге қол жеткізу матрицасы:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Әрекет</th>
<th class="tableblock halign-left valign-top">Желі иесі</th>
<th class="tableblock halign-left valign-top">Желі пайдаланушысы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Желіні қарау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Желіні өңдеу</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімсіз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Басқа жобаларға желіге қол жеткізуді ұсыну</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімсіз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жобаны желіден ажырату</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімді. Егер жобада қосылған ВМ порттары немесе [PaaS-сервистері](../../../../start/concepts/architecture#architecture) болса, қате туралы хабарлама пайда болады. Барлық бос емес порттарды жойыңыз.

Егер жобада файлдық қоймалар, жүктеме теңгергіштері немесе жетілдірілген маршрутизаторлар болса, ажырату орындалады. Бұл ретте сервистер желіге қосулы күйде қалады, яғни жобалар арасындағы желілік байланыс сақталады. Ажыратылатын желіден барлық файлдық қоймаларды, жүктеме теңгергіштерін және жетілдірілген маршрутизаторларды жою ұсынылады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімсіз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Желіні жою</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімді. Егер желіде бос емес порттар болса (желі иесінің де, желі пайдаланушысының да), қате туралы хабарлама пайда болады. Барлық бос емес порттарды, соның ішінде сервистік порттарды жою қажет</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімсіз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ішкі желілерді қарау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ішкі желілерді жасау, өңдеу, жою</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімсіз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Порттарды қарау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімді. Барлық жобаларға бағытталған барлық порттар көрінеді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімді. Жобаның барлық порттары көрінеді. Файлдық қоймалар, жүктеме теңгергіштері және жетілдірілген маршрутизаторлар үшін жасалатын сервистік порттар көрінбейді, өйткені олар желі иесінің жобасына тиесілі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Порттарды жасау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Порттарды өңдеу</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімсіз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Порттарды жою</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тек өз жобасындағы порттарды жою қолжетімді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тек өз жобасындағы порттарды жою қолжетімді</p></td>
</tr>
</tbody>
</table>

## Сыртқы желі {params[number=1.3;position=prefix;anchor=vnet-net-types-external-net]}

_Сыртқы желі_ (`ext-net`, `internet`) жария IP-адрестері бар ішкі желілерге қол жеткізуді ұсынады. Мұндай желі барлық жобаларда болады және интернеттен сервистерге қол жеткізуді қамтамасыз ету үшін пайдаланылады. Толығырақ [Желілік адрестеу және интернетке қол жеткізу](../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet) бөлімінде.


<info>


Сыртқы желілерде тек `/32` префиксі бар IP-адрестер ғана бөлінеді.

</info>

Мұндай желінің ішкі желілерін өзгертуге немесе жоюға болмайды. Жеке кабинеттен, OpenStack CLI немесе Terraform-нан келесі операциялар қолжетімді:

- бұл желіні виртуалды машинаға тағайындау;
- бұл желіні маршрутизатор үшін сыртқы желі ретінде тағайындау.

## Сервистік желі {params[number=1.4;position=prefix;anchor=vnet-net-types-service-net]}

_Сервистік желі_ ВМ мен VK Cloud ішкі ресурстары арасындағы желілік байланысты қамтамасыз етеді. Мысалы, сервистік желіні пайдаланып, интернетке қолжетімсіз ВМ-нен [VK Object Storage бакеттеріне қосылуға](../../../../networks/vnet/how-to-guides/s3-service-net#vnet-s3-service-net) болады.

Сервистік желі ВМ-ге интернетке немесе басқа ВМ-ге қол жеткізуді қамтамасыз етпейді.

Сервистік желіні өз жобаңызға қосу үшін [техникалық қолдау қызметіне](/kz/contacts) хабарласыңыз.