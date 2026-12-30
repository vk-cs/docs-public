# Lifecycle {params[number=1;position=prefix;anchor=api-spec-s3-lifecycle]}



Все доступные методы для работы с жизненным циклом объектов:

- [GetBucketLifecycleConfiguration](#api-spec-s3-get-bucket-lifecycle-configuration) — посмотреть конфигурацию жизненного цикла.
- [PutBucketLifecycle](#api-spec-s3-put-bucket-lifecycle) — установить конфигурацию с правилами жизненного цикла.
- [DeleteBucketLifecycle](#api-spec-s3-delete-bucket-lifecycle) — удалить конфигурацию жизненного цикла.

Конфигурация с правилами жизненного цикла передается в формате XML. Для фильтрации объектов, попадающих под правило, используются [теги](../../../../../storage/s3/concepts/features#s3-concepts-features-tagging) и [ключ объекта](../../../../../storage/s3/concepts/about#s3-concepts-about-object-key).

## XML-структура конфигурации жизненного цикла {params[number=1.1;position=prefix;anchor=api-spec-s3-lifecycle-request-body]}

<details>
<summary>Общий вид конфигурации с префиксом и тегами</summary>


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
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">repeating complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Правило жизненного цикла</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Expiration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Срок жизни объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Expiration.Days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:integer (integer)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество дней, через которое объект будет удален</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.ID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (string)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальный идентификатор правила</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (enum)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Статус правила. Возможные значения:

- `Enabled` — правило применяется;
- `Disabled` — правило не применяется</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Filter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Фильтр по объектам, к которым должно применяться правило</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Filter.And`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Логический оператор «И». Применяется для сочетания в одном правиле фильтрации по префиксу и нескольким тегам</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Filter.And.Prefix`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (string)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Префикс [ключа объекта](../../../../../storage/s3/concepts/about#s3-concepts-about-object-key).</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Filter.And.Tag`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">repeating complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Тег](../../../../../storage/s3/concepts/features#s3-concepts-features-tagging) объекта.</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Общий вид конфигурации только c префиксами</summary>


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
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">repeating complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Правило жизненного цикла</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Expiration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Срок жизни объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Expiration.Days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:integer (integer)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество дней, через которое объект будет удален</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.ID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (string)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальный идентификатор правила</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (enum)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Статус правила. Возможные значения:

- `Enabled` — правило применяется;
- `Disabled` — правило не применяется</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Filter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Фильтр по объектам, к которым должно применяться правило</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Filter.Prefix`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (string)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Префикс [ключа объекта](../../../../../storage/s3/concepts/about#s3-concepts-about-object-key).</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Общий вид конфигурации только по одному тегу</summary>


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
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">repeating complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Правило жизненного цикла</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Expiration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Срок жизни объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Expiration.Days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:integer (integer)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество дней, через которое объект будет удален</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.ID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (string)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальный идентификатор правила</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">xs\:string (enum)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Статус правила. Возможные значения:

- `Enabled` — правило применяется;
- `Disabled` — правило не применяется</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Filter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Фильтр по объектам, к которым должно применяться правило</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Rule.Filter.Tag`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">complex element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Тег](../../../../../storage/s3/concepts/features#s3-concepts-features-tagging)  объекта.</p></td>
</tr>
</tbody>
</table>
</details>

## GetBucketLifecycleConfiguration {params[number=1.2;position=prefix;anchor=api-spec-s3-get-bucket-lifecycle-configuration]}

Операция `GET` возвращает информацию по конфигурации жизненного цикла, установленной для бакета.

В конфигурации жизненного цикла для бакета можно указывать правило жизненного цикла с помощью префикса имени ключа объекта, одного или нескольких тегов объекта или сочетания обоих этих параметров. Ответ содержит элемент фильтра, которым можно воспользоваться для изменения параметров фильтра и выбора поднабора объектов, к которым должно быть применимо правило.

Пример запроса:

```curl
GET /?lifecycle HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
x-amz-content-sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
x-amz-date: 20200831T001757Z
Authorization: AWS4-HMAC-SHA256 Credential=II5JDQBAN3JYM4DNEB6C/20200831/ru-msk/s3/aws4_request,SignedHeaders=host;x-amz-content-sha256;x-amz-date,Signature=e92e48fb16dad3d9d332460adde86493b8930262d9385e002b0408e17a2781f4
```

Пример ответа:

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

В конфигурации жизненного цикла для бакета можно указывать правило жизненного цикла с помощью префикса имени ключа объекта.

Операция `PUT` создает новую конфигурацию жизненного цикла для бакета или заменяет существующую.

Пример запроса:

```curl
PUT /?lifecycle HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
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

Пример ответа:

```curl
HTTP/1.1 200 OK
Date: Mon, 31 Aug 2020 17:31:43 GMT
x-amz-request-id: tx00000000000000010ad2b-005a6135e2-f647d-ru-mska
Content-Length: 0
Content-Type: application/xml
Connection: close
```

## DeleteBucketLifecycle {params[number=1.4;position=prefix;anchor=api-spec-s3-delete-bucket-lifecycle]}

Операция `DELETE` удаляет конфигурацию жизненного цикла из указанного бакета. Удаляются все правила конфигурации жизненного цикла из подресурса жизненного цикла, связанного с бакетом, что позволяет исключать срок действия из объектов. Как следствие, сервис больше не будет автоматически удалять объекты согласно правилам, содержащимся в удаленной конфигурации жизненного цикла.

Пример запроса:

```curl
DELETE /?lifecycle HTTP/1.1
Host: my-test-bucket1.hb.ru-msk.vkcloud-storage.ru
x-amz-content-sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
x-amz-date: 20200831T204101Z
Authorization: AWS4-HMAC-SHA256 Credential=II5JDQBAN3JYM4DNEB6C/20200831/ru-msk/s3/aws4_request,SignedHeaders=host;x-amz-content-sha256;x-amz-date,Signature=376fe41764fe6493a33160b36055d8f617b92f9337bce0cf91bc9c5b1e7482b2
```

Пример ответа:

```curl
HTTP/1.1 204 No Content
Date: Mon, 31 Aug 2020 18:13:21 GMT
Connection: close
```
