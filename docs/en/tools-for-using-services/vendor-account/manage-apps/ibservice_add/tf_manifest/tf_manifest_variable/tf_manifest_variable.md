# Input variables for resource configuration {params[number=1;position=prefix;anchor=tf_manifest_variable]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Describe the input variables for resource configuration. Variables can be conditionally divided into the groups shown in [table 1](#tab_tf_variables).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_tf_variables" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 1 — Terraform variables</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 22.2222%;">
<col style="width: 55.5555%;">
<col style="width: 22.2223%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Group</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Possible types</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Special</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Variables that allow using data received from the broker.

The following variables are supported:

* `instance_uuid` — the service deployment identifier. Used in the description of most iVK CS provider resources.
* `email` — the email of the user who connected the service.

When such variables are declared in the manifest, their values will be obtained by Terraform automatically</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">External</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Variables that allow setting values of tariff options configured in the tariff plan configuration wizard.

The variable name must match the name of the tariff option YAML file.

Besides declaring such a variable in the manifest, it must also be:

* Described as a tariff option in its YAML file.
* Specified in the tariff plan (file `plans/<PLAN_NAME>/plan.yaml`).
* Specified in the tariff plan configuration wizard (file `plans/<PLAN_NAME>/display.yaml`).

A default value can be set for an external variable. It will be applied if the external value cannot be obtained</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">number, string, boolean</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Local</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Variables used only in the manifest. Set the value in the `default` argument when declaring the variable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Types supported by Terraform</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<warn>



When declaring a variable, specify the type in the `type` parameter.

</warn>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of declaring special variables</div>
<div class="pp-caption-block__content">

```hcl

# Service deployment identifier
variable "instance_uuid" {
  type    = string
}

# User email
variable "email" {
  type    = string
}
```

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of declaring external and local variables</div>
<div class="pp-caption-block__content">

```hcl

# Name of the virtual network where the VM will be created
variable "sub_network" {
  type    = string
  default = "test-net"
}

# Number of CPUs for the VM
variable "flavor_vcpus" {
  type    = number
  default = 2
}
```

</div>
</div>

When describing input variables, you can use `locals` blocks. With them, you can define variables using computations, including computations based on other declared variables.