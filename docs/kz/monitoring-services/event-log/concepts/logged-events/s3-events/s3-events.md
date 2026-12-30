# VK Object Storage оқиғалары {params[number=1;position=prefix;anchor=event-log-s3]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage Cloud Audit сервисіне жіберетін оқиғалар.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Оқиға</th>
<th class="tableblock halign-left valign-top">Әдіс</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Аккаунттар және қолжетімділік кілттері**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Аккаунт жасау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бар аккаунтқа екінші қолжетімділік кілтін қосу</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімділік кілтін өшіру</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімділік кілтін жою</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Аккаунтты жою</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Префиксі бар қолжетімділік кілттері**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CreatePrefixKey`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Префиксі бар қолжетімділік кілтін жасау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListPrefixKeys`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Префиксі бар қолжетімділік кілттерінің тізімін алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeletePrefixKey`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Префиксі бар қолжетімділік кілтін жою</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Бакеттер**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CreateBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет жасау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HeadBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">HEAD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің бар-жоғын тексеру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListBuckets`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттер тізімін алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListObjects`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттегі объектілер тізімін алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListObjectsV2`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттегі объектілер тізімін алу (API 2-нұсқасы)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketLocation`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет орналасқан аймақты алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакетті жою</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Статикалық сайт**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketWebsite`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің статикалық сайт баптауларын алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketWebsite`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің статикалық сайтын баптау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketWebsite`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің статикалық сайтын өшіру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Қолжетімділік тізімдері (ACL)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketACL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің қолжетімділік тізімін алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketACL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің қолжетімділік тізімін өзгерту</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectACL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің қолжетімділік тізімін алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectACL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің қолжетімділік тізімін өзгерту</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Саясаттар**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketPolicy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет саясатын алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketPolicyStatus`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет саясатының мәртебесін алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketPolicy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет саясатын орнату</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketPolicy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет саясатын жою</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Өмірлік цикл**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketLifecycle`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің өмірлік цикл ережелерін алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketLifecycle`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің өмірлік цикл ережелерін орнату</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketLifecycle`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің өмірлік цикл ережелерін жою</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketLifecycleConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің өмірлік цикл конфигурациясын алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketLifecycleConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің өмірлік цикл конфигурациясын орнату</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**CORS**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің CORS баптауларын алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketCors`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің CORS баптауларын орнату</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің CORS баптауларын жою</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Хабарламалар**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketNotification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің хабарлама баптауларын алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketNotification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің хабарламаларын орнату</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketNotification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің хабарламаларын жою</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketNotificationConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің хабарлама конфигурациясын алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketNotificationConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің хабарлама конфигурациясын орнату</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketNotificationConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің хабарлама конфигурациясын жою</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**OwnershipControls**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketOwnershipControls`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет объектілеріне меншік құқығы баптауларын алу, атап айтқанда [қолжетімділік саясатын](../../../../../storage/s3/concepts/access/bucket-policy#s3-concepts-bucket-policy)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketOwnershipControls`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет объектілеріне меншік құқығы баптауларын орнату</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketOwnershipControls`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет объектілеріне меншік құқығы баптауларын жою</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Объектілер**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HeadObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">HEAD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің бар-жоғын тексеру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectCopy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектіні көшіру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectRange`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің байт диапазоны бойынша бөлігін алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектіні алу. Тек маңыздылық деңгейі `WARNING`, `ERROR`, `CRITICAL`, `ALERT` және `EMERGENCY` болатын оқиғалар ғана жіберіледі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектіні жүктеу. Тек маңыздылық деңгейі `WARNING`, `ERROR`, `CRITICAL`, `ALERT` және `EMERGENCY` болатын оқиғалар ғана жіберіледі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`OptionsObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">OPTIONS</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектіге рұқсат етілген CORS сұрауларын тексеру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектіні жою</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteMultipleObjects` / `DeleteObjects`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бірнеше объектіні жою</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectAttributes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объект атрибуттарын алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Объект нұсқалары**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListObjectVersions`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет объектілерінің нұсқалар тізімін алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Құрама жүктеу**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`InitiateMultipart`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектіні құрама жүктеуді бастау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`UploadPart`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объект бөлігін жүктеу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AbortMultipart`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектіні құрама жүктеуден бас тарту</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListParts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жүктелген объект бөліктерінің тізімін алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CompleteMultipart`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектіні құрама жүктеуді аяқтау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListMultiparts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Аяқталмаған құрама жүктеулер тізімін алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`UploadPartCopy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объект бөлігін басқа объектіден көшіру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Object Lock**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectLegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің мерзімсіз бұғаттау мәртебесін алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectLockConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет объектілерінің бұғаттау конфигурациясын алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің уақытша бұғаттау мәртебесін алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectLegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектіге мерзімсіз бұғаттау орнату</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectLockConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет объектілерінің бұғаттау конфигурациясын орнату</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің уақытша бұғаттауын орнату немесе өзгерту</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Объект тегтері**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объект тегтерін алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объект тегтерін орнату</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объект тегтерін жою</p></td>
</tr>
</tbody>
</table>
