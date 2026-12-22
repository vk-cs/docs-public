# Объект {params[number=1;position=prefix;anchor=api-spec-s3-tagging]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


Объектілерді тегтермен таңбалаумен жұмыс істеуге арналған әдістер:

- [PutObjectTagging](#api-spec-s3-put-object-tagging) — объект тегін қосу немесе өзгерту.
- [GetObjectTagging](#api-spec-s3-get-object-tagging) — объект тегін алу.
- [DeleteObjectTagging](#api-spec-s3-delete-object-tagging) — объектінің барлық тегтерін жою.

## PutObjectTagging {params[number=1.1;position=prefix;anchor=api-spec-s3-put-object-tagging]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>
Бар объектіге [тегтерді](/kz/storage/s3/concepts/features#s3-concepts-features-tagging) қосады. Егер объектіде тегтер бар болса, олар көрсетілген жаңа тегтермен ауыстырылады. Тег — кілт/мән жұбы.

Сұрау денесі:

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
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">`Tagging.TagSet`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Tag `</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">repeating complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Key` кілтінен және `Value` мәнінен тұратын тег. Бірнеше болуы мүмкін</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Tag.Key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (string)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тег кілті</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Tag.Value`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (string)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тег мәні</p></td>
</tr>
</tbody>
</table>

**Сәтті жауап коды**

HTTP: 200 OK.

**Қате кодтары**

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 50%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Қате коды</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
<th class="tableblock halign-left valign-top">HTTP статус коды</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">InternalError</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ішкі қате</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500 Internal Error</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">AccessDenied</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қол жеткізуге тыйым салынған. Есептік жазба ID-і бакет иесіне сәйкес келмейді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400 Bad Request</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">MalformedXML</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұраудағы XML схемаға сәйкес келмейді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400 Bad Request</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">MissingRequestBodyError</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау денесі бос</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400 Bad Request</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">BadRequest</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұраудағы тегтер саны орнатылған лимиттен көп</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400 Bad Request</p></td>
</tr>
</tbody>
</table>

## GetObjectTagging {params[number=1.2;position=prefix;anchor=api-spec-s3-get-object-tagging]}

Объект тегтерінің жиынын қайтарады.

Сұрау мысалы:

```curl
GET /{Key+}?tagging HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
```

Жауап мысалы:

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

Көрсетілген объектіден тегтердің бүкіл жиынын жояды.

Сұрау мысалы:

```curl
DELETE /{Key+}?tagging HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
```

**Сәтті жауап коды**

HTTP: 204.
