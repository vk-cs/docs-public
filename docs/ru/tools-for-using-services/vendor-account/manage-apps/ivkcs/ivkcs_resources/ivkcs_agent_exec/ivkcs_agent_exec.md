# Ресурс ivkcs_agent_exec {params[number=1;position=prefix;anchor=ivkcs_agent_exec]}

Аргументы ресурса `ivkcs_agent_exec` приведены в [таблице 1](#tab_arguments).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_arguments" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Аргументы ресурса ivkcs_agent_exec</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 18.1818%;">
<col style="width: 45.4545%;">
<col style="width: 18.1818%;">
<col style="width: 18.1819%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`uuid`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Идентификатор развертывания сервиса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Общее имя для скриптов, описанных в аргументе `step`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`hosts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Список имен хостов, где будет выполняться скрипт</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, элементы списка — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`step`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Описывает скрипты, которые будут запускаться агентами на хостах. Определяет порядок выполнения скриптов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, структура одного элемента приведена в таблице ниже</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Аргументы одного элемента `step` приведены в [таблице 2](#tab_arguments1).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_arguments1" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 2 — Аргументы одного элемента step</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 15.3846%;">
<col style="width: 38.4615%;">
<col style="width: 15.3846%;">
<col style="width: 15.3846%;">
<col style="width: 15.3847%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
<th class="tableblock halign-left valign-top">Пересоздание ресурса при изменении значения</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`index`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Индекс скрипта, определяет порядок выполнения</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Язык скрипта. Возможные значения:

* `bash`
* `python`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`options`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Параметры выполнения скрипта</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
set, аргументы списка — в [таблице 3](#tab_script_options)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`content`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тело скрипта</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Аргументы `options` для описания опций скрипта приведены в [таблице 3](#tab_script_options).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_script_options" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 3 — Опции скрипта</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 18.1818%;">
<col style="width: 45.4545%;">
<col style="width: 18.1818%;">
<col style="width: 18.1819%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Значение по умолчанию</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`environment_variables`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Список переменных окружения, дополнительных к переменным окружения системы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
list, элементы списка — string в формате `<ENVIRONMENT_VARIABLE_NAME>=<VALUE>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
—</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`exit_codes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Ожидаемые коды выхода скрипта.

Если получен код выхода, означающий успешное выполнение скрипта, то скрипту присваивается статус  `success`.

Если получен код выхода, означающий завершение скрипта с ошибкой, то скрипт будет запущен повторно. Если в результате всех повторных попыток скрипт завершен с ошибкой, то статус скрипта — `failed`

Параметры повторного запуска задаются в опциях:

* `attempts`
* `attempt_pause`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
list, элементы списка — integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`0, -1`.

Код `0` — скрипт завершен успешно.

Код `-1` — с ошибкой</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`halt_codes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Коды выхода скрипта, при которых скрипт не будет запущен повторно</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
list, элементы списка — integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`125`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`stop_signal`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сигнал, отправляемый скрипту, если превышен тайм-аут его выполнения — `SIGTERM`.

Тайм-аут задается в опции `timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`15`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`stop_timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тайм-аут, отсчитываемый с момента получения сигнала `SIGTERM`. По истечении тайм-аута процесс завершается принудительно — `SIGKILL`.

Пример значений:

* `1m`.
* `15s`.
* `1h`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`5s`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`cwd`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Директория для выполнения скрипта</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`/tmp`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Пользователь, от имени которого скрипт будет запущен.

<warn>



Если указанный пользователь не будет найден, то скрипт будет запущен от пользователя по умолчанию.

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`root`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Группа пользователя, от имени которого скрипт будет запущен.

<warn>



Если указанная группа пользователей не будет найдена, то скрипт будет запущен от группы по умолчанию.

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`root`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тайм-аут выполнения скрипта. Если скрипт не завершился в течение тайм-аута, то ему отправляется сигнал `SIGTERM` (задан в опции `stop_signal`).

Значение задается в таком же формате, как и опция `stop_timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`60s`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`attempts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Количество попыток повторного запуска скрипта, если получены коды выхода о завершении скрипта с ошибкой (заданы в опции `exit_codes`).

<warn>



Коды из списка `halt_codes` не приводят к повторному запуску скрипта.

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`3`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`attempt_pause`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Длительность паузы между повторными запусками скрипта.

Значение задается в таком же формате, как и опция `stop_timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`5s`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`pause_before`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Длительность паузы перед запуском скрипта.

Значение задается в таком же формате, как и опция `stop_timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`0`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`pause_after`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Длительность паузы после завершения скрипта.

Значение задается в таком же формате, как и опция `stop_timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`0`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`store_result`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сохранять или нет результат выполнения скрипта на диск хоста</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
true</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`structured_result_file`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Путь файла с форматированным результатом скрипта</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
—</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`once`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет, будет ли скрипт выполняться только один раз или будет выполняться при каждом повторном развертывании сервиса.

Если задано значение `true`, то скрипт будет выполнен только при первоначальном развертывании сервиса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`false`</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Для каждого скрипта, описанного в `step`, ресурс `ivkcs_agent_exec` возвращает атрибут `hash` (формат string), который содержит хеш скрипта для передачи в сервис управления конфигурациями. По полученным значениям сервис управления конфигурациями сравнивает текущее и целевое (описано в манифесте Terraform) состояние хостов.