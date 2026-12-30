# Язык поисковых запросов {params[number=1;position=prefix;anchor=logging-search-tools]}


Язык поисковых запросов позволяет:

- искать по одному или нескольким фильтрующим выражениям;
- применять логические операции и операции сравнения.

Для фильтрации логов используйте параметры фильтров в поисковой строке.


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 42.8571%;">
<col style="width: 28.5715%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Пример</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message: "значение"`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Поиск записей, в сообщениях которых есть заданные значения. Является параметром по умолчанию, в запросе можно не указывать</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message: "Hello world!"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp <ОПЕРАТОР_СРАВНЕНИЯ> "<ЗНАЧЕНИЕ>"`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Поиск записей, отправленных в заданный промежуток времени</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp >= "2022-04-10T00:00:00Z"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`level`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`level <ОПЕРАТОР_СРАВНЕНИЯ> <ЗНАЧЕНИЕ>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Поиск записей с заданными уровнями логирования. Доступные уровни логирования — `DEBUG`, `INFO`, `WARN`, `ERROR`, `CRITICAL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`level = INFO`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload: <ЗНАЧЕНИЕ>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Поиск по тексту записей, в `json_payload` которых есть заданные значения. Вместо `json_payload` можно использовать сокращение `payload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload: warning`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload.field.search`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload.<ПОЛЕ>: <ЗНАЧЕНИЕ>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Лексикографический поиск записей по элементам `json_payload`. Префикс `json_payload` можно не указывать, если корневой элемент дерева не совпадает ни с одним из параметров. Вместо `json_payload` можно использовать сокращение `payload`.

Проверить существование элемента в `json_payload` можно с помощью оператора `EXISTS: json_payload.result EXISTS`. Такой фильтр выведет записи, в `json_payload` которых есть элемент `result`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload.status: created`</p></td>
</tr>
</tbody>
</table>

Для фильтрации списка записей в журнале используйте в поисковой строке пары `<ИМЯ_ПАРАМЕТРА>`/`<ЗНАЧЕНИЕ_ПАРАМЕТРА>`. 

<info>


Если в строке поиска ввести только значение параметра без его имени, записи будут отфильтрованы по вхождению этого значения в параметр `message`.

</info>


## Особенности поиска {params[number=1.1;position=prefix;anchor=logging-search-tools-prop]}

1. Символы `"`, `'` и `＼` в строке поиска экранируются с помощью `＼`.
1. Значение можно не брать в кавычки, если оно:

    - начинается с буквы латинского алфавита и содержит только буквы латинского алфавита, цифры и знаки подчеркивания;
    - является целым числом без знака.

1. Формат значений времени: [RFC3339](https://www.ietf.org/rfc/rfc3339.txt).


## Операторы сравнения {params[number=1.2;position=prefix;anchor=logging-search-tools-operators]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`level > DEBUG`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Меньше</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`level < DEBUG`</p></td>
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

## Логические операторы {params[number=1.3;position=prefix;anchor=logging-search-tools-filters]}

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

## Порядок вычислений {params[number=1.4;position=prefix;anchor=logging-search-tools-order]}

Используйте скобки для задания определенного порядка вычислений, например:

```sql
ПАРАМЕТР_1: "ЗНАЧЕНИЕ_1" AND (ПАРАМЕТР_2 = "ЗНАЧЕНИЕ_2" OR ПАРАМЕТР_3 "ЗНАЧЕНИЕ_3")
```
В этом примере будут найдены записи, в которых параметр `ПАРАМЕТР_1` содержит подстроку `"ЗНАЧЕНИЕ_1"` и выполнено хотя бы одно из двух условий:

- Значение параметра `ПАРАМЕТР_2` равно `"ЗНАЧЕНИЕ_2"`.
- Значение параметра `ПАРАМЕТР_3` меньше, чем `"ЗНАЧЕНИЕ_3"` в лексикографическом смысле.
