# Объекттер мен бакеттерді басқару мүмкіндіктері {params[number=1;position=prefix;anchor=s3-concepts-features]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage сервисі бакеттермен және объектілермен жұмыс істеу үшін келесі мүмкіндіктерді қолдайды:

<!-- исправить ссылки: на управлениями версиями после выкатки 2341, на управление доступом после выкатки 1865 -->
- [стандартты және құрама жүктеу](#s3-concepts-features-object-uploading) объектілерді бакетке;
- [автоматты жоюды](../../concepts/lifecycle#s3-concepts-lifecycle) объектілерге баптау (lifecycle);
- [объектілерді көшіру](#s3-concepts-features-objects-copying);
- [объектілерді жоюдан блоктау](../../concepts/objects-lock#s3-concepts-object-lock) (object lock);
- бакеттегі оқиғалар туралы [хабарламалар](#s3-concepts-features-webhooks);
- бакеттер мен объектілерге [қолжетімділікті басқару](../../concepts/access#s3-concepts-access) құралдарының жиынтығы;
- стандартты HTTP-сұраулар арқылы бакеттер мен объектілерді бағдарламалық басқаруға арналған [API](#s3-concepts-features-s3-api).

## Объекттерді стандартты және құрама жүктеу {params[number=1.1;position=prefix;anchor=s3-concepts-features-object-uploading]}

[Бакетке](../../concepts/about#s3-concepts-about-bucket) кез келген типті файлдарды жүктеуге болады, мысалы, суреттер, резервтік көшірмелер, бейне. Жүктелгеннен кейін файл VK Object Storage [объектісі](../../concepts/about#s3-concepts-about-object) ретінде сақталады.

Файлдың көлеміне байланысты жүктеудің әртүрлі тәсілдері ұсынылады:

- 1 ГБ-ға дейін — кез келген ыңғайлы тәсілмен [стандартты жүктеу](../../instructions/objects/upload-object#s3-instructions-upload-object-standard): жеке кабинет арқылы, [файл менеджерлері](../../connect/s3-file-managers#s3-connect-file-managers), [CLI](../../connect/s3-cli#s3-connect-cli), [SDK](../../connect/s3-sdk#s3-connect-sdk) немесе [API](../../api#s3-api).
- 1 ГБ-дан астам — [CLI](../../connect/s3-cli#s3-connect-cli), [SDK](../../connect/s3-sdk#s3-connect-sdk) немесе [API](../../api#s3-api).
- 32 ГБ-дан астам — тек [құрама жүктеу](../../instructions/objects/upload-object#s3-instructions-upload-object-multipart) [CLI](../../connect/s3-cli#s3-connect-cli), [SDK](../../connect/s3-sdk#s3-connect-sdk) немесе [API](../../api#s3-api) арқылы.

Құрама жүктеу кезінде деректер бірнеше бөлікке бөлінеді және олар бір-бірінен тәуелсіз, кез келген ретпен жүктеледі. Қандай да бір бөлікті жіберу сәтсіз аяқталса, оны басқа бөліктерге әсер етпей қайта жіберуге болады. Барлық бөліктер жүктелгеннен кейін, сақтау орны оларды белгіленген ретпен біріктіріп, объект жасайды.

Құрама жүктеудің артықшылықтары:

- Үлкен файлдың бөліктерін параллель жүктеуге болады, бұл жүктеу уақытын қысқартады.
- Қандай да бір бөлік желі қатесіне байланысты жүктелмесе, оны үлкен файлды жүктегеннен гөрі тезірек қайта жүктеуге болады.
- Жүктеуді тоқтатып, кейін жалғастыруға болады.
- Файлдың соңғы өлшемі белгілі болмай тұрып жүктеуді бастауға болады, яғни файлды жасалған сайын жүктеуге болады.

<info>


Жүктелетін файлдардың өлшеміне шектеулер:

- Құрама емес объектінің немесе құрама объект бөлігінің максималды өлшемі — 32 ГБ.
- Құрама объектінің максималды өлшемі — 320 ТБ.
- Құрама жүктеу бөліктерінің саны — 1-ден 10000-ға дейін.

</info>

<!--## {heading(Процесс составной загрузки)[id=s3-concepts-features-multipart-upload-process]}

Составная загрузка — трехэтапный процесс: вы инициируете загрузку, затем загружаете части объекта и после того, как все части будут загружены, вы завершаете составную загрузку. После получения полного запроса на загрузку нескольких частей VK Object Storage конструирует объект из загруженных частей, и затем можно получить доступ к объекту так же, как и к любому другому объекту в вашем бакете.

Вы можете перечислить все выполняемые вами составные загрузки или получить список частей, которые вы загрузили для конкретной составной загрузки.

1. Инициирование составной загрузки.

   Когда вы отправляете запрос на инициирование составной загрузки, VK Object Storage возвращает ответ с идентификатором загрузки, который является уникальным идентификатором для вашей составной загрузки. Этот идентификатор загрузки должен использоваться каждый раз, когда вы загружаете части файлов, перечисляете детали, завершаете или останавливаете загрузку. Если вы хотите предоставить какие-либо метаданные, описывающие загружаемый объект, вы должны указать их в запросе, чтобы начать составную загрузку.

1. Загрузка частей файла.

   При загрузке частей файла, помимо идентификатора загрузки, необходимо указать номер части. Вы можете выбрать любой номер части от 1 до 10 000. Номер части однозначно определяет часть и ее положение в загружаемом объекте. Номер части, который вы выбираете, необязательно должен быть последовательным (например, это может быть 1, 5 и 14). Если вы загружаете новую часть файла, используя тот же номер части, что и ранее загруженная часть, часть перезаписывается.

   Каждый раз, когда вы загружаете часть, VK Object Storage возвращает заголовок ETag в своем ответе. Для каждой загрузки части файла вы должны записать номер части и значение ETag. Вы должны включить эти значения в последующий запрос, чтобы завершить составную загрузку.

1. Завершение составной загрузки.

   Когда вы завершаете составную загрузку, VK Object Storage создает объект, объединяя части в порядке возрастания на основе номера части файла. Если какие-либо метаданные объекта были предоставлены в запросе на инициирование составной загрузки, VK Object Storage связывает эти метаданные с объектом. После успешного выполнения запроса части файла больше не существуют.

   Ваш полный запрос на составную загрузку должен включать идентификатор загрузки и список номеров частей файла и соответствующих значений ETag. Ответ VK Object Storage включает ETag, который однозначно идентифицирует объединенные данные объекта.

   При желании вы можете остановить составную загрузку. После остановки составной загрузки вы не сможете снова загрузить какую-либо часть с этим ID загрузки. При отмене составной загрузки все ранее загруженные части файлов удаляются. Если загрузка какой-либо части была в процессе, она все равно может быть успешной или неудачной даже после того, как вы остановите составную загрузку. Чтобы освободить все хранилище, используемое всеми частями файлов, вы должны остановить составную загрузку только после завершения загрузки всех частей.-->

## Объекттерді көшіру {params[number=1.2;position=prefix;anchor=s3-concepts-features-objects-copying]}

VK Object Storage сақталған объектілердің көшірмелерін жасауға мүмкіндік береді. Көшіру [CLI, SDK, файл менеджері арқылы](../../instructions/objects/manage-object#s3-instructions-manage-object-copy) немесе [API](../../api/object#api-spec-s3-copy-object) орындалады.

Көшірудің көмегімен мыналарды жасай аласыз:

- Объектілердің қосымша көшірмелерін сол немесе басқа бакетте жасау.
- Объектілердің атауын өзгерту.

  Бакеттегі объектілердің атауын тікелей өзгертуге қолдау көрсетілмейді. Бұл шектеуді айналып өту үшін объектінің көшірмесін жаңа атаумен жасап, одан кейін бастапқы объектіні жоюға болады. [Файл менеджерлерінде](../../connect/s3-file-managers#s3-connect-file-managers) бұл әрекеттер автоматты түрде орындалады.

- Объектінің метадеректерін өзгерту.

  Объектіні бакетке жүктегенде оған кілт/мән форматында метадеректер тағайындалады. Жүктегеннен кейін оларды өзгертудің жалғыз жолы — объектінің көшірмесін сол атпен жасау, көшіру сұрауында жаңа метадеректерді көрсете отырып. Осылайша пайдаланушы метадеректерін және кейбір жүйелік метадеректерді, мысалы, [сақтау класын](../../concepts/about#s3-concepts-about-storage-class) өзгертуге болады.

- Бастапқы объектінің тегтерін көшіру немесе жаңа объектіге жаңа тегтер орнату.

## Бакеттегі оқиғалар туралы хабарламалар {params[number=1.3;position=prefix;anchor=s3-concepts-features-webhooks]}

VK Object Storage вебхуктар (webhooks) көмегімен бакеттегі оқиғалар туралы хабарламалар жіберуін баптауға мүмкіндік береді. Әр вебхукта оқиға түрі және бакетте көрсетілген типтегі оқиға орын алғанда хабарлама немесе HTTP/HTTPS-сұрау келетін URL-мекенжай көрсетіледі. Келесі оқиға түрлері үшін вебхуктар жасауға болады:

- объектіні жасау;
- объектіні көшіру;
- объектіні жою;
- құрама жүктеуді аяқтау.

Вебхуктарды пайдалану мыналарға мүмкіндік береді:

- пайдаланушыны бакетте орын алған оқиға туралы хабардар ету;
- файлдарды жүктегеннен кейін өңдеу мен түрлендіруді баптау;
- сыртқы жүйелермен өзара әрекеттесуді баптау;
- объектілік сақтау орнына логированиені қосу.

Бакет үшін вебхуктардың конфигурациясы [жеке кабинет арқылы](../../instructions/buckets/manage-webhook#s3-instructions-manage-webhook) немесе [API көмегімен](../../api/webhook#s3-api-webhooks) жасалады.

## Объекттерді тегтермен белгілеу {params[number=1.4;position=prefix;anchor=s3-concepts-features-tagging]}

Объекттерді белгілеу (object tags) оларды логикалық түрде топтастыруға мүмкіндік береді. Белгілеу тегтер (tag) арқылы орнатылады.
Тег — бұл кілт/мән жұбы.

<warn>


Бакеттер үшін тегтермен белгілеуге қолдау көрсетілмейді.

</warn>

Шектеулер:

- Тегі бар объект үшін:

  - Объектіде 10-ға дейін тег болуы мүмкін.
  - Объектілерге байланысты тегтердің кілттері бірегей болуы тиіс.

- Тегтің кілті мен мәні үшін:

  - Кілт ұзындығы — 128 Unicode-таңбаға дейін, бірақ 256 байттан аспайды.
  - Мән ұзындығы — 256 Unicode-таңбаға дейін, бірақ 528 байттан аспайды.
  - Кодтау — UTF-16.
  - Кілт пен мән регистрге тәуелді.
  - Рұқсат етілген таңбалар — латын әліпбиінің әріптері, сандар, бос орын және `+`, `-`, `=`, `.`, `_`, `:`, `/` таңбалары.

<!--- //* Зарезервированный префикс для ключей и значений — `aws:`, префикс `user:` используется в отчетах биллинга. -->

<warn>


Кілттер мен тегтердің атауларында құпия ақпаратты пайдаланбау ұсынылады.

</warn>

Тегтерді жаңа объектілерге олар жүктелген кезде немесе бар объектілерге қосуға болады.

## API пайдалану {params[number=1.5;position=prefix;anchor=s3-concepts-features-s3-api]}

VK Object Storage стандартты HTTP-сұраулар арқылы бакеттер мен объектілерді бағдарламалық басқару үшін RESTful XML [API](../../api#s3-api) ұсынады. VK Object Storage API [Amazon Web Service S3 API](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) өзара әрекеттесуге арналған және онымен үйлесімді интерфейске ие. VK Object Storage API-ға қолжетімділік үшін AWS S3 сервисі үшін жасалған протокол пайдаланылады.

API-ға сұрауларды [CLI](../../connect/s3-cli#s3-connect-cli), [SDK](../../connect/s3-sdk#s3-connect-sdk) немесе [файл менеджерлері](../../connect/s3-file-managers#s3-connect-file-managers) арқылы жібере аласыз.

AWS S3 API-ның кейбір әдістері VK Object Storage сервисінде іске асырылмаған. Мұндай әдістер үшін сұраулар XML форматындағы S3-үйлесімді `NotImplemented` қате туралы жауапты қайтарады.

<details>
<summary>VK Object Storage-да іске асырылған AWS S3 API әдістері</summary>

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Әдіс</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Бакет**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CreateBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жаңа бакет жасайды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакетті жояды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HeadBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің бар-жоғын және пайдаланушыда оған қолжетімділік құқығы бар-жоғын тексереді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListBuckets`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттер тізімін қайтарады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketLocation`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің өңірін қайтарады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Объект**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CopyObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бар объектінің көшірмесін жасайды (сол немесе басқа бакетте)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектіні бакеттен жояды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteObjects`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бірнеше объектіні бір сұраумен жояды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің мазмұнын қайтарады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HeadObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің метадеректерін қайтарады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListObjects`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1000-ға дейін объект қайтарады. Бұл ескірген әдіс, үйлесімділік үшін қолдау көрсетіледі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListObjectsV2`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1000-ға дейін объект қайтарады. Өзекті әдіс</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектіні бакетке қосады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectRange`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің тек көрсетілген байттық диапазонын қайтарады (range-сұрау)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`OptionsObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектке алдын ала CORS-сұрауды (OPTIONS әдісін) өңдейді. Рұқсаттар тақырыптарын қайтарады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Объектілерді блоктау (object lock)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectLegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объект үшін мерзімсіз (legal hold) блоктаудың ағымдағы күйін қайтарады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің ағымдағы уақытша блоктауы (retention) туралы ақпаратты қайтарады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectLegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің мерзімсіз (legal hold) блоктауын орнатады немесе алып тастайды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectLockConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттегі әдепкі блоктау баптауларын жасайды немесе өзгертеді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объект үшін уақытша блоктауды (retention) орнатады немесе жаңартады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Қолжетімділікті басқару (ACL)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectACL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің ACL-ін (қолжетімділікті басқару тізімі) қайтарады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectACL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің ACL-ін орнатады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің ACL-ін қайтарады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің ACL-ін орнатады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Объектілердің өмірлік циклі (lifecycle)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketLifecycleConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің өмірлік циклінің конфигурациясын қайтарады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketLifecycleConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің өмірлік циклінің конфигурациясын жасайды немесе толығымен ауыстырады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketLifecycle`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің өмірлік циклінің конфигурациясын жояды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Құрама жүктеу (multipart)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AbortMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Аяқталмаған құрама жүктеуді үзіп, ресурстарды босатады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CompleteMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бөліктерді финалды объектке біріктіріп, құрама жүктеуді аяқтайды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CreateMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектіні құрама жүктеуді бастайды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListMultipartUploads`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттегі ағымдағы аяқталмаған құрама жүктеулер тізімін қайтарады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListParts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің жүктелген бөліктерінің тізімін қайтарады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`UploadPart`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объект бөлігін жүктейді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`UploadPartCopy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бар объектіден деректерді көшіру арқылы объект бөлігін жүктейді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Объекттердің иелену саясаттары (ownership controls)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketOwnershipControls`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакетке жүктелетін объектілердің иесін анықтайтын ережелерді орнатады немесе жаңартады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketOwnershipControls`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттегі объектілердің иесін басқару саясаттарын жояды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Объекттерді тегтермен белгілеу (tagging)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектіге тағайындалған тегтерді қайтарады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің тегтерін тағайындайды немесе жаңартады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің тегтерін жояды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Кросс-домендік сұраулар (CORS)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің ағымдағы CORS конфигурациясын қайтарады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің CORS конфигурациясын орнатады немесе ауыстырады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің CORS конфигурациясын жояды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Хабарламалар**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketNotificationConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет үшін хабарламалардың ағымдағы конфигурациясын қайтарады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketNotificationConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Хабарламалардың конфигурациясын орнатады немесе жаңартады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketNotificationConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттегі хабарламалардың конфигурациясын жояды</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>VK Object Storage үшін бірегей API әдістері</summary>

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Әдіс</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CreatePrefixKey`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Көрсетілген префикс бойынша объектілерге қолжетімділік үшін префикстік кілттері бар пайдаланушыны жасайды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListPrefixKeys`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Префикстік кілттері бар пайдаланушылар тізімін қайтарады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeletePrefixKey`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Префикстік кілттерді пайдаланушымен бірге жояды</p></td>
</tr>
</tbody>
</table>
</details>
