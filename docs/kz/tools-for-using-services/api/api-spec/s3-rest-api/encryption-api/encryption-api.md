# Encryption {params[number=1;position=prefix;anchor=api-spec-s3-encryption]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


Объектілерді шифрлаумен жұмыс істеуге арналған әдістер:

- [GetBucketEncryption](#api-spec-s3-get-bucket-encryption) — бакетте орнатылған шифрлау конфигурациясын алу.
- [PutBucketEncryption](#api-spec-s3-put-bucket-encryption) — бакетте объектілерді шифрлауды орнату.
- [DeleteBucketEncryption](#api-spec-s3-delete-bucket-encryption) — объектілерді шифрлауды жою.

## GetBucketEncryption {params[number=1.1;position=prefix;anchor=api-spec-s3-get-bucket-encryption]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>
`GetBucketEncryption` әдісі бакетте орнатылған шифрлау конфигурациясын қайтарады.

Сұрау мысалы:

```curl
GET /?encryption HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
x-amz-expected-bucket-owner: ExpectedBucketOwner
```

Сәтті жауап мысалы:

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

**Қате коды**

HTTP: 400. `ServerSideEncryptionConfigurationNotFoundError` қатесі — әдепкі конфигурацияның болмауы.

## PutBucketEncryption {params[number=1.2;position=prefix;anchor=api-spec-s3-put-bucket-encryption]}

`PutBucketEncryption` әдісі бакет үшін әдепкі шифрлауды орнатады. Егер шифрлау орнатылмаса, бакетке жүктеу кезінде жаңа объектілер шифрланбайды. Кілттерді генерациялау және дешифрлау KMS арқылы орындалады. Қолданылатын шифрлау алгоритмі — AES256.

Сұрау мысалы:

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

**Path параметрлері**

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
<th class="tableblock halign-left valign-top">Міндетті</th>
<th class="tableblock halign-left valign-top">Деректер түрі</th>
<th class="tableblock halign-left valign-top">Мәні</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Bucket</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Иә</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">bucket-name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> <!--- ПУСТАЯ ЯЧЕЙКА  ---></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> <!--- ПУСТАЯ ЯЧЕЙКА  ---></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">SSEAlgorithm</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Иә</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">enum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">AES256</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сақтау кезінде қолданылатын сервер жағындағы шифрлау алгоритмі. Тақырып қосылғанда, бакетте сақталған объект сервер жағында шифрланған болуы тиіс</p></td>
</tr>
</tbody>
</table>

**Жауап коды**

HTTP: 200 OK.

## DeleteBucketEncryption {params[number=1.3;position=prefix;anchor=api-spec-s3-delete-bucket-encryption]}

`DeleteBucketEncryption` әдісі, егер ол берілген болса, бакетте орнатылған объектілерді шифрлау конфигурациясын жояды.

Сұрау мысалы:

```curl
DELETE /?encryption HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
x-amz-expected-bucket-owner: ExpectedBucketOwner
```

**Жауап коды**

HTTP: 204 No Content — сервер сұрауды сәтті өңдеді.
