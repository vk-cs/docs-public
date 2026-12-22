# Object {params[number=1;position=prefix;anchor=api-spec-s3-tagging]}


Методы для работы с маркировкой объектов тегами:

- [PutObjectTagging](#api-spec-s3-put-object-tagging) — Добавить или изменить тег объекта.
- [GetObjectTagging](#api-spec-s3-get-object-tagging) — Получить тег объекта.
- [DeleteObjectTagging](#api-spec-s3-delete-object-tagging) — Удалить все теги объекта.

## PutObjectTagging {params[number=1.1;position=prefix;anchor=api-spec-s3-put-object-tagging]}

Добавляет [теги](../../../../../storage/s3/concepts/features#s3-concepts-features-tagging) к существующему объекту. Если у объекта есть теги, они заменяются указанными новыми тегами. Тег — это пара ключ/значение.

Тело запроса:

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
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">`Tagging.TagSet`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Tag `</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">repeating complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тег, состоящий из ключа `Key` и значения `Value`. Может быть несколько</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Tag.Key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (string)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ключ тега</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Tag.Value`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (string)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Значение тега</p></td>
</tr>
</tbody>
</table>

**Код успешного ответа**

HTTP: 200 OK.

**Коды ошибок**

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 50%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код ошибки</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">HTTP-код статуса</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">InternalError</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Внутренняя ошибка</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500 Internal Error</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">AccessDenied</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступ запрещен. ID учетной записи не соответствует владельцу бакета</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">403 Forbidden</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">MalformedXML</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">XML запроса не соответствует схеме</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400 Bad Request</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">MissingRequestBodyError</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пустое тело запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400 Bad Request</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">BadRequest</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">В запросе количество тегов больше установленного лимита</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400 Bad Request</p></td>
</tr>
</tbody>
</table>

## GetObjectTagging {params[number=1.2;position=prefix;anchor=api-spec-s3-get-object-tagging]}

Возвращает набор тегов объекта.

Пример запроса:

```curl
GET /{Key+}?tagging HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
```

Пример ответа:

```curl
HTTP/1.1 200
<?xml version="1.0" encoding="UTF-8"?>
<Tagging>
   <TagSet>
      <Tag>
         <Key>key-object1</Key>
         <Value>value-object1</Value>
      </Tag>
      <Tag>
         <Key>key-object2</Key>
         <Value>value-object2</Value>
      </Tag>
   </TagSet>
</Tagging>
```

## DeleteObjectTagging {params[number=1.3;position=prefix;anchor=api-spec-s3-delete-object-tagging]}

Удаляет весь набор тегов из указанного объекта.

Пример запроса:

```curl
DELETE /{Key+}?tagging HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
```

**Код успешного ответа**

HTTP: 204.