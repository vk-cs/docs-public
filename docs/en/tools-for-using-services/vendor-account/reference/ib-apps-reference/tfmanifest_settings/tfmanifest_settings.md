


<info>


This article was translated with the help of artificial intelligence.

</info>

The `settings.yaml` file contains parameters for executing the Terraform manifest that describes the deployment of your application.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`preset`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Preset version — a set of providers for Terraform manifests. Possible values:

* `base_v2` — stable preset with VK CS 0.5.5, iVK CS 1.0.1.
* `base_v3` — stable preset with VK CS 0.7.1, iVK CS 1.2.0.
* `base_alpha` — currently tested preset.

When new preset versions are released, older versions remain available for use</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Latest stable preset</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`retry`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Determines whether to re-deploy the infrastructure if the first execution of the Terraform manifest failed. Possible causes of the error:

* Syntax or logic errors in the manifest.
* No access to the cloud platform.
* No `health check` received during [monitoring]().
* Script execution failed.

Possible values:

* `yes` — enable infrastructure deployment retries.
* `no` — disable infrastructure deployment retries</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`yes`</p></td>
</tr>
</tbody>
</table>

Example of the `settings.yaml` file:

```yaml
preset: base_v3
retry: no
```