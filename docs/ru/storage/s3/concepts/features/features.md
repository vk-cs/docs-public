# Возможности по управлению объектами и бакетами {params[number=1;position=prefix;anchor=s3-concepts-features]}

Сервис VK Object Storage поддерживает следующие возможности для работы с бакетами и объектами:

<!-- исправить ссылки: на управлениями версиями после выкатки 2341, на управление доступом после выкатки 1865 -->
- [стандартная и составная загрузка](#s3-concepts-features-object-uploading) объектов в бакет;
- настройка [автоматического удаления](../../concepts/lifecycle#s3-concepts-lifecycle) объектов (lifecycle);
- [копирование объектов](#s3-concepts-features-objects-copying);
- [блокировка удаления объектов](../../concepts/objects-lock#s3-concepts-object-lock) (object lock);
- [уведомления](#s3-concepts-features-webhooks) о событиях в бакете;
- набор инструментов для [управления доступом](../../concepts/access#s3-concepts-access) к бакетам и объектам;
- [API](#s3-concepts-features-s3-api) для программного управления бакетами и объектами с помощью стандартных HTTP-запросов.

## Стандартная и составная загрузка объектов {params[number=1.1;position=prefix;anchor=s3-concepts-features-object-uploading]}

В [бакет](../../concepts/about#s3-concepts-about-bucket) можно загружать файлы любого типа, например, изображения, резервные копии, видео. После загрузки он сохраняется как [объект](../../concepts/about#s3-concepts-about-object) VK Object Storage.

В зависимости от объема файла рекомендованы различные способы загрузки:

- До 1 ГБ — [стандартная загрузка](../../instructions/objects/upload-object#s3-instructions-upload-object-standard) любым удобным способом: через личный кабинет, [файловые менеджеры](../../connect/s3-file-managers#s3-connect-file-managers), [CLI](../../connect/s3-cli#s3-connect-cli), [SDK](../../connect/s3-sdk#s3-connect-sdk) или [API](../../api#s3-api).
- Свыше 1 ГБ — [CLI](../../connect/s3-cli#s3-connect-cli), [SDK](../../connect/s3-sdk#s3-connect-sdk) или [API](../../api#s3-api).
- Свыше 32 ГБ — только [составная загрузка](../../instructions/objects/upload-object#s3-instructions-upload-object-multipart) через [CLI](../../connect/s3-cli#s3-connect-cli), [SDK](../../connect/s3-sdk#s3-connect-sdk) или [API](../../api#s3-api).

При составной загрузке данные разделяются на несколько частей и загружаются независимо по отдельности и в любом порядке. Если передача какой-либо части не удалась, ее можно передать повторно, не затрагивая другие части. Когда все части загружены, хранилище собирает их вместе в заданном порядке и создает объект.

Преимущества составной загрузки:

- Части большого файла можно загружать параллельно, тем самым сокращая время загрузки.
- Если какая-то часть не была загружена из-за ошибки сети, ее быстрее перезагрузить, чем большой файл.
- Можно приостановить загрузку и продолжить ее позднее.
- Начать загрузку можно до того, как будет известен окончательный размер файла, т.е. можно загружать файл по мере его создания.

<info>


Ограничения на размер загружаемых файлов:

- Максимальный размер несоставного объекта или части составного объекта — 32 ГБ.
- Максимальный размер составного объекта — 320 ТБ.
- Количество частей составной загрузки — от 1 до 10000.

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

## Копирование объектов {params[number=1.2;position=prefix;anchor=s3-concepts-features-objects-copying]}

VK Object Storage позволяет создавать копии хранимых объектов. Копирование выполняется [с помощью CLI, SDK, файлового менеджера](../../instructions/objects/manage-object#s3-instructions-manage-object-copy) или [API](../../api/object#api-spec-s3-copy-object).

С помощью копирования вы можете:

- Создавать дополнительные копии объектов в том же самом или другом бакете.
- Переименовывать объекты.

  Прямое переименование объектов в бакете не поддерживается. Обойти это ограничение можно, создав копию объекта с новым именем и затем удалив исходный объект. В [файловых менеджерах](../../connect/s3-file-managers#s3-connect-file-managers) эти действия выполняются автоматически.

- Изменять метаданные объекта.

  При загрузке объекта в бакет ему присваиваются метаданные в формате ключ/значение. Единственный способ изменить их после загрузки — создать копию объекта с тем же именем, указав новые метаданные в запросе на копирование. Таким способом можно изменить пользовательские метаданные и некоторые системные метаданные, например [класс хранения](../../concepts/about#s3-concepts-about-storage-class).

- Копировать теги исходного объекта или задать новые теги новому объекту.

## Уведомления о событиях в бакете {params[number=1.3;position=prefix;anchor=s3-concepts-features-webhooks]}

VK Object Storage позволяет настроить отправку уведомлений о событиях в бакете с помощью вебхуков (webhooks). В каждом вебхуке указывается тип события и URL-адрес, на который приходит сообщение или HTTP/HTTPS-запрос, когда в бакете происходит событие указанного типа. Можно создать вебхуки для следующих типов событий:

- создание объекта;
- копирование объекта;
- удаление объекта;
- завершение составной загрузки.

Использование вебхуков позволяет:

- информировать пользователя о произошедшем в бакете событии;
- настроить обработку и конвертирование файлов после загрузки;
- настроить взаимодействие с внешними системами;
- подключить логирование для объектного хранилища.

Конфигурация вебхуков для бакета создается [через личный кабинет](../../instructions/buckets/manage-webhook#s3-instructions-manage-webhook) или [с помощью API](../../api/webhook#s3-api-webhooks).

## Маркировка объектов тегами {params[number=1.4;position=prefix;anchor=s3-concepts-features-tagging]}

Маркировка объектов (object tags) позволяет их логически группировать. Маркировка устанавливается тегами (tag).
Тег представляет собой пару ключ/значение.

<warn>


Маркировка тегами не поддерживается для бакетов.

</warn>

Ограничения:

- Для объекта с тегом:

  - У объекта может быть до 10 тегов.
  - Теги, связанные с объектами, должны иметь уникальные ключи.

- Для ключа и значения тега:

  - Длина ключа — до 128 Unicode-символов, но не более 256 байт.
  - Длина значения — до 256 Unicode-символов, но не более 528 байт.
  - Кодировка — UTF-16.
  - Ключ и значение регистрозависимы.
  - Допустимые символы — буквы латинского алфавита, цифры, пробел и символы `+`, `-`, `=`, `.`, `_`, `:`, `/`.

<!--- //* Зарезервированный префикс для ключей и значений — `aws:`, префикс `user:` используется в отчетах биллинга. -->

<warn>


Не рекомендуется использовать конфиденциальную информацию в названиях ключей и тегов.

</warn>

Теги могут добавляться к новым объектам при их загрузке или к существующим объектам.

## Использование API {params[number=1.5;position=prefix;anchor=s3-concepts-features-s3-api]}

VK Object Storage предоставляет RESTful XML [API](../../api#s3-api) для программного управления бакетами и объектами с помощью стандартных HTTP-запросов. VK Object Storage API предназначен для взаимодействия с [Amazon Web Service S3 API](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) и имеет совместимый с ним интерфейс. Для доступа к VK Object Storage API используется протокол, созданный для сервиса AWS S3.

Запросы к API вы можете передавать через [CLI](../../connect/s3-cli#s3-connect-cli), [SDK](../../connect/s3-sdk#s3-connect-sdk) или [файловые менеджеры](../../connect/s3-file-managers#s3-connect-file-managers).

Некоторые методы AWS S3 API в сервисе VK Object Storage не реализованы. Запросы для таких методов возвращают S3-совместимый ответ об ошибке `NotImplemented` в формате XML.

<details>
<summary>Методы AWS S3 API, реализованные в VK Object Storage</summary>

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Метод</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Бакет**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CreateBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создает новый бакет</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаляет бакет</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HeadBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Проверяет, существует ли бакет и есть ли у пользователя права доступа к нему</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListBuckets`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возвращает список бакетов</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketLocation`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возвращает регион бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Объект**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CopyObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создает копию существующего объекта (в том же или в другом бакете)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаляет объект из бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteObjects`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаляет несколько объектов одним запросом</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возвращает содержимое объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HeadObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возвращает метаданные объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListObjects`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возвращает до 1000 объектов. Это устаревший метод, поддерживается для совместимости</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListObjectsV2`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возвращает до 1000 объектов. Актуальный метод</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Добавляет объект в бакет</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectRange`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возвращает только указанный байтовый диапазон объекта (range-запрос)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`OptionsObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обрабатывает предварительный CORS-запрос (метод `OPTIONS`) к объекту. Возвращает заголовки разрешений</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Блокировка объектов (object lock)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectLegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возвращает текущее состояние бессрочной (legal hold) блокировки для объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возвращает информацию о текущей временной блокировке (retention) объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectLegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Устанавливает или снимает бессрочную (legal hold) блокировку объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectLockConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создает или изменяет настройки блокировок по умолчанию в бакете</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Устанавливает или обновляет временную блокировку (retention) для объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Управление доступом (ACL)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectACL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возвращает ACL (список управления доступом) объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectACL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Устанавливает ACL объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возвращает ACL бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Устанавливает ACL бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Жизненный цикл объектов (lifecycle)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketLifecycleConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возвращает конфигурацию жизненного цикла бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketLifecycleConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создает или полностью заменяет конфигурацию жизненного цикла бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketLifecycle`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаляет конфигурацию жизненного цикла бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Составная загрузка (multipart)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AbortMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Прерывает незавершенную составную загрузку и освобождает ресурсы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CompleteMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Завершает составную загрузку, собирая части в финальный объект</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CreateMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инициирует составную загрузку объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListMultipartUploads`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возвращает список текущих незавершенных составных загрузок в бакете</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListParts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возвращает список загруженных частей объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`UploadPart`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Загружает часть объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`UploadPartCopy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Загружает часть объекта, скопировав данные из существующего объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Политики владения объектами (ownership controls)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketOwnershipControls`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Устанавливает или обновляет правила, определяющие владельца загружаемых в бакет объектов</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketOwnershipControls`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаляет политики по управлению владельцем объектов в бакете</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Маркировка объектов тегами (tagging)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возвращает теги, назначенные объекту</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Присваивает или обновляет теги объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаляет теги объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Кросс-доменные запросы (CORS)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возвращает текущую конфигурацию CORS бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Устанавливает или заменяет конфигурацию CORS бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаляет конфигурацию CORS бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Уведомления**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketNotificationConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возвращает текущую конфигурацию уведомлений для бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketNotificationConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Устанавливает или обновляет конфигурацию уведомлений</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketNotificationConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаляет конфигурацию уведомлений у бакета</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Методы API, уникальные для VK Object Storage</summary>

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Метод</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CreatePrefixKey`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создает пользователя с префиксными ключами для доступа к объектам по указанному префиксу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListPrefixKeys`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возвращает список пользователей с префиксными ключами</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeletePrefixKey`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаляет префиксные ключи вместе с пользователем</p></td>
</tr>
</tbody>
</table>
</details>
