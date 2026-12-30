# Object Lock {params[number=1;position=prefix;anchor=s3-api-object-lock]}



<info>


This article was translated with the help of artificial intelligence.

</info>


Methods for working with object lock:

- [GetObjectLegalHold](#api-spec-s3-get-object-legal-hold) — Get the legal hold status.
- [PutObjectLegalHold](#api-spec-s3-put-object-legal-hold) — Set or remove a legal hold.
- [GetObjectRetention](#api-spec-s3-get-object-retention) — Get the retention status.
- [PutObjectRetention](#api-spec-s3-put-object-retention) — Set, configure, or remove retention.
- [GetObjectLockConfiguration](#api-spec-s3-get-object-lock-configuration) — Get the default retention status.
- [PutObjectLockConfiguration](#api-spec-s3-put-object-lock-configuration) — Set, configure, or remove the default retention.

## GetObjectLegalHold {params[number=1.1;position=prefix;anchor=api-spec-s3-get-object-legal-hold]}

Returns the legal hold status set on an object.

Request example:

```curl
GET /{Key+}?legal-hold HTTP/1.1
Host: my-test-bucket1.hb.bizmrg.com
```

Response example:

```curl
HTTP/1.1 200
<?xml version="1.0" encoding="UTF-8"?>
<LegalHold>
   <Status>string</Status>
</LegalHold>
```

## PutObjectLegalHold {params[number=1.2;position=prefix;anchor=api-spec-s3-put-object-legal-hold]}

The `PutObjectLegalHold` method sets or removes a legal hold on an object.

Request body:

```xml
<LegalHold xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
   <Status>string</Status>
</LegalHold>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`LegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Object legal hold settings</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`LegalHold.Status `</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (enum)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Legal hold status:

- `ON` — hold is set
- `OFF` — hold is removed</p></td>
</tr>
</tbody>
</table>

Request example:

```curl
PUT /{Key+}?legal-hold HTTP/1.1
Host: my-test-bucket1.hb.bizmrg.com
<?xml version="1.0" encoding="UTF-8"?>
<LegalHold xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
   <Status>string</Status>
</LegalHold>
```

## GetObjectRetention {params[number=1.3;position=prefix;anchor=api-spec-s3-get-object-retention]}

Get the retention status set on an object.

Request example:

```curl
GET /{Key+}?retention HTTP/1.1
Host: my-test-bucket1.hb.bizmrg.com
```

Response example:

```curl
HTTP/1.1 200
<?xml version="1.0" encoding="UTF-8"?>
<Retention>
   <Mode>string</Mode>
   <RetainUntilDate>timestamp</RetainUntilDate>
</Retention>
```

## PutObjectRetention {params[number=1.4;position=prefix;anchor=api-spec-s3-put-object-retention]}

The `PutObjectRetention` method sets, configures, or removes retention on an object.

To bypass governance-mode retention when calling this method, include a header with the value `x-amz-bypass-governance-retention` in the request.

Request body:

```curl
<Retention xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
   <Mode>string</Mode>
   <RetainUntilDate>timestamp</RetainUntilDate>
</Retention>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`Retention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Object retention settings</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Retention.Mode `</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (enum)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Lock type:

- `GOVERNANCE` — governance-mode retention
- `COMPLIANCE` — compliance-mode retention</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Retention.RetainUntilDate`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:dateTime</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Date and time when the object's retention period expires, in ISO8601 format</p></td>
</tr>
</tbody>
</table>

Request example:

```curl
PUT /{Key+}?retention HTTP/1.1
Host: my-test-bucket1.hb.bizmrg.com
x-amz-bypass-governance-retention: BypassGovernanceRetention
<?xml version="1.0" encoding="UTF-8"?>

```

## GetObjectLockConfiguration {params[number=1.5;position=prefix;anchor=api-spec-s3-get-object-lock-configuration]}

Get the default retention status.

Request example:

```curl
GET /?object-lock HTTP/1.1
Host: my-test-bucket1.hb.bizmrg.com
```

Response example:

```curl
HTTP/1.1 200
<?xml version="1.0" encoding="UTF-8"?>
<ObjectLockConfiguration>
   <ObjectLockEnabled>string</ObjectLockEnabled>
   <Rule>
      <DefaultRetention>
         <Days>integer</Days>
         <Mode>string</Mode>
         <Years>integer</Years>
      </DefaultRetention>
   </Rule>
</ObjectLockConfiguration>
```

## PutObjectLockConfiguration {params[number=1.6;position=prefix;anchor=api-spec-s3-put-object-lock-configuration]}

The `PutObjectLockConfiguration` method is used to set, configure, and remove the default retention.

Request body:

```curl
<ObjectLockConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
   <ObjectLockEnabled>string</ObjectLockEnabled>
   <Rule>
      <DefaultRetention>
         <Days>integer</Days>
         <Mode>string</Mode>
         <Years>integer</Years>
      </DefaultRetention>
   </Rule>
</ObjectLockConfiguration>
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
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">`ObjectLockConfiguration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ObjectLockEnabled `</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`xs\:string (enum)`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Lock status. `Enabled` — enabled</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`complex element`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Default retention rule</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.DefaultRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`complex element`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Default retention parameter</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.DefaultRetention.Mode`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`xs\:string (enum)`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Lock type:

- `GOVERNANCE` — governance-mode retention
- `COMPLIANCE` — compliance-mode retention</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.DefaultRetention.Days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`xs\:integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Retention period in days from the moment the object is uploaded. Cannot be specified together with `Years`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.DefaultRetention.Years`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`xs\:integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Retention period in years from the moment the object is uploaded. Cannot be specified together with `Days`</p></td>
</tr>
</tbody>
</table>

Request example:

```curl
PUT /?object-lock HTTP/1.1
Host: my-test-bucket1.hb.bizmrg.com
<?xml version="1.0" encoding="UTF-8"?>
<ObjectLockConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
   <ObjectLockEnabled>string</ObjectLockEnabled>
   <Rule>
      <DefaultRetention>
         <Days>integer</Days>
         <Mode>string</Mode>
         <Years>integer</Years>
      </DefaultRetention>
   </Rule>
</ObjectLockConfiguration>
```
