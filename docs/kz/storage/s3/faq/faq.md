# Сұрақ-жауаптар {params[number=1;position=prefix;anchor=s3-faq]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

<details>
<summary>VK Object Storage қызметіндегі сұраулар шегі қандай?</summary>

Бакетке сұраулар санына шектеу:

- Қарапайым сұраулар — секундына 1000 сұраудан аспайды.
- Листинг сұраулары — секундына 250 сұраудан аспайды.

Сұраулар шегі әр бакет үшін бөлек белгіленген. Егер сұраулар саны шектен асса, қызмет `503` HTTP жауап кодын қайтарады.

[VK Object Storage қызметінің шектері](../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-s3) туралы толығырақ.
</details>

<details>
<summary>VK Object Storage бакетінің жалпы өлшемін қалай көруге болады?</summary>

Бакеттің жалпы өлшемін AWS CLI көмегімен көруге болады:

1. Егер әлі орнатылмаса, [AWS CLI](../connect/s3-cli#s3-connect-cli) орнатыңыз және баптаңыз.
1. Консольде команданы орындаңыз:

   ```console
   aws s3 ls s3://<ИМЯ_БАКЕТА> --summarize --human-readable --recursive --endpoint-url <ENDPOINT_URL>
   ```
   Мұнда:

   - `<ИМЯ_БАКЕТА>` — жалпы өлшемін көру қажет бакеттің атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

   Бакеттің жалпы өлшемі команданың жауабында `Total Size` өрісінде көрсетіледі.
</details>

<details>
<summary>Жойылған объектілер мен бакеттерді қалпына келтіруге бола ма?</summary>

Объектілер мен бакеттер қайтарылмайтын түрде жойылады. Оларды техникалық қолдау қызметі арқылы да қалпына келтіру мүмкін емес.

Объектілерді жоюдан қорғау үшін [версиялау](../concepts/versioning#s3-concepts-versioning) және [объектілерді блоктау](../concepts/objects-lock#s3-concepts-object-lock) мүмкіндіктерін пайдаланыңыз. 
</details>

{cut(Объектілерді версиялау қолданыла ма?)
Иә, қолданылады. [VK Object Storage бакеттеріндегі объектілерді версиялау туралы толығырақ](../concepts/versioning#s3-concepts-versioning).
{/cut}

<details>
<summary>VK Object Storage қандай AWS S3 API әдістерін қолдайды?</summary>


Іске асырылған AWS S3 API әдістерінің тізімі [API пайдалану](../concepts/features#s3-concepts-features-s3-api) бөлімінде келтірілген.

VK Object Storage қызметінде іске асырылмаған AWS S3 API әдістері XML форматындағы `NotImplemented` S3-үйлесімді қате жауабын қайтарады.
</details>

<details>
<summary>Бакеттер мен объектілерге қолжетімділікті қалай басқаруға болады?</summary>


Пайдаланушылардың бакеттер мен объектілерге қолжетімділігін басқару үшін қолжетімділік саясаттарын [баптаңыз](../instructions/access-management/bucket-policy#s3-instructions-bucket-policy). Қажет болған жағдайда қосымша ACL [баптаңыз](../instructions/access-management/acl#s3-instructions-acl).

API, CLI немесе Terraform көмегімен бакеттер мен объектілерге қолжетімділік алу үшін VK Object Storage аккаунтын және қолжетімділік кілттерін [жасаңыз](../instructions/access-management/access-keys#s3-instructions-access-keys).
</details>

<details>
<summary>Бакеттегі жеке каталогқа қолжетімділікті шектеуге бола ма?</summary>

Иә, болады. Мұндай қолжетімділік белгілі бір префиксі бар объектілерге бапталады:

- [префикстік кілтті қосыңыз](../instructions/access-management/bucket-keys#s3-instructions-bucket-keys) және оны VK Object Storage аккаунтының орнына пайдаланыңыз;
- қолжетімділік саясаттарын [баптаңыз](../instructions/access-management/bucket-policy#s3-instructions-bucket-policy).
</details>

<details>
<summary>Бакет объектілерінің резервтік көшірмесін жасауға бола ма?</summary>

Иә, болады. Бакет объектілерінің резервтік көшірмесін жасау үшін тағы бір бакет жасаңыз және бастапқы бакеттің барлық объектілерін оған көшіріңіз, мысалы, [AWS CLI](../instructions/objects/manage-object#s3-instructions-manage-object-copy) немесе [файлдық менеджер](../connect/s3-file-managers#s3-connect-file-managers) көмегімен.

Деректерді резервтік көшірмелеу VK Object Storage функциялары арқылы орындалады және жеке қызмет ретінде ұсынылмайды.
</details>

<details>
<summary>Бакетке SSL-сертификатын қалай орнатуға болады?</summary>

SSL-сертификатын орнату үшін [техникалық қолдау қызметіне](/kz/contacts) жүгініңіз:

- [Let’s Encrypt](https://letsencrypt.org/ru) сертификатын орнату үшін сұрауда бакеттің атауын немесе идентификаторын және ол байланысқан доменді көрсетіңіз. 
- Өз SSL-сертификатыңызды орнату үшін сұрауда бакеттің атауын немесе идентификаторын, ол байланысқан доменді көрсетіңіз және сұрауға сертификат пен жеке кілті бар мұрағатты қосыңыз. Бакет байланысқан доменнің атауы RFC 1123 форматында болуы тиіс.

  [Бакет туралы ақпаратты қалай көруге болады](../instructions/buckets/manage-bucket#s3-instructions-manage-bucket).
</details>

<details>
<summary>Бакетке байланысқан бірнеше домендік атауларға SSL-сертификаттарын шығаруға бола ма?</summary>


Иә, әр домен үшін жеке сертификат шығарылады.
</details>

<details>
<summary>Объектілік қоймада қандай деректерді сақтауға болады?</summary>

Объектілік қоймада деректерді кез келген форматта сақтауға болады, мысалы, медиафайлдар, резервтік көшірмелер, BigData деректер жиындары, логтар.
</details>

<details>
<summary>Объектілік қойманы басқару үшін қандай файлдық менеджерлерді пайдалануға болады?</summary>

Қолданылатын файлдық менеджерлер:

- [CyberDuck](../connect/s3-file-managers#s3-connect-file-managers-cyberduck),
- [WinSCP](../connect/s3-file-managers#s3-connect-file-managers-winscp),
- [Диск-О:](../connect/s3-file-managers#s3-connect-file-managers-disk-o),
- [s3fs](../connect/s3-file-managers#s3-connect-file-managers-s3fs).
</details>

<details>
<summary>Объектілік қойманың құны нене байланысты?</summary>

Объектілік қойманың құнына мыналар әсер етеді:

- шығатын трафик көлемі;
- қоймадағы деректер көлемі.

Кіретін трафик пен бос бакеттер тарифтеленбейді. Төлем секундтық есеппен шығарылады және әр ағымдағы есептік кезең үшін алынады.

Шығындарды оңтайландыру үшін ең қолайлы [сақтау сыныбын](../concepts/about#s3-concepts-about-storage-class) таңдаңыз. Егер бакет объектілеріне жиі қолжетімділік қажет болса, `Hotbox` сақтау сыныбын пайдаланыңыз. Егер сирек қолжетімділікті қажет ететін деректердің ауқымды көлемін сақтау қажет болса, `Icebox` сақтау сыныбын пайдаланыңыз. Өзекті бағалар [прайс-листте](https://cloud.vk.ru/pricelist) орналастырылған.
</details>

<details>
<summary>Бір жобада қанша бакет жасауға болады?</summary>

Бір жобада 100 бакеттен аспайтын бакет жасауға болады.

[VK Object Storage қызметінің шектері](../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-s3) туралы толығырақ.
</details>

<details>
<summary>Бакет қанша объектіні қамтуы мүмкін?</summary>

Бакеттегі объектілер санына шектеулер жоқ.

[VK Object Storage қызметінің шектері](../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-s3) туралы толығырақ.
</details>

<details>
<summary>Бір сұрауда VK Object Storage қызметінен бакеттен қанша объектіні сұрауға болады?</summary>


1000 объект.

[VK Object Storage қызметінің шектері](../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-s3) туралы толығырақ.
</details>

<details>
<summary>Объектілерді құрамдас жүктеу кезінде ағындар санына шектеулер бар ма?</summary>


[Объектілерді құрамдас жүктеу](../concepts/features#s3-concepts-features-object-uploading) кезінде мұндай шектеулер жоқ, бірақ объектіні максималды өлшемдегі бөліктерге (32 ГБ) бөлу ұсынылмайды. Объектілерді 20–200 МБ өлшемді бөліктерге бөліңіз.
</details>

<details>
<summary>VK Object Storage қызметінде қанша аккаунт жасауға болады?</summary>

Бір жобада 25 аккаунттан аспайтын аккаунт жасауға болады.

[VK Object Storage қызметінің шектері](../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-s3) туралы толығырақ.
</details>

<details>
<summary>Қандай сақтау түрлері бар?</summary>

Үш сақтау сыныбы қолданылады: `Hotbox`, `Icebox` және `BackupBucket`.

[Бакеттің сақтау сыныптары](../concepts/about#s3-concepts-about-storage-class) туралы толығырақ.
</details>

<details>
<summary>2 ТБ-дан үлкен объектілерді жүктеуге бола ма?</summary>

Иә, бірақ тек [құрамдас жүктеу](../instructions/objects/upload-object#s3-instructions-upload-object-multipart) арқылы. Өлшемі 32 ГБ-дан үлкен объектілер үшін бакетке жүктеудің басқа тәсілдері қолжетімсіз.
</details>

{cut(Бакеттегі объектілер саны мен оған жаңа объектілерді жүктеу жылдамдығы арасында тәуелділік бар ма?)
Мұндай тәуелділік жоқ. Жүктеу жылдамдығы тек провайдердің өткізу қабілеттілігіне байланысты.
{/cut}

<details>
<summary>VK Object Storage қызметінде объектілерді бакетке жүктеу жылдамдығы қандай?</summary>


Объектілерді бакетке жүктеу жылдамдығы провайдердің өткізу қабілеттілігіне байланысты. Жалпы жағдайда бір ағын шеңберінде мына мәндерге бағдарлануға болады:

- 1 ГБ өлшемдегі объект үшін шамамен 100 Мбит/с;
- әрқайсысы 3 МБ объектілер жиыны үшін 80–100 Мбит/с.
</details>

<details>
<summary>Әрекеттер журналын алуға бола ма?</summary>

Иә, болады. Мәселелерді диагностикалау немесе есептеулерді тексеру үшін әрекеттер журналын алу қажет болса, [техникалық қолдау қызметіне](/kz/contacts) жүгініңіз.
</details>

<details>
<summary>Объект бакеттен қолжетімділік құқықтарын мұра ала ма?</summary>


Жоқ, VK Object Storage қызметінде бакеттен объектіге қолжетімділік құқықтарын мұра беру жоқ.

[Объектіге қолжетімділік құқықтарын тағайындау](../concepts/access/s3-acl#s3-concepts-acl) туралы толығырақ.
</details>

<details>
<summary>Бакеттегі барлық объектілерге қолжетімділік деңгейін қалай өзгертуге болады?</summary>

Бакеттегі немесе оның каталогіндегі барлық объектілерге қолжетімділік деңгейін [өзгерту](../instructions/objects/manage-object#s3-instructions-manage-object-access) үшін:

- VK Cloud жеке кабинетінде: барлық объектілерді немесе каталогтерді құсбелгілер арқылы таңдаңыз.
- AWS CLI көмегімен: `--recursive` параметрін пайдаланыңыз.
</details>

<details>
<summary>Резервтік көшірмелеу кезінде бакеттегі деректерді өзгертулерден қалай қорғауға болады?</summary>


[Объектілерді жоюды блоктау](../instructions/objects/object-lock#s3-instructions-object-lock) механизмін пайдаланыңыз. Резервтік көшірмелеуге арналған сервислік аккаунтқа деректерді жазу ғана құқығын [беріңіз](../instructions/access-management/acl#s3-instructions-acl).
</details>

<details>
<summary>VK Object Storage объектілік қоймасына жүктеу жылдамдығы нене байланысты?</summary>


Жылдамдық сіздің арнаның өткізу қабілеттілігіне және жүктеу тәсіліне байланысты. Ірі файлдарды немесе көптеген шағын файлдарды жүктеуді жеделдету үшін [құрамдас жүктеуді](../instructions/objects/upload-object#s3-instructions-upload-object-multipart) пайдаланыңыз.
</details>

<details>
<summary>VK Object Storage объектілерін жеке кабинетке кірмей қалай жүктеп алуға болады?</summary>


- S3-клиенттерін пайдаланыңыз. Мысалдар: AWS CLI, Cyberduck, S3 Browser және т.б.
- Объектке Pre-signed URL [генерациялаңыз](../instructions/access-management/signed-url#s3-instructions-signed-url). Бұл аутентификацияны қажет етпей VK Object Storage қызметіндегі объектіге қолжетімділік алуға мүмкіндік беретін уақытша сілтеме.
- Статикалық хостингті [баптаңыз](../instructions/manage-static-site#s3-instructions-manage-static-site). Бұл бакеттегі объектілерді веб-сайттың бір бөлігі сияқты HTTP(S) арқылы қолжетімді етеді.
</details>

<details>
<summary>Объектінің метадеректерінің максималды өлшемі қандай?</summary>

[Объектінің метадеректерінің](../concepts/about#s3-concepts-about-object-key-rules) максималды өлшемі — 2048 байт. Метадеректер және олармен жұмыс туралы толығырақ [Amazon S3 ресми құжаттамасында](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingMetadata.html).
</details>

<details>
<summary>Бакетте объектілердің өмірлік циклі ережелерін орнаттым. Тазарту қаншалықты жиі өтетін болады?</summary>


[Өмірлік цикл](../concepts/lifecycle#s3-concepts-lifecycle) ережелері күн сайын қолданылады. Объект үшін өмірлік цикл ережесі орнатылады:

- ол өмірлік циклі көрсетілген бакетке қосылған кезде;
- объект орналасқан бакет үшін өмірлік цикл ережелері қосылған кезде.

Объектілер фондық режимде жойылады: олар белгіленген уақыт жеткенде қолжетімсіз болады және кезек ретімен жойылады. 

Егер объект үшін жою уақыты емес, жүктеуден кейінгі күндер саны берілсе, мысалы, 7 күн, онда объект ереже қолданылған сәттен бастап 7 толық күннен (168 сағат) кейін қолжетімсіз болады және келесі тәулік ішінде жойылады. Егер өмірлік цикл операцияларын орындау кезегі үлкен болса, жою көбірек уақыт алуы мүмкін.
</details>

<details>
<summary>VK Object Storage аккаунтының қолжетімділік кілттерінің өмір сүру уақыты қандай?</summary>


Қолжетімділік кілтінің өмір сүру уақыты шектелмеген. Кілт сіз оны қолмен [деактивациялағанша](../instructions/access-management/access-keys#s3-instructions-access-keys-deactivate-access-key) немесе [жойғанша](../instructions/access-management/access-keys#s3-instructions-access-keys-delete-access-key) қолданылады. Қауіпсіздік мақсатында кілттерді мерзімді түрде ротациялау ұсынылады.
</details>

<details>
<summary>Жеке бакеттер бойынша шығындардың детализациясын көруге бола ма?</summary>


Жоқ, жеке бакеттер бойынша шығындардың детализациясы қолжетімсіз. **Баланс және төлемдер** бөлімінде VK Object Storage қызметін пайдаланудың жалпы құны көрсетіледі.
</details>