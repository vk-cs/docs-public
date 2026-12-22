# ivkcs_agent_script_result data source {params[number=1;position=prefix;anchor=ivkcs_agent_script_result]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The arguments of the `ivkcs_agent_script_result` data source are provided in [table 1](#tab_source_args).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_source_args" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 1 — Arguments of the ivkcs_agent_script_result data source</div>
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
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Format</th>
<th class="tableblock halign-left valign-top">Required</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`uuid`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Service deployment identifier</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`host`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The name of the host where the script was executed. Corresponds to the name specified in the `hosts` argument of the `ivkcs_agent_exec` resource</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The name of the script group. Corresponds to the value of the `name` argument of the `ivkcs_agent_exec` resource</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`index`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The script index. Corresponds to the value of the `step.index` argument of the `ivkcs_agent_exec` resource</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

The `ivkcs_agent_script_result` data source returns the attributes provided in [table 2](#tab_source_args1).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_source_args1" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 2 — Attributes of the ivkcs_agent_script_result data source</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`result`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The script execution result</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`structured_result`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The formatted result of the script execution</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of the `ivkcs_agent_script_result` data source</div>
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