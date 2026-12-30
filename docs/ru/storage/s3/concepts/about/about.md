# Введение {params[number=1;position=prefix;anchor=s3-concepts-about]}

VK Object Storage — это [объектное хранилище данных](../../../../computing/iaas/concepts/data-storage/storage-types#iaas-concepts-storage-types), основанное на протоколе S3. Оно подходит для хранения данных большого объема, к которым нечасто обращаются. Работать с VK Object Storage можно в личном кабинете VK Cloud, с помощью интерфейса командной строки AWS CLI, а также ряда [других инструментов](#s3-concepts-about-tools).

VK Object Storage отличает:

- низкая стоимость хранения данных в сравнении с другими [типами хранилищ](../../../../computing/iaas/concepts/data-storage/storage-types#iaas-concepts-storage-types) в VK Cloud;
- высокая масштабируемость и доступность;
- простота интеграции с приложениями.

Данные в VK Object Storage хранятся в [бакетах](#s3-concepts-about-bucket) в виде независимых [объектов](#s3-concepts-about-object) и их [метаданных](#s3-concepts-about-metadata).

## Бакет {params[number=1.1;position=prefix;anchor=s3-concepts-about-bucket]}

*Бакет* — это контейнер для хранения [объектов](#s3-concepts-about-object). В бакет может быть загружено любое количество объектов. Общий объем объектов в бакете также неограничен. Пользователь, создавший бакет, получает полные права доступа к бакету и объектам в нем и может делиться этими правами с другими.

У каждого бакета есть имя, которое используется для доступа к объектам внутри него. Имя должно удовлетворять определенным [требованиям](#s3-concepts-about-bucket-naming). После создания бакета изменить его имя нельзя.

В проекте можно создать [несколько бакетов](../../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-s3), но нельзя вложить один бакет в другой. Внутри каждого бакета можно построить иерархию директорий. Для этого к именам объектов нужно добавить [префиксы](#s3-concepts-about-object-key), которые VK Object Storage интерпретирует как имена директорий.

Бакет можно использовать для хостинга статических сайтов, [привязав к нему свой домен](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-domain), а также в [сервисе CDN в качестве источника](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-cdn).

В VK Object Storage поддерживаются:

- [автоматическое удаление](../../concepts/lifecycle#s3-concepts-lifecycle) объектов из бакета по заданным правилам;
- [настройка уведомлений](../../concepts/features#s3-concepts-features-webhooks) о событиях в бакете;
- [синхронизация](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-sync) содержимого бакета и локальной директории;
- кросс-доменные запросы ресурсов в бакете по технологии [CORS](../../instructions/access-management/cors#s3-instructions-cors).

### Правила именования бакетов {params[number=1.1.1;position=prefix;anchor=s3-concepts-about-bucket-naming]}

Имя бакета должно:

- быть уникальным для всего сервиса VK Object Storage.
- содержать от 3 до 63 символов.
- начинаться и заканчиваться буквой или цифрой.
- состоять только из строчных латинских букв, цифр и символов: `.`, `-`.

  Для лучшей совместимости рекомендуется избегать использования точек (`.`) в именах бакетов. Если включить точки в имя сегмента, вы не сможете использовать адресацию в стиле виртуального хоста через HTTPS, если не выполните собственную проверку сертификата. Это связано с тем, что сертификаты безопасности, используемые для виртуального хостинга бакетов, не работают для бакетов с точками в их именах.

  Это ограничение не влияет на сегменты, используемые для статического хостинга веб-сайтов, поскольку статический хостинг веб-сайтов доступен только через HTTP.

Имя бакета не должно:

- совпадать с именем других бакетов сервиса VK Object Storage.
- начинаться с префикса `xn--`.
- начинаться или заканчиваться символами `-` и `.`.
- содержать подряд две точки `..`, дефис и точку `-.`, точку и дефис `.-`.

  Примеры: `my..bucket`, `my-.bucket`, `my.-bucket`.

- иметь формат IP-адреса или схожий с ним, например `192.168.5.4`.

Имя бакета содержится в URL-адресах находящихся в нем объектов, поэтому не используйте в имени конфиденциальную информацию. Она будет отображаться в ссылке на объект, если вы предоставите публичный доступ к нему.

<details>
<summary>Примеры имен бакетов, соответствующих рекомендуемым правилам</summary>


- `docexamplebucket1`
- `log-delivery-march-2020`
- `my-hosted-content`
</details>

<details>
<summary>Примеры недопустимых имен бакетов</summary>


- `doc_example_bucket` (содержит символы подчеркивания)
- `DocExampleBucket` (содержит прописные буквы)
- `doc-example-bucket-` (заканчивается дефисом)
</details>

## Объект {params[number=1.2;position=prefix;anchor=s3-concepts-about-object]}

*Объект* — это файл, загруженный в хранилище, и его [метаданные](#s3-concepts-about-metadata). Файл может быть любого формата, например: медиафайл, резервная копия, массив данных BigData.

Объекты в VK Object Storage хранятся в [бакетах](#s3-concepts-about-bucket). В зависимости от размера файла используется [стандартная или составная загрузка](../../concepts/features#s3-concepts-features-object-uploading) объекта в бакет.

При загрузке объекта ему назначаются:

- [ключ объекта](#s3-concepts-about-object-key) — специальный идентификатор, по которому осуществляется доступ к объекту;
- [метаданные](#s3-concepts-about-metadata), описывающие свойства объекта;
- [уровень доступа](../../instructions/objects/manage-object#s3-instructions-manage-object-access);
- [класс хранения](#s3-concepts-about-storage-class).

Наряду с операциями загрузки, скачивания, копирования и удаления объектов в VK Object Storage поддерживаются:

- [изменение уровня доступа](../../instructions/objects/manage-object#s3-instructions-manage-object-access) для объекта;
- предоставление доступа к объекту по [подписанной ссылке](../../instructions/access-management/signed-url#s3-instructions-signed-url);
- временная и постоянная [блокировка](../../concepts/objects-lock#s3-concepts-object-lock) объекта от удаления или перезаписи.

## Ключ объекта {params[number=1.3;position=prefix;anchor=s3-concepts-about-object-key]}

*Ключ объекта* — это комбинация имени объекта и префиксов к имени. Префиксы отделяются друг от друга и от имени объекта разделителем `/`. Префиксы необязательны, но позволяют организовывать структуру хранения объектов для более удобной их идентификации.

Модель данных VK Object Storage представляет собой плоскую структуру: вы создаете бакет, в котором хранятся объекты. Нет иерархии вложенных бакетов. Однако если в ключе указаны префиксы к имени объекта, VK Object Storage будет использовать их как имена директорий в бакете. Например, для объекта с ключом `photos/myphoto1.jpg` префиксом будет `photos/`. Если будет загружен новый объект с ключом `photos/myphoto2.jpg`, то они будут объединены общим префиксом `photos/`. Для удобства пользователя в [файловых менеджерах](../../connect/s3-file-managers#s3-connect-file-managers) и личном кабинете VK Cloud объекты `photos/myphoto1.jpg` и `photos/myphoto2.jpg` будут отображаться как файлы `myphoto1.jpg` и `myphoto2.jpg` в директории `photos/`.

При выборе имени объекта и префиксов рекомендуется следовать приведенным ниже правилам.

### Рекомендации по созданию ключа объекта {params[number=1.3.1;position=prefix;anchor=s3-concepts-about-object-key-rules]}

Ключ объекта состоит из символов Юникод. Длина ключа в кодировке UTF-8 — не более 1024 байт.

В ключе объекта вы можете использовать любой символ Юникод. Однако некоторые символы могут вызвать проблемы с рядом приложений и веб-протоколов. Чтобы избежать проблем, следуйте рекомендациям:  

- В ключе объекта рекомендуется использовать только латинские буквы, цифры и спецсимволы `/`, `!`, `-`, `_`, `.`, `*`, `'`, `(`, `)`. Символ `/` отделяет друг от друга префиксы и имя объекта.
- Ключ объекта не должен:

  - заканчиваться косой чертой `/`;
  - содержать две точки подряд: `..`;
  - состоять только из одной точки: `.`;
  - состоять только из пробела или содержать ведущие или завершающие пробелы.

- В ключе объекта не рекомендуется использовать приведенные ниже символы. Некоторые из них нуждаются в кодировании при их использовании в URL-адресах, а некоторые являются непечатаемыми и могут не обрабатываться вашим браузером. Чтобы обеспечить корректную адресацию объекта с такими символами в ключе, требуется дополнительная обработка ключа объекта в коде.

  Нежелательные символы:

  - спецсимволы `$`, `&`, `@`, `=`, `;`, `:`, `+`, `\`, `%`, `,`, `?`, `#`;
  - символы с ASCII-кодами `00h`–`1Fh` (десятичные коды `0`–`31`);
  - символ `DEL` с ASCII-кодом `7Fh` (десятичный код `127`);
  - пробел, так как в некоторых случаях могут быть потеряны значимые последовательности пробелов, особенно при наличии нескольких пробелов;
  - все невидимые символы Юникод.

<details>
<summary>Примеры ключей объектов, соответствующих рекомендациям</summary>


- `Development/Projects.xls`
- `Finance/statement1.pdf`
- `Finance/taxdocument.pdf`
- `s3-dg.pdf`

На основе префиксов `Development/` и `Finance/` VK Object Storage создаст директории в бакете. Открыв директорию `Development`, вы увидите в ней объект `Projects.xlsx`, в директории `Finance` найдете объекты `statement1.pdf` и `taxdocument.pdf`. Имя `s3-dg.pdf` не имеет префикса, поэтому этот объект будет размещаться на корневом уровне бакета.
</details>

## Метаданные объекта {params[number=1.4;position=prefix;anchor=s3-concepts-about-metadata]}

У каждого объекта VK Object Storage есть *метаданные*. Это пары ключ/значение, описывающие свойства объекта. Различают метаданные, присваиваемые сервисом (например, класс хранения или дата создания), и пользовательские метаданные. Некоторые сервисные метаданные доступны пользователю для управления, в частности класс хранения объекта.

Вы можете установить метаданные объекта во время его загрузки. После загрузки напрямую изменить метаданные объекта нельзя. Единственный способ сделать это — [скопировать](../../instructions/objects/manage-object#s3-instructions-manage-object-copy) объект. При копировании нужно указать ключ объекта одновременно в качестве источника и цели и задать для копии новые метаданные. Таким способом вы можете изменить:

- пользовательские метаданные,
- системные метаданные, управляемые пользователем, например класс хранения.

Метаданные, управляемые сервисом, при этом будут сброшены. Например, будет сброшена дата создания объекта.

## Лимиты {params[number=1.5;position=prefix;anchor=s3-concepts-about-limits]}


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 10%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Лимит</th>
<th class="tableblock halign-left valign-top">Комментарий</th>
<th class="tableblock halign-left valign-top">Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество аккаунтов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество бакетов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество объектов в бакете</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер одного файла</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">32 ГБ для обычного файла, 320 ТБ для составной загрузки</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер одного бакета</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Рейт-лимит: обычные запросы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1000 запросов/с</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">не ограничено, максимальное известное значение среди всех проектов: 9000 запросов/с</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Рейт-лимит: запросы на листинг</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">250 запросов/с</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">не ограничено, максимальное известное значение среди всех проектов: 500 запросов/с</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество lifecycle-правил</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

## Инструменты работы с хранилищем {params[number=1.6;position=prefix;anchor=s3-concepts-about-tools]}

Для работы с объектным хранилищем VK Object Storage доступны следующие инструменты:

- [Личный кабинет](https://msk.cloud.vk.ru/app/) VK Cloud.
- [Интерфейсы командной строки](../../connect/s3-cli#s3-connect-cli): AWS CLI, s3cmd CLI.
- [Файловые менеджеры](../../connect/s3-file-managers#s3-connect-file-managers): CyberDuck, WinSCP, Диск-О:, s3fs.
- [Наборы инструментов разработчика](../../connect/s3-sdk#s3-connect-sdk): SDK для Java, .NET, JavaScript, Ruby, Python (Boto), PHP, Go, AWS-инструменты для PowerShell, Mobile SDK для iOS и Android.
- [VK Object Storage API](../../api#s3-api).

## Классы хранения {params[number=1.7;position=prefix;anchor=s3-concepts-about-storage-class]}

Классы хранения отличаются назначением и [стоимостью хранения](https://cloud.vk.ru/pricelist) данных и доступны для бакетов, объектов и составных загрузок. В VK Object Storage поддерживается несколько классов хранения:

- `Hotbox` — для хранения и быстрой раздачи большого количества файлов для высоконагруженных сайтов, приложений, медиасервисов, онлайн-СМИ, сайтов с многопользовательским контентом и мобильных приложений. В API обозначается названием `STANDARD`.
- `Icebox` — для редко используемых данных: бэкапов, логов, медиаконтента, научных, статистических данных, а также рабочих архивов. В API обозначается названием `STANDARD_IA`.

- `BackupBucket` (только для бакетов) — для [резервных копий инстансов](../../../../storage/backups#cloud-backup), созданных как автоматически, так и вручную. Бакеты такого класса нельзя самостоятельно создать или удалить. После удаления резервных копий бакет BackupBucket может остаться пустым. Он необходим объектному хранилищу для дальнейшей работы с планами резервного копирования в проекте. В API обозначается названием `BACKUP`.

## Шифрование подключения к хранилищу {params[number=1.8;position=prefix;anchor=s3-concepts-about-connect]}

Подключение к VK Object Storage возможно как с шифрованием (протоколы TLS 1.2 и TLS 1.3), так и без него.

Шифры TLS 1.2 (`ssl_ciphers`):

- `ECDHE-ECDSA-AES128-GCM-SHA256`,
- `ECDHE-ECDSA-AES256-GCM-SHA384`,
- `ECDHE-RSA-AES128-GCM-SHA256`,
- `ECDHE-RSA-AES256-GCM-SHA384`,
- `ECDHE-ECDSA-CHACHA20-POLY1305`,
- `ECDHE-RSA-CHACHA20-POLY1305`.

Шифры TLS 1.3 (`ssl_conf_command Ciphersuites`):

- `TLS_AES_128_GCM_SHA256`,
- `TLS_AES_256_GCM_SHA384`,
- `TLS_CHACHA20_POLY1305_SHA256`.