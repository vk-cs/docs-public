# Объектілерді шифрлау {params[number=1;position=prefix;anchor=s3-concepts-encryption]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage объектілерді сервер жағында шифрлай алады (Server-Side Encryption, SSE): қоймаға жазу алдында AES-256 алгоритмімен шифрлау, ал жүктеп алу алдында дешифрлау орындалады.

Шифрлау тек жаңа объект жасалған кезде орындалады, атап айтқанда:
- қарапайым жүктеу;
- құрамдас жүктеу;
- жүктелген объектінің көшірмесін жасау.

Өлшемі 21 байттан аз объектілер шифрлау параметрлеріне қарамастан шифрланбайды.

Шифрлаудың екі режимі қолданылады:

- SSE-S3 — VK Object Storage пайдаланушының қатысуынсыз басқаратын кілттермен шифрлау. SSE-S3 үшін объектіні шифрлаудың екі тәсілі бар:

    - Жекелеген объектілерді қоймаға [жүктеу](../../instructions/objects/upload-object#s3-instructions-upload-object) немесе [көшіру](../../instructions/objects/manage-object#s3-instructions-manage-object-copy) кезінде шифрлау параметрлерін қолмен көрсету арқылы шифрлау.
    - Бакеттегі барлық жаңа объектілер үшін оларды қоймаға [жүктеу](../../instructions/objects/upload-object#s3-instructions-upload-object) немесе [көшіру](../../instructions/objects/manage-object#s3-instructions-manage-object-copy) кезінде [қосылған](../../instructions/buckets/manage-encryption#s3-instructions-manage-encryption) әдепкі шифрлау. Шифрлау параметрлерін көрсету қажет емес, олар автоматты түрде қолданылады.

      <warn>

      
      Әдепкі шифрлауды қосу бакетке бұрын жүктелген объектілерге әсер етпейді. Егер объект шифрланған болса, ол сол кілттік материалды пайдалануды жалғастырады. Егер объект шифрланбаған болса, ол шифрсыз қалады.
      

      </warn>

- SSE-C — тек өз кілттеріңізбен қолмен шифрлау. Пайдаланушы шифрлау кілттерін өзі басқарады және олардың сақталуын қамтамасыз етеді. Бакет деңгейінде әдепкі шифрлау қолжетімсіз. Кілтті әр сұрауда беру қажет: объектіні [жүктеу](../../instructions/objects/upload-object#s3-instructions-upload-object), [көшіру](../../instructions/objects/manage-object#s3-instructions-manage-object-copy), [оқу](../../instructions/objects/manage-object#s3-instructions-manage-object-download) кезінде немесе оның метадеректерін [қарау](../../instructions/objects/manage-object#s3-instructions-manage-object-view) кезінде.

## Шифрлау және дешифрлау процестері {params[number=1.1;position=prefix;anchor=s3-concepts-encryption-process]}

### SSE-S3 {params[number=1.1.1;position=prefix;anchor=s3-concepts-encryption-process-sse-s3]}

SSE-S3 режимінде екі деңгейлі шифрлау схемасы (envelope encryption) қолданылады: объект мазмұны DEK (Data Encryption Key) деректерді шифрлау кілтімен шифрланады, ал DEK-тің өзі KEK (Key Encryption Key) кілттерді шифрлау кілтімен шифрланады.

Объектіні жүктеу немесе көшіру кезінде процесс былай жүреді:

1. VK Object Storage бакетіне жаңа файл жүктеледі немесе бар файл көшіріледі.
1. Кездейсоқ симметриялық DEK кілті жасалады, онымен файл мазмұны AES-256 алгоритмі бойынша шифрланады. Құрамдас жүктеу кезінде объекттің барлық бөліктері бір кілтпен шифрланады.
1. VK Object Storage бакетте жүктелген файлдың шифрланған мазмұны бар объект жасайды.
1. Симметриялық DEK кілті KEK шифрлау кілтімен шифрланады, оны VK Object Storage ішкі ережелер бойынша өзі басқарады.
1. VK Object Storage кілттерді сақтайды:

    - KEK кілттерді басқарудың жеке оқшауланған сервисінде сақталады. VK Object Storage DEK шифрлау және дешифрлау үшін осы сервиске жүгінеді. KEK-тің өзі VK Object Storage жүйесіне берілмейді.
    - DEK объектімен бірге шифрланған күйде сақталады және пайдаланушыға қолжетімсіз.

   Пайдаланушының KEK-ке де, DEK-ке де тікелей қолжетімділігі жоқ.

SSE-S3 режимінде объектіні оқу сұрауы кезінде кері процесс орындалады:

1. VK Object Storage KEK шифрлау кілтінің көмегімен DEK кілтін дешифрлайды.
1. Алынған DEK объект мазмұнын дешифрлау үшін пайдаланылады.
1. Пайдаланушыға дешифрланған мазмұн беріледі.

### SSE-C {params[number=1.1.2;position=prefix;anchor=s3-concepts-encryption-process-sse-c]}

SSE-C режимінде жаңа объектіні жүктеу немесе бар объектіні көшіру кезінде: 

1. VK Object Storage бакетіне жаңа файл жүктеледі немесе бар файл көшіріледі. Жүктеу кезінде шифрлау кілті де беріледі.
1. Көрсетілген кілт AES-256 алгоритмі бойынша шифрлау үшін пайдаланылады. Құрамдас жүктеу кезінде объекттің барлық бөліктері дәл осы кілтпен шифрланады.
1. VK Object Storage бакетте жүктелген файлдың шифрланған мазмұны бар объект жасайды.

SSE-C режимінде объектіні оқу сұрауы кезінде кері процесс орындалады:

1. VK Object Storage көрсетілген шифрлау кілтінің көмегімен объект мазмұнын дешифрлайды.
1. Пайдаланушыға дешифрланған мазмұн беріледі.

## Шифрлау режимдерінің мүмкіндіктері {params[number=1.2;position=prefix;anchor=s3-concepts-encryption-capabilities]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Сипаттама</th>
<th class="tableblock halign-left valign-top">SSE-S3</th>
<th class="tableblock halign-left valign-top">SSE-C</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кілттерді басқару</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кілттерді VK Object Storage басқарады, оларды сақтау сервистің жауапкершілік аймағында. Пайдаланушының кілттерді басқаруға қолжетімділігі жоқ және ол өз кілттерін пайдалана алмайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы кілттерді өзі басқарады, соның ішінде олардың сақталуын қамтамасыз етеді. Кілт жоғалған жағдайда мазмұнға қолжетімділік қайтарымсыз жоғалады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектілерге сұраулар протоколы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">HTTP және HTTPS</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тек HTTPS</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Мазмұнды дешифрлау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Оқуға қолжетімділігі бар барлық пайдаланушылар үшін орындалады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тек шифрлау кілті көрсетілгенде орындалады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Мазмұнды шифрлау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрауда SSE-S3 шифрлау параметрлері анық берілсе немесе бакет үшін әдепкі шифрлау қосылса орындалады. Соңғы жағдайда жүктелетін барлық объектілер шифрланады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тек шифрлау кілті көрсетілгенде орындалады. Бакет деңгейінде әдепкі шифрлау қолдау көрсетілмейді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кілттерді ротациялау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кілттерді ротациялау көзделмеген. DEK кілті файлды жүктеу кезінде бір рет беріледі, ал KEK кілтін кілттерді басқарудың жеке оқшауланған сервисі басқарады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ротация көзделмеген. Шифрлау кілтін жаңартудың жалғыз тәсілі — жаңа кілтпен шифрланған файлды қайта жүктеу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қашан пайдалану керек</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Деректерді ашық түрде сақтауға жол берілмегенде, мысалы, комплаенс немесе реттеуші ұйымдардың талаптарын сақтау үшін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кілттерге үстемірек бақылау қажет болғанда, мысалы, шифрланған объектілердің мазмұнына қолжетімділікті неғұрлым икемді бөлу үшін. Режим күрделірек баптау мен интеграцияны болжайды</p></td>
</tr>
</tbody>
</table>
