# Статикалық сайттарды хостингтеу {params[number=1;position=prefix;anchor=s3-concepts-static-site-hosting]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

*Статикалық сайттарды хостингтеу* (static site hosting) — VK Object Storage [бакетінің](../about#s3-concepts-about-bucket) статикалық контентке қолжетімділік мүмкіндіктерін кеңейтетін қосымша опция. Бұл опция болмаған жағдайда [объектінің](../about#s3-concepts-about-object) мазмұнын алу үшін оның [кілтіне](../about#s3-concepts-about-object-key) сәйкес URL қолданылады. Статикалық сайттарды хостингтеу статикалық контентті бағыттау ережелерімен үйлестіруге, сондай-ақ индекстік бетті (мысалы, `index.html`) және сұрау қатесі кезінде қайтарылатын қате бетін (мысалы, `404`) көрсетуге мүмкіндік береді.

Қолдану мысалдары:

- визитка-сайт,
- жеке блог,
- лендингтер,
- сұрауларды бағыттау,
- құжаттама.

VK Object Storage негізіндегі статикалық сайт келесіден тұруы мүмкін:

- статикалық контенттен: HTML, CSS, медиа файлдары (суреттер, аудио, видео), құжаттар (PDF, TXT) және браузерде көруге қолжетімді басқа да форматтар.
- серверлік өңдеуді қажет етпейтін JavaScript сценарий (скрипт) файлдарынан: ашылатын мәзірлер, табтар, аккордеондар т.б.

[Орнатудан](../../instructions/manage-static-site#s3-instructions-manage-static-site-setup) кейін статикалық сайт мына мекенжай бойынша қолжетімді:

```text
https://<ИМЯ_БАКЕТА>.hb-website.<ENDPOINT_HOSTNAME>/<PREFIX>
```


Мұнда:

- `<ИМЯ_БАКЕТА>` — статикалық сайт конфигурациясы орнатылған бакеттің атауы;
- `<ENDPOINT_HOSTNAME>` — VK Object Storage қызметінің хост атауы, аккаунттің [аймағына](/kz/tools-for-using-services/account/concepts/regions) сәйкес болуы тиіс:

  - `hb.vkcloud-storage.ru` немесе `hb.ru-msk.vkcloud-storage.ru` — Мәскеу аймағының домені;
  - `hb.kz-ast.vkcloud-storage.ru` — Қазақстан аймағының домені.
  
- `<PREFIX>` — индекстік бет объектісінің кілт префиксі. Бос болуы мүмкін.

## Статикалық сайттың JSON-конфигурациясы {params[number=1.1;position=prefix;anchor=s3-concepts-static-site-hosting-config]}

Конфигурация JSON форматында беріледі және AWS CLI арқылы [конфигурацияны басқару](../../instructions/manage-static-site#s3-instructions-manage-static-site) кезінде қолданылады.

Конфигурацияның жалпы құрылымы:

```json
{
   "IndexDocument": {           // Индексная страница
      "Suffix": "string"
   },
   "ErrorDocument": {           // Страница ошибки
      "Key": "string"
   },
   "RoutingRules": [            // Правила перенаправления
      {
          "Condition": {
              "HttpErrorCodeReturnedEquals": "string",
         "KeyPrefixEquals": "string"
         },
         "Redirect": {
             "HostName": "string",
         "HttpRedirectCode": "string",
         "Protocol": "http"|"https",
         "ReplaceKeyPrefixWith": "string",
         "ReplaceKeyWith": "string"
         }
      }
   ...
   ],
    "RedirectAllRequestsTo": {   // Безусловное перенаправление всех запросов
    "HostName": "string",
    "Protocol": "http"|"https"
    }
}
```

### Индексік бет конфигурациясының параметрлері {params[number=1.1.1;position=prefix;anchor=s3-concepts-static-site-hosting-indexdocument]}

`IndexDocument` — индекстік бетті анықтайтын конфигурация элементі.

`IndexDocument` конфигурацияның басқа элементтерімен үйлесімділігі:


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Конфигурация элементі</th>
<th class="tableblock halign-left valign-top">Үйлесімділік</th>
<th class="tableblock halign-left valign-top">Функционалдық</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ErrorDocument`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Қате беті](#s3-concepts-static-site-hosting-errordocument)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RoutingRules`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Бағыттау ережелері](#s3-concepts-static-site-hosting-routingrules)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RedirectAllRequestsTo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Шартсыз бағыттау](#s3-concepts-static-site-hosting-redirectallrequeststo)</p></td>
</tr>
</tbody>
</table>

`IndexDocument` параметрлері:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 83.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">`IndexDocument` — `object` форматындағы элемент</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Suffix`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Индексік бет объектісінің суффиксі (атауы).

Формат: `string`.

Сайт беті ашылғанда көрсетілген мәні бар объектінің мазмұны жүктеледі.

Ішінде `/` таңбасы болмауы тиіс.

Толық жол: `IndexDocument` → `Suffix`</p></td>
</tr>
</tbody>
</table>

<details>
<summary>Индексік бет сұраулары қалай өңделеді</summary>


Мысалы, сіздің индекстік бетіңіз — `index.html` атаулы объект. Сұралған URL құрылымына қарай VK Object Storage сұрауды әртүрлі өңдейді.

- Басты бетке өту кезінде, мысалы `https://<ИМЯ_БАКЕТА>.hb-website.<ENDPOINT_HOSTNAME>` немесе `https://<ИМЯ_БАКЕТА>.hb-website.<ENDPOINT_HOSTNAME>/`, `index.html` кілті бар объектінің мазмұны жүктеледі.
- URL-дегі жол `/` таңбасымен аяқталса, `<СУФФИКС>index.html` кілті бар объектінің мазмұны жүктеледі. Мысалы, `https://<ИМЯ_БАКЕТА>.hb-website.<ENDPOINT_HOSTNAME>/images/photos/` мекенжайына өту кезінде `<СУФФИКС>` мәні `images/photos/` болады. Нәтижесінде `images/photos/index.html` кілті бар объектінің мазмұны жүктеледі.
- URL-дегі жол `/` таңбасымен аяқталмаса, алдымен сілтеме нақты бір объектіге жасалған сұрау ретінде түсіндіріледі және VK Object Storage оның мазмұнын қайтаруға тырысады. Мұндай объект болмаса, соңында `/` бар жолға бағыттау орындалады. Мысалы, `https://<ИМЯ_БАКЕТА>.hb-website.<ENDPOINT_HOSTNAME>/docs/billing` мекенжайына өту кезінде алдымен `docs/billing` объектісінің мазмұны сұралады. Мұндай объект болмаса, сұрау `https://<ИМЯ_БАКЕТА>.hb-website.<ENDPOINT_HOSTNAME>/docs/billing/` мекенжайына бағытталады.
- Индекстік бет табылмаса немесе оған қолжетімдік болмаса, сәйкесінше `404` және `403` HTTP қате кодтары қайтарылады.
</details>

### Қате беті конфигурациясының параметрлері {params[number=1.1.2;position=prefix;anchor=s3-concepts-static-site-hosting-errordocument]}

`ErrorDocument` — қате бетін анықтайтын конфигурация элементі. [Индексік бетті](#s3-concepts-static-site-hosting-indexdocument) анықтайтын `IndexDocument` конфигурация элементімен бірге қолданылады.

Мысалы, жоқ бет ашылғанда `404` қатесі пайда болады. Жоқ беттің орнына көрсетілген объектінің мазмұны, мысалы `errordoc/file.html`, жүктеледі.

`ErrorDocument` конфигурацияның басқа элементтерімен үйлесімділігі:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Конфигурация элементі</th>
<th class="tableblock halign-left valign-top">Үйлесімділік</th>
<th class="tableblock halign-left valign-top">Функционалдық</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`IndexDocument`
(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Индексік бет](#s3-concepts-static-site-hosting-indexdocument)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RoutingRules`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Бағыттау ережелері](#s3-concepts-static-site-hosting-routingrules)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RedirectAllRequestsTo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Шартсыз бағыттау](#s3-concepts-static-site-hosting-redirectallrequeststo)</p></td>
</tr>
</tbody>
</table>

`ErrorDocument` параметрлері:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 83.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">`ErrorDocument` — `object` форматындағы элемент.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қате бар бет объектісінің толық кілті.

Формат: `string`.

`RoutingRules` ішінде [бағыттау ережесі](#s3-concepts-static-site-hosting-routingrules) жоқ `4XX` HTTP-жауабы кезінде көрсетілген кілті бар объектіден мазмұн жүктеледі. Бағыттау орындалмайды.

Толық жол: `ErrorDocument` → `Key`</p></td>
</tr>
</tbody>
</table>

### Бағыттау ережелері конфигурациясының параметрлері {params[number=1.1.3;position=prefix;anchor=s3-concepts-static-site-hosting-routingrules]}

`RoutingRules` — бағыттау ережелерін анықтайтын конфигурация элементі. [Индексік бетті](#s3-concepts-static-site-hosting-indexdocument) анықтайтын `IndexDocument` конфигурация элементімен бірге қолданылады.

<warn>


Конфигурацияны құрастырғанда шексіз бағыттау циклін түзуі мүмкін ережелерден аулақ болыңыз. Мысалы, `RoutingRules[1]` ережесі бойынша бағыттаудан кейін жаңа сұрау `RoutingRules[2]` ішіндегі `Condition` шартына сәйкес келеді, ол бастапқы мекенжайға бағыттайды, ал ол `RoutingRules[1]` ішіндегі `Condition` шартына сәйкес келеді.

</warn>

`RoutingRules` конфигурацияның басқа элементтерімен үйлесімділігі:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Конфигурация элементі</th>
<th class="tableblock halign-left valign-top">Үйлесімділік</th>
<th class="tableblock halign-left valign-top">Функционалдық</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`IndexDocument`
(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Индексік бет](#s3-concepts-static-site-hosting-indexdocument)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ErrorDocument`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Қате беті](#s3-concepts-static-site-hosting-errordocument)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RedirectAllRequestsTo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Шартсыз бағыттау](#s3-concepts-static-site-hosting-redirectallrequeststo)</p></td>
</tr>
</tbody>
</table>

`RoutingRules` параметрлері:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 72.7273%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">`RoutingRules` — `array` (массив) форматындағы бағыттау ережелері:
- `RoutingRules[i]` массивінің әрбір элементі — `object` форматындағы жеке ереже, онда `Condition` шарты және `Redirect` бағыттау параметрлері анықталады.
- Ережелер `RoutingRules` массивінде көрсетілген ретпен қолданылады.
- Ереже жұмыс істесе, жаңа сұрау қалыптасады, оған да `RoutingRules` ережелері қолданылады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Condition`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`object` форматындағы ереженің іске қосылу шарттары.

Бірде-бір шарт көрсетілмесе, бағыттау барлық сұраулар үшін іске қеседі.

Толық жол: `RoutingRules[i]` → `Condition`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HttpErrorCodeReturnedEquals`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ереже іске қысатын `4XX` немесе `5XX` форматындағы қате коды.

`KeyPrefixEquals` пен бірге қолданылса, ереже екі шарт да сақталғанда ғана іске қеседі.

Формат: `string`.

Көрсетілген қате коды бар HTTP-жауабы алынғанда `RoutingRules[i]` → `Redirect` ішінде көрсетілген ереже іске қеседі.

Толық жол: `RoutingRules[i]` → `Condition` → `HttpErrorCodeReturnedEquals`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`KeyPrefixEquals`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұралған объектінің кілт префиксі. Толық кілт көрсетілсе, ереже осы объектіге ғана қолданылады.

`HttpErrorCodeReturnedEquals` пен бірге қолданылса, ереже екі шарт да сақталғанда ғана іске қеседі.

Формат: `string`.

Көрсетілген кілті немесе префиксі бар бет ашылғанда `RoutingRules[i]` → `Redirect` ішінде көрсетілген ереже іске қеседі.

Толық жол: `RoutingRules[i]` → `Condition` → `KeyPrefixEquals`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Redirect`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`object` форматында бағыттау параметрлерін анықтайды.

Толық жол: `RoutingRules[i]` → `Redirect`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HostName`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бағыттау орындалатын хосттың атауы.

Формат: `string`.

`Redirect` параметрлерінің басқаларымен бірге қолданылуы мүмкін.

Мәні көрсетілмесе, хост атауы өзгертілмейді.

Толық жол: `RoutingRules[i]` → `Redirect` → `HostName`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HttpRedirectCode`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бағыттау кезінде қайтарылатын `3XX` форматындағы HTTP-код.

Формат: `string`.

Мәні көрсетілмесе, әдепкі жауап коды — `301` қолданылады.

`Redirect` параметрлерінің басқаларымен бірге қолданылуы мүмкін.

Толық жол: `RoutingRules[i]` → `Redirect` → `HttpRedirectCode`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Protocol`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Протоколды өзгерту қажет болғанда көрсетіледі.

Формат: `string`.

Мүмкін мәндері: `http`, `https`.

`Redirect` параметрлерінің басқаларымен бірге қолданылуы мүмкін.

Толық жол: `RoutingRules[i]` → `Redirect` → `Protocol`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ReplaceKeyPrefixWith`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұралған объектінің префиксі ауыстырылатын объектінің кілт префиксі.

Формат: `string`.

Бос жол көрсетілсе, жаңа сұрау префикссіз болады.

Әдетте бір префикстен екіншісіне объектілер тобын бағыттау үшін `RoutingRules[i]` → `Condition` → `KeyPrefixEquals` ішімен бірге қолданылады.

`HostName`, `HttpRedirectCode` және `Protocol` параметрлерімен бірге қолданылуы мүмкін.

`ReplaceKeyWith` параметрімен үйлесімді емес.

Толық жол: `RoutingRules[i]` → `Redirect` → `ReplaceKeyPrefixWith`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ReplaceKeyWith`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бағыттау қажет объектінің кілті.

Формат: `string`.

`HostName`, `HttpRedirectCode` және `Protocol` параметрлерімен бірге қолданылуы мүмкін.

`ReplaceKeyPrefixWith` параметрімен үйлесімді емес.

Толық жол: `RoutingRules[i]` → `Redirect` → `ReplaceKeyWith`</p></td>
</tr>
</tbody>
</table>

### Шартсыз бағыттау конфигурациясының параметрлері {params[number=1.1.4;position=prefix;anchor=s3-concepts-static-site-hosting-redirectallrequeststo]}

`RedirectAllRequestsTo` — сайттың барлық сұраулары үшін шартсыз бағыттау ережелерін анықтайтын конфигурация элементі.

<info>



Шартсыз бағыттау бос бакетпен де жұмыс істей алады.

</info>

`RedirectAllRequestsTo` конфигурацияның басқа элементтерімен үйлесімділігі:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Конфигурация элементі</th>
<th class="tableblock halign-left valign-top">Үйлесімділік</th>
<th class="tableblock halign-left valign-top">Функционалдық</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`IndexDocument`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Индексік бет](#s3-concepts-static-site-hosting-indexdocument)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ErrorDocument`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Қате беті](#s3-concepts-static-site-hosting-errordocument)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RoutingRules`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Бағыттау ережелері](#s3-concepts-static-site-hosting-routingrules)</p></td>
</tr>
</tbody>
</table>

`RedirectAllRequestsTo` параметрлері:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 83.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">`RedirectAllRequestsTo` — `object` форматындағы элемент, сайттың барлық сұраулары үшін шартсыз бағыттау ережелерін анықтайды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HostName`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бағыттау орындалатын хосттың атауы. Міндетті параметр.

Формат: `string`.

`Protocol` ішімен бірге қолданылуы мүмкін.

Толық жол: `RedirectAllRequestsTo` → `HostName`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Protocol`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Протоколды өзгерту қажет болғанда көрсетіледі.

Формат: `string`.

Мүмкін мәндері: `http`, `https`.

`HostName` ішімен бірге қолданылуы мүмкін.

Толық жол: `RedirectAllRequestsTo` → `Protocol`</p></td>
</tr>
</tbody>
</table>

## Конфигурациялар мысалдары {params[number=1.2;position=prefix;anchor=s3-concepts-static-site-hosting-examples]}

Кейбір параметрлер бір-бірімен үйлесімді емес, сондықтан олардың тіркесімдер саны шектеулі.

- Тек [индекстік бет](#s3-concepts-static-site-hosting-indexdocument) `IndexDocument`:

    ```json
    {
        "IndexDocument": {
        "Suffix": "index.html"
        }
    }
    ```

- [Индексік бет](#s3-concepts-static-site-hosting-indexdocument) `IndexDocument` және [қате беті](#s3-concepts-static-site-hosting-errordocument) `ErrorDocument`:

    ```json
    {
        "IndexDocument": {
        "Suffix": "index.html"
        },
        "ErrorDocument": {
        "Key": "error.html"
        }
    }
    ```

- [Индексік бет](#s3-concepts-static-site-hosting-indexdocument) `IndexDocument` және [бағыттау ережелері](#s3-concepts-static-site-hosting-routingrules) `RoutingRules`:

    ```json
    {
        "IndexDocument": {
        "Suffix": "index.html"
        },
        "RoutingRules": [
        {
            "Condition": {
            "KeyPrefixEquals": "docs/"
            },
            "Redirect": {
            "ReplaceKeyPrefixWith": "documents/",
            "HttpRedirectCode": "301"
            }
        }
        ]
    }
    ```

    Келтірілген мысалда `docs/` префиксі бар барлық сұраулар `documents/` мекенжайына бағытталады және `301` HTTP жауап коды қайтарылады.

- [Индексік бет](#s3-concepts-static-site-hosting-indexdocument) `IndexDocument`, [қате беті](#s3-concepts-static-site-hosting-errordocument) `ErrorDocument` және [бағыттау ережелері](#s3-concepts-static-site-hosting-routingrules) `RoutingRules`:

    ```json
    {
        "IndexDocument": {
        "Suffix": "index.html"
        },
        "ErrorDocument": {
        "Key": "error.html"
        },
        "RoutingRules": [
        {
            "Condition": {
            "HttpErrorCodeReturnedEquals": "404"
            },
            "Redirect": {
            "ReplaceKeyWith": "index.html",
            "HttpRedirectCode": "302"
            }
        }
        ]
    }
    ```

    Келтірілген мысалда `404` HTTP қатесі кезінде сұрау `index.html` мекенжайына бағытталады, өзге қателер кезінде `error.html` мазмұны қайтарылады.

- Барлық сұраулар үшін [шартсыз бағыттау](#s3-concepts-static-site-hosting-redirectallrequeststo) `RedirectAllRequestsTo`:

    ```json
    {
        "RedirectAllRequestsTo": {
        "HostName": "example.com",
        "Protocol": "https"
        }
    }
    ```

    Келтірілген мысалда барлық сұраулар `https` протоколы бойынша `example.com` мекенжайына бағытталады. Жауабында әрқашан `301` коды қайтарылады.