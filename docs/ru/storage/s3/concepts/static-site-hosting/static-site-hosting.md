# Хостинг статических сайтов {params[number=1;position=prefix;anchor=s3-concepts-static-site-hosting]}

*Хостинг статических сайтов* (static site hosting) — дополнительная опция для [бакета](../about#s3-concepts-about-bucket) VK Object Storage, которая расширяет возможности доступа к статическому контенту. Без этой опции для получения содержания [объекта](../about#s3-concepts-about-object) используется URL, соответствующий его [ключу](../about#s3-concepts-about-object-key). Хостинг статических сайтов позволяет комбинировать статический контент с правилами перенаправления, а также задавать индексную страницу (например, `index.html`) и страницу ошибки, возвращаемую при ошибках запроса (например, `404`).

Примеры использования:

- сайт-визитка,
- личный блог,
- лендинги,
- перенаправление запросов,
- документация.

Статический сайт на основе VK Object Storage может состоять из:

- статического контента: HTML, CSS, файлы медиа (изображения, аудио, видео), документы (PDF, TXT) и другие форматы, доступные для просмотра в браузере.
- файлов сценариев (скриптов) на JavaScript, не требующих серверной обработки: раскрывающиеся меню, табы, аккордеоны и др.

После [установки](../../instructions/manage-static-site#s3-instructions-manage-static-site-setup) конфигурации, cтатический сайт доступен по адресу:

```text
https://<ИМЯ_БАКЕТА>.hb-website.<ENDPOINT_HOSTNAME>/<PREFIX>
```


Здесь:

- `<ИМЯ_БАКЕТА>` — имя бакета, для которого была установлена конфигурация статического сайта;
- `<ENDPOINT_HOSTNAME>` — имя хоста сервиса VK Object Storage, должен соответствовать [региону](/ru/tools-for-using-services/account/concepts/regions) аккаунта:

  - `hb.vkcloud-storage.ru` или `hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
  - `hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.
  
- `<PREFIX>` — префикс ключа объекта индексной страницы. Может быть пустым.

## JSON-конфигурация статического сайта {params[number=1.1;position=prefix;anchor=s3-concepts-static-site-hosting-config]}

Конфигурация предоставляется в формате JSON и используется при [управлении конфигурацией](../../instructions/manage-static-site#s3-instructions-manage-static-site) через AWS CLI.

Общая структура конфигурации:

```json
{
   "IndexDocument": {           // Индексная страница
      "Suffix": "string"
   },
   "ErrorDocument": {           // Страница ошибки
      "Key": "string"
   },
   "RoutingRules": [            // Правила перенаправления
      {
          "Condition": {
              "HttpErrorCodeReturnedEquals": "string",
         "KeyPrefixEquals": "string"
         },
         "Redirect": {
             "HostName": "string",
         "HttpRedirectCode": "string",
         "Protocol": "http"|"https",
         "ReplaceKeyPrefixWith": "string",
         "ReplaceKeyWith": "string"
         }
      }
   ...
   ],
    "RedirectAllRequestsTo": {   // Безусловное перенаправление всех запросов
    "HostName": "string",
    "Protocol": "http"|"https"
    }
}
```

### Параметры конфигурации индексной страницы {params[number=1.1.1;position=prefix;anchor=s3-concepts-static-site-hosting-indexdocument]}

`IndexDocument` — элемент конфигурации, который задает индексную страницу.

Совместимость `IndexDocument` с другими элементами конфигурации:


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Элемент конфигурации</th>
<th class="tableblock halign-left valign-top">Совместимость</th>
<th class="tableblock halign-left valign-top">Функциональность</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ErrorDocument`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Страница ошибки](#s3-concepts-static-site-hosting-errordocument)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RoutingRules`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Правила перенаправления](#s3-concepts-static-site-hosting-routingrules)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RedirectAllRequestsTo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Безусловное перенаправление](#s3-concepts-static-site-hosting-redirectallrequeststo)</p></td>
</tr>
</tbody>
</table>

Параметры `IndexDocument`:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 83.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">`IndexDocument` — элемент формата `object`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Suffix`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Суффикс (имя) для объекта индексной страницы.

Формат: `string`.

При открытии страницы сайта будет загружаться содержание объекта с указанным значением.

Не может содержать символ `/`.

Полный путь: `IndexDocument` → `Suffix`</p></td>
</tr>
</tbody>
</table>

<details>
<summary>Как обрабатываются запросы индексной страницы</summary>


Например, ваша индексная страница — это объект с именем `index.html`. В зависимости от конструкции запрашиваемого URL, VK Object Storage по-разному обработает запрос.

- При обращении к домашней странице, например `https://<ИМЯ_БАКЕТА>.hb-website.<ENDPOINT_HOSTNAME>` или `https://<ИМЯ_БАКЕТА>.hb-website.<ENDPOINT_HOSTNAME>/`, будет загружаться содержание объекта с ключом `index.html`.
- Если путь в URL заканчивается на `/`, будет загружаться содержание объекта с ключом `<СУФФИКС>index.html`. Например, при обращении по `https://<ИМЯ_БАКЕТА>.hb-website.<ENDPOINT_HOSTNAME>/images/photos/`, `<СУФФИКС>` имеет значение `images/photos/`. В итоге будет загружено содержимое объекта с ключом `images/photos/index.html`.
- Если путь в URL заканчивается не на `/`, сначала ссылка интерпретируется как запрос к конкретному объекту и VK Object Storage попытается вернуть его содержимое. Если такого объекта нет, будет выполнено перенаправление на путь с `/` в конце. Например, при обращении к `https://<ИМЯ_БАКЕТА>.hb-website.<ENDPOINT_HOSTNAME>/docs/billing` сначала будет запрошено содержимое объекта `docs/billing`. Если такого объекта нет, запрос будет перенаправлен на `https://<ИМЯ_БАКЕТА>.hb-website.<ENDPOINT_HOSTNAME>/docs/billing/`.
- Если индексную страницу не удалось обнаружить или к ней нет доступа, будут возвращены HTTP-коды ошибки `404` и `403` соответственно.
</details>

### Параметры конфигурации страницы ошибки {params[number=1.1.2;position=prefix;anchor=s3-concepts-static-site-hosting-errordocument]}

`ErrorDocument` — элемент конфигурации, который задает страницу ошибки. Используется вместе с элементом конфигурации `IndexDocument`, который задает [индексную страницу](#s3-concepts-static-site-hosting-indexdocument).

Например, при открытии несуществующей страницы возникнет ошибка `404`. Вместо несуществующей страницы загрузится содержание указанного объекта, например `errordoc/file.html`.

Совместимость `ErrorDocument` с другими элементами конфигурации:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Элемент конфигурации</th>
<th class="tableblock halign-left valign-top">Совместимость</th>
<th class="tableblock halign-left valign-top">Функциональность</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`IndexDocument`
(обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Индексная страница](#s3-concepts-static-site-hosting-indexdocument)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RoutingRules`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Правила перенаправления](#s3-concepts-static-site-hosting-routingrules)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RedirectAllRequestsTo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Безусловное перенаправление](#s3-concepts-static-site-hosting-redirectallrequeststo)</p></td>
</tr>
</tbody>
</table>

Параметры `ErrorDocument`:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 83.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">`ErrorDocument` — элемент формата `object`.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Полный ключ объекта страницы с ошибкой.

Формат: `string`.

При HTTP-ответе `4XX`, для которого в `RoutingRules` нет [правила перенаправления](#s3-concepts-static-site-hosting-routingrules), будет загружаться содержание из объекта с указанным ключом. Перенаправление не выполняется.

Полный путь: `ErrorDocument` → `Key`</p></td>
</tr>
</tbody>
</table>

### Параметры конфигурации правил перенаправления {params[number=1.1.3;position=prefix;anchor=s3-concepts-static-site-hosting-routingrules]}

`RoutingRules` — элемент конфигурации, который задает правила перенаправления. Используется вместе с элементом конфигурации `IndexDocument`, который задает [индексную страницу](#s3-concepts-static-site-hosting-indexdocument).

<warn>


При составлении конфигурации избегайте правил, способных образовать бесконечный цикл перенаправления. Например, после перенаправления по правилу `RoutingRules[1]` новый запрос удовлетворяет `Condition` из `RoutingRules[2]`, которое перенаправляет на изначальный адрес, который соответствует `Condition` из `RoutingRules[1]`.

</warn>

Совместимость `RoutingRules` с другими элементами конфигурации:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Элемент конфигурации</th>
<th class="tableblock halign-left valign-top">Совместимость</th>
<th class="tableblock halign-left valign-top">Функциональность</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`IndexDocument`
(обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Индексная страница](#s3-concepts-static-site-hosting-indexdocument)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ErrorDocument`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Страница ошибки](#s3-concepts-static-site-hosting-errordocument)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RedirectAllRequestsTo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Безусловное перенаправление](#s3-concepts-static-site-hosting-redirectallrequeststo)</p></td>
</tr>
</tbody>
</table>

Параметры `RoutingRules`:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 72.7273%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">`RoutingRules` — правила перенаправления в формате `array` (массив):
- Каждый элемент массива `RoutingRules[i]` — отдельное правило в формате `object`, в котором задаются условие `Condition` и параметры перенаправления `Redirect`.
- Правила применяются в том порядке, в котором они указаны в массиве `RoutingRules`.
- Если правило сработало, формируется новый запрос, к которому также применяются правила `RoutingRules`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Condition`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Условия срабатывания правила в формате `object`.

Если не указано ни одного условия, перенаправление будет срабатывать для всех запросов. 

Полный путь: `RoutingRules[i]` → `Condition`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HttpErrorCodeReturnedEquals`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Код ошибки в формате `4XX` или `5XX`, при котором срабатывает правило.

Если используется вместе с `KeyPrefixEquals`, правило сработает только при соблюдении обоих условий.

Формат: `string`.

При получении HTTP-ответа с указанным кодом ошибки срабатывает правило, указанное в `RoutingRules[i]` → `Redirect`.

Полный путь: `RoutingRules[i]` → `Condition` → `HttpErrorCodeReturnedEquals`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`KeyPrefixEquals`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Префикс ключа запрошенного объекта. Если указать полный ключ, правило будет применяться только к этому объекту.

Если используется вместе с `HttpErrorCodeReturnedEquals`, правило сработает только при соблюдении обоих условий.

Формат: `string`.

При открытии страницы с указанным ключом или префиксом срабатывает правило, указанное в `RoutingRules[i]` → `Redirect`.

Полный путь: `RoutingRules[i]` → `Condition` → `KeyPrefixEquals`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Redirect`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Задает настройки перенаправления в формате `object`.

Полный путь: `RoutingRules[i]` → `Redirect`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HostName`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя того хоста, на который будет выполнено перенаправление.

Формат: `string`.

Может использоваться совместно с другими параметрами `Redirect`.

Если значение не указано, имя хоста не будет изменено.

Полный путь: `RoutingRules[i]` → `Redirect` → `HostName`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HttpRedirectCode`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">HTTP-код в формате `3XX`, который будет возвращаться при перенаправлении.

Формат: `string`.

Если значение не указано, используется код ответа по умолчанию — `301`.

Может использоваться совместно с другими параметрами `Redirect`.

Полный путь: `RoutingRules[i]` → `Redirect` → `HttpRedirectCode`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Protocol`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Указывается при необходимости изменить протокол.

Формат: `string`.

Возможные значения: `http`, `https`.

Может использоваться совместно с другими параметрами `Redirect`.

Полный путь: `RoutingRules[i]` → `Redirect` → `Protocol`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ReplaceKeyPrefixWith`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Префикс ключа объекта, на который необходимо заменить префикс запрошенного объекта.

Формат: `string`.

При указании пустой строки новый запрос будет без префикса.

Обычно используется вместе с `RoutingRules[i]` → `Condition` → `KeyPrefixEquals` для перенаправления группы объектов с одного префикса на другой.

Может использоваться совместно с параметрами `HostName`, `HttpRedirectCode` и `Protocol`.

Несовместимо с параметром `ReplaceKeyWith`.

Полный путь: `RoutingRules[i]` → `Redirect` → `ReplaceKeyPrefixWith`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ReplaceKeyWith`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ключ объекта, на который нужно перенаправить.

Формат: `string`.

Может использоваться совместно с параметрами `HostName`, `HttpRedirectCode` и `Protocol`.

Несовместимо с параметром `ReplaceKeyPrefixWith`.

Полный путь: `RoutingRules[i]` → `Redirect` → `ReplaceKeyWith`</p></td>
</tr>
</tbody>
</table>

### Параметры конфигурации безусловного перенаправления {params[number=1.1.4;position=prefix;anchor=s3-concepts-static-site-hosting-redirectallrequeststo]}

`RedirectAllRequestsTo` — элемент конфигурации, который задает безусловные правила перенаправления для всех запросов сайта.

<info>



Безусловное перенаправление может работать и с пустым бакетом.

</info>

Совместимость `RedirectAllRequestsTo` с другими элементами конфигурации:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Элемент конфигурации</th>
<th class="tableblock halign-left valign-top">Совместимость</th>
<th class="tableblock halign-left valign-top">Функциональность</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`IndexDocument`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Индексная страница](#s3-concepts-static-site-hosting-indexdocument)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ErrorDocument`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Страница ошибки](#s3-concepts-static-site-hosting-errordocument)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RoutingRules`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Правила перенаправления](#s3-concepts-static-site-hosting-routingrules)</p></td>
</tr>
</tbody>
</table>

Параметры `RedirectAllRequestsTo`:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 83.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">`RedirectAllRequestsTo` — элемент формата `object`, задает безусловные правила перенаправления для всех запросов сайта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HostName`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя того хоста, на который будет выполнено перенаправление. Обязательный параметр.

Формат: `string`.

Может использоваться совместно с `Protocol`.

Полный путь: `RedirectAllRequestsTo` → `HostName`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Protocol`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Указывается при необходимости изменить протокол.

Формат: `string`.

Возможные значения: `http`, `https`.

Может использоваться совместно с `HostName`.

Полный путь: `RedirectAllRequestsTo` → `Protocol`</p></td>
</tr>
</tbody>
</table>

## Примеры конфигураций {params[number=1.2;position=prefix;anchor=s3-concepts-static-site-hosting-examples]}

Некоторые параметры несовместимы друг с другом, поэтому число их комбинаций ограничено. 

- Только [индексная страница](#s3-concepts-static-site-hosting-indexdocument) `IndexDocument`:

    ```json
    {
        "IndexDocument": {
        "Suffix": "index.html"
        }
    }
    ```

- [Индексная страница](#s3-concepts-static-site-hosting-indexdocument) `IndexDocument` и [страница ошибки](#s3-concepts-static-site-hosting-errordocument) `ErrorDocument`:

    ```json
    {
        "IndexDocument": {
        "Suffix": "index.html"
        },
        "ErrorDocument": {
        "Key": "error.html"
        }
    }
    ```

- [Индексная страница](#s3-concepts-static-site-hosting-indexdocument) `IndexDocument` и [правила перенаправления](#s3-concepts-static-site-hosting-routingrules) `RoutingRules`:

    ```json
    {
        "IndexDocument": {
        "Suffix": "index.html"
        },
        "RoutingRules": [
        {
            "Condition": {
            "KeyPrefixEquals": "docs/"
            },
            "Redirect": {
            "ReplaceKeyPrefixWith": "documents/",
            "HttpRedirectCode": "301"
            }
        }
        ]
    }
    ```

    В приведенном примере все запросы с префиксом `docs/` будут перенаправляться на `documents/` и возвращать HTTP-код ответа `301`.

- [Индексная страница](#s3-concepts-static-site-hosting-indexdocument) `IndexDocument`, [страница ошибки](#s3-concepts-static-site-hosting-errordocument) `ErrorDocument` и [правила перенаправления](#s3-concepts-static-site-hosting-routingrules) `RoutingRules`:

    ```json
    {
        "IndexDocument": {
        "Suffix": "index.html"
        },
        "ErrorDocument": {
        "Key": "error.html"
        },
        "RoutingRules": [
        {
            "Condition": {
            "HttpErrorCodeReturnedEquals": "404"
            },
            "Redirect": {
            "ReplaceKeyWith": "index.html",
            "HttpRedirectCode": "302"
            }
        }
        ]
    }
    ```

    В приведенном примере при HTTP-ошибке `404` запрос перенаправляется на `index.html`, при других ошибках возвращается содержимое `error.html`.

- [Безусловное перенаправление](#s3-concepts-static-site-hosting-redirectallrequeststo) `RedirectAllRequestsTo` для всех запросов: 

    ```json
    {
        "RedirectAllRequestsTo": {
        "HostName": "example.com",
        "Protocol": "https"
        }
    }
    ```

    В приведенном примере все запросы перенаправляются на `example.com` по протоколу `https`. В ответе всегда возвращается код `301`.
