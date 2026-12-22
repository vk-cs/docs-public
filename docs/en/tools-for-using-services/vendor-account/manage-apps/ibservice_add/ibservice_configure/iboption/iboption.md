## Structure {params[anchor=iboption_structure]}



<info>


This article was translated with the help of artificial intelligence.

</info>

<warn>



The YAML file name of a postpaid tariff option must match the `param` value in the API request for sending metrics (for details, see the section [Push model of postpaid billing](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#billing_push)).

</warn>

A tariff option is described by the parameters and sections listed in [table 1](#tab_top_level_options).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_top_level_options" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 1 — Parameters and sections for describing a tariff option</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 22.2222%;">
<col style="width: 55.5555%;">
<col style="width: 22.2223%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Required</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">actions</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
This parameter defines how the option is billed (for details, see the section [Billing](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing)). Possible values:

* For free or prepaid billing, specify one or both values:

   * `create` — the option will be active when the service is connected.
   * `update` — the option will be active when the tariff plan is updated.

   If the option is active, the user will be able to change its value.
* For postpaid billing, specify the value `resource_usages`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">schema</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
This section defines:

* The type of the tariff option.
* The name and description of the tariff option ([figure 1](#pic_tariff_option)).
* The settings of the tariff option value.

The section parameters are described in the section [The schema section](#iboption_schema)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">billing</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
This section defines:

* The cost of the tariff option.
* The user-defined increment for a tariff option of the `integer` type.

The section parameters are described in the section [The billing section](#iboption_billing)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_tariff_option" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_shema.png" alt="pic1" class="pp-img--align-left" width="45%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 1 — Tariff option</div>
</div>

Examples of describing different types of tariff options are provided in the section [Filling in YAML files of tariff options](../ibopt_fill_in#IB_option_fill_in).

## The billing section {params[anchor=iboption_billing]}

Paid tariff options can be options of the following types:

* Numeric (`integer`, `number`). Both prepaid and postpaid billing are supported.
* Boolean (`boolean`). Prepaid billing is supported.

For more information about billing types, see the section [Billing](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing).

Depending on the billing type and the option type, specify the parameters and child sections listed in [table 2](#tab_billing_integer), [table 3](#tab_billing_boolean), [table 4](#tab_billing_number) in the `billing` section.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_billing_integer" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 2 — Parameters of the billing section for a prepaid option of the integer type with an increment</div>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">base</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the default value of the tariff option included in the cost of the tariff plan.

The default value is the minimum value that the user can set.

If the parameter is not specified, the default value of the tariff option will automatically be `0`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">cost</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the cost of the increment by which the tariff option value can be changed.

If changing the option is free, specify `0`. The increment parameters are defined in the `unit` section</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float64, >= 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the parameters of the option increment</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">Parameters of the `unit` section</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit.size</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the size of the increment by which the tariff option value can be changed.

The value specified in this parameter is billed according to the cost set in the `billig.cost` parameter</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit.measurement</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the units of measurement for the increment specified in the `unit.size` parameter</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_billing_boolean" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 3 — Parameters of the billing section for a prepaid boolean switch option</div>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">cost</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Defines the cost of the option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float64, >= 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_billing_number" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 4 — Parameters of the billing section for a postpaid option of the integer or number type</div>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">cost</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the cost of a unit of the tariff option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float64, >= 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the units of measurement of the option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">Parameters of the `unit` section</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit.size</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The billing increment of the option. The value must be `1`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit.measurement</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the units of measurement of the option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<warn>



Postpaid tariff options can only be in a free tariff plan.

</warn>

## The schema section {params[anchor=iboption_schema]}

### The schema section for numeric tariff options {params[anchor=iboption_numeric_schemas]}

#### Free or prepaid tariff option of the integer type {params[anchor=iboption_option_integer]}

Subtypes of the `integer` tariff option:

* Constant ([figure 2](#pic_tariff_option_integer)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_tariff_option_integer" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_int_const.png" alt="pic1" class="pp-img--align-left" width="40%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Figure 2 — Constant tariff option of the integer type</div>
   </div>
* With selecting a value from a list ([figure 3](#pic_tariff_option_select)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_tariff_option_select" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_int_enum.png" alt="pic1" class="pp-img--align-left" width="60%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Figure 3 — Tariff option of the integer type with selecting a value from a list</div>
   </div>
* With an increment ([figure 4](#pic_tariff_option_step), [figure 5](#pic_tariff_option_step_plus)).

   By default, the option increment is 1. You can change the increment size and make it paid in the [The billing section](#iboption_billing) section.

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_tariff_option_step" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_int_with_step.png" alt="pic1" class="pp-img--align-left" width="35%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Figure 4 — Tariff option of the integer type with an increment</div>
   </div>

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_tariff_option_step_plus" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_int_with_step1.png" alt="pic1" class="pp-img--align-left" width="40%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Figure 5 — Tariff option of the integer type with an increment, the value is increased by the increment</div>
   </div>

The parameters for a free or prepaid tariff option of the `integer` type are provided in [table 5](#tab_tariff_option_integer). The cost of the option is described in the [The billing section](#iboption_billing) section.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_tariff_option_integer" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 5 — The schema section for a tariff option of the integer type</div>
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
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Main parameters of the tariff option, the same for all subtypes**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The name of the tariff option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">hint</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A hint describing the tariff option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the type of the tariff option. Specify the value `integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Parameters for configuring the tariff option subtype**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Parameter for a constant option**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">const</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the value of the constant tariff option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Parameters for an option with selecting a value**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">enum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the list of values from which the user can select one</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">List, within the list — integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the default value of the tariff option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Parameters for an option with increment 1**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the default value of the tariff option.

If the parameter is not specified, the default value is `0`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, >= 0 or `minimum`, &#8656; `maximum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">minimum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the minimum value of the tariff option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, >= 0 and &#8656; `maximum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">maximum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the maximum value of the tariff option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0 and >= `minimum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">tag</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A tag. Allows linking several options together.

Used to describe a disk (for details, see the section [Describing a disk using tariff option files](../ibopt_fill_in#IBoption_fill_in_volume))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Parameters for an option with a user-defined increment. The increment is configured in the [The billing section](#iboption_billing) section**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the default value of the tariff option, calculated relative to the default value (the default value is set in the `billing.base` parameter):

* If the value `0` is specified, the default value of the tariff option equals the default value (set in the `billing.base` parameter).
* If the value `n > 0` is specified, the default value of the tariff option is the sum of the default value and an increment multiple of `n`:

   ```
   billing.base + n * billing.unit.size
   ```</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, >= 0 or `minimum`, &#8656; `maximum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">minimum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the minimum value of the tariff option, calculated relative to the default value (the default value is set in the `billing.base` parameter):

* If the value `0` is specified, the minimum value of the tariff option equals the default value.
* If the value `n > 0` is specified, the minimum value of the tariff option is the sum of the default value and an increment multiple of `n`:

   ```
   billing.base + n * billing.unit.size
   ```</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, >= 0 and &#8656; `maximum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">maximum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the maximum value of the tariff option, calculated relative to the default value (the default value is set in the `billing.base` parameter):

* If the value `0` is specified, the maximum value of the tariff option equals the default value.
* If the value `n > 0` is specified, the maximum value of the tariff option is the sum of the default value and an increment multiple of `n`:

   ```
   billing.base + n * billing.unit.size
   ```</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0 and >= `minimum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

#### Postpaid tariff option of the integer or number type {params[anchor=iboption_option_postpaid]}

The parameters for a postpaid numeric tariff option are provided in [table 6](#tab_tariff_option_postpaid). The cost of the option is described in the [The billing section](#iboption_billing) section.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_tariff_option_postpaid" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 6 — The schema section for a postpaid option</div>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The name of the tariff option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">hint</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A hint describing the tariff option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the type of the tariff option. Specify the value `integer` or `number`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

### The schema section for a tariff option of the string type {params[anchor=iboption_option_string]}

Subtypes of the `string` tariff option:

* Constant ([figure 6](#pic_option_string_const)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_string_const" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_string_const.png" alt="pic1" class="pp-img--align-left" width="60%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Figure 6 — Constant tariff option of the string type</div>
   </div>
* With entering a value ([figure 7](#pic_option_string_input)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_string_input" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_string_input.png" alt="pic1" class="pp-img--align-left" width="45%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Figure 7 — Tariff option of the string type with entering a value</div>
   </div>
* With selecting a value from a list ([figure 8](#pic_option_string_enum)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_string_enum" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_string_enum.png" alt="pic1" class="pp-img--align-left" width="60%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Figure 8 — Tariff option of the string type with selecting a value from a list</div>
   </div>

The parameters for a tariff option of the `string` type are provided in [table 7](#tab_option_string).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_option_string" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 7 — The schema section for a tariff option of the string type</div>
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
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Main parameters of the tariff option, the same for all subtypes**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The name of the tariff option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">hint</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A hint describing the tariff option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the type of the tariff option. Specify the value `string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Parameters for configuring the tariff option subtype**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Parameter for a constant option**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">const</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the value of the constant tariff option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Parameters for an option with entering a value**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the default value</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">pattern</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the pattern that the tariff option value must match</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">regex</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">minLength</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the minimum number of characters for the tariff option value</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0 and &#8656; `maxLength`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">maxLength</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the maximum number of characters for the tariff option value</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0 and >= `minLength`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Parameters for an option with selecting a value from a list**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">enum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the list of values from which the user can select one</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">List, within the list — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the default value</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

### The schema section for a tariff option of the boolean type {params[anchor=iboption_option_boolean]}

Subtypes of the `boolean` tariff option:

* Constant ([figure 9](#pic_option_boolean_const)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_boolean_const" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_bool_const.png" alt="pic1" class="pp-img--align-left" width="35%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Figure 9 — Constant tariff option of the boolean type</div>
   </div>
* Switch ([figure 10](#pic_option_boolean)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_boolean" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_bool.png" alt="pic1" class="pp-img--align-left" width="50%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Figure 10 — Boolean switch</div>
   </div>

The parameters for a tariff option of the `boolean` type are provided in [table 8](#tab_option_boolean).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_option_boolean" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 8 — The schema section for a tariff option of the boolean type</div>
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
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Main parameters of the tariff option, the same for all subtypes**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The name of the tariff option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">hint</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A hint describing the tariff option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the type of the tariff option. Specify the value `boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Parameters for configuring the tariff option subtype**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Parameter for a constant option**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">const</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the value of the constant tariff option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Parameter for a switch option**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the default value of the tariff option.

<warn>



If the `default` parameter is not specified for a `boolean` switch, the default value will be `false`.

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

To make a tariff option of the `boolean` type paid, describe its cost in the [The billing section](#iboption_billing) section.

### The schema section for a datasource-type tariff option {params[anchor=iboption_option_datasource]}

Parameters for a tariff option of the `datasource` type are provided in [table 9](#pic_option_datasource).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="pic_option_datasource" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 9 — The schema section for a datasource-type tariff option</div>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The name of the tariff option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">hint</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A hint describing the tariff option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Together with the `datasource` section, defines the tariff option as an option associated with the cloud platform entities.

Set the value to `string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the default value.

Can be set only for the `datasource` types:

* `az`.
* `volume_type`.

Possible values for `az` (Moscow region):

* `ms1`.
* `gz1`.

Possible values for `volume_type`:

* `ceph-ssd` — an SSD disk.
* `ceph-hdd` — an HDD disk.
* `high-iops` — a High-IOPS SSD disk (SSD with enhanced performance)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">tag</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A tag. Allows linking multiple options together.

Used to describe a disk (for details, see the section [Describing a disk using tariff option files](../ibopt_fill_in#IBoption_fill_in_volume))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A section that, together with the `type` parameter, defines the tariff option as an option associated with the cloud platform entities.

The section describes a specific type of cloud platform entity</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Parameters of the `datasource` section**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A parameter that defines the type of cloud platform entity.

Possible values:

* `flavor` — VM types available in the user's project of the cloud platform.
* `az` — availability zones of the cloud platform.
* `network` — networks available in the cloud platform project.
* `subnet` — subnets available in the cloud platform project.
* `volume_type` — disk type.

The user will be shown a list of values corresponding to the specified type, taking into account the filters (the filters are set in the `datasource.filter` section). The user will need to select one value from this list</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The section can be set only for the `datasource` types:

* `flavor`
* `network`
* `volume_type`

Defines filters for the VM type, network, or disk</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Filters for the VM type `datasource.filter`**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter.vcpus</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines filters for the VM CPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Provided in the table [CPU and RAM limits for VMs](#tab_CPU_RAM)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter.ram</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines filters for the VM RAM</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Provided in the table [CPU and RAM limits for VMs](#tab_CPU_RAM)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Filters for the network `datasource.filter`**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter.kind</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines filters by network type.

Possible values:

* `external` — external networks only.
* `internal` — internal networks only.
* `all` — all networks</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">List</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter.shared</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines filters by network sharing.

Possible values:

* `true` — the network is available for use by all projects.
* `false` — the network is available only in the user's project.

Default value: `false`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">List</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Filters for the disk type `datasource.filter`**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter.disk_class.enum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines filters by disk type.

Possible values:

* `ssd` — an SSD disk.
* `hdd` — an HDD disk.
* `high_iops_disk` — a High-IOPS SSD disk (SSD with enhanced performance)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">List</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter.name.enum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines filters by disk name.

Possible values:

* `ceph-ssd` — an SSD disk.
* `ceph-hdd` — an HDD disk.
* `high-iops` — a High-IOPS SSD disk (SSD with enhanced performance)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">List</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

CPU and RAM limits for VMs are set using the parameters provided in [table 10](#tab_CPU_RAM).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_CPU_RAM" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 10 — CPU and RAM limits for VMs</div>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">minimum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the minimum value for CPU or RAM — depending on the section in which this parameter is set.

For RAM, the value is specified in MB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0 and &#8656;  `maximum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">maximum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the maximum value for CPU or RAM — depending on the section in which this parameter is set</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0 and >= `minimum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>