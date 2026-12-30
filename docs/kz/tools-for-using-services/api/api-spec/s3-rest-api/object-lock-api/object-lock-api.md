# Объект {params[number=1;position=prefix;anchor=api-spec-s3-object-lock]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


Объектілерді бұғаттаумен жұмыс істеуге арналған әдістер:

- [GetObjectLegalHold](#api-spec-s3-get-object-legal-hold) — мерзімсіз бұғаттаудың статусын алу.
- [PutObjectLegalHold](#api-spec-s3-put-object-legal-hold) — мерзімсіз бұғаттауды орнату немесе алып тастау.
- [GetObjectRetention](#api-spec-s3-get-object-retention) — объектіге орнатылған уақытша бұғаттаудың статусын алу.
- [PutObjectRetention](#api-spec-s3-put-object-retention) — объектіге уақытша бұғаттауды орнату, баптау немесе алып тастау.
- [GetObjectLockConfiguration](#api-spec-s3-get-object-lock-configuration) — әдепкі уақытша бұғаттаудың статусын алу.
- [PutObjectLockConfiguration](#api-spec-s3-put-object-lock-configuration) — әдепкі уақытша бұғаттауды орнату, баптау немесе алып тастау.

## GetObjectLegalHold {params[number=1.1;position=prefix;anchor=api-spec-s3-get-object-legal-hold]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>
Объектіге орнатылған мерзімсіз бұғаттаудың статусын қайтарады.

Сұрау мысалы:

```curl
GET /{Key+}?legal-hold HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
```

Жауап мысалы:

```curl
HTTP/1.1 200
<?xml version="1.0" encoding="UTF-8"?>
<LegalHold>
   <Status>string</Status>
</LegalHold>
```

## PutObjectLegalHold {params[number=1.2;position=prefix;anchor=api-spec-s3-put-object-legal-hold]}

`PutObjectLegalHold` әдісі объектіге мерзімсіз бұғаттауды орнатады немесе алып тастайды.

Сұрау денесі:

```xml
<LegalHold xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
   <Status>string</Status>
</LegalHold>
```

Сұрау параметрлері:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Түрі</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`LegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің мерзімсіз бұғаттау баптаулары</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`LegalHold.Status `</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (enum)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Мерзімсіз бұғаттау статусы:

- `ON` — бұғаттау орнатылған
- `OFF` — бұғаттау алынды</p></td>
</tr>
</tbody>
</table>

Сұрау мысалы:

```curl
PUT /{Key+}?legal-hold HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
<?xml version="1.0" encoding="UTF-8"?>
<LegalHold xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
   <Status>string</Status>
</LegalHold>
```

## GetObjectRetention {params[number=1.3;position=prefix;anchor=api-spec-s3-get-object-retention]}

Объектіге орнатылған уақытша бұғаттаудың статусын алу.

Сұрау мысалы:

```curl
GET /{Key+}?retention HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
```

Жауап мысалы:

```curl
HTTP/1.1 200
<?xml version="1.0" encoding="UTF-8"?>
<Retention>
   <Mode>string</Mode>
   <RetainUntilDate>timestamp</RetainUntilDate>
</Retention>
```

## PutObjectRetention {params[number=1.4;position=prefix;anchor=api-spec-s3-put-object-retention]}

`PutObjectRetention` әдісі объектіге уақытша бұғаттауды орнатады, баптайды немесе алып тастайды.

Әдісті орындау кезінде уақытша басқарылатын бұғаттауды айналып өту үшін сұрауда `x-amz-bypass-governance-retention` мәні бар тақырыпты көрсетіңіз.

Сұрау денесі:

```curl
<Retention xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
   <Mode>string</Mode>
   <RetainUntilDate>timestamp</RetainUntilDate>
</Retention>
```

Сұрау параметрлері:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Түрі</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Retention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектінің уақытша бұғаттау баптаулары</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Retention.Mode `</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (enum)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бұғаттау түрі:

- `GOVERNANCE` — уақытша басқарылатын бұғаттау
- `COMPLIANCE` — уақытша қатаң бұғаттау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Retention.RetainUntilDate`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:dateTime</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ISO8601 форматындағы объект бұғаттауының қолданылу мерзімі аяқталатын күн мен уақыт</p></td>
</tr>
</tbody>
</table>

Сұрау мысалы:

```curl
PUT /{Key+}?retention HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
x-amz-bypass-governance-retention: BypassGovernanceRetention
<?xml version="1.0" encoding="UTF-8"?>

```

## GetObjectLockConfiguration {params[number=1.5;position=prefix;anchor=api-spec-s3-get-object-lock-configuration]}

Әдепкі уақытша бұғаттаудың статусын алу.

Сұрау мысалы:

```curl
GET /?object-lock HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
```

Жауап мысалы:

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

`PutObjectLockConfiguration` әдісі әдепкі уақытша бұғаттауды орнату, баптау және алып тастау үшін қолданылады.

Сұрау денесі:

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

Сұрау параметрлері:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Түрі</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">`ObjectLockConfiguration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ObjectLockEnabled `</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`xs\:string (enum)`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бұғаттау статусы. `Enabled` — қосылған</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`complex element`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әдепкі бұғаттау ережесі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.DefaultRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`complex element`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әдепкі бұғаттау параметрі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.DefaultRetention.Mode`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`xs\:string (enum)`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бұғаттау түрі:

- `GOVERNANCE` — уақытша басқарылатын бұғаттау
- `COMPLIANCE` — уақытша қатаң бұғаттау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.DefaultRetention.Days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`xs\:integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объект жүктелген сәттен бастап күндермен бұғаттау мерзімі. `Years` параметрімен бір уақытта көрсетуге болмайды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.DefaultRetention.Years`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`xs\:integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объект жүктелген сәттен бастап жылдармен бұғаттау мерзімі. `Days` параметрімен бір уақытта көрсетуге болмайды</p></td>
</tr>
</tbody>
</table>

Сұрау мысалы:

```curl
PUT /?object-lock HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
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

