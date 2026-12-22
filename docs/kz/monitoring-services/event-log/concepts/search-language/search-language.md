# Іздеу сұрауларының тілі {params[number=1;position=prefix;anchor=event-log-search-language]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


Іздеу сұрауларының тілі мыналарға мүмкіндік береді:

- бір немесе бірнеше сүзгілеу өрнегі бойынша іздеу жасауға;
- логикалық операциялар мен салыстыру операцияларын қолдануға.

Логтарды сүзгілеу үшін іздеу жолағындағы сүзгі параметрлерін пайдаланыңыз.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`event_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Оқиғаның бірегей идентификаторы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Оқиғаның пайда болу уақыты, [RFC3339](https://www.ietf.org/rfc/rfc3339.txt).

Мысал: 2006-01-02T15:04:05Z07:00</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`action`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Оқиға түрі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`request_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау идентификаторы, Cloud Logging-пен байланыстыру үшін қолданылады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`severity`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Оқиғаның маңыздылық деңгейі. Қолжетімді мәндер: `DEFAULT`,`DEBUG`, `INFO`, `NOTICE`, `WARNING`, `ERROR`, `CRITICAL`, `ALERT`, `EMERGENCY`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Адамға түсінікті оқиға сипаттамасы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`source.id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Оқиға көзінің идентификаторы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`source.address`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Оқиға көзінің IP мекенжайы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`subject.user_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Субъектінің идентификаторы — әрекеттерімен оқиға байланыстырылған пайдаланушы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`subject.address`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушының IP мекенжайы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`subject.project_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">OpenStack-тағы жоба идентификаторы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`subject.metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушыны анықтайтын қосымша метадеректер.

Мысалы: `subject.metadata.email` — пайдаланушының поштасы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`resource.id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">OpenStack-тағы ресурс идентификаторы немесе соған ұқсас</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`resource.type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ресурс түрі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`resource.metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ресурсты анықтайтын қосымша метадеректер.

Мысалы:

- `resource.metadata.service_id` — сервис атауы (`DBaaS`);
- `resource.metadata.group_id` — қосалқы сервис атауы (`Redis`);
- `resource.metadata.stream_id` — ресурс орналасқан объектінің атауы (`DB_id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status.code`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Операцияны орындау күйінің коды.

Мысалы, [HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) коды немесе [gRPC](https://developers.google.com/maps-booking/reference/grpc-api/status_codes) коды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status.message`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Операцияны орындау күйінің сипаттамасы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`labels`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Оқиғаларды іздеуге болатын белгілер</p></td>
</tr>
</tbody>
</table>


Журналдағы жазбалар тізімін сүзгілеу үшін іздеу жолағында `<ИМЯ_ПАРАМЕТРА>`/`<ЗНАЧЕНИЕ_ПАРАМЕТРА>` жұптарын пайдаланыңыз. 

<info>


Егер іздеу жолағына параметр атауынсыз тек параметр мәні енгізілсе, жазбалар осы мәннің `message` параметріне енуі бойынша сүзіледі.

</info>

## Іздеу ерекшеліктері {params[number=1.1;position=prefix;anchor=event-log-search-lang-prop]}


1. Іздеу жолындағы `"`, `'` және `＼` таңбалары `＼` көмегімен экрандалады.
1. Мәнді тырнақшаға алмауға болады, егер ол:

    - латын әліпбиінің әрпінен басталып, тек латын әліпбиінің әріптерін, цифрларды және астын сызу таңбаларын қамтыса;
    - таңбасыз бүтін сан болса.

1. Уақыт мәндерінің пішімі: [RFC3339](https://www.ietf.org/rfc/rfc3339.txt).
1. Ендірілген объектілердегі барлық мәндер жолдар ретінде қарастырылады және лексикографиялық тәртіппен салыстырылады.
1. `:`, `=`, `<>` операторларының көмегімен массив-параметрлер бойынша іздеу қолдау көрсетіледі.

## Салыстыру операторлары {params[number=1.2;position=prefix;anchor=event-log-search-lang-operators]}


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Оператор</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
<th class="tableblock halign-left valign-top">Мысал</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`=`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тең</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message="ИСКОМЫЙ_ТЕКСТ"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тең емес</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message<>"ИСКОМЫЙ_ТЕКСТ"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Артық</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`severity > DEBUG`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Аз</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`severity < DEBUG`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`>=`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Артық немесе тең</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp >= "2023-04-10T10:20:00Z"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<=`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Аз немесе тең</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp <= "2023-04-10T10:20:00Z"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`:`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қамтиды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message: "ИСКОМЫЙ_ТЕКСТ"`</p></td>
</tr>
</tbody>
</table>

## Логикалық операторлар {params[number=1.3;position=prefix;anchor=event-log-search-lang-filters]}

Бір сүзгіде бірнеше шартты логикалық операторлардың көмегімен біріктіруге болады.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Оператор</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
<th class="tableblock halign-left valign-top">Мысал</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AND`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Барлық шарттарды қанағаттандырады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`service_id=databases AND severity=ERROR`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`OR`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кемінде бір шартты қанағаттандырады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`severity=ERROR OR status.code=500`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NOT`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Осы шартты қанағаттандырмайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NOT message: hello`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`EXIST`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жазба осы параметрді қамтиды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`subject.metadata.email EXIST`</p></td>
</tr>
</tbody>
</table>

## Есептеу тәртібі {params[number=1.4;position=prefix;anchor=event-log-search-lang-order]}

Белгілі бір есептеу тәртібін беру үшін жақшаларды пайдаланыңыз, мысалы:

```sql
ПАРАМЕТР_1: "ЗНАЧЕНИЕ_1" AND (ПАРАМЕТР_2 = "ЗНАЧЕНИЕ_2" OR ПАРАМЕТР_3 "ЗНАЧЕНИЕ_3")
```
Бұл мысалда `ПАРАМЕТР_1` параметрі `"ЗНАЧЕНИЕ_1"` ішкіжолын қамтитын және екі шарттың кемінде бірі орындалатын жазбалар табылады:

- `ПАРАМЕТР_2` параметрінің мәні `"ЗНАЧЕНИЕ_2"` мәніне тең.
- `ПАРАМЕТР_3` параметрінің мәні лексикографиялық мағынада `"ЗНАЧЕНИЕ_3"` мәнінен кіші.

## Өрнек мысалдары {params[number=1.5;position=prefix;anchor=event-log-search-lang-examples]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Өрнек</th>
<th class="tableblock halign-left valign-top">Іздеу нәтижесі</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`source.id=iam AND (subject.address="127.0.0.1" OR status.code=500)`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`127.0.0.1` IP мекенжайы бар пайдаланушымен болған немесе 500 қате кодын тудырған IAM сервисінің барлық оқиғалары</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`severity=CRITICAL AND subject.metadata.email: "@example.ru"`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`example.ru` пошта домені бар пайдаланушыларда болған барлық сыни оқиғалар</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp > "2023-06-02T15:04:05Z03:00" AND source.address="127.0.0.1" AND resource.metadata.stream_id="2278584446"`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`127.0.0.1` IP мекенжайы бойынша `2278584446` атауы бар объектіде 2023 жылғы 2 маусымда 15:04:05-тен кейін болған барлық оқиғалар. Уақыт UTC+3 уақыт белдеуі үшін көрсетілген</p></td>
</tr>
</tbody>
</table>
