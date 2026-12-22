# Источник данных ivkcs_agent_script_result {params[number=1;position=prefix;anchor=ivkcs_agent_script_result]}

Аргументы источника данных `ivkcs_agent_script_result` приведены в [таблице 1](#tab_source_args).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_source_args" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Аргументы источника данных ivkcs_agent_script_result</div>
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
`host`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Имя хоста, где был выполнен скрипт. Соответствует имени, указанному в аргументе `hosts` ресурса `ivkcs_agent_exec`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Имя группы скриптов. Соответствует значению аргумента `name` ресурса `ivkcs_agent_exec`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`index`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Индекс скрипта. Соответствует значению аргумента `step.index` ресурса `ivkcs_agent_exec`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Источник данных `ivkcs_agent_script_result` возвращает атрибуты, приведенные в [таблице 2](#tab_source_args1).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_source_args1" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 2 — Атрибуты источника данных ivkcs_agent_script_result</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`result`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Результат выполнения скрипта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`structured_result`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Форматированный результат выполнения скрипта</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример источника данных `ivkcs_agent_script_result`</div>
<div class="pp-caption-block__content">

```hcl
data "ivkcs_agent_script_result" "step_1_result" {
  uuid  = var.instance_uuid
  host  = local.hosts_names[0]
  group = ivkcs_agent_exec.start.name
  index = 1

  depends_on = [
    ivkcs_agent_exec.start
  ]
}
```

</div>
</div>
