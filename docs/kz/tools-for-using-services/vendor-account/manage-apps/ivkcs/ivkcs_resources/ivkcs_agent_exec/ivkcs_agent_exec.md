# ivkcs_agent_exec ресурсы {params[number=1;position=prefix;anchor=ivkcs_agent_exec]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

`ivkcs_agent_exec` ресурсының аргументтері [1 кестеде](#tab_arguments) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_arguments" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 1 — ivkcs_agent_exec ресурсының аргументтері</div>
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
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Форматы</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`uuid`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервисді орналастыру идентификаторы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`step` аргументінде сипатталған скрипттердің жалпы атауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`hosts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипт орындалатын хосттар атауларының тізімі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, тізім элементтері — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`step`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Хосттарда агенттер орындайтын скрипттерді сипаттайды. Скрипттердің орындалу ретін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, бір элементтің құрылымы төмендегі кестеде келтірілген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Бір `step` элементінің аргументтері [2 кестеде](#tab_arguments1) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_arguments1" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 2 — Бір step элементінің аргументтері</div>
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
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Форматы</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
<th class="tableblock halign-left valign-top">Мәні өзгергенде ресурсты қайта жасау</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`index`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипттің индексі, орындалу ретін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипт тілі. Мүмкін мәндері:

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
Скриптті орындау параметрлері</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
set, тізім аргументтері — [3 кестеде](#tab_script_options)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`content`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипттің денесі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Скрипт опцияларын сипаттайтын `options` аргументтері [3 кестеде](#tab_script_options) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_script_options" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 3 — Скрипт опциялары</div>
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
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Форматы</th>
<th class="tableblock halign-left valign-top">Әдепкі мәні</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`environment_variables`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Жүйенің орта айнымалыларына қосымша орта айнымалыларының тізімі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
list, тізім элементтері — `<ENVIRONMENT_VARIABLE_NAME>=<VALUE>` форматындағы string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
—</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`exit_codes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипттің күтілетін шығу кодтары.

Егер скрипттің сәтті орындалғанын білдіретін шығу коды алынса, скриптке `success` статусы тағайындалады.

Егер скрипт қатамен аяқталғанын білдіретін шығу коды алынса, скрипт қайта іске қосылады. Барлық қайталап іске қосу әрекеттері нәтижесінде скрипт қатамен аяқталса, скрипт статусы — `failed`

Қайта іске қосу параметрлері келесі опцияларда берілген:

* `attempts`
* `attempt_pause`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
list, тізім элементтері — integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`0, -1`.

`0` коды — скрипт сәтті аяқталды.

`-1` коды — қатамен аяқталды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`halt_codes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипт қайта іске қосылатын болмайтын шығу кодтары</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
list, тізім элементтері — integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`125`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`stop_signal`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипттің орындалу уақыты асқан жағдайда скриптке жіберілетін сигнал — `SIGTERM`.

Тайм-аут `timeout` опциясында беріледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`15`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`stop_timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`SIGTERM` сигналы алынған сәттен бастап есептелетін тайм-аут. Тайм-аут біткеннен кейін процесс мәжбүрлі түрде аяқталады — `SIGKILL`.

Мәндер мысалдары:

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
Скрипт орындалатын директория</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`/tmp`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипт іске қосылатын пайдаланушы.

<warn>



Егер көрсетілген пайдаланушы табылмаса, скрипт әдепкі пайдаланушы атынан іске қосылады.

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
Скрипт іске қосылатын пайдаланушының тобы.

<warn>



Егер көрсетілген пайдаланушылар тобы табылмаса, скрипт әдепкі топ атынан іске қосылады.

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
Скриптті орындау тайм-ауты. Егер скрипт тайм-аут ішінде аяқталмаса, оған `SIGTERM` сигналы жіберіледі (`stop_signal` опциясында берілген).

Мән `stop_timeout` опциясы сияқты форматта беріледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`60s`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`attempts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипттің қатамен аяқталғаны туралы шығу кодтары алынған жағдайда (`exit_codes` опциясында берілген) скриптті қайта іске қосудың әрекеттер саны.

<warn>



`halt_codes` тізіміндегі кодтар скриптті қайта іске қоспайды.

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
Скриптті қайталап іске қосу арасындағы паузаның ұзақтығы.

Мән `stop_timeout` опциясы сияқты форматта беріледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`5s`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`pause_before`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипт іске қосылмай тұрғандағы паузаның ұзақтығы.

Мән `stop_timeout` опциясы сияқты форматта беріледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`0`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`pause_after`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипт аяқталғаннан кейінгі паузаның ұзақтығы.

Мән `stop_timeout` опциясы сияқты форматта беріледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`0`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`store_result`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипт орындалуының нәтижесін хост дискіне сақтау керек пе, жоқ па</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
true</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`structured_result_file`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипттің форматталған нәтижесі бар файлдың жолы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
—</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`once`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипт тек бір рет орындалатынын, әрбір қайталап орналастыру кезінде орындалатынын анықтайды.

Егер `true` мәні берілсе, скрипт сервисді алғашқы орналастыру кезінде ғана орындалады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`false`</p></td>
</tr>
</tbody>
</table>

</div>
</div>

`step` ішінде сипатталған әрбір скрипт үшін `ivkcs_agent_exec` ресурсы конфигурацияларды басқару сервисіне беру үшін скрипт хешін қамтитын `hash` атрибутын (string форматы) қайтарады. Алынған мәндер бойынша конфигурацияларды басқару сервисі хосттардың ағымдағы және мақсатты (Terraform манифесінде сипатталған) күйін салыстырады.