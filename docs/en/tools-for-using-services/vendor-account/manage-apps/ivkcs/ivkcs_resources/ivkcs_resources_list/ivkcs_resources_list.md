# List of resources {params[number=1;position=prefix;anchor=ivkcs_resources_list]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The iVK CS provider resources are listed in [table 1](#tab_provider_resources).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_provider_resources" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 1 — iVK CS provider resources</div>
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
`ivkcs_ssh_keypair`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Creating a key pair that is not stored in the cloud platform</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_user_data`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Creating a cloud-config configuration to configure VMs during service instance deployment.

Agent initialization on hosts and pairing the agent with the configuration management service.

Used together with the `vkcs_compute_instance` resource of the VK CS provider</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_agent_init`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Agent initialization on hosts and pairing the agent with the configuration management service.

<warn>



This resource is deprecated. In Terraform manifests, use the `ivkcs_user_data` resource.

</warn></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_agent_exec`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Running scripts during service deployment</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_agent_check`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Monitoring the state of a service instance on hosts</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_s3`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Creating S3 buckets</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_dns`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Creating A records in the cloud platform DNS (fifth-level and higher domains)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_compute_instance_reboot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Rebooting a host during service deployment</p></td>
</tr>
</tbody>
</table>

</div>
</div>