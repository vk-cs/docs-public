# Lifecycle {params[number=1;position=prefix;anchor=api-spec-s3-lifecycle]}



<info>


This article was translated with the help of artificial intelligence.

</info>



All available methods for working with object lifecycle:

- [GetBucketLifecycleConfiguration](#api-spec-s3-get-bucket-lifecycle-configuration) — view the lifecycle configuration.
- [PutBucketLifecycle](#api-spec-s3-put-bucket-lifecycle) — set a configuration with lifecycle rules.
- [DeleteBucketLifecycle](#api-spec-s3-delete-bucket-lifecycle) — delete the lifecycle configuration.

The configuration with lifecycle rules is transmitted in XML format. To filter objects that fall under a rule, [tags](../../../../../storage/s3/concepts/features#s3-concepts-features-tagging) and [the object key](../../../../../storage/s3/concepts/about#s3-concepts-about-object-key) are used.

## XML structure of the lifecycle configuration {params[number=1.1;position=prefix;anchor=api-spec-s3-lifecycle-request-body]}

<details>
<summary>General view of a configuration with prefix and tags</summary>


```XML
<LifecycleConfiguration>
  <Rule>
    <Expiration>
      <Days>30</Days>
    </Expiration>
    <ID>string</ID>
    <Status>Enabled</Status>
    <Filter>
      <And>
        <Prefix>string</Prefix>
        <Tag>
          <Key>tagKey1</Key>
          <Value>tagValue1</Value>
        </Tag>
        <Tag>
          <Key>tagKey2</Key>
          <Value>tagValue2</Value>
        </Tag>
        <Tag>
          <Key>tagKey3</Key>
          <Value>tagValue3</Value>
        </Tag>
      </And>
    </Filter>
  </Rule>
</LifecycleConfiguration>
```

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">repeating complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Lifecycle rule</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Expiration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Object lifetime</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Expiration.Days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:integer (integer)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of days after which the object will be deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.ID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (string)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Unique identifier of the rule</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (enum)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Rule status. Possible values:

- `Enabled` — the rule is applied;
- `Disabled` — the rule is not applied</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Filter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Filter for the objects to which the rule should apply</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Filter.And`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Logical "AND" operator. Used to combine prefix filtering and multiple tags in a single rule</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Filter.And.Prefix`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (string)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Prefix of the [object key](../../../../../storage/s3/concepts/about#s3-concepts-about-object-key).</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Filter.And.Tag`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">repeating complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Tag](../../../../../storage/s3/concepts/features#s3-concepts-features-tagging) of the object.</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>General view of a configuration with prefixes only</summary>


```XML
<LifecycleConfiguration>
  <Rule>
    <Expiration>
      <Days>30</Days>
    </Expiration>
    <ID>string</ID>
    <Status>Enabled</Status>
    <Filter>
      <Prefix>string</Prefix>
    </Filter>
  </Rule>
</LifecycleConfiguration>
```

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">repeating complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Lifecycle rule</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Expiration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Object lifetime</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Expiration.Days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:integer (integer)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of days after which the object will be deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.ID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (string)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Unique identifier of the rule</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (enum)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Rule status. Possible values:

- `Enabled` — the rule is applied;
- `Disabled` — the rule is not applied</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Filter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Filter for the objects to which the rule should apply</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Filter.Prefix`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (string)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Prefix of the [object key](../../../../../storage/s3/concepts/about#s3-concepts-about-object-key).</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>General view of a configuration with a single tag only</summary>


```XML
<LifecycleConfiguration>
  <Rule>
    <Expiration>
      <Days>30</Days>
    </Expiration>
    <ID>string</ID>
    <Status>Enabled</Status>
    <Filter>
      <Tag>
        <Key>tagKey</Key>
        <Value>tagValue</Value>
      </Tag>
    </Filter>
  </Rule>
</LifecycleConfiguration>
```
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">repeating complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Lifecycle rule</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Expiration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Object lifetime</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Expiration.Days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:integer (integer)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of days after which the object will be deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.ID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (string)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Unique identifier of the rule</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (enum)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Rule status. Possible values:

- `Enabled` — the rule is applied;
- `Disabled` — the rule is not applied</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Filter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Filter for the objects to which the rule should apply</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Filter.Tag`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Tag](../../../../../storage/s3/concepts/features#s3-concepts-features-tagging)  of the object.</p></td>
</tr>
</tbody>
</table>
</details>

## GetBucketLifecycleConfiguration {params[number=1.2;position=prefix;anchor=api-spec-s3-get-bucket-lifecycle-configuration]}

The `GET` operation returns information about the lifecycle configuration set for the bucket.

In the bucket's lifecycle configuration, you can specify a lifecycle rule using the object key name prefix, one or more object tags, or a combination of both parameters. The response contains a filter element that can be used to change the filter parameters and select the subset of objects to which the rule should apply.

Example request:

```curl
GET /?lifecycle HTTP/1.1
Host: my-test-bucket1.hb.bizmrg.com
x-amz-content-sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
x-amz-date: 20200831T001757Z
Authorization: AWS4-HMAC-SHA256 Credential=II5JDQBAN3JYM4DNEB6C/20200831/ru-msk/s3/aws4_request,SignedHeaders=host;x-amz-content-sha256;x-amz-date,Signature=e92e48fb16dad3d9d332460adde86493b8930262d9385e002b0408e17a2781f4
```

Example response:

```curl
HTTP/1.1 200 OK
Date: Mon, 31 Aug 2020 17:44:35 GMT
x-amz-request-id: tx000000000000000023935-005a613936-fcf92-ru-mska
Content-Type: application/xml
Content-Length: 488
Connection: close

<LifecycleConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <Rule>
        <ID>Expire old logs</ID>
        <Prefix>logs/</Prefix>
        <Status>Enabled</Status>
        <Expiration>
            <Days>90</Days>
        </Expiration>
    </Rule>
</LifecycleConfiguration>
```

## PutBucketLifecycle {params[number=1.3;position=prefix;anchor=api-spec-s3-put-bucket-lifecycle]}

In the bucket's lifecycle configuration, you can specify a lifecycle rule using the object key name prefix.

The `PUT` operation creates a new lifecycle configuration for the bucket or replaces an existing one.

Example request:

```curl
PUT /?lifecycle HTTP/1.1
Host: my-test-bucket1.hb.bizmrg.com
Content-Length: 488
Content-Type: application/xml
x-amz-content-sha256: 34850007f92ec3331486b48fd7db15f48315fe73c4a9b135e6d9fd629276c1e7
x-amz-date: 20200831T000345Z
Authorization: AWS4-HMAC-SHA256 Credential=II5JDQBAN3JYM4DNEB6C/20200831/ru-msk/s3/aws4_request,SignedHeaders=content-md5;content-type;host;x-amz-content-sha256;x-amz-date,Signature=fc07a541c2acdbf7527eba358afa0a6d460c9bfec539dd29dfa6b5b854aae109

<LifecycleConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <Rule>
        <ID>Expire old logs</ID>
        <Prefix>logs/</Prefix>
        <Status>Enabled</Status>
        <Expiration>
            <Days>90</Days>
        </Expiration>
    </Rule>
</LifecycleConfiguration>
```

Example response:

```curl
HTTP/1.1 200 OK
Date: Mon, 31 Aug 2020 17:31:43 GMT
x-amz-request-id: tx00000000000000010ad2b-005a6135e2-f647d-ru-mska
Content-Length: 0
Content-Type: application/xml
Connection: close
```

## DeleteBucketLifecycle {params[number=1.4;position=prefix;anchor=api-spec-s3-delete-bucket-lifecycle]}

The `DELETE` operation deletes the lifecycle configuration from the specified bucket. All lifecycle configuration rules are deleted from the lifecycle subresource associated with the bucket, which makes it possible to exclude the expiration from objects. As a result, the service will no longer automatically delete objects according to the rules contained in the deleted lifecycle configuration.

Example request:

```curl
DELETE /?lifecycle HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
x-amz-content-sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
x-amz-date: 20200831T204101Z
Authorization: AWS4-HMAC-SHA256 Credential=II5JDQBAN3JYM4DNEB6C/20200831/ru-msk/s3/aws4_request,SignedHeaders=host;x-amz-content-sha256;x-amz-date,Signature=376fe41764fe6493a33160b36055d8f617b92f9337bce0cf91bc9c5b1e7482b2
```

Example response:

```curl
HTTP/1.1 204 No Content
Date: Mon, 31 Aug 2020 18:13:21 GMT
Connection: close
```
