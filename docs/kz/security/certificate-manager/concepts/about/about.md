# Сервис туралы {params[number=1;position=prefix;anchor=cm-about]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Сертификаттар менеджері — VK Cloud қауіпсіз және оқшауланған ортасында [сертификаттарды](#cm-about-certificates) орталықтандырылған түрде сақтауға арналған сервис.

Сервис TLS-сертификаттарды кілттер мен секреттермен бірге бір жерде сақтауға, олардың әрекет ету мерзімін бақылауға және қосымшалар мен сервистерге орнату үшін экспорттауға мүмкіндік береді. Сертификаттар менеджері сертификаттарды тек сақтайды: ол оларды шығармайды, кері қайтарып алмайды және ұзартпайды.

Сертификаттар менеджері KMS белсендірілген жобаларда қолжетімді, оны бөлек қосу қажет емес. Сертификаттарға қолжетімділік құқықтары секреттер және кілттер менеджерлерімен ортақ, толығырақ — [Қолжетімділікті басқару](../iam-access#cm-concepts-iam) бөлімінде. Сертификаттармен әрекеттер, соның ішінде жеке кілтті экспорттау, [Cloud Audit](../../../../monitoring-services/event-log#event-log) сервисінде жазылады.

## Сертификаттар {params[number=1.1;position=prefix;anchor=cm-about-certificates]}

_Сертификат_ — сертификаттандыру орталығының (CA) түбірлік немесе аралық TLS-сертификаты. Соңғы (leaf) сертификаттар, мысалы, сайт сертификаты, қолдау көрсетілмейді.

Сертификатпен бірге мыналарды сақтауға болады:

- _Сертификаттар тізбегі_ — сертификатты түбірлік сертификатпен байланыстыратын эмитенттердің сертификаттары.
- _Жеке кілт_ — құпиясөзбен қорғалмаған RSA, ECDSA немесе Ed25519 алгоритмінің кілті. Жеке кілт жеке кабинетте көрсетілмейді, оны тек экспорттауға болады.

Жүктелетін деректерге қойылатын талаптар:

- Пішімі — PEM, файлдардың кеңейтімі — `.pem`, `.crt` немесе `.key`.
- Сұраудың өлшемі — 22 МиБ-тан көп емес.
- Сертификаттың әрекет ету мерзімі басталып қойған.

Әр сертификат үшін субъект, эмитент, сериялық нөмір, бақылау сомасы, әрекет ету мерзімінің басталу және аяқталу күндері, қосылған күні, сондай-ақ [әрекет ету мерзімінің мәртебесі](#cm-about-validity) және [қолжетімділік мәртебесі](#cm-about-availability) көрсетіледі.

Сертификаттарды VK Cloud жеке кабинеті арқылы [басқаруға](../../instructions/manage-certificate#cm-manage-certificate) болады.

## Әрекет ету мерзімі {params[number=1.2;position=prefix;anchor=cm-about-validity]}

Әрекет ету мерзімінің мәртебесі сертификаттың әрекет ету мерзімінің аяқталу күні бойынша есептеледі.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Мәртебе</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Өзекті`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әрекет ету мерзімінің аяқталуына 14 күннен астам қалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Мерзімі аяқталуда`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әрекет ету мерзімінің аяқталуына 14 күн немесе одан аз қалды. Қалған күндер саны көрсетіледі, мысалы, `5 күннен кейін аяқталады`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Мерзімі өтіп кеткен`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әрекет ету мерзімі аяқталды. Егер ол бір тәуліктен астам бұрын аяқталса, өткен күндер саны көрсетіледі, мысалы, `3 күн бұрын мерзімі өтті`</p></td>
</tr>
</tbody>
</table>

Әрекет ету мерзімінің аяқталуы туралы басқа хабарламалар жоқ. Сертификатты пайдалануды жалғастыру үшін өз сертификаттандыру орталығыңызда жаңасын шығарып, оны менеджерге [қосыңыз](../../instructions/manage-certificate#cm-certificate-add).

## Қолжетімділік мәртебесі {params[number=1.3;position=prefix;anchor=cm-about-availability]}

Қолжетімділік мәртебесі сертификатты қарауға және экспорттауға бола ма, соны көрсетеді.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Мәртебе</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Белсенді`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификат сақталды. Қарау және экспорттау қолжетімді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Орындалуда`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификат өңделуде</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Жойылуда`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификат жойылуда</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Қате`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификатты сақтау мүмкін болмады</p></td>
</tr>
</tbody>
</table>

`Белсенді` мәртебесінен басқа барлық мәртебелерде сертификат пен сертификаттар тізбегінің мазмұнын қарауға және оларды экспорттауға болмайды. Сертификат туралы ақпарат (метадеректер) кез келген мәртебеде қолжетімді.

## Сертификатты қосу кезіндегі қателер {params[number=1.4;position=prefix;anchor=cm-about-errors]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 60%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Хабарлама</th>
<th class="tableblock halign-left valign-top">Не істеу керек</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Тек сертификаттандыру орталығының (CA) сертификаттарын импорттауға болады`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Түбірлік немесе аралық CA-сертификатты жүктеңіз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Кілт тіркелген сертификатқа сәйкес келмейді`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Сертификат** блогындағы сертификатқа тиесілі жеке кілтті жүктеңіз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Кілт құпиясөзбен қорғалған. Құпиясөзді алып тастаңыз.`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жеке кілттен құпиясөзді алып тастаңыз, мысалы, `openssl pkey -in <ШИФРЛАНҒАН_КІЛТ> -out <ШИФРЫ_АШЫЛҒАН_КІЛТ>` пәрменімен, және кілтті қайта жүктеңіз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`«Сертификат» өрісінде тізбектің төменгі сертификаты болуы керек...`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Эмитенттердің сертификаттарын **Сертификаттар тізбегі** блогына көшіріңіз немесе бүкіл тізбекті **Сертификат** блогына жүктеңіз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Сертификаттар бір тізбек құрмайды...`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тізбектен қалғандарымен байланыспаған сертификаттарды алып тастаңыз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Сертификаттың әрекет ету мерзімі әлі басталмады...`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификатты оның әрекет ету мерзімі басталған күннен кейін жүктеңіз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Сұраудың өлшемі 22 МиБ-тан асады...`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жүктелетін деректердің көлемін азайтыңыз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Мұндай атаумен сертификат бұрыннан бар`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификаттың басқа атауын беріңіз</p></td>
</tr>
</tbody>
</table>
