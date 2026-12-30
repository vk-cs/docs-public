# Объекттердің өмірлік циклі {params[number=1;position=prefix;anchor=s3-concepts-lifecycle]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage бакеттегі объекттердің өмірлік циклін (lifecycle) конфигурациялауға мүмкіндік береді. Өмірлік цикл — бакеттен объекттердің немесе олардың [нұсқаларының](../versioning#s3-concepts-versioning) белгіленген ережелер бойынша автоматтандырылған жойылуы.

Ережелер бір бакет деңгейінде белгіленеді. Бакеттер тобына немесе жобаға арналған өмірлік циклді конфигурациялау мүмкін емес.

Жеке кабинетте өмірлік цикл ережелерін [басқару](../../instructions/manage-lifecycle#s3-instructions-manage-lifecycle) тек жекелей жүргізіледі. Бірнеше ережені бірден қосу, жою және өзгерту мыналар арқылы мүмкін:

- [AWS CLI](../../connect/s3-cli#s3-connect-cli) арқылы өмірлік циклдің [JSON-конфигурациясы](#s3-concepts-lifecycle-config) көмегімен.  
- [API](../../api/lifecycle#s3-api-lifecycle) арқылы XML-конфигурациясы көмегімен.

Өмірлік цикл ережелерін жасау ерекшеліктері:

- Конфигурацияда кемінде бір ереже болуы тиіс.
- Ереженің атауы (`ID` параметрі) — тек сандардан, латын әріптерінен және `_`, `.`, `-` таңбаларынан тұратын бірегей идентификатор.
- Әрбір өмірлік цикл ережесі мыналарды қамтиды:

  - Ережеге ілігетін объекттерді таңдауға арналған фильтр (`Filter` параметрі). Бір немесе екі түрлі фильтрацияны қамтуы мүмкін:

    - Объект [кілтінің](../about#s3-concepts-about-object-key) префиксі бойынша (`Prefix` параметрі). Префикс мысалдары: `image`, `image/`, `image/photo`.

      Бір ережеде тек бір префикс болуы мүмкін. Объекттерді бірнеше префикс бойынша фильтрлеу үшін әрбір префикске жеке ереже жасау қажет.

    - Объект [тегтері](../features#s3-concepts-features-tagging) бойынша (`Tag` немесе `Tags` параметрі).

  - Объекттің өмір сүру уақыты (`Expiration` параметрі). Объект қанша күннен кейін жойылатынын анықтайды.

- Сақтау шығындарын азайту үшін `AbortIncompleteMultipartUpload` параметрі арқылы аяқталмаған құрама жүктеулерді үзуді ұсынылады. Бұл параметр құрама жүктеу инициализациясынан кейін қанша күн өткен соң аяқталмаған жүктеу үзіліп, жүктелген бөліктер жойылатынын анықтайды.

- Ереже қосылғаннан кейін ол бакеттегі сәйкес объекттерге немесе объект нұсқаларына автоматты түрде қолданылады.

    Одан әрі объекттер фондық режимде жойылады: алдымен өмір сүру уақыты өткеннен кейін қолжетімсіз болады, содан кейін келесі 24 сағат ішінде кезек бойынша жойылады.

Шектеулер:

- Әрбір бакет үшін 50 ережеден аспайтын мөлшерде ереже белгілеуге болады.
- API арқылы ережелерді жасағанда ережелері бар XML-файлының өлшемі 512 КБ-тан аспауы тиіс.

Өмірлік цикл ережелері фондық режимде асинхронды жұмыс істейді және VK Object Storage қызметінің өнімділігіне әсер етпейді.

## Өмірлік цикл ережелерінің конфигурациясы {params[number=1.1;position=prefix;anchor=s3-concepts-lifecycle-config]}

- `ID` — ереженің бірегей идентификаторы.
- `Status` — ереженің статусы. Мүмкін мәндері: `Enabled` — ереже қолданылады, `Disabled` — ереже қолданылмайды.

JSON-конфигурациясы үшін барлық ережелер `Rules[i]` элементтерінен тұратын `Rules` массиві (array) түрінде `object` форматында беріледі.

<warn>



[Орнату](../../instructions/manage-lifecycle#s3-instructions-manage-lifecycle) конфигурациясының үлгілерін қолданар алдында қажет:

- `Days`, `ExpiredObjectDeleteMarker` элементтерінен тұратын `Expiration` блогінде тек біреуін қалдырып, қалғанын өшіру;
- барлық `// <ТЕКСТ_КОММЕНТАРИЯ>` комментарийлерін өшіру;
- өрістерді қажетті мәндермен толтыру;
- версионирленген жоқ бакет болса, `NoncurrentVersionExpiration` конфигурация элементін өшіру.

Әйтпесе, AWS CLI командасын орындау қатеге ұшырауы мүмкін.

</warn>

<details>
<summary>Префикс пен бірнеше тегі бар конфигурация үлгісі JSON форматында</summary>


```json
{
  "Rules": [
    {
      "ID": "Object expiration rule",
      "Status": "Enabled",
      "Expiration": {
        "Days": 1,                                       // ExpiredObjectDeleteMarker орнына көрсетіледі
        "ExpiredObjectDeleteMarker": true                // Days орнына көрсетіледі (тек версионирленген бакеттер үшін)
      },
      "ID": "string",
      "Status": "Enabled",
      "Filter": {
        "And": {
          "Prefix": "string",
          "Tags": [
            { "Key": "tagKey1", "Value": "tagValue1" },
            { "Key": "tagKey2", "Value": "tagValue2" },
            { "Key": "tagKey3", "Value": "tagValue3" }
          ]
        }
      },
      "NoncurrentVersionExpiration": {                   // Тек версионирленген бакеттер үшін
        "NoncurrentDays": 30,
        "NewerNoncurrentVersions": 50
      },
      "AbortIncompleteMultipartUpload": {                // Аяқталмаған құрамдас жүктеулерді үзу
        "DaysAfterInitiation": 7
      }
    }
  ]
}
```

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Аты</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Expiration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің өмір сүру мерзімі. Объектінің ағымдағы нұсқасына, [версионирлеу статусына](../versioning#s3-concepts-versioning-status) және [өшіру маркерінің](../versioning#s3-concepts-versioning-delete-marker) болуына байланысты бұл мерзім біткеннен кейін объектіге әрекеттердің бірі қолданылады.

Версионирлеуі өшірілген бакет үшін объект қайтарылмайтын түрде өшіріледі.

Версионирлеуі қосылған бакет үшін.

- Ағымдағы нұсқа өшіру маркері емес — өшіру маркері жасалады және ағымдағы нұсқаға айналады.
- Ағымдағы нұсқа өшіру маркері — ештеңе болмайды. Алайда басқа нұсқалар жоқ болып, `Days` орнына `ExpiredObjectDeleteMarker` қолданылса, өшіру маркері өшіріледі.

Версионирлеуі тоқтатылған бакет үшін.

- `null` — жалғыз нұсқа: `null` нұсқасы өшіріледі.
- Нұсқалар бірнеше және ағымдағы — `null`: `null` нұсқасы өшіріледі. `null` нұсқасы өшірілгеннен кейін объектінің басқа нұсқалары қалса, `null` нұсқасы бар өшіру маркері жасалады.
- Нұсқалар бірнеше және ағымдағы `null` емес: тек `null` нұсқасы бар өшіру маркері жасалады.
- Ағымдағы нұсқа өшіру маркері — ештеңе болмайды. Алайда басқа нұсқалар жоқ болып, `Days` орнына `ExpiredObjectDeleteMarker` қолданылса, өшіру маркері өшіріледі.

`Days` немесе `ExpiredObjectDeleteMarker` конфигурация элементтері арқылы беріледі.

Форматы: `object`.

Толық жолы: `Rules[i]` → `Expiration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакетке жүктелгеннен кейінгі күндер саны.

`Rules[i]` → `Expiration` → `ExpiredObjectDeleteMarker` конфигурация элементімен үйлеспейді.

Форматы: `integer`.

Толық жолы: `Rules[i]` → `Expiration` → `Days`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ExpiredObjectDeleteMarker`

(тек версионирленген бакеттер үшін)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің басқа нұсқалары қалмағанда, бакеттен объектінің өшіру маркерін өшіру қажет пе екенін анықтайтын опция.

Форматы: `boolean`, `true` мәнінде.

Толық жолы: `Rules[i]` → `Expiration` → `ExpiredObjectDeleteMarker`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ереженің бірегей идентификаторы.

Форматы: `string`.

Толық жолы: `Rules[i]` → `ID`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ереженің статусы.

Форматы: `string`.

Мүмкін мәндері:

- `Enabled` — ереже қолданылады;
- `Disabled` — ереже қолданылмайды.

Толық жолы: `Rules[i]` → `Status`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Filter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ереже қолданылатын объектілер бойынша фильтр.

Форматы: `object`.

Толық жолы: `Rules[i]` → `Filter`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`And`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бір ережеде префикс бойынша да, бірнеше тег бойынша да сүзгілеу қолданылған кезде қолданылатын конфигурация элементі.

Форматы: `object`.

Толық жолы: `Rules[i]` → `Filter` → `And`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Prefix`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Объект кілтінің](../about#s3-concepts-about-object-key) префиксі

Форматы: `string`.

Толық жолы: `Rules[i]` → `Filter` → `And` → `Prefix`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Tags`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив (array) түріндегі объектінің [тегтері](../features#s3-concepts-features-tagging). `Tags[i]` массивінің әрбір элементі `object` форматында болады және `Key` және `Value` кілт/мән жұптарын қамтиды.

Форматы: `array`.

Толық жолы: `Rules[i]` → `Filter` → `And` → `Tags`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Тегтің](../features#s3-concepts-features-tagging) кілті.

Форматы: `string`.

Толық жолы: `Rules[i]` → `Filter` → `And` → `Tags[i]` → `Key`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Value`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Тегтің](../features#s3-concepts-features-tagging) мәні.

Форматы: `string`.

Толық жолы: `Rules[i]` → `Filter` → `And` → `Tags[i]` → `Value`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NoncurrentVersionExpiration`

(тек версионирленген бакеттер үшін)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің өткенге айналған нұсқаларын өшіру шарттары.

Форматы: `object`.

Толық жолы: `Rules[i]` → `NoncurrentVersionExpiration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NoncurrentDays`

(тек версионирленген бакеттер үшін)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің өткенге айналған нұсқасы сақталатын күндер саны, содан кейін бұл нұсқа өшіріледі.

`NewerNoncurrentVersions`-пен бірге қолданылса, өткенге айналған нұсқаны өшіру екі лимитке де жеткенде ғана орындалады.

Форматы: `integer`.

Толық жолы: `Rules[i]` → `NoncurrentVersionExpiration` → `NoncurrentDays`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NewerNoncurrentVersions`

(тек версионирленген бакеттер үшін)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сақталатын объектінің өткенге айналған нұсқаларының саны. Көрсетілген лимитке жеткенде, объектінің ескі нұсқалары автоматты түрде өшіріледі.

`NoncurrentDays`-пен бірге қолданылса, өткенге айналған нұсқаны өшіру екі лимитке де жеткенде ғана орындалады.

Форматы: `integer`, бірақ 100-ден аспайды.

Толық жолы: `Rules[i]` → `NoncurrentVersionExpiration` → `NewerNoncurrentVersions`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AbortIncompleteMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Аяқталмаған құрамдас жүктеулерді үзу шарттары.

- Құрамдас жүктеу инициализацияланғаннан кейінгі `DaysAfterInitiation`-де көрсетілген күндер саны ішінде аяқталмаса, VK Object Storage құрамдас жүктеуді үзіп, оған байланысты жүктелген барлық бөліктерді өшіреді.
- Құрамдас жүктеу көрсетілген күндер саны ішінде аяқталса, бұл ереже бойынша ешқандай әрекет орындалмайды.

Ереже барлық аяқталмаған жүктеулерге, оның ішінде бұрыннан бар жүктеулерге де қолданылады. `AbortIncompleteMultipartUpload` объектілерді өшірмейді, тек жүктелетін объектінің аяқталмаған бөліктерін өшіреді.

Форматы: `object`.

Толық жолы: `Rules[i]` → `AbortIncompleteMultipartUpload`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DaysAfterInitiation`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құрамдас жүктеу инициализацияланғаннан кейінгі күндер саны, ол өткеннен кейін аяқталмаған жүктеу үзіледі.

Форматы: `integer`.

Толық жолы: `Rules[i]` → `AbortIncompleteMultipartUpload` → `DaysAfterInitiation`</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Тек префикстері бар конфигурация үлгісі JSON форматында</summary>


```json
{
  "Rules": [
    {
      "Expiration": {
        "Days": 30,                              // ExpiredObjectDeleteMarker орнына көрсетіледі
        "ExpiredObjectDeleteMarker": true        // Days орнына көрсетіледі (тек версионирленген бакеттер үшін)
      },
      "ID": "string",
      "Status": "Enabled",
      "Filter": {
        "Prefix": "string"
      },
      "NoncurrentVersionExpiration": {           // Тек версионирленген бакеттер үшін
        "NoncurrentDays": 30,
        "NewerNoncurrentVersions": 50
      },
      "AbortIncompleteMultipartUpload": {        // Аяқталмаған құрамдас жүктеулерді үзу
        "DaysAfterInitiation": 7
      }
    }
  ]
}
```

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Аты</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Expiration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің өмір сүру мерзімі. Объектінің ағымдағы нұсқасына, [версионирлеу статусына](../versioning#s3-concepts-versioning-status) және [өшіру маркерінің](../versioning#s3-concepts-versioning-delete-marker) болуына байланысты бұл мерзім біткеннен кейін объектіге әрекеттердің бірі қолданылады.

Версионирлеуі өшірілген бакет үшін объект қайтарылмайтын түрде өшіріледі.

Версионирлеуі қосылған бакет үшін.

- Ағымдағы нұсқа өшіру маркері емес — өшіру маркері жасалады және ағымдағы нұсқаға айналады.
- Ағымдағы нұсқа өшіру маркері — ештеңе болмайды. Алайда басқа нұсқалар жоқ болып, `Days` орнына `ExpiredObjectDeleteMarker` қолданылса, өшіру маркері өшіріледі.

Версионирлеуі тоқтатылған бакет үшін.

- `null` — жалғыз нұсқа: `null` нұсқасы өшіріледі.
- Нұсқалар бірнеше және ағымдағы — `null`: `null` нұсқасы өшіріледі. `null` нұсқасы өшірілгеннен кейін объектінің басқа нұсқалары қалса, `null` нұсқасы бар өшіру маркері жасалады.
- Нұсқалар бірнеше және ағымдағы `null` емес: тек `null` нұсқасы бар өшіру маркері жасалады.
- Ағымдағы нұсқа өшіру маркері — ештеңе болмайды. Алайда басқа нұсқалар жоқ болып, `Days` орнына `ExpiredObjectDeleteMarker` қолданылса, өшіру маркері өшіріледі.

`Days` немесе `ExpiredObjectDeleteMarker` конфигурация элементтері арқылы беріледі.

Форматы: `object`.

Толық жолы: `Rules[i]` → `Expiration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакетке жүктелгеннен кейінгі күндер саны.

`Rules[i]` → `Expiration` → `ExpiredObjectDeleteMarker` конфигурация элементімен үйлеспейді.

Форматы: `integer`.

Толық жолы: `Rules[i]` → `Expiration` → `Days`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ExpiredObjectDeleteMarker`

(тек версионирленген бакеттер үшін)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің басқа нұсқалары қалмағанда, бакеттен объектінің өшіру маркерін өшіру қажет пе екенін анықтайтын опция.

Форматы: `boolean`, `true` мәнінде.

Толық жолы: `Rules[i]` → `Expiration` → `ExpiredObjectDeleteMarker`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ереженің бірегей идентификаторы.

Форматы: `string`.

Толық жолы: `Rules[i]` → `ID`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ереженің статусы.

Форматы: `string`.

Мүмкін мәндері:

- `Enabled` — ереже қолданылады;
- `Disabled` — ереже қолданылмайды.

Толық жолы: `Rules[i]` → `Status`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Filter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ереже қолданылатын объектілер бойынша фильтр.

Форматы: `object`.

Толық жолы: `Rules[i]` → `Filter`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Prefix`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Объект кілтінің](../about#s3-concepts-about-object-key) префиксі

Форматы: `string`.

Толық жолы: `Rules[i]` → `Filter` → `Prefix`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NoncurrentVersionExpiration`

(тек версионирленген бакеттер үшін)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің өткенге айналған нұсқаларын өшіру шарттары.

Форматы: `object`.

Толық жолы: `Rules[i]` → `NoncurrentVersionExpiration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NoncurrentDays`

(тек версионирленген бакеттер үшін)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің өткенге айналған нұсқасы сақталатын күндер саны, содан кейін бұл нұсқа өшіріледі.

`NewerNoncurrentVersions`-пен бірге қолданылса, өткенге айналған нұсқаны өшіру екі лимитке де жеткенде ғана орындалады.

Форматы: `integer`.

Толық жолы: `Rules[i]` → `NoncurrentVersionExpiration` → `NoncurrentDays`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NewerNoncurrentVersions`

(тек версионирленген бакеттер үшін)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сақталатын объектінің өткенге айналған нұсқаларының саны. Көрсетілген лимитке жеткенде, объектінің ескі нұсқалары автоматты түрде өшіріледі.

`NoncurrentDays`-пен бірге қолданылса, өткенге айналған нұсқаны өшіру екі лимитке де жеткенде ғана орындалады.

Форматы: `integer`, бірақ 100-ден аспайды.

Толық жолы: `Rules[i]` → `NoncurrentVersionExpiration` → `NewerNoncurrentVersions`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AbortIncompleteMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Аяқталмаған құрамдас жүктеулерді үзу шарттары.

- Құрамдас жүктеу инициализацияланғаннан кейінгі `DaysAfterInitiation`-де көрсетілген күндер саны ішінде аяқталмаса, VK Object Storage құрамдас жүктеуді үзіп, оған байланысты жүктелген барлық бөліктерді өшіреді.
- Құрамдас жүктеу көрсетілген күндер саны ішінде аяқталса, бұл ереже бойынша ешқандай әрекет орындалмайды.

Ереже барлық аяқталмаған жүктеулерге, оның ішінде бұрыннан бар жүктеулерге де қолданылады. `AbortIncompleteMultipartUpload` объектілерді өшірмейді, тек жүктелетін объектінің аяқталмаған бөліктерін өшіреді.

Форматы: `object`.

Толық жолы: `Rules[i]` → `AbortIncompleteMultipartUpload`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DaysAfterInitiation`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құрамдас жүктеу инициализацияланғаннан кейінгі күндер саны, ол өткеннен кейін аяқталмаған жүктеу үзіледі.

Форматы: `integer`.

Толық жолы: `Rules[i]` → `AbortIncompleteMultipartUpload` → `DaysAfterInitiation`</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Тек бір тег бойынша конфигурация үлгісі JSON форматында</summary>


```json
{
  "Rules": [
    {
      "Expiration": {
        "Days": 30,                              // ExpiredObjectDeleteMarker орнына көрсетіледі
        "ExpiredObjectDeleteMarker": true        // Days орнына көрсетіледі (тек версионирленген бакеттер үшін)
      },
      "ID": "string",
      "Status": "Enabled",
      "Filter": {
        "Tag": { "Key": "env", "Value": "prod" }
      },
      "NoncurrentVersionExpiration": {           // Тек версионирленген бакеттер үшін
        "NoncurrentDays": 30,
        "NewerNoncurrentVersions": 50
      },
      "AbortIncompleteMultipartUpload": {        // Аяқталмаған құрамдас жүктеулерді үзу
        "DaysAfterInitiation": 7
      }
    }
  ]
}
```
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Аты</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Expiration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің өмір сүру мерзімі. Объектінің ағымдағы нұсқасына, [версионирлеу статусына](../versioning#s3-concepts-versioning-status) және [өшіру маркерінің](../versioning#s3-concepts-versioning-delete-marker) болуына байланысты бұл мерзім біткеннен кейін объектіге әрекеттердің бірі қолданылады.

Версионирлеуі өшірілген бакет үшін объект қайтарылмайтын түрде өшіріледі.

Версионирлеуі қосылған бакет үшін.

- Ағымдағы нұсқа өшіру маркері емес — өшіру маркері жасалады және ағымдағы нұсқаға айналады.
- Ағымдағы нұсқа өшіру маркері — ештеңе болмайды. Алайда басқа нұсқалар жоқ болып, `Days` орнына `ExpiredObjectDeleteMarker` қолданылса, өшіру маркері өшіріледі.

Версионирлеуі тоқтатылған бакет үшін.

- `null` — жалғыз нұсқа: `null` нұсқасы өшіріледі.
- Нұсқалар бірнеше және ағымдағы — `null`: `null` нұсқасы өшіріледі. `null` нұсқасы өшірілгеннен кейін объектінің басқа нұсқалары қалса, `null` нұсқасы бар өшіру маркері жасалады.
- Нұсқалар бірнеше және ағымдағы `null` емес: тек `null` нұсқасы бар өшіру маркері жасалады.
- Ағымдағы нұсқа өшіру маркері — ештеңе болмайды. Алайда басқа нұсқалар жоқ болып, `Days` орнына `ExpiredObjectDeleteMarker` қолданылса, өшіру маркері өшіріледі.

`Days` немесе `ExpiredObjectDeleteMarker` конфигурация элементтері арқылы беріледі.

Форматы: `object`.

Толық жолы: `Rules[i]` → `Expiration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакетке жүктелгеннен кейінгі күндер саны.

`Rules[i]` → `Expiration` → `ExpiredObjectDeleteMarker` конфигурация элементімен үйлеспейді.

Форматы: `integer`.

Толық жолы: `Rules[i]` → `Expiration` → `Days`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ExpiredObjectDeleteMarker`

(тек версионирленген бакеттер үшін)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің басқа нұсқалары қалмағанда, бакеттен объектінің өшіру маркерін өшіру қажет пе екенін анықтайтын опция.

`Rules[i]` → `Expiration` → `Days` конфигурация элементімен үйлеспейді.

Форматы: `boolean`, `true` мәнінде.

Толық жолы: `Rules[i]` → `Expiration` → `ExpiredObjectDeleteMarker`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ереженің бірегей идентификаторы.

Форматы: `string`.

Толық жолы: `Rules[i]` → `ID`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ереженің статусы.

Форматы: `string`.

Мүмкін мәндері:

- `Enabled` — ереже қолданылады;
- `Disabled` — ереже қолданылмайды.

Толық жолы: `Rules[i]` → `Status`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Filter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ереже қолданылатын объектілер бойынша фильтр.

Форматы: `object`.

Толық жолы: `Rules[i]` → `Filter`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Tag`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Key` және `Value` кілт/мән жұбы түріндегі объектінің [тегі](../features#s3-concepts-features-tagging).

Форматы: `object`.

Толық жолы: `Rules[i]` → `Filter` → `Tag`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NoncurrentVersionExpiration`

(тек версионирленген бакеттер үшін)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің өткенге айналған нұсқаларын өшіру шарттары.

Форматы: `object`.

Толық жолы: `Rules[i]` → `NoncurrentVersionExpiration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NoncurrentDays`

(тек версионирленген бакеттер үшін)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің өткенге айналған нұсқасы сақталатын күндер саны, содан кейін бұл нұсқа өшіріледі.

`NewerNoncurrentVersions`-пен бірге қолданылса, өткенге айналған нұсқаны өшіру екі лимитке де жеткенде ғана орындалады.

Форматы: `integer`.

Толық жолы: `Rules[i]` → `NoncurrentVersionExpiration` → `NoncurrentDays`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NewerNoncurrentVersions`

(тек версионирленген бакеттер үшін)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сақталатын объектінің өткенге айналған нұсқаларының саны. Көрсетілген лимитке жеткенде, объектінің ескі нұсқалары автоматты түрде өшіріледі.

`NoncurrentDays`-пен бірге қолданылса, өткенге айналған нұсқаны өшіру екі лимитке де жеткенде ғана орындалады.

Форматы: `integer`, бірақ 100-ден аспайды.

Толық жолы: `Rules[i]` → `NoncurrentVersionExpiration` → `NewerNoncurrentVersions`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AbortIncompleteMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Аяқталмаған құрамдас жүктеулерді үзу шарттары.

- Құрамдас жүктеу инициализацияланғаннан кейінгі `DaysAfterInitiation`-де көрсетілген күндер саны ішінде аяқталмаса, VK Object Storage құрамдас жүктеуді үзіп, оған байланысты жүктелген барлық бөліктерді өшіреді.
- Құрамдас жүктеу көрсетілген күндер саны ішінде аяқталса, бұл ереже бойынша ешқандай әрекет орындалмайды.

Ереже барлық аяқталмаған жүктеулерге, оның ішінде бұрыннан бар жүктеулерге де қолданылады. `AbortIncompleteMultipartUpload` объектілерді өшірмейді, тек жүктелетін объектінің аяқталмаған бөліктерін өшіреді.

Форматы: `object`.

Толық жолы: `Rules[i]` → `AbortIncompleteMultipartUpload`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DaysAfterInitiation`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құрамдас жүктеу инициализацияланғаннан кейінгі күндер саны, ол өткеннен кейін аяқталмаған жүктеу үзіледі.

Форматы: `integer`.

Толық жолы: `Rules[i]` → `AbortIncompleteMultipartUpload` → `DaysAfterInitiation`</p></td>
</tr>
</tbody>
</table>
</details>