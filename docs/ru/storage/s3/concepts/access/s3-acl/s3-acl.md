# Управление доступом (ACL) {params[number=1;position=prefix;anchor=s3-concepts-acl]}

ACL (Access Control List, список управления доступом) в сервисе VK Object Storage определяет, каким учетным записям или группам хранилища предоставляется доступ к бакету или объекту. У каждого бакета или объекта свой ACL, который может содержать до 100 элементов. В каждом элементе указывается [получатель прав](#s3-concepts-acl-permittees) и вид [разрешения](#s3-concepts-acl-permissions), которое ему выдается. При получении запроса к бакету и объекту VK Object Storage проверяет в соответствующих ACL, есть ли у отправителя запроса нужные права.

Сервис VK Object Storage поддерживает набор [стандартных ACL](#s3-concepts-acl-pre-set) — заранее подготовленных списков получателей прав и назначенных им разрешений. При создании бакета VK Object Storage по умолчанию применяется стандартный ACL `private`. Этот ACL дает полный контроль над бакетом его владельцу и запрещает доступ остальным пользователям.

ACL объекта может назначаться:

- При загрузке в бакет нового объекта через личный кабинет вы выбираете для него один из [стандартных ACL](#s3-concepts-acl-pre-set).
- При загрузке с помощью API вы можете указать ACL объекта в теле или заголовках запроса.

Если не указывать ACL, новому бакету или объекту будет назначен стандартный ACL `private` с максимально ограниченным доступом: при создании бакета доступ получит только владелец бакета, при добавлении объекта доступ получит только владелец объекта.

В дальнейшем ACL для бакета или объекта можно изменить. ACL бакета и объекта внутри него могут различаться.

Параметры ACL могут быть переданы [переданы](../../../instructions/access-management/acl#s3-instructions-acl) через [конфигурацию](../../../api/acl#api-spec-s3-acl-request-body) в формате:

- XML, при отправке запроса через API;
- JSON, если используется AWS CLI.

## Получатели прав {params[number=1.1;position=prefix;anchor=s3-concepts-acl-permittees]}

Права доступа к бакетам и объектам могут быть даны следующим категориям получателей:

- Проект VK Cloud.
- Предварительно определенные метагруппы:

    - `AuthenticatedUsers` — все учетные записи VK Object Storage в любом проекте VK Cloud.
    - `AllUsers` — любой анонимный пользователь, в том числе не являющийся пользователем VK Object Storage и VK Cloud.

<warn>


Используйте метагруппы только в случае необходимости.

Открыв доступ к бакету и объектам в нем неопределенному кругу лиц, вы не сможете контролировать операции с этими ресурсами, в том числе платные. Оплата операций с бакетом ложится на его владельца.

</warn>

## Разрешения {params[number=1.2;position=prefix;anchor=s3-concepts-acl-permissions]}


В таблице приведены виды разрешений, которые VK Object Storage поддерживает в ACL. Для каждого разрешения указано, какие права оно дает и какие операции разрешает выполнять при предоставлении на бакете и на объекте.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 42.8571%;">
<col style="width: 42.8572%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Разрешение ACL</th>
<th class="tableblock halign-left valign-top">Предоставлено для бакета</th>
<th class="tableblock halign-left valign-top">Предоставлено для объекта</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`READ`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получение списка объектов в бакете

HeadBucket, ListMultiparts, ListObjects, ListParts</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Чтение содержимого объекта и его метаданных

GetObject, HeadObject</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`WRITE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание, перезапись и удаление любого объекта в бакете

AbortMultipartUpload, CompleteMultipartUpload, InitiateMultipartUpload, UploadPart, PutObject, DeleteObject</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Неприменимо</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`READ_ACP`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Чтение ACL бакета

GetBucketAcl</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Чтение ACL объекта

GetObjectAcl</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`WRITE_ACP`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установка ACL для бакета

PutBucketAcl</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установка ACL для объекта

PutObjectAcl</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`FULL_CONTROL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все права в рамках разрешений для бакета: `READ`, `WRITE`, `READ_ACP` и `WRITE_ACP`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все права в рамках разрешений для объекта: `READ`, `READ_ACP` и `WRITE_ACP`</p></td>
</tr>
</tbody>
</table>

Информацию об операциях, перечисленных в таблице, можно найти в [разделе с описанием VK Object Storage API](../../../api#s3-api).

## Стандартные ACL {params[number=1.3;position=prefix;anchor=s3-concepts-acl-pre-set]}

VK Object Storage предоставляет предварительно настроенные списки управления доступом — стандартные ACL. Эти списки можно использовать в API-запросах на доступ к бакету, объекту или к их текущим ACL.

Стандартный ACL указывается в запросе с помощью HTTP-заголовка `x-amz-acl`. Можно указать только один стандартный ACL. Когда VK Object Storage получает запрос, содержащий стандартный ACL, он добавляет преднастроенные разрешения в ACL соответствующего бакета или объекта.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 14.2857%;">
<col style="width: 57.1429%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Стандартный ACL</th>
<th class="tableblock halign-left valign-top">Область применения</th>
<th class="tableblock halign-left valign-top">Преднастроенные разрешения</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`private`

(по умолчанию)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет и объект</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Владелец имеет полные права (`FULL_CONTROL`). Остальные пользователи не имеют прав доступа</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`public-read`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет и объект</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Владелец имеет полные права (`FULL_CONTROL`). Метагруппа `AllUsers` имеет доступ на чтение (`READ`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`authenticated-read`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет и объект</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Владелец имеет полные права (`FULL_CONTROL`). Метагруппа `AuthenticatedUsers` имеет права на чтение (`READ`)

Если указать этот стандартный ACL при создании бакета, VK Object Storage проигнорирует его</p></td>
</tr>
</tbody>
</table>