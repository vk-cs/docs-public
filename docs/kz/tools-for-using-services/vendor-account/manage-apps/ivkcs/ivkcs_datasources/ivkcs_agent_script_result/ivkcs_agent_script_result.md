# ivkcs_agent_script_result дереккөзі {params[number=1;position=prefix;anchor=ivkcs_agent_script_result]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

`ivkcs_agent_script_result` дереккөзінің аргументтері [1 кестеде](#tab_source_args) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_source_args" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 1 — ivkcs_agent_script_result дереккөзінің аргументтері</div>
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
Сервисті орналастыру идентификаторы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`host`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипт орындалған хосттың атауы. `ivkcs_agent_exec` ресурсының `hosts` аргументінде көрсетілген атауға сәйкес келеді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипттер тобының атауы. `ivkcs_agent_exec` ресурсының `name` аргументінің мәніне сәйкес келеді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`index`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипт индексі. `ivkcs_agent_exec` ресурсының `step.index` аргументінің мәніне сәйкес келеді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

`ivkcs_agent_script_result` дереккөзі [2 кестеде](#tab_source_args1) келтірілген атрибуттарды қайтарады.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_source_args1" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 2 — ivkcs_agent_script_result дереккөзінің атрибуттары</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`result`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Скрипттің орындалу нәтижесі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`structured_result`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Скрипттің орындалу нәтижесінің форматталған түрі</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">`ivkcs_agent_script_result` дереккөзінің мысалы</div>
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