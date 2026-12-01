# {heading(События VK Object Storage)[id=event-log-s3]}

События, которые VK Object Storage передает в Cloud Audit.

[cols="2,1,1,3", options="header"]
|===
|Событие
|Метод
|Тип ответа
|Описание

4+|**Аккаунты и ключи доступа**

|Создание аккаунта
|PUT
|Все
|![](../../../../../assets/no.svg "inline")

|Добавление второго ключа доступа в существующий аккаунт
|PUT
|Все
|![](../../../../../assets/no.svg "inline")

|Деактивация ключа доступа
|PUT
|Все
|![](../../../../../assets/no.svg "inline")

|Удаление ключа доступа
|DEL
|Все
|![](../../../../../assets/no.svg "inline")

|Удаление аккаунта
|DEL
|Все
|![](../../../../../assets/no.svg "inline")

4+|**Ключи доступа с префиксом**

|`CreatePrefixKey`
|PUT
|Все
|Создание ключа доступа с префиксом

|`ListPrefixKeys`
|GET
|Все
|Получение списка ключей доступа с префиксом

|`DeletePrefixKey`
|DEL
|Все
|Удаление ключа доступа с префиксом

4+|**Бакеты**

|`CreateBucket`
|PUT
|Все
|Создание бакета

|`HeadBucket`
|HEAD
|Только неуспешные
|Проверка существования бакета

|`ListBuckets`
|GET
|Только неуспешные
|Получение списка бакетов

|`ListObjects`
|GET
|Только неуспешные
|Получение списка объектов в бакете

|`ListObjectsV2`
|GET
|Только неуспешные
|Получение списка объектов в бакете (версия 2 API)

|`GetBucketLocation`
|GET
|Только неуспешные
|Получение региона размещения бакета

|`DeleteBucket`
|DEL
|Все
|Удаление бакета

4+|**Статический сайт**

|`GetBucketWebsite`
|GET
|Все
|Получение настроек статического сайта бакета

|`PutBucketWebsite`
|PUT
|Все
|Настройка статического сайта бакета

|`DeleteBucketWebsite`
|DEL
|Все
|Отключение статического сайта бакета

4+|**Списки доступа (ACL)**

|`GetBucketACL`
|GET
|Все
|Получение списка доступа бакета

|`PutBucketACL`
|PUT
|Все
|Изменение списка доступа бакета

|`GetObjectACL`
|GET
|Все
|Получение списка доступа объекта

|`PutObjectACL`
|PUT
|Все
|Изменение списка доступа объекта

4+|**Политики**

|`GetBucketPolicy`
|GET
|Все
|Получение политики бакета

|`GetBucketPolicyStatus`
|GET
|Все
|Получение статуса политики бакета

|`PutBucketPolicy`
|PUT
|Все
|Установка политики бакета

|`DeleteBucketPolicy`
|DEL
|Все
|Удаление политики бакета

4+|**Жизненный цикл**

|`GetBucketLifecycle`
|GET
|Все
|Получение правил жизненного цикла бакета

|`PutBucketLifecycle`
|PUT
|Все
|Установка правил жизненного цикла бакета

|`DeleteBucketLifecycle`
|DEL
|Все
|Удаление правил жизненного цикла бакета

|`GetBucketLifecycleConfiguration`
|GET
|Все
|Получение конфигурации жизненного цикла бакета

|`PutBucketLifecycleConfiguration`
|PUT
|Все
|Установка конфигурации жизненного цикла бакета

4+|**CORS**

|`GetBucketCORS`
|GET
|Все
|Получение настроек CORS бакета

|`PutBucketCors`
|PUT
|Все
|Установка настроек CORS бакета

|`DeleteBucketCORS`
|DEL
|Все
|Удаление настроек CORS бакета

{ifdef(s3,s3-pdf)}
4+|**Шифрование**

|`GetBucketEncryption`
|GET
|Все
|Получение настроек шифрования бакета

|`PutBucketEncryption`
|PUT
|Все
|Установка шифрования бакета

|`DeleteBucketEncryption`
|DEL
|Все
|Отключение шифрования бакета

{/ifdef}
4+|**Уведомления**

|`GetBucketNotification`
|GET
|Все
|Получение настроек уведомлений бакета

|`PutBucketNotification`
|PUT
|Все
|Установка уведомлений бакета

|`DeleteBucketNotification`
|DEL
|Все
|Удаление уведомлений бакета

|`GetBucketNotificationConfiguration`
|GET
|Все
|Получение конфигурации уведомлений бакета

|`PutBucketNotificationConfiguration`
|PUT
|Все
|Установка конфигурации уведомлений бакета

|`DeleteBucketNotificationConfiguration`
|DEL
|Все
|Удаление конфигурации уведомлений бакета

4+|**OwnershipControls**

|`GetBucketOwnershipControls`
|GET
|Все
|Получение настроек владения объектами бакета, в частности {linkto(../../../../../storage/s3/concepts/access/bucket-policy#s3-concepts-bucket-policy)[text=политики доступа]}

|`PutBucketOwnershipControls`
|PUT
|Все
|Установка настроек владения объектами бакета

|`DeleteBucketOwnershipControls`
|DEL
|Все
|Удаление настроек владения объектами бакета

4+|**Объекты**

|`HeadObject`
|HEAD
|Только неуспешные
|Проверка существования объекта

|`PutObjectCopy`
|PUT
|Все
|Копирование объекта

|`GetObjectRange`
|GET
|Только неуспешные
|Получение части объекта по диапазону байтов

|`GetObject`
|GET
|Только неуспешные
|Получение объекта

|`PutObject`
|PUT
|Только неуспешные
|Загрузка объекта

|`OptionsObject`
|OPTIONS
|Все
|Проверка разрешенных CORS-запросов к объекту

|`DeleteObject`
|DEL
|Все
|Удаление объекта

|`DeleteMultipleObjects` / `DeleteObjects`
|DEL
|Все
|Удаление нескольких объектов

|`GetObjectAttributes`
|GET
|Только неуспешные
|Получение атрибутов объекта

4+|**Версии объектов**

|`ListObjectVersions`
|GET
|Все
|Получение списка версий объектов бакета

4+|**Составная загрузка**

|`InitiateMultipart`
|POST
|Все
|Начало составной загрузки объекта

|`UploadPart`
|PUT
|Все
|Загрузка части объекта

|`AbortMultipart`
|DEL
|Все
|Отмена составной загрузки объекта

|`ListParts`
|GET
|Все
|Получение списка загруженных частей объекта

|`CompleteMultipart`
|POST
|Все
|Завершение составной загрузки объекта

|`ListMultiparts`
|GET
|Все
|Получение списка незавершенных составных загрузок

|`UploadPartCopy`
|PUT
|Все
|Копирование части объекта из другого объекта

4+|**Object Lock**

|`GetObjectLegalHold`
|GET
|Все
|Получение статуса бессрочной блокировки объекта

|`GetObjectLockConfiguration`
|GET
|Все
|Получение конфигурации блокировки объектов бакета

|`GetObjectRetention`
|GET
|Все
|Получить статус временной блокировки объекта

|`PutObjectLegalHold`
|PUT
|Все
|Установка бессрочной блокировки объекта

|`PutObjectLockConfiguration`
|PUT
|Все
|Установка конфигурации блокировки объектов бакета

|`PutObjectRetention`
|PUT
|Все
|Установить или изменить временную блокировку объекта

4+|**Теги объектов**

|`GetObjectTagging`
|GET
|Все
|Получение тегов объекта

|`PutObjectTagging`
|PUT
|Все
|Установка тегов объекта

|`DeleteObjectTagging`
|DEL
|Все
|Удаление тегов объекта
|===
