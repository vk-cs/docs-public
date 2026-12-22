# Язык поисковых запросов {params[number=1;position=prefix;anchor=event-log-search-language]}


Язык поисковых запросов позволяет:

- искать по одному или нескольким фильтрующим выражениям;
- применять логические операции и операции сравнения.

Для фильтрации логов используйте параметры фильтров в поисковой строке.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`event_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальный идентификатор события</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время возникновения события, [RFC3339](https://www.ietf.org/rfc/rfc3339.txt).

Пример: 2006-01-02T15:04:05Z07:00</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`action`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип события</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`request_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор запроса, служит для связи с Cloud Logging</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`severity`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Серьезность события. Доступные значения: `DEFAULT`,`DEBUG`, `INFO`, `NOTICE`, `WARNING`, `ERROR`, `CRITICAL`, `ALERT`, `EMERGENCY`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Понятное человеку описание события</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`source.id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор источника события</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`source.address`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">IP-адрес источника события</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`subject.user_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор субъекта — пользователя, с действиями которого связано событие</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`subject.address`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">IP-адрес пользователя</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`subject.project_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор проекта в OpenStack</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`subject.metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дополнительные метаданные, определяющие пользователя.

Например: `subject.metadata.email` — почта пользователя</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`resource.id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор ресурса в OpenStack или аналогичный</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`resource.type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип ресурса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`resource.metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дополнительные метаданные, определяющие ресурс.

Например:

- `resource.metadata.service_id` — имя сервиса (`DBaaS`);
- `resource.metadata.group_id` — имя подсервиса (`Redis`);
- `resource.metadata.stream_id` — имя объекта, где находится ресурс (`DB_id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status.code`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Код статуса выполнения операции.

Например, код [HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) или код [gRPC](https://developers.google.com/maps-booking/reference/grpc-api/status_codes)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status.message`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Описание статуса выполнения операции</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`labels`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Метки, по которым можно искать события</p></td>
</tr>
</tbody>
</table>


Для фильтрации списка записей в журнале используйте в поисковой строке пары `<ИМЯ_ПАРАМЕТРА>`/`<ЗНАЧЕНИЕ_ПАРАМЕТРА>`. 

<info>


Если в строке поиска ввести только значение параметра без его имени, записи будут отфильтрованы по вхождению этого значения в параметр `message`.

</info>

## Особенности поиска {params[number=1.1;position=prefix;anchor=event-log-search-lang-prop]}


1. Символы `"`, `'` и `＼` в строке поиска экранируются с помощью `＼`.
1. Значение можно не брать в кавычки, если оно:

    - начинается с буквы латинского алфавита и содержит только буквы латинского алфавита, цифры и знаки подчеркивания;
    - является целым числом без знака.

1. Формат значений времени: [RFC3339](https://www.ietf.org/rfc/rfc3339.txt).
1. Все значения во вложенных объектах рассматриваются как строки и сравниваются в лексикографическом порядке.
1. Поддерживается поиск по параметрам-массивам с помощью операторов `:`, `=`, `<>`.

## Операторы сравнения {params[number=1.2;position=prefix;anchor=event-log-search-lang-operators]}


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Оператор</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Пример</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`=`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Равно</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message="ИСКОМЫЙ_ТЕКСТ"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Не равно</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message<>"ИСКОМЫЙ_ТЕКСТ"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Больше</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`severity > DEBUG`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Меньше</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`severity < DEBUG`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`>=`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Больше либо равно</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp >= "2023-04-10T10:20:00Z"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<=`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Меньше либо равно</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp <= "2023-04-10T10:20:00Z"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`:`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Содержит</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message: "ИСКОМЫЙ_ТЕКСТ"`</p></td>
</tr>
</tbody>
</table>

## Логические операторы {params[number=1.3;position=prefix;anchor=event-log-search-lang-filters]}

Объединить несколько условий в одном фильтре можно с помощью логических операторов.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Оператор</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Пример</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AND`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удовлетворяет всем условиям</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`service_id=databases AND severity=ERROR`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`OR`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удовлетворяет как минимум одному условию</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`severity=ERROR OR status.code=500`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NOT`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Не удовлетворяет этому условию</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NOT message: hello`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`EXIST`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запись содержит этот параметр</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`subject.metadata.email EXIST`</p></td>
</tr>
</tbody>
</table>

## Порядок вычислений {params[number=1.4;position=prefix;anchor=event-log-search-lang-order]}

Используйте скобки для задания определенного порядка вычислений, например:

```sql
ПАРАМЕТР_1: "ЗНАЧЕНИЕ_1" AND (ПАРАМЕТР_2 = "ЗНАЧЕНИЕ_2" OR ПАРАМЕТР_3 "ЗНАЧЕНИЕ_3")
```
В этом примере будут найдены записи, в которых параметр `ПАРАМЕТР_1` содержит подстроку `"ЗНАЧЕНИЕ_1"` и выполнено хотя бы одно из двух условий:

- Значение параметра `ПАРАМЕТР_2` равно `"ЗНАЧЕНИЕ_2"`.
- Значение параметра `ПАРАМЕТР_3` меньше, чем `"ЗНАЧЕНИЕ_3"` в лексикографическом смысле.

## Примеры выражений {params[number=1.5;position=prefix;anchor=event-log-search-lang-examples]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Выражение</th>
<th class="tableblock halign-left valign-top">Результат поиска</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`source.id=iam AND (subject.address="127.0.0.1" OR status.code=500)`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все события сервиса IAM, произошедшие с пользователем по IP-адресу `127.0.0.1` или вызвавшие код ошибки 500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`severity=CRITICAL AND subject.metadata.email: "@example.ru"`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все критические события, произошедшие у пользователей с почтовым доменом `example.ru`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp > "2023-06-02T15:04:05Z03:00" AND source.address="127.0.0.1" AND resource.metadata.stream_id="2278584446"`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Все события, произошедшие на объекте с именем `2278584446` по IP-адресу `127.0.0.1` после 15:04:05 2 июня 2023 года. Время указано для часового пояса UTC+3</p></td>
</tr>
</tbody>
</table>