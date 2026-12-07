Available methods for working with prefix access keys:

- {linkto(#api-spec-s3-pak-create)[text=%text]} — create prefix access keys;
- {linkto(#api-spec-s3-pak-list)[text=%text]} — get a list of prefix access keys;
- {linkto(#api-spec-s3-pak-delete)[text=%text]} — delete prefix access keys.

Limitations of working with prefix access keys are described in the {ifdef(public)}{linkto(../../../../../storage/s3/concepts/access/account-and-keys#s3-concepts-account-and-keys-bucket-access-keys)[text=Bucket access keys]}{/ifdef}{ifdef(s3,s3-pdf)}{linkto(../../concepts/access/account-and-keys#s3-concepts-account-and-keys-bucket-access-keys)[text=Bucket access keys]}{/ifdef} section.

## {heading(CreatePrefixKey)[id=api-spec-s3-pak-create]}

The `PUT` operation creates a user with prefix access keys for access along a specific path. A user can have only one pair of prefix access keys.

Request example:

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

Here, `<ENDPOINT_HOSTNAME>` is the host name used in your {var(s3)} installation.
{/ifdef}

Request parameters:

- `username` — the user who will own the keys;
- `prefix` — the path prefix that will be accessible with these keys.

Response example:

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

Description of XML elements:

- `BucketName` — the bucket name.
- `Prefix` — the path prefix that will be accessible with these keys.
- `UserName` — the user who owns the keys.
- `SecretKey` — the secret key, returned only at creation time; the key cannot be retrieved afterward.
- `AccessKey` — the public key.

{ifdef(s3,s3-pdf)}
The `CreatePrefixKeyResult` data type is described in the {linkto(../../concepts/xml-specs#s3-concepts-xml-specs-create-prefix-key-result)[text=Data types description]} section.
{/ifdef}

## {heading(ListPrefixKeys)[id=api-spec-s3-pak-list]}

The `GET` operation returns a list of bucket users with prefix access keys.

Request example:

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

Here, `<ENDPOINT_HOSTNAME>` is the host name used in your {var(s3)} installation.
{/ifdef}

Request parameters:

- `max-keys` — the maximum number of items in the listing (optional);
- `name-prefix` — the prefix by user names (optional);
- `marker` — the user name or part of a user name from which the listing will start (optional).

Response example:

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

Description of XML elements:

- `BucketName` — the bucket name.
- `IsTruncated` — `true` if only part of the prefix users is shown.
- `Marker` — the user name or part of a user name from which the listing will start.
- `NamePrefix` — the prefix by user names.
- `MaxKeys` — the maximum number of items in the listing.
- `Contents` — a block containing a user.
- `UserName` — the user name.
- `Prefix` — the prefix for which data is accessible to this user.
- `AccessKey` — the public key. The secret key is not returned.
- `Enabled` — the access key status: `true` — enabled, `false` — disabled.

{ifdef(s3,s3-pdf)}
The `ListPrefixKeysResult` data type is described in the {linkto(../../concepts/xml-specs#s3-concepts-xml-specs-list-prefix-keys-result)[text=Data types description]} section.
{/ifdef}

## {heading(DeletePrefixKey)[id=api-spec-s3-pak-delete]}

The `DELETE` operation deletes prefix access keys together with the user.

Request example:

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

Here, `<ENDPOINT_HOSTNAME>` is the host name used in your {var(s3)} installation.
{/ifdef}

Request parameters:

- `username` — the user name;
- `prefix` — the path for which objects are accessible to this user (optional).

Response example:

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

Description of XML elements:

- `Prefix` — the path prefix that will be accessible with these keys.
- `UserName` — the user who owns the keys.

{ifdef(s3,s3-pdf)}
The `DeletePrefixKeyResult` data type is described in the {linkto(../../concepts/xml-specs#s3-concepts-xml-specs-delete-prefix-key-result)[text=Data types description]} section.
{/ifdef}
