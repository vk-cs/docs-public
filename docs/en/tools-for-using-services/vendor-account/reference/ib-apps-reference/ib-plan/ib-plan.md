The configuration file `plans/<PLAN_NAME>/plan.yaml` contains the following information:

- [General parameters of the <PLAN_NAME> tariff plan](#plan_parameters).
- The [billing section](#plan_billing) with the cost parameters of the `<PLAN_NAME>` tariff plan excluding paid tariff options.
- (Optional) The [parameters_patch section](#plan_options), which selectively overrides tariff option parameters for the `<PLAN_NAME>` plan.

## General parameters of the tariff plan {params[anchor=plan_parameters]}



<info>


This article was translated with the help of artificial intelligence.

</info>















<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 18.1818%;">
<col style="width: 45.4545%;">
<col style="width: 18.1818%;">
<col style="width: 18.1819%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Name</th>
<th class="tableblock halign-left valign-top"> Description</th>
<th class="tableblock halign-left valign-top"> Format</th>
<th class="tableblock halign-left valign-top"> Required</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> UUID4 tariff plan identifier (ID), generated using a UUID4 generator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `string (UUID4)`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `revision`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tariff plan revision. The combination of the revision and the tariff plan ID determines its uniqueness within the service. The remaining parameters describe the characteristics of a specific tariff plan revision.

<warn>



If a tariff plan with the same identifier and revision already exists for this service, the plan will not be updated

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `string`, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Technical name of the tariff plan, which is not displayed in the Marketplace interface. Can contain only Latin letters and the `_` character</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `string`, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `description`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Name of the tariff plan, which is displayed in the Marketplace interface</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `string`, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `free`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Determines whether the tariff plan is free</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `billing`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [The billing section of the tariff plan](#plan_billing), determines the cost of the tariff plan excluding paid tariff options</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `parameters_patch`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [The parameters_patch section](#plan_options), selectively overrides tariff option parameters for a specific plan</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `resource_usages`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> List of postpaid tariff options.

<warn>



Cannot be specified for a tariff plan with prepaid tariff options

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Array</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Yes — for a plan with postpaid options</p></td>
</tr>
</tbody>
</table>














## The billing section of the tariff plan {params[anchor=plan_billing]}















Section parameters:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 23.0769%;">
<col style="width: 38.4615%;">
<col style="width: 15.3846%;">
<col style="width: 7.6923%;">
<col style="width: 15.3847%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Format</th>
<th class="tableblock halign-left valign-top">Required</th>
<th class="tableblock halign-left valign-top">Default value</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cost`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Cost of the tariff plan for the billing period, excluding paid tariff options. Specified in the currency of the country where Marketplace is deployed.

For a free tariff plan — `0`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`float`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`refundable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Determines whether funds are refunded to the project's bonus account for the remaining days of the billing period if the user changed the tariff plan or deleted the service instance.

The parameter affects the date the payment for the service is charged when the user changes the tariff plan (edits the tariff options or switches to a new one):

- If `true`, the date does not change.
- If `false`, the date is updated to the date the tariff plan was changed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`true`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`billing_cycle_flat`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Duration of the billing period for the billing.

Record format: `<NUMBER_OF_MONTHS> mons <NUMBER_OF_DAYS> days`. For example, `1 mons 15 days`, `30 days`.

<info>



The number of days in a `mons` month is calculated based on the calendar value, so the periods `1 mons 0 days` and `0 mons 31 days` are not equal to each other.

</info></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`1 mons 0 days`</p></td>
</tr>
</tbody>
</table>

Example of filling in the `billing` section:

```yaml
billing:
  cost: 2000
  refundable: true
  billing_cycle_flat: 1 mons 0 days
```













The following shows how the cost of the tariff plan from this example is displayed in the tariff plan configuration wizard.

<img src="/en/tools-for-using-services/vendor-account/reference/ib-apps-reference/assets/plan_billing.png" alt="pic1" class="pp-img--align-left" width="80%" />

## The parameters_patch section {params[anchor=plan_options]}
















This section selectively overrides tariff option parameters for the tariff plan: individual parameters or entire sections of the tariff option description.

<tabs>
<tablist>
<tab>Overriding individual tariff option parameters</tab>
<tab>Overriding an entire tariff option section</tab>
</tablist>
<tabpanel>



For each parameter being overridden, its name is specified with the path to the root section. The parameter name and the names of its parent sections are separated by dots.

Example of overriding tariff option parameters:

```yaml
parameters_patch:
  users:
    schema.const: 5000
  volume_data_size:
    schema.default: 550
    schema.minimum: 550
```

In this example, new values are assigned to:

- the `cost` parameter in the `schema` section of the `users` tariff option;
- the `default` and `minimum` parameters in the `schema` section of the `volume_data_size` tariff option.

The possible parameters, depending on the type of tariff option, are provided in the [Tariff option YAML file](/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/tariff-options) section.

</tabpanel>
<tabpanel>



The tariff option section being overridden is specified in the same format as in the tariff option YAML file.

Example of overriding the `billing` section of a tariff option:

```yaml
parameters_patch:
  assemblies_size:
    billing:
      base: 25
      cost: 0
      unit:
        size: 100
```

In this example, the entire `billing` section of the `assemblies_size` tariff option is replaced with a new one.

</tabpanel>
</tabs>

<warn>


Simultaneously overriding an entire section and an individual parameter from that section is not allowed.

</warn>

The parameter values specified in the `parameters_patch` section take precedence over the values from the tariff option YAML files.

If the tariff plans use options that differ significantly from each other:

- It is recommended to describe each option in a separate YAML file in the `parameters` directory.
- It is not recommended to describe a single tariff option for all tariff plans and override most of its parameters in different tariff plans.












## Examples of plan.yaml files {params[anchor=ibexample_plan]}

Example of a tariff plan with overridden tariff option parameters:

















```yaml
id: b2b42648-XXXX-b4cddbf010b2
revision: v. 1.0
name: basic
description: Basic
free: false

billing:
  cost: 2000
  refundable: true
  billing_cycle_flat: 1 mons

parameters_patch:
  users:
    schema.const: 5000
  volume_data_size:
    schema.default: 550
    schema.minimum: 550
```











Example of a free tariff plan with a postpaid tariff option:


















```yaml
id: 3aa541d8-XXXX-6dbf542b3f90
revision: v. 1.1
name: postpaid
description: Postpaid
free: true

billing:
  cost: 0

resource_usages:
  - storage
```








