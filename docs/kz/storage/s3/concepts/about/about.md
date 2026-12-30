# Кіріспе {params[number=1;position=prefix;anchor=s3-concepts-about]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage — бұл S3 протоколына негізделген [объектілік деректер қоймасы](../../../../computing/iaas/concepts/data-storage/storage-types#iaas-concepts-storage-types). Ол сирек қолданылатын үлкен көлемдегі деректерді сақтауға жарамды. VK Object Storage қызметімен VK Cloud жеке кабинетінде, AWS CLI командалық жол интерфейсі арқылы және бірқатар [басқа құралдар](#s3-concepts-about-tools) көмегімен жұмыс істеуге болады.

VK Object Storage мыналармен ерекшеленеді:

- VK Cloud қызметіндегі басқа [қойма түрлері](../../../../computing/iaas/concepts/data-storage/storage-types#iaas-concepts-storage-types)мен салыстырғанда деректерді сақтаудың төмен құны;
- жоғары масштабталушылық және қолжетімділік;
- қосымшалармен оңай интеграциялау.

VK Object Storage қызметінде деректер тәуелсіз [объектілер](#s3-concepts-about-object) және олардың [метадеректері](#s3-concepts-about-metadata) түрінде [бакеттерде](#s3-concepts-about-bucket) сақталады.

## Бакет {params[number=1.1;position=prefix;anchor=s3-concepts-about-bucket]}

*Бакет* — бұл [объектілерді](#s3-concepts-about-object) сақтауға арналған контейнер. Бакетке кез келген сандағы объектілерді жүктеуге болады. Бакеттегі объектілердің жалпы көлемі де шектелмеген. Бакетті құрған пайдаланушы бакетке және ондағы объектілерге толық қолжетімділік алады және осы құқықтарды басқалармен бөлісе алады.

Әр бакеттің оның ішіндегі объектілерге қолжетімділік үшін қолданылатын аты бар. Атау белгілі бір [талаптарға](#s3-concepts-about-bucket-naming) сай болуы керек. Бакет құрылғаннан кейін оның атын өзгертуге болмайды.

Жобада [бірнеше бакет құруға](../../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-s3) болады, бірақ бір бакетті екіншісіне енгізуге болмайды. Әр бакеттің ішінде каталогтар иерархиясын құруға болады. Ол үшін объектілердің атауларына VK Object Storage каталог атаулары ретінде түсіндіретін [префикстер](#s3-concepts-about-object-key) қосу қажет.

Бакетті статикалық сайттарды хостингтеу үшін, оған өз доменін [байланыстырып](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-domain), сонымен қатар [CDN қызметінде дереккөз ретінде](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-cdn) қолдануға болады.

VK Object Storage қызметінде мыналар қолданылады:

- бакеттегі объектілерді белгіленген ережелер бойынша [автоматты жою](../../concepts/lifecycle#s3-concepts-lifecycle);
- бакеттегі оқиғалар туралы [хабарландыруларды баптау](../../concepts/features#s3-concepts-features-webhooks);
- бакет мазмұны мен жергілікті каталогты [синхрондау](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-sync);
- [CORS](../../instructions/access-management/cors#s3-instructions-cors) технологиясы бойынша бакеттегі ресурстарға кросс-домендік сұранымдар.

### Бакеттерді атау ережелері {params[number=1.1.1;position=prefix;anchor=s3-concepts-about-bucket-naming]}

Бакеттің атауы:

- VK Object Storage қызметінің барлық ауқымында бірегей болуы керек.
- 3-тен 63 символға дейін болуы керек.
- әріп немесе цифрмен басталып, аяқталуы керек.
- тек кіші латын әріптерінен, цифрлардан және мына таңбалардан тұруы керек: `.`, `-`.

  Жақсы үйлесімділік үшін бакет атауларында нүктелерді (`.`) қолданбау ұсынылады. Егер бакет атауына нүктелер енгізілсе, өз куәлігіңізді өзіңіз тексерменізе, HTTPS арқылы виртуалды хост стиліндегі адрестеуді қолдана алмайсыз. Бұл бакеттерді виртуалды хостингтеу үшін қолданылатын қауіпсіздік куәліктері атауларында нүктесі бар бакеттер үшін жұмыс істемейтіндіктен болады.

  Бұл шектеу статикалық веб-сайттарды хостингтеу үшін қолданылатын бакеттерге әсер етпейді, өйткені статикалық веб-сайттарды хостингтеу тек HTTP арқылы қолжетімді.

Бакеттің атауы мыналарға болмауы керек:

- VK Object Storage қызметінің басқа бакеттерінің атауларымен сәйкес келмеуі керек.
- `xn--` префиксінен басталмауы керек.
- `-` және `.` таңбаларынан басталмай немесе аяқталмауы керек.
- қатар тұрған екі нүкте `..`, дефис және нүкте `-.`, нүкте және дефис `.-` тіркестерін қамтымауы керек.

  Мысалдар: `my..bucket`, `my-.bucket`, `my.-bucket`.

- IP-мекенжайының форматында немесе соған ұқсас форматта болмауы керек, мысалы `192.168.5.4`.

Бакеттің атауы ондағы объектілердің URL-мекенжайларында көрсетіледі, сондықтан атауда құпия ақпаратты қолданбаңыз. Ол объектіге жалпыға қолжетімділік берсеңіз, объектіге сілтемеде көрсетіледі.

<details>
<summary>Ұсынылатын ережелерге сай келетін бакет атауларының мысалдары</summary>


- `docexamplebucket1`
- `log-delivery-march-2020`
- `my-hosted-content`
</details>

<details>
<summary>Рұқсат етілмейтін бакет атауларының мысалдары</summary>


- `doc_example_bucket` (астын сызу таңбаларын қамтиды)
- `DocExampleBucket` (бас әріптерді қамтиды)
- `doc-example-bucket-` (дефиспен аяқталады)
</details>

## Объект {params[number=1.2;position=prefix;anchor=s3-concepts-about-object]}

*Объект* — бұл қоймаға жүктелген файл және оның [метадеректері](#s3-concepts-about-metadata). Файл кез келген форматта болуы мүмкін, мысалы: медиафайл, резервтік көшірме, BigData деректер массиві.

VK Object Storage қызметіндегі объектілер [бакеттерде](#s3-concepts-about-bucket) сақталады. Файл өлшеміне байланысты объектіні бакетке [стандартты немесе құрама жүктеу](../../concepts/features#s3-concepts-features-object-uploading) қолданылады.

Объект жүктелген кезде оған мыналар тағайындалады:

- [объект кілті](#s3-concepts-about-object-key) — объектіге қолжетімділік жүзеге асырылатын арнайы идентификатор;
- объект қасиеттерін сипаттайтын [метадеректер](#s3-concepts-about-metadata);
- [қолжетімділік деңгейі](../../instructions/objects/manage-object#s3-instructions-manage-object-access);
- [сақтау класы](#s3-concepts-about-storage-class).

Объектілерді жүктеу, жүктеп алу, көшіру және жою операцияларымен қатар VK Object Storage қызметінде мыналар қолданылады:

- объект үшін [қолжетімділік деңгейін өзгерту](../../instructions/objects/manage-object#s3-instructions-manage-object-access);
- объектіге [қол қойылған сілтеме](../../instructions/access-management/signed-url#s3-instructions-signed-url) арқылы қолжетімділікті беру;
- объектіні жоюдан немесе қайта жазудан уақытша және тұрақты [блоктау](../../concepts/objects-lock#s3-concepts-object-lock).

## Объект кілті {params[number=1.3;position=prefix;anchor=s3-concepts-about-object-key]}

*Объект кілті* — бұл объект атауының және оның префикстерінің тіркесімі. Префикстер бір-бірінен және объект атауынан `/` бөлгішімен бөлінеді. Префикстер міндетті емес, бірақ объектілерді ыңғайлырақ идентификациялау үшін оларды сақтау құрылымын ұйымдастыруға мүмкіндік береді.

VK Object Storage деректер моделі — жазық құрылым: сіз объектілер сақталатын бакет құрасыз. Құрама бакеттер иерархиясы жоқ. Дегенмен, егер объект кілтінде атауға арналған префикстер көрсетілсе, VK Object Storage оларды бакеттегі каталог атаулары ретінде қолданады. Мысалы, `photos/myphoto1.jpg` кілті бар объект үшін префикс `photos/` болады. Егер `photos/myphoto2.jpg` кілті бар жаңа объект жүктелсе, олар ортақ `photos/` префиксімен біріктіріледі. Пайдаланушыға ыңғайлы болу үшін [файл менеджерлерінде](../../connect/s3-file-managers#s3-connect-file-managers) және VK Cloud жеке кабинетінде `photos/myphoto1.jpg` және `photos/myphoto2.jpg` объектілері `photos/` каталогіндегі `myphoto1.jpg` және `myphoto2.jpg` файлдары ретінде көрсетіледі.

Объект атауын және префикстерін таңдағанда төмендегі ережелерді ұстану ұсынылады.

### Объект кілтін құру бойынша ұсыныстар {params[number=1.3.1;position=prefix;anchor=s3-concepts-about-object-key-rules]}

Объект кілті Юникод таңбаларынан тұрады. UTF-8 кодтауындағы кілт ұзындығы — 1024 байттан аспайды.

Объект кілтінде кез келген Юникод таңбасын қолдануға болады. Алайда кейбір таңбалар бірқатар қосымшалар мен веб-протоколдарда проблемалар тудыруы мүмкін. Проблемалардан сақ болу үшін мына ұсыныстарды орындаңыз:  

- Объект кілтінде тек латын әріптерін, цифрларды және `/`, `!`, `-`, `_`, `.`, `*`, `'`, `(`, `)` арнайы таңбаларын қолдану ұсынылады. `/` таңбасы префикстер мен объект атауын бір-бірінен бөледі.
- Объект кілті мыналарға болмауы керек:

  - қиғаш сызықпен `/` аяқталмауы керек;
  - қатар тұрған екі нүктені қамтымауы керек: `..`;
  - тек бір нүктеден тұрмауы керек: `.`;
  - тек бос орыннан тұрмауы немесе басында/соңында бос орындар қамтымауы керек.

- Объект кілтінде төмендегі таңбаларды қолдану ұсынылмайды. Олардың кейбірі URL-мекенжайларда қолданылғанда кодтауды қажет етеді, ал кейбірі баспайтын таңбалар болып табылады және браузеріңізде өңделмеуі мүмкін. Мұндай таңбалары бар объектіге дұрыс адрестеуді қамтамасыз ету үшін кодта объект кілтінің қосымша өңделуі қажет.

  Жағымсыз таңбалар:

  - `$`, `&`, `@`, `=`, `;`, `:`, `+`, `\`, `%`, `,`, `?`, `#` арнайы таңбалары;
  - `00h`–`1Fh` ASCII кодтары бар таңбалар (ондық кодтары `0`–`31`);
  - `7Fh` ASCII коды бар `DEL` таңбасы (ондық коды `127`);
  - бос орын, өйткені кейбір жағдайларда маңызды бос орындар тізбектері, әсіресе бірнеше бос орын болғанда, жоғалуы мүмкін;
  - барлық көрінбейтін Юникод таңбалары.

<details>
<summary>Ұсыныстарға сай келетін объект кілттерінің мысалдары</summary>


- `Development/Projects.xls`
- `Finance/statement1.pdf`
- `Finance/taxdocument.pdf`
- `s3-dg.pdf`

`Development/` және `Finance/` префикстері негізінде VK Object Storage бакетте каталогтар құрады. `Development` каталогін ашсаңыз, онда `Projects.xlsx` объектісін көресіз, `Finance` каталогінен `statement1.pdf` және `taxdocument.pdf` объектілерін табасыз. `s3-dg.pdf` атауының префиксі жоқ, сондықтан бұл объект бакеттің түбір деңгейінде орналасады.
</details>

## Объект метадеректері {params[number=1.4;position=prefix;anchor=s3-concepts-about-metadata]}

Әр VK Object Storage объектісінде *метадеректер* бар. Бұл объект қасиеттерін сипаттайтын кілт/мән жұптары. Қызмет тағайындайтын метадеректер (мысалы, сақтау класы немесе жасалған күні) және пайдаланушылық метадеректер болып бөлінеді. Кейбір қызмет метадеректері, атап айтқанда объектінің сақтау класы, пайдаланушыға басқару үшін қолжетімді.

Объект метадеректерін оны жүктеген кезде орнатуға болады. Жүктегеннен кейін объектінің метадеректерін тікелей өзгертуге болмайды. Мұны жасаудың жалғыз жолы — объектіні [көшіру](../../instructions/objects/manage-object#s3-instructions-manage-object-copy). Көшіру кезінде объект кілтін бір мезгілде дереккөз де, мақсат та ретінде көрсету және көшірмеге жаңа метадеректерді орнату қажет. Осылайша сіз мыналарды өзгерте аласыз:

- пайдаланушылық метадеректер,
- пайдаланушы басқаратын жүйелік метадеректер, мысалы, сақтау класы.

Осы кезде қызмет басқаратын метадеректер алынып тасталады. Мысалы, объектінің жасалған күні алынып тасталады.

## Шектеулер {params[number=1.5;position=prefix;anchor=s3-concepts-about-limits]}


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


## Қоймамен жұмыс істеу құралдары {params[number=1.6;position=prefix;anchor=s3-concepts-about-tools]}

VK Object Storage объектілік қоймасымен жұмыс істеу үшін мына құралдар қолжетімді:

- [Жеке кабинет](https://kz.cloud.vk.kz/app/) VK Cloud.
- [Командалық жол интерфейстері](../../connect/s3-cli#s3-connect-cli): AWS CLI, s3cmd CLI.
- [Файл менеджерлері](../../connect/s3-file-managers#s3-connect-file-managers): CyberDuck, WinSCP, Диск-О:, s3fs.
- [Әзірлеуші құралдар жиынтығы](../../connect/s3-sdk#s3-connect-sdk): Java, .NET, JavaScript, Ruby, Python (Boto), PHP, Go үшін SDK, PowerShell үшін AWS-құралдары, iOS және Android үшін Mobile SDK.
- [VK Object Storage API](../../api#s3-api).

## Сақтау класстары {params[number=1.7;position=prefix;anchor=s3-concepts-about-storage-class]}

Сақтау класстары деректердің және [сақтау құнының](https://cloud.vk.ru/pricelist) арналуымен ерекшеленеді және бакеттер, объектілер және құрама жүктеулер үшін қолжетімді. VK Object Storage қызметінде бірнеше сақтау класы қолданылады:

- `Hotbox` — жоғары жүктемелі сайттар, қосымшалар, медиасервистер, онлайн-БАҚ, көп пайдаланушылық контенті бар сайттар және мобильді қосымшалар үшін көп санды файлдарды сақтау және жылдам тарату үшін. API-де `STANDARD` атауымен белгіленеді.
- `Icebox` — сирек қолданылатын деректер үшін: резервтік көшірмелер, логтар, медиаконтент, ғылыми және статистикалық деректер, сонымен қатар жұмыс архивтері. API-де `STANDARD_IA` атауымен белгіленеді.

- `BackupBucket` (тек бакеттер үшін) — автоматты да, қолмен де жасалған [инстанстардың резервтік көшірмелері](../../../../storage/backups#cloud-backup) үшін. Осы класстағы бакеттерді өз бетінше құруға немесе жоюға болмайды. Резервтік көшірмелер жойылғаннан кейін BackupBucket бакеті бос қалуы мүмкін. Ол жобадағы резервтік көшірмелеу жоспарларымен әрі қарай жұмыс істеу үшін объектілік қоймаға қажет. API-де `BACKUP` атауымен белгіленеді.


## Қоймаға қосылу шифрлауы {params[number=1.8;position=prefix;anchor=s3-concepts-about-connect]}

VK Object Storage қызметіне шифрлаумен (TLS 1.2 және TLS 1.3 протоколдары) да, онсыз да қосылуға болады.

TLS 1.3 шифрлары (`ssl_conf_command Ciphersuites`):

TLS 1.2 шифрлары (`ssl_ciphers`):

- `ECDHE-ECDSA-AES128-GCM-SHA256`,
- `ECDHE-ECDSA-AES256-GCM-SHA384`,
- `ECDHE-RSA-AES128-GCM-SHA256`,
- `ECDHE-RSA-AES256-GCM-SHA384`,
- `ECDHE-ECDSA-CHACHA20-POLY1305`,
- `ECDHE-RSA-CHACHA20-POLY1305`.

- `TLS_AES_128_GCM_SHA256`,
- `TLS_AES_256_GCM_SHA384`,
- `TLS_CHACHA20_POLY1305_SHA256`.