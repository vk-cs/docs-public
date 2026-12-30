# Файл settings.yaml {params[number=1;position=prefix;anchor=tf_manifest_settings]}



<info>


This article was translated with the help of artificial intelligence.

</info>

In the `settings.yaml` file, specify the parameters listed in [table 1](#tab_setting).

<info>



If the service package does not contain a `settings.yaml` file, the default parameter values will be applied to the Terraform manifests.

</info>

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_setting" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Parameters in the settings.yaml file</div>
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
<th class="tableblock halign-left valign-top">Required</th>
<th class="tableblock halign-left valign-top">Default value</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">preset</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The preset version — a set of providers for Terraform manifests. Possible values:

* `base_v2` — a stable preset with VK CS 0.5.5, iVK CS 1.0.1.
* `base_v3` — a stable preset with VK CS 0.7.1, iVK CS 1.2.0.
* `base_alpha` — the current preset under testing.

When new preset versions are released, the older versions remain available for use</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The latest stable preset</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">retry</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Determines whether to redeploy the infrastructure if the first Terraform manifest run failed. Possible causes of the error:

* Syntax or logic errors in the manifest.
* No access to the cloud platform.
* No `health check` received during monitoring (for more details, see the section [Monitoring](../tf_manifest_monitoring/#tf_manifest_monitoring)).
* Script execution failed.

Possible values:

* `yes` — enable infrastructure redeployment retries.
* `no` — disable infrastructure redeployment retries</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`yes`</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример файла `settings.yaml`</div>
<div class="pp-caption-block__content">

```yaml
preset: base_v3
retry: no
```

</div>
</div>