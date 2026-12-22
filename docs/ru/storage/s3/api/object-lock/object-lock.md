# Object Lock {params[number=1;position=prefix;anchor=s3-api-object-lock]}


Методы для работы с блокировкой объектов:

- [GetObjectLegalHold](#api-spec-s3-get-object-legal-hold) — Получить статус бессрочной блокировки.
- [PutObjectLegalHold](#api-spec-s3-put-object-legal-hold) — Установить или снять бессрочную блокировку.
- [GetObjectRetention](#api-spec-s3-get-object-retention) — Получить статус временной блокировки.
- [PutObjectRetention](#api-spec-s3-put-object-retention) — Установить, настроить или снять временную блокировку.
- [GetObjectLockConfiguration](#api-spec-s3-get-object-lock-configuration) — Получить статус временной блокировки по умолчанию.
- [PutObjectLockConfiguration](#api-spec-s3-put-object-lock-configuration) — Установить, настроить или снять временную блокировку по умолчанию.

## GetObjectLegalHold {params[number=1.1;position=prefix;anchor=api-spec-s3-get-object-legal-hold]}

Возвращает статус бессрочной блокировки, установленной на объект.

Пример запроса:

```curl
GET /{Key+}?legal-hold HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
```

Пример ответа:

```curl
HTTP/1.1 200
<?xml version="1.0" encoding="UTF-8"?>
<LegalHold>
   <Status>string</Status>
</LegalHold>
```

## PutObjectLegalHold {params[number=1.2;position=prefix;anchor=api-spec-s3-put-object-legal-hold]}

Метод `PutObjectLegalHold` устанавливает или снимает бессрочную блокировку на объект.

Тело запроса:

```xml
<LegalHold xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
   <Status>string</Status>
</LegalHold>
```

Параметры запроса:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`LegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Настройки бессрочной блокировки объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`LegalHold.Status `</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (enum)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Статус бессрочной блокировки:

- `ON` — блокировка установлена
- `OFF` — блокировка снят</p></td>
</tr>
</tbody>
</table>

Пример запроса:

```curl
PUT /{Key+}?legal-hold HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
<?xml version="1.0" encoding="UTF-8"?>
<LegalHold xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
   <Status>string</Status>
</LegalHold>
```

## GetObjectRetention {params[number=1.3;position=prefix;anchor=api-spec-s3-get-object-retention]}

Получить статус временной блокировки, установленной на объект.

Пример запроса:

```curl
GET /{Key+}?retention HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
```

Пример ответа:

```curl
HTTP/1.1 200
<?xml version="1.0" encoding="UTF-8"?>
<Retention>
   <Mode>string</Mode>
   <RetainUntilDate>timestamp</RetainUntilDate>
</Retention>
```

## PutObjectRetention {params[number=1.4;position=prefix;anchor=api-spec-s3-put-object-retention]}

Метод `PutObjectRetention` устанавливает, настраивает или снимает временную блокировку на объект.

При выполнении метода для обхода временной управляемой блокировки укажите в запросе заголовок со значением `x-amz-bypass-governance-retention`.

Тело запроса:

```curl
<Retention xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
   <Mode>string</Mode>
   <RetainUntilDate>timestamp</RetainUntilDate>
</Retention>
```

Параметры запроса:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Retention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Настройки временной блокировки объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Retention.Mode `</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (enum)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип блокировки:

- `GOVERNANCE` — временная управляемая блокировка
- `COMPLIANCE` — временная строгая блокировка</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Retention.RetainUntilDate`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:dateTime</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дата и время истечения срока действия блокировки объекта в формате ISO8601</p></td>
</tr>
</tbody>
</table>

Пример запроса:

```curl
PUT /{Key+}?retention HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
x-amz-bypass-governance-retention: BypassGovernanceRetention
<?xml version="1.0" encoding="UTF-8"?>

```

## GetObjectLockConfiguration {params[number=1.5;position=prefix;anchor=api-spec-s3-get-object-lock-configuration]}

Получить статус временной блокировки по умолчанию.

Пример запроса:

```curl
GET /?object-lock HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
```

Пример ответа:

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

Метод `PutObjectLockConfiguration` используется для установки, настройки и снятия временной блокировки по умолчанию.

Тело запроса:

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
Параметры запроса:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">`ObjectLockConfiguration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ObjectLockEnabled `</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`xs\:string (enum)`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Статус блокировки. `Enabled` — включена</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`complex element`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Правило блокировки по умолчанию</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.DefaultRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`complex element`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Параметр блокировки по умолчанию</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.DefaultRetention.Mode`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`xs\:string (enum)`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип блокировки:

- `GOVERNANCE` — временная управляемая блокировка
- `COMPLIANCE` — временная строгая блокировка</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.DefaultRetention.Days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`xs\:integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Срок блокировки в днях от момента загрузки объекта. Нельзя указывать одновременно с `Years`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.DefaultRetention.Years`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`xs\:integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Срок блокировки в годах от момента загрузки объекта. Нельзя указывать одновременно с `Days`</p></td>
</tr>
</tbody>
</table>

Пример запроса:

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
