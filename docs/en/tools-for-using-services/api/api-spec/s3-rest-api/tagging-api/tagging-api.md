# Object {params[number=1;position=prefix;anchor=api-spec-s3-tagging]}



<info>


This article was translated with the help of artificial intelligence.

</info>


Methods for working with object tagging:

- [PutObjectTagging](#api-spec-s3-put-object-tagging) — Add or change an object tag.
- [GetObjectTagging](#api-spec-s3-get-object-tagging) — Get an object tag.
- [DeleteObjectTagging](#api-spec-s3-delete-object-tagging) — Delete all object tags.

## PutObjectTagging {params[number=1.1;position=prefix;anchor=api-spec-s3-put-object-tagging]}

Adds [tags](../../../../../storage/s3/concepts/features#s3-concepts-features-tagging) to an existing object. If the object already has tags, they are replaced with the specified new tags. A tag is a key/value pair.

Request body:

```curl
<?xml version="1.0" encoding="UTF-8"?>
<Tagging xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
   <TagSet>
      <Tag>
         <Key>string</Key>
         <Value>string</Value>
      </Tag>
   </TagSet>
</Tagging>
```

Request parameters:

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
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">`Tagging.TagSet`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Tag `</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">repeating complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A tag consisting of a `Key` and a `Value`. There can be several</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Tag.Key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (string)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Tag key</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Tag.Value`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (string)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Tag value</p></td>
</tr>
</tbody>
</table>

**Successful response code**

HTTP: 200 OK.

**Error codes**

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 50%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Error code</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">HTTP status code</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">InternalError</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Internal error</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500 Internal Error</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">AccessDenied</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Access denied. The account ID does not match the bucket owner</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400 Bad Request</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">MalformedXML</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The request XML does not match the schema</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400 Bad Request</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">MissingRequestBodyError</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Empty request body</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400 Bad Request</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">BadRequest</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of tags in the request exceeds the set limit</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400 Bad Request</p></td>
</tr>
</tbody>
</table>

## GetObjectTagging {params[number=1.2;position=prefix;anchor=api-spec-s3-get-object-tagging]}

Returns the set of object tags.

Request example:

```curl
GET /{Key+}?tagging HTTP/1.1
Host: my-test-bucket1.hb.bizmrg.com
```

Response example:

```curl
HTTP/1.1 200
<?xml version="1.0" encoding="UTF-8"?>
<Tagging>
   <TagSet>
      <Tag>
         <Key>key-object1</Key>
         <Value>value-object1</Value>
      </Tag>
         <Key>key-object2</Key>
         <Value>value-object2</Value>
      </Tag>
   </TagSet>
</Tagging>
```

## DeleteObjectTagging {params[number=1.3;position=prefix;anchor=api-spec-s3-delete-object-tagging]}

Deletes the entire set of tags from the specified object.

Request example:

```curl
DELETE /{Key+}?tagging HTTP/1.1
Host: my-test-bucket1.hb.bizmrg.com
```

**Successful response code**

HTTP: 204.
