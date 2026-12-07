Префикстік кілттермен жұмыс істеуге арналған қолжетімді әдістер:

- {linkto(#api-spec-s3-pak-create)[text=%text]} — префикстік кілттерді жасау;
- {linkto(#api-spec-s3-pak-list)[text=%text]} — префикстік кілттер тізімін алу;
- {linkto(#api-spec-s3-pak-delete)[text=%text]} — префикстік кілттерді жою.

Префикстік кілттермен жұмыс істеудегі шектеулер {ifdef(public)}{linkto(/kz/storage/s3/concepts/access/account-and-keys#s3-concepts-account-and-keys-bucket-access-keys)[text=Бакетке қол жеткізу кілттері]}{/ifdef}{ifdef(s3,s3-pdf)}{linkto(../../concepts/access/account-and-keys#s3-concepts-account-and-keys-bucket-access-keys)[text=Бакетке қол жеткізу кілттері]}{/ifdef} бөлімінде сипатталған.

## {heading(CreatePrefixKey)[id=api-spec-s3-pak-create]}

{include(/kz/_includes/_translated_by_ai_kz.md)}
`PUT` операциясы белгілі бір жол бойынша қолжетімділік үшін префикстік кілттері бар пайдаланушыны жасайды. Бір пайдаланушыда префикстік кілттердің тек бір жұбы ғана болуы мүмкін.

Сұрау мысалы:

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

Мұнда `<ENDPOINT_HOSTNAME>` — сіздің {var(s3)} инсталляцияңызда қолданылатын хост атауы.
{/ifdef}

Сұрау параметрлері:

- `username` — кілттер тиесілі болатын пайдаланушы;
- `prefix` — осы кілттер арқылы қолжетімді болатын жол префиксі.

Жауап мысалы:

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

XML элементтерінің сипаттамасы:

- `BucketName` — бакет атауы.
- `Prefix` — осы кілттер арқылы қолжетімді болатын жол префиксі.
- `UserName` — кілттер тиесілі болатын пайдаланушы.
- `SecretKey` — құпия кілт, тек жасау кезінде ғана қайтарылады, кейін кілтті алу мүмкін емес.
- `AccessKey` — жария кілт.

{ifdef(s3,s3-pdf)}
`CreatePrefixKeyResult` деректер түрінің сипаттамасы {linkto(../../concepts/xml-specs#s3-concepts-xml-specs-create-prefix-key-result)[text=Деректер түрлерінің сипаттамасы]} бөлімінде келтірілген.
{/ifdef}

## {heading(ListPrefixKeys)[id=api-spec-s3-pak-list]}

`GET` операциясы бакеттің префикстік кілттері бар пайдаланушылар тізімін қайтарады.

Сұрау мысалы:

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

Мұнда `<ENDPOINT_HOSTNAME>` — сіздің {var(s3)} инсталляцияңызда қолданылатын хост атауы.
{/ifdef}

Сұрау параметрлері:

- `max-keys` — листингтегі элементтердің ең көп саны (міндетті емес);
- `name-prefix` — пайдаланушы аттары бойынша префикс (міндетті емес);
- `marker` — листинг басталатын пайдаланушы аты немесе оның бір бөлігі (міндетті емес).

Жауап мысалы:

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

XML элементтерінің сипаттамасы:

- `BucketName` — бакет атауы.
- `IsTruncated` — `true`, егер префикстік пайдаланушылардың тек бір бөлігі ғана шығарылса.
- `Marker` — листинг басталатын пайдаланушы аты немесе оның бір бөлігі.
- `NamePrefix` — пайдаланушы аттары бойынша префикс.
- `MaxKeys` — листингтегі элементтердің ең көп саны.
- `Contents` — пайдаланушыны қамтитын блок.
- `UserName` — пайдаланушы аты.
- `Prefix` — осы пайдаланушы үшін деректер қолжетімді болатын префикс.
- `AccessKey` — жария кілт. Құпия кілт қайтарылмайды.
- `Enabled` — кілт күйі: `true` — қосылған, `false` — өшірілген.

{ifdef(s3,s3-pdf)}
`ListPrefixKeysResult` деректер түрінің сипаттамасы {linkto(../../concepts/xml-specs#s3-concepts-xml-specs-list-prefix-keys-result)[text=Деректер түрлерінің сипаттамасы]} бөлімінде келтірілген.
{/ifdef}

## {heading(DeletePrefixKey)[id=api-spec-s3-pak-delete]}

`DELETE` операциясы префикстік кілттерді пайдаланушымен бірге жояды.

Сұрау мысалы:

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

Мұнда `<ENDPOINT_HOSTNAME>` — сіздің {var(s3)} инсталляцияңызда қолданылатын хост атауы.
{/ifdef}

Сұрау параметрлері:

- `username` — пайдаланушы аты;
- `prefix` — осы пайдаланушы үшін объектілер қолжетімді болатын жол (міндетті емес).

Жауап мысалы:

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

XML элементтерінің сипаттамасы:

- `Prefix` — осы кілттер арқылы қолжетімді болатын жол префиксі.
- `UserName` — кілттер тиесілі болатын пайдаланушы.

{ifdef(s3,s3-pdf)}
`DeletePrefixKeyResult` деректер түрінің сипаттамасы {linkto(../../concepts/xml-specs#s3-concepts-xml-specs-delete-prefix-key-result)[text=Деректер түрлерінің сипаттамасы]} бөлімінде келтірілген.
{/ifdef}
