# События VK Object Storage {params[number=1;position=prefix;anchor=event-log-s3]}

События, которые VK Object Storage передает в Cloud Audit.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 42.8572%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Событие</th>
<th class="tableblock halign-left valign-top">Метод</th>
<th class="tableblock halign-left valign-top">Тип ответа</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Аккаунты и ключи доступа**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание аккаунта</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Добавление второго ключа доступа в существующий аккаунт</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Деактивация ключа доступа</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление ключа доступа</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление аккаунта</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Ключи доступа с префиксом**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CreatePrefixKey`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание ключа доступа с префиксом</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListPrefixKeys`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение списка ключей доступа с префиксом</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeletePrefixKey`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление ключа доступа с префиксом</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Бакеты**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CreateBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HeadBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">HEAD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Только неуспешные</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Проверка существования бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListBuckets`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Только неуспешные</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение списка бакетов</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListObjects`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Только неуспешные</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение списка объектов в бакете</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListObjectsV2`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Только неуспешные</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение списка объектов в бакете (версия 2 API)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketLocation`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Только неуспешные</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение региона размещения бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Статический сайт**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketWebsite`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение настроек статического сайта бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketWebsite`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Настройка статического сайта бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketWebsite`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Отключение статического сайта бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Списки доступа (ACL)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketACL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение списка доступа бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketACL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменение списка доступа бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectACL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение списка доступа объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectACL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменение списка доступа объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Политики**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketPolicy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение политики бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketPolicyStatus`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение статуса политики бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketPolicy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установка политики бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketPolicy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление политики бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Жизненный цикл**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketLifecycle`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение правил жизненного цикла бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketLifecycle`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установка правил жизненного цикла бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketLifecycle`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление правил жизненного цикла бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketLifecycleConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение конфигурации жизненного цикла бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketLifecycleConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установка конфигурации жизненного цикла бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**CORS**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение настроек CORS бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketCors`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установка настроек CORS бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление настроек CORS бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Уведомления**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketNotification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение настроек уведомлений бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketNotification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установка уведомлений бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketNotification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление уведомлений бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketNotificationConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение конфигурации уведомлений бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketNotificationConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установка конфигурации уведомлений бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketNotificationConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление конфигурации уведомлений бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**OwnershipControls**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketOwnershipControls`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение настроек владения объектами бакета, в частности [политики доступа](../../../../../storage/s3/concepts/access/bucket-policy#s3-concepts-bucket-policy)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketOwnershipControls`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установка настроек владения объектами бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketOwnershipControls`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление настроек владения объектами бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Объекты**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HeadObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">HEAD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Только неуспешные</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Проверка существования объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectCopy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Копирование объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectRange`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Только неуспешные</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение части объекта по диапазону байтов</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Только неуспешные</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Только неуспешные</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Загрузка объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`OptionsObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">OPTIONS</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Проверка разрешенных CORS-запросов к объекту</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteMultipleObjects` / `DeleteObjects`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление нескольких объектов</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectAttributes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Только неуспешные</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение атрибутов объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Версии объектов**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListObjectVersions`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение списка версий объектов бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Составная загрузка**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`InitiateMultipart`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Начало составной загрузки объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`UploadPart`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Загрузка части объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AbortMultipart`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Отмена составной загрузки объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListParts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение списка загруженных частей объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CompleteMultipart`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Завершение составной загрузки объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListMultiparts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение списка незавершенных составных загрузок</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`UploadPartCopy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Копирование части объекта из другого объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Object Lock**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectLegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение статуса бессрочной блокировки объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectLockConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение конфигурации блокировки объектов бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получить статус временной блокировки объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectLegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установка бессрочной блокировки объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectLockConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установка конфигурации блокировки объектов бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установить или изменить временную блокировку объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Теги объектов**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GET</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение тегов объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установка тегов объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DEL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление тегов объекта</p></td>
</tr>
</tbody>
</table>
