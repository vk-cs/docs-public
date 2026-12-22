# The ivkcs_ssh_keypair resource {params[number=1;position=prefix;anchor=ivkcs_ssh_keypair]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The argument of the `ivkcs_ssh_keypair` resource is given in [table 1](#tab_arguments).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_arguments" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 1 — The ivkcs_ssh_keypair resource argument</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 13.3333%;">
<col style="width: 33.3333%;">
<col style="width: 13.3333%;">
<col style="width: 13.3333%;">
<col style="width: 13.3333%;">
<col style="width: 13.3335%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Format</th>
<th class="tableblock halign-left valign-top">Required</th>
<th class="tableblock halign-left valign-top">Default value</th>
<th class="tableblock halign-left valign-top">Resource recreation when the value is changed</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`bit_size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The size of the private and public SSH keys.

<info>



Check whether the OS has a restriction on the minimum SSH key size.

</info></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2048</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

The `ivkcs_ssh_keypair` resource returns the attributes given in [table 2](#tab_attributes).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_attributes" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 2 — The ivkcs_ssh_keypair resource attributes</div>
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
`public_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The public SSH key in the `RSA` format. Used in the `ssh_authorized_keys` argument of the [ivkcs_user_data resource](../ivkcs_user_data/#ivkcs_user_data) resource</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`private_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The private SSH key in the `RSA` format used to establish connections to VMs</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of the `ivkcs_ssh_keypair` resource</div>
<div class="pp-caption-block__content">

```hcl
resource "ivkcs_ssh_keypair" "key" {
  bit_size = 3072
}
```

</div>
</div>