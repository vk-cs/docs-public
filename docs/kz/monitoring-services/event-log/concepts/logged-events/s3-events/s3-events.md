# {heading(VK Object Storage оқиғалары)[id=event-log-s3]}

{include(/kz/_includes/_translated_by_ai.md)}

VK Object Storage Cloud Audit сервисіне жіберетін оқиғалар.

[cols="2,1,3", options="header"]
|===
|Оқиға
|Әдіс
|Сипаттама

3+|**Аккаунттар және қолжетімділік кілттері**

|Аккаунт жасау
|PUT
|![](../../../../../assets/no.svg "inline")

|Бар аккаунтқа екінші қолжетімділік кілтін қосу
|PUT
|![](../../../../../assets/no.svg "inline")

|Қолжетімділік кілтін өшіру
|PUT
|![](../../../../../assets/no.svg "inline")

|Қолжетімділік кілтін жою
|DEL
|![](../../../../../assets/no.svg "inline")

|Аккаунтты жою
|DEL
|![](../../../../../assets/no.svg "inline")

3+|**Префиксі бар қолжетімділік кілттері**

|`CreatePrefixKey`
|PUT
|Префиксі бар қолжетімділік кілтін жасау

|`ListPrefixKeys`
|GET
|Префиксі бар қолжетімділік кілттерінің тізімін алу

|`DeletePrefixKey`
|DEL
|Префиксі бар қолжетімділік кілтін жою

3+|**Бакеттер**

|`CreateBucket`
|PUT
|Бакет жасау

|`HeadBucket`
|HEAD
|Бакеттің бар-жоғын тексеру

|`ListBuckets`
|GET
|Бакеттер тізімін алу

|`ListObjects`
|GET
|Бакеттегі объектілер тізімін алу

|`ListObjectsV2`
|GET
|Бакеттегі объектілер тізімін алу (API 2-нұсқасы)

|`GetBucketLocation`
|GET
|Бакет орналасқан аймақты алу

|`DeleteBucket`
|DEL
|Бакетті жою

3+|**Статикалық сайт**

|`GetBucketWebsite`
|GET
|Бакеттің статикалық сайт баптауларын алу

|`PutBucketWebsite`
|PUT
|Бакеттің статикалық сайтын баптау

|`DeleteBucketWebsite`
|DEL
|Бакеттің статикалық сайтын өшіру

3+|**Қолжетімділік тізімдері (ACL)**

|`GetBucketACL`
|GET
|Бакеттің қолжетімділік тізімін алу

|`PutBucketACL`
|PUT
|Бакеттің қолжетімділік тізімін өзгерту

|`GetObjectACL`
|GET
|Объектінің қолжетімділік тізімін алу

|`PutObjectACL`
|PUT
|Объектінің қолжетімділік тізімін өзгерту

3+|**Саясаттар**

|`GetBucketPolicy`
|GET
|Бакет саясатын алу

|`GetBucketPolicyStatus`
|GET
|Бакет саясатының мәртебесін алу

|`PutBucketPolicy`
|PUT
|Бакет саясатын орнату

|`DeleteBucketPolicy`
|DEL
|Бакет саясатын жою

3+|**Өмірлік цикл**

|`GetBucketLifecycle`
|GET
|Бакеттің өмірлік цикл ережелерін алу

|`PutBucketLifecycle`
|PUT
|Бакеттің өмірлік цикл ережелерін орнату

|`DeleteBucketLifecycle`
|DEL
|Бакеттің өмірлік цикл ережелерін жою

|`GetBucketLifecycleConfiguration`
|GET
|Бакеттің өмірлік цикл конфигурациясын алу

|`PutBucketLifecycleConfiguration`
|PUT
|Бакеттің өмірлік цикл конфигурациясын орнату

3+|**CORS**

|`GetBucketCORS`
|GET
|Бакеттің CORS баптауларын алу

|`PutBucketCors`
|PUT
|Бакеттің CORS баптауларын орнату

|`DeleteBucketCORS`
|DEL
|Бакеттің CORS баптауларын жою

{ifdef(s3,s3-pdf)}
3+|**Шифрлау**

|`GetBucketEncryption`
|GET
|Бакеттің шифрлау баптауларын алу

|`PutBucketEncryption`
|PUT
|Бакеттің шифрлауын орнату

|`DeleteBucketEncryption`
|DEL
|Бакеттің шифрлауын өшіру

{/ifdef}
3+|**Хабарламалар**

|`GetBucketNotification`
|GET
|Бакеттің хабарлама баптауларын алу

|`PutBucketNotification`
|PUT
|Бакеттің хабарламаларын орнату

|`DeleteBucketNotification`
|DEL
|Бакеттің хабарламаларын жою

|`GetBucketNotificationConfiguration`
|GET
|Бакеттің хабарлама конфигурациясын алу

|`PutBucketNotificationConfiguration`
|PUT
|Бакеттің хабарлама конфигурациясын орнату

|`DeleteBucketNotificationConfiguration`
|DEL
|Бакеттің хабарлама конфигурациясын жою

3+|**OwnershipControls**

|`GetBucketOwnershipControls`
|GET
|Бакет объектілеріне меншік құқығы баптауларын алу, атап айтқанда {linkto(../../../../../storage/s3/concepts/access/bucket-policy#s3-concepts-bucket-policy)[text=қолжетімділік саясатын]}

|`PutBucketOwnershipControls`
|PUT
|Бакет объектілеріне меншік құқығы баптауларын орнату

|`DeleteBucketOwnershipControls`
|DEL
|Бакет объектілеріне меншік құқығы баптауларын жою

3+|**Объектілер**

|`HeadObject`
|HEAD
|Объектінің бар-жоғын тексеру

|`PutObjectCopy`
|PUT
|Объектіні көшіру

|`GetObjectRange`
|GET
|Объектінің байт диапазоны бойынша бөлігін алу

|`GetObject`
|GET
|Объектіні алу. Тек маңыздылық деңгейі `WARNING`, `ERROR`, `CRITICAL`, `ALERT` және `EMERGENCY` болатын оқиғалар ғана жіберіледі

|`PutObject`
|PUT
|Объектіні жүктеу. Тек маңыздылық деңгейі `WARNING`, `ERROR`, `CRITICAL`, `ALERT` және `EMERGENCY` болатын оқиғалар ғана жіберіледі

|`OptionsObject`
|OPTIONS
|Объектіге рұқсат етілген CORS сұрауларын тексеру

|`DeleteObject`
|DEL
|Объектіні жою

|`DeleteMultipleObjects` / `DeleteObjects`
|DEL
|Бірнеше объектіні жою

|`GetObjectAttributes`
|GET
|Объект атрибуттарын алу

3+|**Объект нұсқалары**

|`ListObjectVersions`
|GET
|Бакет объектілерінің нұсқалар тізімін алу

3+|**Құрама жүктеу**

|`InitiateMultipart`
|POST
|Объектіні құрама жүктеуді бастау

|`UploadPart`
|PUT
|Объект бөлігін жүктеу

|`AbortMultipart`
|DEL
|Объектіні құрама жүктеуден бас тарту

|`ListParts`
|GET
|Жүктелген объект бөліктерінің тізімін алу

|`CompleteMultipart`
|POST
|Объектіні құрама жүктеуді аяқтау

|`ListMultiparts`
|GET
|Аяқталмаған құрама жүктеулер тізімін алу

|`UploadPartCopy`
|PUT
|Объект бөлігін басқа объектіден көшіру

3+|**Object Lock**

|`GetObjectLegalHold`
|GET
|Объектінің мерзімсіз бұғаттау мәртебесін алу

|`GetObjectLockConfiguration`
|GET
|Бакет объектілерінің бұғаттау конфигурациясын алу

|`GetObjectRetention`
|GET
|Объектінің уақытша бұғаттау мәртебесін алу

|`PutObjectLegalHold`
|PUT
|Объектіге мерзімсіз бұғаттау орнату

|`PutObjectLockConfiguration`
|PUT
|Бакет объектілерінің бұғаттау конфигурациясын орнату

|`PutObjectRetention`
|PUT
|Объектінің уақытша бұғаттауын орнату немесе өзгерту

3+|**Объект тегтері**

|`GetObjectTagging`
|GET
|Объект тегтерін алу

|`PutObjectTagging`
|PUT
|Объект тегтерін орнату

|`DeleteObjectTagging`
|DEL
|Объект тегтерін жою
|===
