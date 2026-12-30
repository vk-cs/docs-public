# plan.yaml file {params[number=1;position=prefix;anchor=ibplan]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The `plans/<PLAN_NAME>/plan.yaml` file describes the parameters of a specific tariff plan. After the service package is uploaded and the service is published, the tariff plan will become available in the public store namespaces (`namespace_public`) specified in the service key (for more information, see the section [Uploading an image-based application to the store](../../ibservice_upload)).

In the `plans/<PLAN_NAME>/plan.yaml` file, specify the parameters and sections given in [table 1](#tab_plan_param).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_plan_param" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 1 — Parameters of the plans/<PLAN_NAME>/plan.yaml file</div>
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
<th class="tableblock halign-left valign-top"> Name</th>
<th class="tableblock halign-left valign-top"> Description</th>
<th class="tableblock halign-left valign-top"> Format</th>
<th class="tableblock halign-left valign-top"> Required</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> id</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> UUID4 tariff plan identifier (ID) generated using a UUID4 generator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> string (UUID4)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> revision</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Revision of the tariff plan. The combination of the revision and the tariff plan ID determines its uniqueness within the service. The remaining parameters describe the characteristics of a specific tariff plan revision</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Technical name of the tariff plan, which is not displayed in the store interface. It must be specified in Latin letters using an underscore instead of spaces</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Name of the tariff plan that is displayed in the store interface</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> free</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Defines whether this tariff plan is free or not</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> billing</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Defines the cost of the tariff plan excluding paid tariff options (for more information, see the section [billing section of a tariff plan](#plan_billing))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> parameters_patch</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Allows overriding the parameters of tariff options for a specific plan (for more information, see the section [parameters_patch section](#plan_options))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> resource_usages</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Contains a list of postpaid tariff options</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Array</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Yes — for a plan with postpaid options</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<err>



The combination of the tariff plan ID and revision must be unique within the service. If a plan with the same identifier and revision already exists in this service, the tariff plan will not be updated.

</err>

<warn>



Within a single tariff plan, only options of one billing type are allowed: a tariff plan with prepaid options or a tariff plan with postpaid options.

</warn>

Examples of `plans/<PLAN_NAME>/plan.yaml` files are provided in the section [Examples of plan.yaml files](#ibexample_plan).

## billing section of a tariff plan {params[number=1.1;position=prefix;anchor=plan_billing]}

For the tariff plan cost, only the prepaid billing type is supported (for more information, see the section [Billing](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing)).

To describe the cost of a tariff plan ([figure 1](#pic_plan_billing)), specify the `billing` section in the `plans/<PLAN_NAME>/plan.yaml` file and set the parameters given in [table 2](#tab_plan_billing).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_plan_billing" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 2 — Parameters of the billing section</div>
<div class="pp-caption-block__content">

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
<td class="tableblock halign-left valign-top"><p class="tableblock">cost</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Defines the cost of the tariff plan for a billing period excluding paid tariff options.

If the plan is free, specify `0`. The cost is set in the currency of the country where the store is deployed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
—</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">refundable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Defines whether or not to refund funds for the remaining days of the billing period to the project bonus account if the user changed the tariff plan or deleted the service instance.

This parameter affects the date when the service payment is charged if the user changes the tariff plan (edits tariff options or switches to a new one):

* If the value is `true`, the date does not change.
* If the value is `false`, the date is updated to the date of the tariff plan change</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`true`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">billing_cycle_flat</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Defines the duration of the billing period for billing.

Format: `<NUMBER_OF_MONTHS> mons <NUMBER_OF_DAYS> days`. For example, `1 mons 15 days`, `30 days`.

<info>



The number of days in the month `mons` is calculated based on the calendar value. Therefore, the periods `1 mons 0 days` and `0 mons 31 days` are not equal to each other.

</info></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`1 mons 0 days`</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of filling in the `billing` section</div>
<div class="pp-caption-block__content">

```yaml
billing:
  cost: 2000
  refundable: true
  billing_cycle_flat: 1 mons 0 days
```

</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_plan_billing" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../../assets/plan_billing.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 1 — Tariff plan cost</div>
</div>

<warn>



The cost of using the cloud platform computing resources is not included in the tariff plan cost of the service.

</warn>

Paid tariff options can be added to the plan cost. To do this, describe their cost in YAML files (for more information, see the section [Filling in YAML files of tariff options](../ibopt_fill_in#IB_option_fill_in)).

<info>



To make effective use of the bonuses provided for testing and debugging the service in the store (for more information, see the section [Uploading a service package to the store](../../ibservice_upload/ibservice_upload_package#ibservice_upload_package)), specify a test cost for the tariff plan and its options.

</info>

## parameters_patch section {params[number=1.2;position=prefix;anchor=plan_options]}

To override the parameters of tariff options for a specific tariff plan or add new ones not specified in the YAML files:

1. In the `plans/<PLAN_NAME>/plan.yaml` file, specify:

   * The `parameters_patch` section.
   * Inside `parameters_patch` — the names of the YAML files of the tariff options.

1. Set the values of the tariff option parameters. Specify the parameter names with the path to the root section. Separate the parameter name and the names of its parent sections with a dot.

   The possible parameters depending on the tariff option type are given in the section [Tariff option YAML file](../iboption).

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Example of overriding tariff option parameters</div>
   <div class="pp-caption-block__content">

   ```yaml
   parameters_patch:
     users:
       schema.const: 5000
     volume_data_size:
       schema.default: 550
       schema.minimum: 550
   ```
   
   </div>
   </div>

   The parameter values specified in the tariff option YAML file will not be applied in the tariff plan.

To override a tariff option section completely:

1. In the `plans/<PLAN_NAME>/plan.yaml` file, specify:

   * The `parameters_patch` section.
   * Inside `parameters_patch` — a tariff option section. For example, `billing`.

1. Set the section parameters (for more information, see the section [Tariff option YAML file](../iboption)).

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Example of overriding the `billing` section of a tariff option</div>
   <div class="pp-caption-block__content">

   ```yaml
   parameters_patch:
     assemblies_size:
       billing:
         base: 25
         cost: 0
         unit:
           size: 100
   ```
   
   </div>
   </div>

   The parameters specified for this section in the tariff option YAML file will not be applied in the tariff plan.

<warn>



Simultaneously overriding a section completely and an individual parameter from that section is prohibited.

</warn>

<info>



If the tariff plans use options that differ significantly from each other, it is recommended to describe each option in a separate YAML file in the `parameters` directory. It is not recommended to describe one option and override most of its parameters within tariff plans.

</info>

## Examples of plan.yaml files {params[number=1.3;position=prefix;anchor=ibexample_plan]}

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of a tariff plan with overriding tariff option parameters</div>
<div class="pp-caption-block__content">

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

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of a tariff plan with a postpaid tariff option</div>
<div class="pp-caption-block__content">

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

</div>
</div>