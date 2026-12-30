# Кіруге басқару (ACL) {params[number=1;position=prefix;anchor=s3-concepts-acl]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage сервисіндегі ACL (Access Control List, қолжетімділікті басқару тізімі) қойманың қандай есептік жазбаларына немесе топтарына бакетке немесе объектіге қолжетімділік берілетінін анықтайды. Әр бакетте немесе объектіде өз ACL-і бар, ол 100 элементке дейін қамтуы мүмкін. Әр элементте [құқық алушы](#s3-concepts-acl-permittees) және оған берілетін [рұқсат түрі](#s3-concepts-acl-permissions) көрсетіледі. Бакетке немесе объектіге сұрау түскен кезде VK Object Storage тиісті ACL-дерде сұрауды жіберушіде қажетті құқықтардың бар-жоғын тексереді.

VK Object Storage сервисі [стандартты ACL](#s3-concepts-acl-pre-set) жиынтығын — алдын ала дайындалған құқық алушылар тізімін және оларға тағайындалған рұқсаттарды қолдайды. Бакет жасағанда VK Object Storage әдепкі бойынша `private` стандартты ACL қолданылады. Бұл ACL бакет иесіне оған толық басқару құқығын береді және қалған пайдаланушыларға кіруге тыйым салады.

Объектінің ACL тағайындалуы мүмкін:

- Жеке кабинет арқылы бакетке жаңа объект жүктегенде сіз оған [стандартты ACL](#s3-concepts-acl-pre-set)-нің бірін таңдайсыз.
- API көмегімен жүктегенде объектінің ACL-ін сұраудың денесінде немесе тақырыптарында көрсетуге болады.

ACL көрсетілмесе, жаңа бакетке немесе объектіге максималды шектеулі кіруге бар `private` стандартты ACL тағайындалады: бакет жасағанда кіруге тек бакет иесі алады, объект қосқанда кіруге тек объект иесі алады.

Кейіннен бакет немесе объект үшін ACL өзгертуге болады. Бакеттің және оның ішіндегі объектінің ACL-і әртүрлі болуы мүмкін.

ACL параметрлері [берілуі](../../../instructions/access-management/acl#s3-instructions-acl) мына форматтағы [конфигурация](../../../api/acl#api-spec-s3-acl-request-body) арқылы берілуі мүмкін:

- XML, API арқылы сұрау жібергенде;
- JSON, AWS CLI қолданылғанда.

## Құқық алушылар {params[number=1.1;position=prefix;anchor=s3-concepts-acl-permittees]}

Бакеттерге және объектілерге кіру құқықтары келесі құқық алушылар категорияларына берілуі мүмкін:

- VK Cloud жобасы.
- Алдын ала анықталған метатоптар:

    - `AuthenticatedUsers` — кез келген VK Cloud жобасындағы VK Object Storage-нің барлық тіркелгілері.
    - `AllUsers` — кез келген анонимді пайдаланушы, соның ішінде VK Object Storage және VK Cloud пайдаланушысы емес те.

<warn>


Метатоптарды тек қажет болған жағдайда ғана қолданыңыз.

Бакетке және ондағы объектілерге анықталмаған адамдар шеңберіне кіруге рұқсат ашқанда, сіз осы ресурстармен жасалатын операцияларды, ақылы операцияларды да қоса, бақылай алмайсыз. Бакетпен жасалатын операциялардың ақысы оның иесіне тиесілі.

</warn>

## Рұқсаттар {params[number=1.2;position=prefix;anchor=s3-concepts-acl-permissions]}

Кестеде VK Object Storage ACL ішінде қолдайтын рұқсат түрлері келтірілген. Әрбір рұқсат үшін оның қандай құқықтар беретіндігі және бакетте және объектіде берілген кезде қандай операцияларды орындауға рұқсат ететіні көрсетілген.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 42.8571%;">
<col style="width: 42.8572%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">ACL рұқсаты</th>
<th class="tableblock halign-left valign-top">Бакет үшін берілген</th>
<th class="tableblock halign-left valign-top">Объект үшін берілген</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`READ`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттегі объектілер тізімін алу

HeadBucket, ListMultiparts, ListObjects, ListParts</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объект мазмұнын және оның метадеректерін оқу

GetObject, HeadObject</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`WRITE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттегі кез келген объектіні жасау, қайта жазу және жою

AbortMultipartUpload, CompleteMultipartUpload, InitiateMultipartUpload, UploadPart, PutObject, DeleteObject</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолданылмайды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`READ_ACP`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің ACL-ін оқу

GetBucketAcl</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің ACL-ін оқу

GetObjectAcl</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`WRITE_ACP`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет үшін ACL орнату

PutBucketAcl</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объект үшін ACL орнату

PutObjectAcl</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`FULL_CONTROL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакетке арналған рұқсаттар шеңберіндегі барлық құқықтар: `READ`, `WRITE`, `READ_ACP` және `WRITE_ACP`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектіге арналған рұқсаттар шеңберіндегі барлық құқықтар: `READ`, `READ_ACP` және `WRITE_ACP`</p></td>
</tr>
</tbody>
</table>


<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


Кестеде көрсетілген операциялар туралы ақпаратты [VK Object Storage API сипаттамасы бар бөлімнен](../../../api#s3-api) табуға болады.

## Стандартты ACL {params[number=1.3;position=prefix;anchor=s3-concepts-acl-pre-set]}

VK Object Storage алдын ала баптастырылған кіруге басқару тізімдерін — стандартты ACL-ді ұсынады. Бұл тізімдерді бакетке, объектіге немесе олардың ағымдағы ACL-іне кіруге арналған API-сұрауларда қолдануға болады.

Стандартты ACL сұрауда `x-amz-acl` HTTP-тақырыбы арқылы көрсетіледі. Тек бір стандартты ACL көрсетуге болады. VK Object Storage стандартты ACL бар сұрауды алғанда, ол алдын ала баптастырылған рұқсаттарды сәйкес бакеттің немесе объектінің ACL-іне қосады.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 14.2857%;">
<col style="width: 57.1429%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Стандартты ACL</th>
<th class="tableblock halign-left valign-top">Қолдану аясы</th>
<th class="tableblock halign-left valign-top">Алдын ала баптастырылған рұқсаттар</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`private`

(әдепкі)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет және объект</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Иесінде толық құқықтар бар (`FULL_CONTROL`). Қалған пайдаланушыларда кіру құқықтары жоқ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`public-read`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет және объект</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Иесінде толық құқықтар бар (`FULL_CONTROL`). `AllUsers` метатобында оқу құқығы бар (`READ`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`authenticated-read`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет және объект</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Иесінде толық құқықтар бар (`FULL_CONTROL`). `AuthenticatedUsers` метатобында оқу құқықтары бар (`READ`)

Бакет жасағанда осы стандартты ACL көрсетілсе, VK Object Storage оны елемейді</p></td>
</tr>
</tbody>
</table>