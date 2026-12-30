# Объекттерді блоктау (object lock) {params[number=1;position=prefix;anchor=s3-concepts-object-lock]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage объекттерді олардың жойылуын немесе қайта жазылуын блоктау арқылы (object lock) қорғауға мүмкіндік береді. VK Object Storage қызметіндегі объекттерді блоктау мыналарды қамтамасыз етуге арналған:

- Киберқауіптерге төзімділік. Өзгермейтін резервтік көшірмелер объекттердің бұзылмаған күйін қалпына келтіруге мүмкіндік береді.
- Деректердің тұтастығы және қателерден қорғау. Объекттердің өзгермейтіндігі маңызды ақпаратты адам факторынан немесе бағдарламалық ақаулардан туындайтын кездейсоқ немесе әдейі жою мен бұзудан қорғайды.
- Нормативтік талаптарды сақтау. Аудит пен заңды маңыздылықты қамтамасыз ету үшін заң деректер белгіленген уақыт ішінде өзгеріссіз сақталуын талап етуі мүмкін.

VK Object Storage қызметінде блоктаудың екі түрі қолданылады: 

- [уақытша](#s3-concepts-object-lock-retention-period) (retention period);
- [мерзімсіз](#s3-concepts-object-lock-legal-hold) (legal hold).

Бұл түрлерді жеке де, бір объект үшін бірге де қолдануға болады, бұл қорғаудың икемді сценарийлерін қамтамасыз етеді.

Объекттерді блоктауды тек [версиялау](../versioning#s3-concepts-versioning) қосылған бакетте қосуға болады. Блоктау қосулы кезінде бакеттегі версиялауды тоқтатуға болмайды.

## Уақытша блоктау {params[number=1.1;position=prefix;anchor=s3-concepts-object-lock-retention-period]}

Уақытша блоктау белгіленген уақыт ішінде әрекет етеді. Уақытша блоктаудың екі режимі қолданылады: басқарылатын режим (`GOVERNANCE`) және қатаң режим (`COMPLIANCE`).

Екі режимде де:

- Объект белгіленген мерзім бітпей жойылмайды.
- Блоктау мерзімін қысқартуға болмайды, тек ұзартуға болады.

### Уақытша блоктаудың басқарылатын режимі {params[number=1.1.1;position=prefix;anchor=s3-concepts-object-lock-governance]}

Басқарылатын режим (`GOVERNANCE`) деректерді қорғаудың ішкі саясаттарын жүзеге асыру үшін жарамды. Ол әзірлеушілердің немесе автоматтандырылған скрипттердің маңызды файлдарды кездейсоқ жоюына жол бермейді, бірақ әкімшілерге деректерді басқару бойынша қажетті операцияларды орындау мүмкіндігін қалдырады.

`GOVERNANCE` режимінде [жазу құқықтары](../access/s3-acl#s3-concepts-acl-permissions) (`WRITE`) бар пайдаланушы бұғаттауды айналып өте алады:

- объектті белгіленген мерзім бітпей жою;
- блоктау мерзімін қысқарту;
- режимді `COMPLIANCE` режиміне өзгерту.

### Уақытша блоктаудың қатаң режимі {params[number=1.1.2;position=prefix;anchor=s3-concepts-object-lock-compliance]}

Қатаң блоктау режимі (`COMPLIANCE`) қорғаныстың ең жоғары деңгейін қамтамасыз етеді. Бұл режимде блокталған объектті сақтау мерзімі бітпей ешбір пайдаланушы, жобаның әкімшісі де, қайта жаза алмайды немесе жоя алмайды.

Қатаң режим деректердің өзгермейтіндігі техникалық және процедуралық деңгейде кепілдендірілуі тиіс қатаң нормативтік немесе заңнамалық талаптарды (мысалы, 152-ФЗ) орындау үшін жарамды.

## Мерзімсіз блоктау {params[number=1.2;position=prefix;anchor=s3-concepts-object-lock-legal-hold]}

Мерзімсіз бұғаттаудың аяқталу мерзімі жоқ және ол айқын түрде алынғанға дейін әрекет етеді. Мұндай бұғаттауды объектіге кез келген уақытта қолдана немесе объектіден алып тастай алатын пайдаланушы — [жазу құқықтары](../access/s3-acl#s3-concepts-acl-permissions) (`WRITE`) бар пайдаланушы.

Мерзімсіз блоктау объектке белгіленген уақытша блоктау мерзімінен тәуелсіз әрекет етеді және оған қатысты басымдыққа ие.

Мерзімсіз блоктау деректерді сақтау мерзімі анықталмаған жағдайларда, мысалы, сот таластары, ішкі аудиттер немесе тергеулер кезінде қолданылады. Деректер тиісті процесс аяқталғанға дейін қорғалған күйде қалады, осыдан кейін блоктауды алуға болады.

## Блокталған объекттерді жою {params[number=1.3;position=prefix;anchor=s3-concepts-object-lock-delete]}

Блоктау қосылған объектті жою әрекеті нұсқа идентификаторы қолданылғанына байланысты әртүрлі нәтиже береді:

- API сұрауындағы `versionId` параметрінде, `DeleteObject`, `DeleteMultipleObjects` әдістерінде немесе AWS CLI `delete-object`, `delete-objects` командаларында;
- жеке кабинетте VK Cloud **Объект нұсқаларын көрсету** опциясы қосулы кезде объектіні [жойған](../../instructions/objects/manage-object#s3-instructions-manage-object-delete) кезде.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Нұсқа идентификаторын қолдану</th>
<th class="tableblock halign-left valign-top"> Не болады</th>
<th class="tableblock halign-left valign-top"> Айналып өту мүмкіндігі</th>
<th class="tableblock halign-left valign-top"> Нәтиже</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Нұсқа идентификаторынсыз</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Қорғалған нұсқа жойылмайды, оның орнына объекттің ағымдағы нұсқасына айналатын [жою маркері](../versioning#s3-concepts-versioning-delete-marker) жасалады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Қолданылмайды, өйткені іс жүзінде жою жүзеге аспайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Ағымдағы нұсқа [жою маркері](../versioning#s3-concepts-versioning-delete-marker); болады, алдыңғы нұсқа жойылмайды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Блокталған нұсқаның идентификаторымен</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Көрсетілген нұсқаны жою әрекеті орындалады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Тек [уақытша блоктаудың басқарылатын режимі](#s3-concepts-object-lock-governance) (`GOVERNANCE`) үшін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Операция қабылданбайды, [уақытша блоктау](#s3-concepts-object-lock-retention-period) мерзімі бітпейінше немесе [мерзімсіз блоктау](#s3-concepts-object-lock-legal-hold) алынбайынша жою қолжетімсіз</p></td>
</tr>
</tbody>
</table>

[Жою маркері](../versioning#s3-concepts-versioning-delete-marker)н блоктауға болмайды, ал оны жойғанда объекттің алдыңғы нұсқасы ағымдағы нұсқаға айналады.

## Блоктау түрлерін салыстыру {params[number=1.4;position=prefix;anchor=s3-concepts-object-comparison]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">**Сипаттама**</p></td>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Уақытша блоктау**</p></td>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">**Мерзімсіз блоктау**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Басқарылатын режим**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Қатаң режим**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қорғау түрі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уақытша (белгіленген кезеңге)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уақытша (белгіленген кезеңге)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Мерзімсіз (айқын алу қажет)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Айналып өту немесе алу мүмкіндігі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Иә (құқықтар болған жағдайда)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоқ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Иә (құқықтар болған жағдайда)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Блоктау мерзімін өзгерту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Өзгертуге болады (құқықтар болған жағдайда)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тек ұзартуға болады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолданылмайды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Негізгі сценарий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кездейсоқ жоюдан қорғау, ішкі саясаттар</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нормативтік және заңнамалық талаптар</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Соттық және аудиттік талаптар</p></td>
</tr>
</tbody>
</table>