# The ivkcs_compute_instance_reboot resource {params[number=1;position=prefix;anchor=ivkcs_compute_instance_reboot]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The argument of the `ivkcs_compute_instance_reboot` resource is given in [table 1](#tab_arguments).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_arguments" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 1 — Argument of the ivkcs_compute_instance_reboot resource</div>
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
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Format</th>
<th class="tableblock halign-left valign-top">Required</th>
<th class="tableblock halign-left valign-top">Resource recreation upon value change</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`instance`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
ID of the host that will be rebooted.

The ID is computed by the resource that creates the host (the `vkcs_compute_instance` resource of the VK CS provider)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

If the reboot occurs immediately after creating a VM, use a pause between creation and reboot. The pause will ensure that all processes occurring during VM creation are completed.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of the `ivkcs_compute_instance_reboot` resource with a pause</div>
<div class="pp-caption-block__content">

```hcl

# Creating a pause
resource "time_sleep" "before_reboot" {
  create_duration = "30s"

  depends_on = [

    # Dependency on VM creation and disk attachment
    vkcs_compute_instance.compute,
    vkcs_compute_volume_attach.attached,
  ]
}

# VM reboot
resource "ivkcs_compute_instance_reboot" "reboot" {
  instance = vkcs_compute_instance.compute.id

  depends_on = [

    # Dependency on the pause
    time_sleep.before_reboot,
  ]
}

# Running scripts
resource "ivkcs_agent_exec" "start" {
  …
  depends_on = [

    # Dependency on VM reboot
    ivkcs_compute_instance_reboot.reboot,
  ]
  …
}
```

</div>
</div>