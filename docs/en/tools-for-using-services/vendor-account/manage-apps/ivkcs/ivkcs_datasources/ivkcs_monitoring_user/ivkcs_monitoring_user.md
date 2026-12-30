# ivkcs_monitoring_user data source {params[number=1;position=prefix;anchor=ivkcs_monitoring_user]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The `ivkcs_monitoring_user` data source returns the attributes listed in [table 1](#tab_attributes). The attributes allow configuring the output plugin of the monitoring agent (Telegraf) to send metrics to Cloud Monitoring (for more information, see the section [Integration with the Cloud Monitoring of the cloud platform](../../../ib_cloud_monitoring)).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_attributes" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 1 — Attributes of the ivkcs_monitoring_user data source</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 50%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Value</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`user_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ID of the service user in the Keycloak of the cloud platform</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
From the provider</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`password`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Password of the service user in the Keycloak of the cloud platform. Contains sensitive data</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Generated when the monitoring agent is installed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`project_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Project identifier (OpenStack PID) of the cloud platform</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
From the provider</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`auth_url`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Authorization URL in the cloud platform</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://infra.mail.ru:5000/v3/`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`namespace`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Namespace in the Cloud Monitoring service</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`mcs/vm`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`endpoint`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">URL for sending metrics to Cloud Monitoring</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`monitoring.mcs.mail.ru:443`</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of the `ivkcs_monitoring_user` data source</div>
<div class="pp-caption-block__content">

```hcl
data "ivkcs_monitoring_user" "write" {}
```

</div>
</div>