# Encryption {params[number=1;position=prefix;anchor=api-spec-s3-encryption]}


Методы для работы с шифрованием объектов:

- [GetBucketEncryption](#api-spec-s3-get-bucket-encryption) — получить конфигурацию шифрования, установленную на бакет.
- [PutBucketEncryption](#api-spec-s3-put-bucket-encryption) — установить шифрование объектов на бакет.
- [DeleteBucketEncryption](#api-spec-s3-delete-bucket-encryption) — удалить шифрование объектов.

## GetBucketEncryption {params[number=1.1;position=prefix;anchor=api-spec-s3-get-bucket-encryption]}

Метод `GetBucketEncryption` возвращает конфигурацию шифрования, установленную на бакет.

Пример запроса:

```curl
GET /?encryption HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
x-amz-expected-bucket-owner: ExpectedBucketOwner
```

Пример успешного ответа:

```curl
HTTP/1.1 200
<?xml version="1.0" encoding="UTF-8"?>
<ServerSideEncryptionConfiguration>
   <Rule>
      <ApplyServerSideEncryptionByDefault>
         <KMSMasterKeyID>string</KMSMasterKeyID>
         <SSEAlgorithm>string</SSEAlgorithm>
      </ApplyServerSideEncryptionByDefault>
      <BucketKeyEnabled>boolean</BucketKeyEnabled>
   </Rule>
   ...
</ServerSideEncryptionConfiguration>
```

**Код ошибки**

HTTP: 400. Ошибка `ServerSideEncryptionConfigurationNotFoundError` — отсутствие конфигурации по умолчанию.

## PutBucketEncryption {params[number=1.2;position=prefix;anchor=api-spec-s3-put-bucket-encryption]}

Метод `PutBucketEncryption` устанавливает шифрование для бакета по умолчанию. Если шифрование не устанавливало, новые объекты при загрузке в бакет не шифруются. Генерация и расшифровка ключей производится KMS. Используемый алгоритм шифрования AES256.

Пример запроса:

```curl
PUT /?encryption HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
Content-MD5: ContentMD5
x-amz-sdk-checksum-algorithm: ChecksumAlgorithm
x-amz-expected-bucket-owner: ExpectedBucketOwner
<?xml version="1.0" encoding="UTF-8"?>
<ServerSideEncryptionConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
					      <Rule>
                  <ApplyServerSideEncryptionByDefault>
                     <SSEAlgorithm>AES256</SSEAlgorithm>
                  </ApplyServerSideEncryptionByDefault>
               </Rule>
            </ServerSideEncryptionConfiguration>
```

**Path параметры**

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 42.8572%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
<th class="tableblock halign-left valign-top">Тип данных</th>
<th class="tableblock halign-left valign-top">Значение</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Bucket</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Да</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">bucket-name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя бакета</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя бакета, для которого устанавливается шифрование объектов по умолчанию</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">SSEAlgorithm</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Да</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">enum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">AES256</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Алгоритм шифрования на стороне сервера, используемый при хранении. При добавлении заголовка объект, сохраненный в бакете, должен быть зашифрован на стороне сервера</p></td>
</tr>
</tbody>
</table>

**Код ответа**

HTTP: 200 OK.

## DeleteBucketEncryption {params[number=1.3;position=prefix;anchor=api-spec-s3-delete-bucket-encryption]}

Метод `DeleteBucketEncryption` удаляет установленную на бакет конфигурацию шифрования объектов, если она задана.

Пример запроса:

```curl
DELETE /?encryption HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
x-amz-expected-bucket-owner: ExpectedBucketOwner
```

**Код ответа**

HTTP: 204 No Content — сервер успешно обработал запрос.
