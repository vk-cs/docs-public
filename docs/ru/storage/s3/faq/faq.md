# Вопросы и ответы {params[number=1;position=prefix;anchor=s3-faq]}

<details>
<summary>Какой лимит запросов в VK Object Storage?</summary>

Ограничение на количество запросов к бакету:

- Обычные запросы — не более 1000 запросов в секунду.
- Запросы на листинг — не более 250 запросов в секунду.

Лимит запросов установлен отдельно для каждого бакета. Если количество запросов превысило лимит, сервис вернет HTTP-код ответа `503`.

Подробнее о [лимитах сервиса VK Object Storage](../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-s3).
</details>

<details>
<summary>Как посмотреть общий размер бакета VK Object Storage?</summary>

Общий размер бакета можно посмотреть с помощью AWS CLI:

1. Установите и настройте [AWS CLI](../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. В консоли выполните команду:

   ```console
   aws s3 ls s3://<ИМЯ_БАКЕТА> --summarize --human-readable --recursive --endpoint-url <ENDPOINT_URL>
   ```
   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, общий размер которого нужно посмотреть.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   Общий размер бакета будет указан в ответе команды в поле `Total Size`.
</details>

<details>
<summary>Можно ли восстановить удаленные объекты и бакеты?</summary>

Объекты и бакеты удаляются безвозвратно. Их нельзя восстановить даже через техническую поддержку.

Для защиты объектов от удаления, воспользуйтесь [версионированием](../concepts/versioning#s3-concepts-versioning) и [блокировкой объектов](../concepts/objects-lock#s3-concepts-object-lock). 
</details>

<details>
<summary>Поддерживается ли версионирование объектов?</summary>

Да, поддерживается. [Подробнее о версионировании объектов в бакетах VK Object Storage](../concepts/versioning#s3-concepts-versioning).
</details>

<details>
<summary>Какие методы AWS S3 API поддерживает VK Object Storage?</summary>


Список реализованных методов AWS S3 API приведен в разделе [Использование API](../concepts/features#s3-concepts-features-s3-api).

Методы AWS S3 API, которые не реализованы в сервисе VK Object Storage, возвращают S3-совместимый ответ об ошибке `NotImplemented` в формате XML.
</details>

<details>
<summary>Как управлять доступом к бакетам и объектам?</summary>


Чтобы управлять доступом пользователей к бакетам и объектам, [настройте](../instructions/access-management/bucket-policy#s3-instructions-bucket-policy) политики доступа. При необходимости дополнительно [настройте](../instructions/access-management/acl#s3-instructions-acl) ACL.

Для доступа к бакетам и объектам с помощью API, CLI или Terraform [создайте](../instructions/access-management/access-keys#s3-instructions-access-keys) аккаунт VK Object Storage и ключи доступа.
</details>

<details>
<summary>Можно ли ограничить доступ к отдельной директории в бакете?</summary>

Да, можно. Такой доступ настраивается для объектов с определенным префиксом:

- [добавьте](../instructions/access-management/bucket-keys#s3-instructions-bucket-keys) префиксный ключ и используйте его вместо аккаунта VK Object Storage;
- [настройте](../instructions/access-management/bucket-policy#s3-instructions-bucket-policy) политики доступа.
</details>

<details>
<summary>Можно ли сделать резервную копию объектов бакета?</summary>

Да, можно. Чтобы сделать резервную копию объектов бакета, создайте еще один бакет и скопируйте в него все объекты исходного бакета, например, с помощью [AWS CLI](../instructions/objects/manage-object#s3-instructions-manage-object-copy) или [файлового менеджера](../connect/s3-file-managers#s3-connect-file-managers).

Резервное копирование данных выполняется с помощью функций VK Object Storage и не предоставляется как отдельный сервис.
</details>

<details>
<summary>Как установить SSL-сертификат на бакет?</summary>

Чтобы установить SSL-сертификат, обратитесь в [техническую поддержку](/ru/contacts):


- Для установки сертификата [Let’s Encrypt](https://letsencrypt.org/ru) укажите в запросе имя или идентификатор бакета и домен, к которому он привязан. 
- Для установки своего SSL-сертификата укажите в запросе имя или идентификатор бакета, домен, к которому он привязан, и добавьте к запросу архив с сертификатом и приватным ключом. Имя домена, к которому привязан бакет, должно быть в формате RFC 1123.

  [Как просмотреть информацию о бакете](../instructions/buckets/manage-bucket#s3-instructions-manage-bucket).
</details>

<details>
<summary>Можно ли выпустить SSL-сертификаты для нескольких доменных имен, привязанных к бакету?</summary>


Да, для каждого домена выпускается отдельный сертификат.
</details>

<details>
<summary>Какие данные можно хранить в объектном хранилище?</summary>

В объектном хранилище можно хранить данные в любом формате, например, медиафайлы, резервные копии, массивы данных BigData, логи.
</details>

<details>
<summary>Какие файловые менеджеры можно использовать для управления объектным хранилищем?</summary>

Поддерживаемые файловые менеджеры:

- [CyberDuck](../connect/s3-file-managers#s3-connect-file-managers-cyberduck),
- [WinSCP](../connect/s3-file-managers#s3-connect-file-managers-winscp),
- [Диск-О:](../connect/s3-file-managers#s3-connect-file-managers-disk-o),
- [s3fs](../connect/s3-file-managers#s3-connect-file-managers-s3fs).
</details>

<details>
<summary>От чего зависит стоимость объектного хранилища?</summary>

На стоимость объектного хранилища влияет:

- объем исходящего трафика;
- количество данных в хранилище.

Входящий трафик и пустые бакеты не тарифицируются. Оплата рассчитывается посекундно и снимается за каждый текущий расчетный период.

Чтобы оптимизировать расходы, выберите наиболее подходящий [класс хранения](../concepts/about#s3-concepts-about-storage-class). Если к объектам бакета нужен частый доступ, используйте класс хранения `Hotbox`. Если же нужно хранить значительный объем данных с редким доступом к ним, используйте класс хранения `Icebox`. Актуальные цены размещены в [прайс-листе](https://cloud.vk.ru/pricelist).
</details>

<details>
<summary>Сколько бакетов можно создать в одном проекте?</summary>

В одном проекте можно создать не более 100 бакетов.

Подробнее о [лимитах сервиса VK Object Storage](../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-s3).
</details>

<details>
<summary>Сколько объектов может содержать бакет?</summary>

На количество объектов в бакете ограничений нет.

Подробнее о [лимитах сервиса VK Object Storage](../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-s3).
</details>

<details>
<summary>Сколько объектов из бакета можно запросить в одном запросе к VK Object Storage?</summary>


1000 объектов.

Подробнее о [лимитах сервиса VK Object Storage](../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-s3).
</details>

<details>
<summary>Есть ли ограничения на количество потоков при составной загрузке объектов?</summary>


При [составной загрузке объектов](../concepts/features#s3-concepts-features-object-uploading) таких ограничений нет, но не рекомендуется разделять объект на части максимального размера (32 ГБ). Разделяйте объекты на части по 20–200 МБ.
</details>

<details>
<summary>Сколько аккаунтов можно создать в VK Object Storage?</summary>

В одном проекте можно создать не более 25 аккаунтов.

Подробнее о [лимитах сервиса VK Object Storage](../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-s3).
</details>

<details>
<summary>Какие есть типы хранения?</summary>

Поддерживается три класса хранения: `Hotbox`, `Icebox` и `BackupBucket`.

Подробнее о [классах хранения бакета](../concepts/about#s3-concepts-about-storage-class).
</details>

<details>
<summary>Можно ли загружать объекты более 2 ТБ?</summary>

Да, но только с помощью [составной загрузки](../instructions/objects/upload-object#s3-instructions-upload-object-multipart). Для объектов, размер которых больше 32 ГБ, другие способы загрузки в бакет недоступны.
</details>

<details>
<summary>Есть ли зависимость между количеством объектов в бакете и скоростью загрузки туда новых объектов?</summary>

Такой зависимости нет. Скорость загрузки зависит только от пропускной способности провайдера.
</details>

<details>
<summary>Какая в VK Object Storage скорость загрузки объектов в бакет?</summary>


Скорость загрузки объектов в бакет зависит от пропускной способности провайдера. В общем случае можно ориентироваться на следующие значения в рамках потока:

- около 100 Мбит/с для объекта размером 1 ГБ;
- 80–100 Мбит/с для набора объектов по 3 МБ.
</details>

<details>
<summary>Можно ли получить журнал действий?</summary>

Да, можно. Чтобы получить журнал действий для диагностики проблем или проверки начислений, обратитесь в [техническую поддержку](/ru/contacts).
</details>

<details>
<summary>Наследует ли объект права доступа от бакета?</summary>


Нет, в сервисе VK Object Storage нет наследования прав доступа от бакета к объекту.

Подробнее о [назначении прав доступа к объекту](../concepts/access/s3-acl#s3-concepts-acl).
</details>

<details>
<summary>Как изменить уровень доступа ко всем объектам в бакете?</summary>

Чтобы [изменить](../instructions/objects/manage-object#s3-instructions-manage-object-access) уровень доступа ко всем объектам в бакете или в его директории:

- В личном кабинете VK Cloud: выберите все объекты или директории с помощью флажков.
- С помощью AWS CLI: используйте параметр `--recursive`.
</details>

<details>
<summary>Как защитить данные в бакете от изменения при резервном копировании?</summary>


Используйте механизм [блокировки удаления объектов](../instructions/objects/object-lock#s3-instructions-object-lock). Сервисному аккаунту для резервного копирования [выдайте права](../instructions/access-management/acl#s3-instructions-acl) только на запись данных.
</details>

<details>
<summary>Oт чего зависит скорость загрузки в объектное хранилище VK Object Storage?</summary>


Скорость зависит от пропускной способности вашего канала и способа загрузки. Чтобы ускорить загрузку больших файлов или множества небольших файлов, используйте [составную загрузку](../instructions/objects/upload-object#s3-instructions-upload-object-multipart).
</details>

<details>
<summary>Как скачать объекты VK Object Storage не заходя в личный кабинет?</summary>


- Используйте S3-клиенты. Пример: AWS CLI, Cyberduck, S3 Browser и другие.
- [Сгенерируйте](../instructions/access-management/signed-url#s3-instructions-signed-url) Pre-signed URL на объект. Это временная ссылка, которая позволяет получить доступ к объекту в VK Object Storage без необходимости аутентификации.
- [Настройте](../instructions/manage-static-site#s3-instructions-manage-static-site) статический хостинг. Это делает объекты в бакете доступными через HTTP(S), как если бы они были частью веб-сайта.
</details>

<details>
<summary>Какой максимальный размер метаданных объекта?</summary>

Максимальный размер [метаданных объекта](../concepts/about#s3-concepts-about-object-key-rules) — 2048 байт. Подробнее о метаданных и работе с ними в [официальной документации Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingMetadata.html).
</details>

<details>
<summary>Я установил правила жизненного цикла объектов в бакете. Как часто будет проходить очистка?</summary>


Правила [жизненного цикла](../concepts/lifecycle#s3-concepts-lifecycle) применяются ежедневно. Для объекта правило жизненного цикла устанавливается:

- при его добавлении в бакет с уже указанным жизненным циклом;
- при добавлении правил жизненного цикла для бакета, в котором объект расположен.

Объекты удаляются в фоновом режиме: они становятся недоступны по достижении заданного времени и удаляются в порядке очереди. 

Если у объекта задано не время удаления, а количество дней после загрузки, например, 7 дней, то объект станет недоступным через 7 полных дней (168 часов) с момента применения правила и будет удален в течение следующих суток. Если очередь на выполнение операций жизненного цикла большая, удаление может занять больше времени.
</details>

<details>
<summary>Какое время жизни у ключей доступа аккаунта VK Object Storage?</summary>


Время жизни ключа доступа не ограничено. Ключ действует до тех пор, пока вы его не [деактивируете](../instructions/access-management/access-keys#s3-instructions-access-keys-deactivate-access-key) или не [удалите](../instructions/access-management/access-keys#s3-instructions-access-keys-delete-access-key) вручную. В целях безопасности рекомендуется периодически проводить ротацию ключей.
</details>

<details>
<summary>Можно ли посмотреть детализацию расходов по отдельным бакетам?</summary>


Нет, детализация затрат по отдельным бакетам недоступна. В разделе **Баланс и платежи** отображается общая стоимость использования сервиса VK Object Storage.
</details>