# Шифрование объектов {params[number=1;position=prefix;anchor=s3-concepts-encryption]}

VK Object Storage может шифровать объекты на стороне сервера (Server-Side Encryption, SSE): перед записью в хранилище выполняется шифрование алгоритмом AES-256, а перед скачиванием — дешифрование.

Шифрование выполняется только при создании нового объекта, а именно:
- обычная загрузка;
- составная загрузка;
- создание копии уже загруженного объекта.

Объекты размером меньше 21 байта не шифруются независимо от параметров шифрования.

Используются два режима шифрования:

- SSE-S3 — шифрование ключами, которыми управляет VK Object Storage без участия пользователя. Для SSE-S3 доступно два способа зашифровать объект:

    - Шифрование отдельных объектов с ручным указанием параметров шифрования при [загрузке](../../instructions/objects/upload-object#s3-instructions-upload-object) в хранилище или [копировании](../../instructions/objects/manage-object#s3-instructions-manage-object-copy).
    - Шифрования по умолчанию, [включенное](../../instructions/buckets/manage-encryption#s3-instructions-manage-encryption) для всех новых объектов в бакете при их [загрузке](../../instructions/objects/upload-object#s3-instructions-upload-object) в хранилище или [копировании](../../instructions/objects/manage-object#s3-instructions-manage-object-copy). Параметры шифрования указывать не нужно, они применяются автоматически.

      <warn>

      
      Включение шифрования по умолчанию не повлияет на уже загруженные в бакет объекты. Если объект был зашифрован, он продолжит использовать тот же ключевой материал. Если объект не был зашифрован, то он останется без шифрования.
      

      </warn>

- SSE-C — только ручное шифрование собственными ключами. Пользователь самостоятельно управляет ключами шифрования и обеспечивает их хранение. Шифрование по умолчанию на уровне бакета недоступно. Ключ нужно передавать в каждом запросе: при [загрузке](../../instructions/objects/upload-object#s3-instructions-upload-object), [копировании](../../instructions/objects/manage-object#s3-instructions-manage-object-copy), [чтении](../../instructions/objects/manage-object#s3-instructions-manage-object-download) объекта или [просмотре](../../instructions/objects/manage-object#s3-instructions-manage-object-view) его метаданных.

## Процессы шифрования и дешифрования {params[number=1.1;position=prefix;anchor=s3-concepts-encryption-process]}

### SSE-S3 {params[number=1.1.1;position=prefix;anchor=s3-concepts-encryption-process-sse-s3]}

В режиме SSE-S3 используется двухуровневая схема шифрования (envelope encryption): содержимое объекта шифруется ключом данных DEK (Data Encryption Key), а сам DEK — ключом шифрования ключей KEK (Key Encryption Key).

При загрузке или копировании объекта процесс устроен так:

1. В бакет VK Object Storage загружается новый файл или копируется существующий.
1. Генерируется случайный симметричный ключ DEK, которым шифруется содержимое файла по алгоритму AES-256. При составной загрузке все части объекта шифруются одним ключом.
1. VK Object Storage создает в бакете объект с зашифрованным содержимым загруженного файла.
1. Симметричный ключ DEK шифруется ключом шифрования KEK, которым управляет VK Object Storage самостоятельно по внутренним правилам.
1. VK Object Storage сохраняет ключи:

    - KEK хранится в отдельном изолированном сервисе управления ключами. VK Object Storage обращается к этому сервису для шифрования и дешифрования DEK. Сам KEK в VK Object Storage не передается.
    - DEK хранится в зашифрованном виде вместе с объектом и недоступен пользователю.

   Прямого доступа ни к KEK, ни к DEK у пользователя нет.

При запросе на чтение объекта в режиме SSE-S3 выполняется обратный процесс:

1. VK Object Storage с помощью ключа шифрования KEK дешифрует ключ DEK.
1. Полученный DEK используется для дешифрования содержимого объекта.
1. Пользователю отдается дешифрованное содержимое.

### SSE-C {params[number=1.1.2;position=prefix;anchor=s3-concepts-encryption-process-sse-c]}

При загрузке нового или копировании существующего объекта в режиме SSE-C: 

1. В бакет VK Object Storage загружается новый файл или копируется существующий. При загрузке передается также ключ шифрования.
1. Указанный ключ используется для шифрования по алгоритму AES-256. При составной загрузке все части объекта шифруются этим же ключом.
1. VK Object Storage создает в бакете объект с зашифрованным содержимым загруженного файла.

При запросе на чтение объекта в режиме SSE-C выполняется обратный процесс:

1. VK Object Storage с помощью указанного ключа шифрования дешифрует содержимое объекта.
1. Пользователю отдается дешифрованное содержимое.

## Возможности режимов шифрования {params[number=1.2;position=prefix;anchor=s3-concepts-encryption-capabilities]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Характеристика</th>
<th class="tableblock halign-left valign-top">SSE-S3</th>
<th class="tableblock halign-left valign-top">SSE-C</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Управление ключами</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ключами управляет VK Object Storage, их хранение в зоне ответственности сервиса. Пользователь не имеет доступа к управлению ключами и не может использовать собственные ключи</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пользователь управляет ключами самостоятельно, в том числе обеспечивает их хранение. При утере ключа доступ к содержимому будет безвозвратно утерян</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Протокол запросов к объектам</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">HTTP и HTTPS</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Только HTTPS</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дешифрование содержимого</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Выполняется для всех пользователей, которые имеют доступ на чтение</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Выполняется только при указании ключа шифрования</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шифрование содержимого</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Выполняется, если в запросе явно переданы параметры шифрования SSE-S3 или для бакета включено шифрование по умолчанию. В последнем случае шифруются все загружаемые объекты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Выполняется только при указании ключа шифрования. Шифрование по умолчанию на уровне бакета не поддерживается</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ротация ключей</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ротация ключей не предусмотрена. Ключ DEK выдается один раз при загрузке файла, а ключом KEK управляет отдельный изолированный сервис управления ключами</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ротация не предусмотрена. Единственный способ обновить ключ шифрования — заново загрузить файл, зашифрованный новым ключом</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Когда использовать</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Когда недопустимо хранение данных в открытом виде, например для соблюдения требований комплаенса или регулирующих организаций</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Когда нужен больший контроль над ключами, например для более гибкого разграничения доступа к содержимому зашифрованных объектов. Режим предполагает более сложную настройку и интеграцию</p></td>
</tr>
</tbody>
</table>
