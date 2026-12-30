# ACL {params[number=1;position=prefix;anchor=api-spec-s3-acl]}



ACL (Access Control List, список управления доступом) позволяет контролировать, каким пользователям какие разрешены операции в сервисе VK Object Storage. Каждый бакет и объект имеет свой ACL, в котором перечислены [получатели прав доступа](#api-spec-s3-acl-permittees) и предоставленные им [разрешения](#api-spec-s3-acl-permissions).

Доступны следующие методы API для операций с ACL бакетов и объектов:

- [GetBucketACL](#api-spec-s3-get-bucket-acl) — Получить ACL бакета.
- [PutBucketACL](#api-spec-s3-put-bucket-acl) — Установить ACL бакета.
- [GetObjectACL](#api-spec-s3-get-object-acl) — Получить ACL объекта.
- [PutObjectACL](#api-spec-s3-put-object-acl) — Установить ACL объекта.

Устанавливать ACL можно как при создании бакета или загрузке объекта, так и после. Задать конфигурацию ACL в методах `PutBucketACL` и `PutObjectACL` можно двумя способами:

- В теле запроса — в виде [XML-структуры конфигурации ACL](#api-spec-s3-acl-request-body). Способ используется только для существующих бакетов или объектов.
- В [заголовках запроса](#api-spec-s3-acl-request-headers). Способ используется как при создании бакета или загрузке объекта, так и для существующих бакетов или объектов.

В одном запросе можно использовать только один из этих способов.

## XML-структура конфигурации ACL {params[number=1.1;position=prefix;anchor=api-spec-s3-acl-request-body]}

Конфигурация ACL в формате XML содержит следующие элементы:

- `<Owner>` — содержит идентификатор (`ID`) и имя (`DisplayName`) того [проекта](#api-spec-s3-acl-project), в котором находится бакет или объект. Чтобы получить `ID` и `DisplayName`, [запросите](../../../../../storage/s3/instructions/access-management/acl#s3-instructions-bucket-acl-view) информацию об ACL бакета. 
- `<Grant>` — определяет, какому получателю какие предоставляются разрешения. `<Grant>` содержит элементы `<Grantee>` и `<Permission>`.

  - `<Grantee>` — указывает получателя прав доступа с помощью атрибутов:

    - `ID` — идентификатор [получателя прав](#api-spec-s3-acl-permittees).
    - `Type` — тип получателя прав: `CanonicalUser` или `Group`.

  - `<Permission>` — указывает вид предоставляемого [разрешения](#api-spec-s3-acl-permissions).

Пример XML-структуры конфигурации ACL:

```curl
<AccessControlPolicy>
  <Owner>
    <ID>Owner-canonical-user-ID</ID>
    <DisplayName>owner-display-name</DisplayName>
  </Owner>
  <AccessControlList>
    <Grant>
      <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="CanonicalUser">
        <ID>Owner-canonical-user-ID</ID>
        <DisplayName>owner-display-name</DisplayName>
      </Grantee>
      <Permission>FULL_CONTROL</Permission>
    </Grant>
  </AccessControlList>
</AccessControlPolicy>
```

## Заголовки запроса {params[number=1.2;position=prefix;anchor=api-spec-s3-acl-request-headers]}

Для указания конфигурации ACL в запросах `PUT` используются следующие заголовки:

- `x-amz-acl` — назначает бакету или объекту преднастроенный [стандартный ACL](../../../../../storage/s3/concepts/access/s3-acl#s3-concepts-acl-pre-set).
- `x-amz-grant-read` — устанавливает разрешение на чтение (`READ`).
- `x-amz-grant-write` — устанавливает разрешение на запись (`WRITE`).
- `x-amz-grant-read-acp` — устанавливает разрешение на чтение ACL (`READ_ACP`).
- `x-amz-grant-write-acp` — устанавливает разрешение на запись ACL (`WRITE_ACP`).
- `x-amz-grant-full-control` — дает полный контроль (`FULL_CONTROL`).

Заголовок `x-amz-acl` нельзя комбинировать в одном запросе с другими перечисленными заголовками. Можно либо использовать стандартный ACL, либо указывать получателей прав в явном виде.

## Получатели доступа {params[number=1.3;position=prefix;anchor=api-spec-s3-acl-permittees]}

Права доступа к бакетам и объектам могут быть даны следующим категориям получателей:

- [Проект](#api-spec-s3-acl-project) VK Cloud.
- Предварительно определенная [метагруппа](#api-spec-s3-acl-meta).

### Проект {params[number=1.3.1;position=prefix;anchor=api-spec-s3-acl-project]}

Проект — единственный получатель доступа в VK Object Storage с типом `CanonicalUser`. Назначается автоматически всем бакетам и объектам с правами `FULL_CONTROL` и полностью совпадает с владельцем. Удалить или изменить этого получателя доступа нельзя. Права, выданные проекту, распространяются на все аккаунты VK Object Storage внутри проекта. 

### Метагруппа {params[number=1.3.2;position=prefix;anchor=api-spec-s3-acl-meta]}

Предопределенная метагруппа — получатель доступа в VK Object Storage с типом `Group` позволяет предоставить отдельные права для двух категорий пользователей за пределами проекта.

- `Authenticated Users` (авторизованные пользователи) — все существующие учетные записи VK Object Storage, из всех проектов VK Cloud.

  <warn>

  
  При предоставлении доступа группе пользователей `Authenticated Users` любой авторизованный пользователь VK Object Storage может получить доступ к ресурсу. Неподписанные (анонимные) запросы отклоняются.
  

  </warn>

  Чтобы предоставить доступ группе `Authenticated Users`:

  - При установке с помощью XML-структуры внутри блока `Grantee` укажите тег `<URI>`.

    Пример: `<URI>http://acs.amazonaws.com/groups/global/AuthenticatedUsers</URI>`

  - При установке с помощью заголовка используйте в его значении ключ `uri`.

    Пример: `uri="http://acs.amazonaws.com/groups/global/AuthenticatedUsers"`

- `All Users` (все пользователи).

  <warn>

  
  При предоставлении доступа группе пользователей `All Users` любой, кто знает полный URL-адрес объекта, будет иметь к нему доступ. Запросы могут быть подписанными (авторизованными) или неподписанными (анонимными).
  

  </warn>

  Чтобы предоставить доступ группе `All Users`:

  - При установке с помощью XML-структуры внутри блока `Grantee` укажите тег `<URI>`.

    Пример: `<URI>http://acs.amazonaws.com/groups/global/AllUsers</URI>`

  - При установке с помощью заголовка используйте в его значении ключ `uri`.

    Пример: `uri="http://acs.amazonaws.com/groups/global/AllUsers"`

  Анонимные неавторизированные пользователи, если им предоставлен доступ, совершают действия под каноническим ID пользователя `65a011a29cdf8ec533ec3d1ccaae921c`, так как у них нет учетной записи в проекте VK Cloud.

<warn>


Используйте метагруппы только в случае необходимости.

Открывая доступ неопределенному кругу лиц, вы теряете контроль над тем, кто совершает операции с вашими ресурсами. При этом, оплата услуг VK Object Storage, будет производиться со счета проекта, к которому принадлежит бакет.

</warn>

## Разрешения {params[number=1.4;position=prefix;anchor=api-spec-s3-acl-permissions]}






В таблице приведены виды разрешений, которые VK Object Storage поддерживает в ACL. Для каждого разрешения указано, какие права оно дает и какие операции разрешает выполнять при предоставлении на бакете и на объекте.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 42.8571%;">
<col style="width: 42.8572%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Разрешение ACL</th>
<th class="tableblock halign-left valign-top">Предоставлено для бакета</th>
<th class="tableblock halign-left valign-top">Предоставлено для объекта</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`READ`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение списка объектов в бакете

HeadBucket, ListMultiparts, ListObjects, ListParts</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Чтение содержимого объекта и его метаданных

GetObject, HeadObject</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`WRITE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание, перезапись и удаление любого объекта в бакете

AbortMultipartUpload, CompleteMultipartUpload, InitiateMultipartUpload, UploadPart, PutObject, DeleteObject</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Неприменимо</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`READ_ACP`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Чтение ACL бакета

GetBucketAcl</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Чтение ACL объекта

GetObjectAcl</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`WRITE_ACP`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установка ACL для бакета

PutBucketAcl</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установка ACL для объекта

PutObjectAcl</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`FULL_CONTROL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все права в рамках разрешений для бакета: `READ`, `WRITE`, `READ_ACP` и `WRITE_ACP`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все права в рамках разрешений для объекта: `READ`, `READ_ACP` и `WRITE_ACP`</p></td>
</tr>
</tbody>
</table>






## GetBucketACL {params[number=1.5;position=prefix;anchor=api-spec-s3-get-bucket-acl]}

Получение ACL для бакета. Для получения необходимо иметь у бакета право `READ_ACP`.

Если право `READ_ACP` предоставлено анонимному пользователю, можно получать ACL бакета без использования заголовка авторизации.

Пример запроса:

```curl
GET /?acl HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
x-amz-content-sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
x-amz-date: 20200831T174434Z
Authorization: AWS4-HMAC-SHA256 Credential=II5JDQBAN3JYM4DNEB6C/20200831/ru-msk/s3/aws4_request,SignedHeaders=host;x-amz-content-sha256;x-amz-date,Signature=71dfa4666fb740d40d05307a29321c65cc620cdb17e8a9cb83d4f0e1b1b9d236
```

Пример ответа:

```curl
HTTP/1.1 200 OK
Date: Mon, 31 Aug 2020 17:44:35 GMT
x-amz-request-id: tx000000000000002764fa6-005963bd03-1268c-ru-mska
Content-Type: application/xml
Content-Length: 848
Connection: close

<?xml version="1.0" encoding="UTF-8"?>
  <AccessControlPolicy xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <Owner>
      <ID>eab55955-ebdb-4f18-a94d-f3558ff150da</ID>
      <DisplayName>VK Cloud_UserName</DisplayName>
    </Owner>
    <AccessControlList>
      <Grant>
        <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="Group">
          <URI>http://acs.amazonaws.com/groups/global/AllUsers</URI>
        </Grantee>
        <Permission>READ</Permission>
      </Grant>
      <Grant>
        <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="CanonicalUser">
          <ID>eab55955-ebdb-4f18-a94d-f3558ff150da</ID>
          <DisplayName>VK Cloud_Username</DisplayName>
        </Grantee>
        <Permission>FULL_CONTROL</Permission>
      </Grant>
    </AccessControlList>
  </AccessControlPolicy>
```

## PutBucketACL {params[number=1.6;position=prefix;anchor=api-spec-s3-put-bucket-acl]}

Установка ACL для бакета. Для установки ACL необходимо иметь у бакета право `WRITE_ACP`.

Запрос с передачей конфигурации ACL в теле запроса:

```curl
PUT /?acl HTTP/1.1
Content-Type: application/xml
Content-Length: 675
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
x-amz-content-sha256: 724483e3830b19d6960345c484fb7904b26e8f2fb34a6c002fa779353b68c8d8
x-amz-date: 20200831T183709Z
Authorization: AWS4-HMAC-SHA256 Credential=II5JDQBAN3JYM4DNEB6C/20200831/ru-msk/s3/aws4_request,SignedHeaders=content-type;host;x-amz-content-sha256;x-amz-date,Signature=1cf3f7771a4086375e5b6597026db6d55d84fbc86e3c3a86ec420ea9123e3163


<AccessControlPolicy xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
  <Owner>
    <ID>eab55955-ebdb-4f18-a94d-f3558ff150da</ID>
  </Owner>
  <AccessControlList>
    <Grant>
      <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="CanonicalUser">
        <ID>eab55955-ebdb-4f18-a94d-f3558ff150da</ID>
      </Grantee>
      <Permission>FULL_CONTROL</Permission>
    </Grant>
    <Grant>
      <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="Group">
        <URI>http://acs.amazonaws.com/groups/global/AllUsers</URI>
      </Grantee>
      <Permission>READ</Permission>
    </Grant>
  </AccessControlList>
</AccessControlPolicy>
```

Пример ответа:

```curl
HTTP/1.1 200 OK
Date: Mon, 31 Aug 2020 18:37:10 GMT
x-amz-request-id: tx00000000000000278ac49-005963c956-1268c-ru-mska
Content-Type: application/xml
Content-Length: 0
Connection: close
```

## GetObjectACL {params[number=1.7;position=prefix;anchor=api-spec-s3-get-object-acl]}

Получение ACL для объекта. Для получения необходимо иметь у объекта право `READ_ACP`.

Пример запроса:

```curl
GET /sammy.png?acl HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
x-amz-content-sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
x-amz-date: 20200831T191224Z
Authorization: AWS4-HMAC-SHA256 Credential=II5JDQBAN3JYM4DNEB6C/20200831/ru-msk/s3/aws4_request,SignedHeaders=host;x-amz-content-sha256;x-amz-date,Signature=950e133849cd19d626291fd2937d927957cf3e97a36707d30d51a9b61ac08a8e
```

Пример ответа:

```curl
HTTP/1.1 200 OK
Date: Mon, 31 Aug 2020 19:12:24 GMT
x-amz-request-id: tx0000000000000027a42dc-005963d198-1268c-ru-mska
Content-Type: application/xml
Content-Length: 848
Connection: close

<?xml version="1.0" encoding="UTF-8"?>
  <AccessControlPolicy xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <Owner>
      <ID>eab55955-ebdb-4f18-a94d-f3558ff150da</ID>
      <DisplayName>VK Cloud_UserName</DisplayName>
    </Owner>
    <AccessControlList>
      <Grant>
        <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="Group">
          <URI>http://acs.amazonaws.com/groups/global/AllUsers</URI>
        </Grantee>
        <Permission>READ</Permission>
      </Grant>
      <Grant>
        <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="CanonicalUser">
          <ID>eab55955-ebdb-4f18-a94d-f3558ff150da</ID>
          <DisplayName>VK Cloud_UserName</DisplayName>
        </Grantee>
        <Permission>FULL_CONTROL</Permission>
      </Grant>
    </AccessControlList>
  </AccessControlPolicy>
```

## PutObjectACL {params[number=1.8;position=prefix;anchor=api-spec-s3-put-object-acl]}

Установка ACL для объекта. Для установки ACL необходимо иметь у объекта право `WRITE_ACP`.

Запрос с передачей конфигурации ACL в теле запроса:

```curl
PUT /sammy.png?acl HTTP/1.1
Сontent-Type: application/xml
Content-Length: 443
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
x-amz-content-sha256:c0bd9ba784be78d4f38bbc1e3b0da2de2e7a8f4ee259b3b840369cf00a78dad2
x-amz-date:20200831T192142Z
Authorization: AWS4-HMAC-SHA256 Credential=II5JDQBAN3JYM4DNEB6C/20200831/ru-msk/s3/aws4_request,SignedHeaders=content-type;host;x-amz-content-sha256;x-amz-date,Signature=dfeeb2386f76b29097adadb35ac15f7d5f244f18cc95f082b0ac6d14ced48b10


<AccessControlPolicy xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
  <Owner>
    <ID>eab55955-ebdb-4f18-a94d-f3558ff150da</ID>
  </Owner>
  <AccessControlList>
    <Grant>
      <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="CanonicalUser">
        <ID>eab55955-ebdb-4f18-a94d-f3558ff150da</ID>
      </Grantee>
      <Permission>FULL_CONTROL</Permission>
    </Grant>
  </AccessControlList>
</AccessControlPolicy>
```

Пример ответа:

```curl
HTTP/1.1 200 OK
Date: Mon, 31 Aug 2020 19:21:42 GMT
x-amz-request-id: tx0000000000000027aafc9-005963d3c6-1268c-ru-mska
Content-Type: application/xml
Content-Length: 0
Connection: close
```

## Рекомендации по обновлению ACL {params[number=1.9;position=prefix;anchor=api-spec-s3-acl-recommendations]}

При установке новой конфигурации ACL, предыдущая конфигурация удаляется. Чтобы этого избежать, рекомендуется устанавливать права доступа всем нужным категориям получателей одновременно.

Пример XML-структуры для одновременной установки разрешений в одном запросе:

```curl
<?xml version="1.0" encoding="UTF-8"?>
<AccessControlPolicy xmlns="http://bucket_name.hb.ru-msk.vkcloud-storage.ru/images/01.jpg/">
   <Owner>
      <ID>Owner-canonical-user-ID</ID>
      <DisplayName>owner-display-name</DisplayName>
   </Owner>
   <AccessControlList>
      <Grant>
         <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="CanonicalUser">
            <ID>Owner-canonical-user-ID</ID>
            <DisplayName>owner-display-name</DisplayName>
         </Grantee>
         <Permission>FULL_CONTROL</Permission>
      </Grant>
     
      <Grant>
         <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="CanonicalUser">
            <ID>user1-canonical-user-ID</ID>
            <DisplayName>user1-display-name</DisplayName>
         </Grantee>
         <Permission>WRITE</Permission>
      </Grant>
     
      <Grant>
         <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="Group">
            <URI>http://acs.amazonaws.com/groups/global/AllUsers</URI> 
         </Grantee>
         <Permission>READ</Permission>
      </Grant>

      <Grant>
         <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="Group">
            <EmailAddress>project-ID</EmailAddress>
         </Grantee>
         <Permission>READ</Permission>
      </Grant>

   </AccessControlList>
</AccessControlPolicy>
```
