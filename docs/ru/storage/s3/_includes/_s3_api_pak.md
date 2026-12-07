Доступные методы для работы с префиксными ключами:

- {linkto(#api-spec-s3-pak-create)[text=%text]} — создать префиксные ключи;
- {linkto(#api-spec-s3-pak-list)[text=%text]} — получить список префиксных ключей;
- {linkto(#api-spec-s3-pak-delete)[text=%text]} — удалить префиксные ключи.

Ограничения по работе с префиксными ключами описаны в разделе {ifdef(public)}{linkto(../../../../../storage/s3/concepts/access/account-and-keys#s3-concepts-account-and-keys-bucket-access-keys)[text=Ключи доступа к бакету]}{/ifdef}{ifdef(s3,s3-pdf)}{linkto(../../concepts/access/account-and-keys#s3-concepts-account-and-keys-bucket-access-keys)[text=Ключи доступа к бакету]}{/ifdef}.

## {heading(CreatePrefixKey)[id=api-spec-s3-pak-create]}

Операция `PUT` создает пользователя с префиксными ключами для доступа по определенному пути. У одного пользователя может быть только одна пара префиксных ключей.

Пример запроса:

{ifdef(public)}
```curl
PUT /?pak&username=examplename&prefix=exampleprefix HTTP/1.1
Host: bucketName.hb.ru-msk.vkcloud-storage.ru
Date: Wed, 14 Feb 2018 11:21:57 GMT
Authorization: authorization string
Connection: close
```
{/ifdef}
{ifdef(s3,s3-pdf)}
```curl
PUT /?pak&username=examplename&prefix=exampleprefix HTTP/1.1
Host: bucketName.<ENDPOINT_HOSTNAME>
Date: Wed, 14 Feb 2018 11:21:57 GMT
Authorization: authorization string
Connection: close
```

Здесь `<ENDPOINT_HOSTNAME>` — имя хоста, которое используется в вашей инсталляции {var(s3)}.
{/ifdef}

Параметры запроса:

- `username` — пользователь, которому будут принадлежать ключи;
- `prefix` — префикс пути, который будет доступен по этим ключам.

Пример ответа:

```curl
HTTP/1.1 200 OK
Server: nginx/1.12.1
Date: Wed, 14 Feb 2018 13:38:54 GMT
Content-Type: application/xml
Content-Length: 351
Connection: close
X-req-id: 2NrqrYuki

<?xml version="1.0" encoding="utf-8"?>
<CreatePrefixKeyResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <BucketName>bucketName</BucketName>
    <Prefix>exampleprefix</Prefix>
    <UserName>examplename</UserName>
    <SecretKey>LVQaicnPLR7eVg5soGgWCJjGe3w3S8toaRxd329xv4w</SecretKey>
    <AccessKey>6hGka6NefpEoNse4xJOEx3</AccessKey>
</CreatePrefixKeyResult>
```

Описание XML-элементов:

- `BucketName` — имя бакета.
- `Prefix` — префикс пути, который будет доступен по этим ключам.
- `UserName` — пользователь, которому принадлежат ключи.
- `SecretKey` — секретный ключ, возвращается только при создании, получить ключ впоследствии невозможно.
- `AccessKey` — публичный ключ.

{ifdef(s3,s3-pdf)}
Описание типа данных `CreatePrefixKeyResult` приведено в разделе {linkto(../../concepts/xml-specs#s3-concepts-xml-specs-create-prefix-key-result)[text=Описание типов данных]}.
{/ifdef}

## {heading(ListPrefixKeys)[id=api-spec-s3-pak-list]}

Операция `GET` возвращает список пользователей с префиксными ключами бакета.

Пример запроса:

{ifdef(public)}
```curl
GET /?pak&marker=prefix&max-keys=2&name-prefix=prefix HTTP/1.1
Authorization: authorization string
Connection: close
Date: Wed, 14 Feb 2018 12:28:10 GMT
Host: bucketName.hb.ru-msk.vkcloud-storage.ru
```
{/ifdef}
{ifdef(s3,s3-pdf)}
```curl
GET /?pak&marker=prefix&max-keys=2&name-prefix=prefix HTTP/1.1
Authorization: authorization string
Connection: close
Date: Wed, 14 Feb 2018 12:28:10 GMT
Host: bucketName.<ENDPOINT_HOSTNAME>
```

Здесь `<ENDPOINT_HOSTNAME>` — имя хоста, которое используется в вашей инсталляции {var(s3)}.
{/ifdef}

Параметры запроса:

- `max-keys` — максимальное количество элементов в листинге (опционально);
- `name-prefix` — префикс по именам пользователей (опционально);
- `marker` — имя или часть имени пользователя, с которого начнется листинг (опционально).

Пример ответа:

```curl
HTTP/1.1 200 OK

Server: nginx/1.12.1
Date: Wed, 14 Feb 2018 13:39:27 GMT
Content-Type: application/xml
Content-Length: 457
Connection: close
X-req-id: 35RBZWzAX

<?xml version="1.0" encoding="utf-8"?>
<ListPrefixKeysResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <BucketName>bucketName</BucketName>
    <IsTruncated>false</IsTruncated>
    <NamePrefix>prefix</NamePrefix>
    <MaxKeys>2</MaxKeys>
    <Marker>prefix</Marker>
    <Contents>
          <UserName>prefixusers/prefix/for1</UserName>
          <Prefix>prefix/for1</Prefix>
          <AccessKey>6hGka6NefpEoNse4xJOEx3</AccessKey>
          <Enabled>true</Enabled>
    </Contents>
    <Contents>
          <UserName>prefixusers/prefix/for2</UserName>
          <Prefix>prefix/for2</Prefix>
          <AccessKey>2aDbqz8LjgqPttf5yKPFz1</AccessKey>
          <Enabled>true</Enabled>
     </Contents>
</ListPrefixKeysResult>
```

Описание XML-элементов:

- `BucketName` — имя бакета.
- `IsTruncated` — `true`, если выведена только часть префиксных пользователей.
- `Marker` — имя или часть имени пользователя, с которого начнется листинг.
- `NamePrefix` — префикс по именам пользователей.
- `MaxKeys` — максимальное количество элементов в листинге.
- `Contents` — блок, содержащий пользователя.
- `UserName` — имя пользователя.
- `Prefix` — префикс, по которому доступны данные для этого пользователя.
- `AccessKey` — публичный ключ. Секретный ключ не возвращается.
- `Enabled` — статус ключа доступа: `true` — включен, `false` — отключен.

{ifdef(s3,s3-pdf)}
Описание типа данных `ListPrefixKeysResult` приведено в разделе {linkto(../../concepts/xml-specs#s3-concepts-xml-specs-list-prefix-keys-result)[text=Описание типов данных]}.
{/ifdef}

## {heading(DeletePrefixKey)[id=api-spec-s3-pak-delete]}

Операция `DELETE` удаляет префиксные ключи вместе с пользователем.

Пример запроса:

{ifdef(public)}
```curl
DELETE /?pak&prefix=prefix/for1&username=prefixusers/prefix/for1 HTTP/1.1
Authorization: authorization string
Connection: close
Date: Wed, 14 Feb 2018 13:05:31 GMT
Host: bucketName.hb.ru-msk.vkcloud-storage.ru
```
{/ifdef}
{ifdef(s3,s3-pdf)}
```curl
DELETE /?pak&prefix=prefix/for1&username=prefixusers/prefix/for1 HTTP/1.1
Authorization: authorization string
Connection: close
Date: Wed, 14 Feb 2018 13:05:31 GMT
Host: bucketName.<ENDPOINT_HOSTNAME>
```

Здесь `<ENDPOINT_HOSTNAME>` — имя хоста, которое используется в вашей инсталляции {var(s3)}.
{/ifdef}

Параметры запроса:

- `username` — имя пользователя;
- `prefix` — путь, по которому доступны объекты для этого пользователя (опционально).

Пример ответа:

```curl
HTTP/1.1 200 OK

Server: nginx/1.12.1
Date: Wed, 14 Feb 2018 13:39:27 GMT
Content-Type: application/xml
Content-Length: 207
Connection: close
X-req-id: 33yVonNmQ

<?xml version="1.0" encoding="utf-8"?>
<DeletePrefixKeyResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
     <UserName>prefixusers/prefix/for1</UserName>
     <Prefix>prefix/for1</Prefix>
</DeletePrefixKeyResult>
```

Описание XML-элементов:

- `Prefix` — префикс пути, который будет доступен по этим ключам.
- `UserName` — пользователь, которому принадлежат ключи.

{ifdef(s3,s3-pdf)}
Описание типа данных `DeletePrefixKeyResult` приведено в разделе {linkto(../../concepts/xml-specs#s3-concepts-xml-specs-delete-prefix-key-result)[text=Описание типов данных]}.
{/ifdef}
