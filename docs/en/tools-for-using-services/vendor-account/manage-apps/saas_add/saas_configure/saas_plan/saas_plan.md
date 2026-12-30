## Structure {params[anchor=saas_plan_structure]}



<info>


This article was translated with the help of artificial intelligence.

</info>

In the `plans` section, describe the service's tariff plans using the following structure:

```json
      "plans": [
        {
          <PLAN_PARAMETERS>,
          "display": {
          },
          "billing": {
          },
          "schemas": {
          }
        },
        ...
      ]
```

Here:

* `<PLAN_PARAMETERS>` — plan parameters (for details, see the section [Tariff plan parameters](#saas_plan_param)).
* The `display` section — describes the configuration wizard of a specific tariff plan (for details, see the section [The display section](#saas_plan_display)).
* The `billing` section — describes the cost of the plan and its options (for details, see the section [The billing section](#saas_plan_billing)).
* The `schemas` section — describes the plan's tariff options (for details, see the section [schemas section](#saas_plan_schema)).

## Tariff plan parameters {params[anchor=saas_plan_param]}

For a tariff plan, specify the parameters listed in [table 2](#tab_plan_params).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_plan_params" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 1 — Tariff plan parameters</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 18.1818%;">
<col style="width: 36.3636%;">
<col style="width: 18.1818%;">
<col style="width: 9.0909%;">
<col style="width: 18.1819%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">id</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Tariff plan identifier UUID4 (ID) generated using the UUID4 generator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string (UUID4)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">revision</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Tariff plan revision. The combination of the revision and the tariff plan ID determines its uniqueness within the service. The remaining parameters describe the characteristics of a specific tariff plan revision</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Technical name of the tariff plan that is not displayed in the store interface. It must consist of Latin letters with an underscore used instead of spaces</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Name of the tariff plan that is displayed in the store interface</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">free</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Defines whether the tariff plan is free or not</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">plan_updateable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines whether the user can switch from one tariff plan to another without deleting the service.

Overrides the value set in the identically named service parameter</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">metadata</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines the test and public store namespaces in which the tariff plan will be available.

Test namespaces are specified in the `test_ns` key.

Public namespaces are specified in the `prod_ns` key.

To obtain the namespace names, send an email to [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com).

If the namespaces are not specified, the values set in the identically named service parameter will be used (for details, see the section [Service parameters](../saas_param#saas_param))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">map, keys — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<err>



The combination of the tariff plan ID and revision must be unique within the service. If a plan with the same identifier and revision already exists in this service, the tariff plan will not be updated.

</err>

## The display section {params[anchor=saas_plan_display]}

In the `display` section, describe the configuration wizard of the tariff plan (for details, see the section [Tariff plan configuration wizard](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_wizard)) using the following structure:

```json
"display": {
  "pages": [
    {
      <PAGE_PARAMETERS>,
      "groups": [
        {
          <GROUP_PARAMETERS>,
          "parameters": [
            {
              <OPTION_PARAMETERS>
            },
            ...
          ]
        }
        ...
      ]
    },
  ...
  ]
}
```

Here:

* The `pages` section — describes the pages of the tariff plan configuration wizard. It can be empty.
* `<PAGE_PARAMETERS>` — parameters of a single page.
* The `groups` section — describes groups of tariff options within a single page.
* `<GROUP_PARAMETERS>` — parameters of a group of tariff options.
* The `parameters` section — defines tariff options within a single group.

   <warn>

   

   The same tariff option can be specified in only one group.

   

   </warn>
* `<OPTION_PARAMETERS>` — parameters of tariff options.

The `display` section describes all pages of the tariff plan configuration wizard except the first and the last ones. The maximum number of pages is 5.

The parameters of pages, groups, and tariff options in groups are identical and are listed in [table 2](#tab_plan_params).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_plan_params" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 2 — Parameters of pages, groups, and tariff options for the tariff plan configuration wizard</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 15.3846%;">
<col style="width: 38.4615%;">
<col style="width: 30.7692%;">
<col style="width: 15.3847%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Name of the page, group, or tariff option in the JSON file.

<warn>



In the store interface, tariff options will be displayed with the names specified in the `description` parameter of these options (the `plans.schemas` section).

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string.

Page name — up to 32 characters.

Group name — up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">index</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Sequential number of the page, the group on the page, or the tariff option in the group</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

The tariff plan configuration wizard shown in [figure 1](#pic_wizard_saas) corresponds to the following content of the `display` section:

```json
"display": {
  "pages": [
    {
      "name": "Настройки", // Имя страницы
      "index": 0,
      "groups": [
        {
          "name": "", // Имя группы
          "index": 0,
          "parameters": [
            {
              "name": "api_requests_daily_limit", // Имя тарифной опции в JSON-файле
              "index": 0,
            },
            {
              "name": "groups",
              "index": 1,
            },
            {
              "name": "products",
              "index": 2,
            },
            {
              "name": "reports",
              "index": 3
            }
          ]
        }
      ]
    }
  ]
}
```

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_wizard_saas" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../../assets/Wizard_SaaS.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 1 — Tariff plan configuration wizard</div>
</div>

By default, all tariff option groups `groups` are displayed and can be configured in the tariff plan configuration wizard. To make a group appear only under certain conditions, use the `when` construct. The construct is described in the section [Конструкция when](/en/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/ib_display#IBdisplay_when).

<warn>



The broker must support creating a service instance taking into account the conditions specified in the `when` constructs.

</warn>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">The `when` structure in JSON format</div>
<div class="pp-caption-block__content">

```json
{
  "when": {
    "in": { // Или "not_in"
      "key": {
        "param": "<OPTION>" // Или "const": "<VALUE>"
      },
      "values": [
        {
          "const": "<VALUE>"
        },
        {
          "param": "<OPTION>"
        },
      ...
      ]
    }
  },
  "parameters": [
  ...
  ]
}
```

</div>
</div>

Here:

* `<OPTION>` — name of the tariff option in the JSON file.
* `<VALUE>` — value of the constant.

The `when` construct in the `pages` section is used in the same way as in image-based applications (for details, see the section [В массиве pages](/en/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/ib_display#IBdisplay_when_in_pages)).

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of using the when construct in the `pages` section</div>
<div class="pp-caption-block__content">

```json
{
  "pages": [
    {
      "name": "Настройки бекапа", // Имя страницы
      "groups": [
        {
          "name": "High-frequency бекап", // Имя группы тарифных опций
          "parameters": [
            {
              "name": "frequency_per_day" // Имя тарифной опции в JSON-файле
            }
          ],
          "when": {
            "in": {
              "key": {
                "param": "backup_method" // Имя тарифной опции в JSON-файле
              },
              "values": [
                {
                  "const": "high-frequency"
                }
              ]
            }
          }
        }
      ]
    }
  ]
}
```

</div>
</div>

In the example above, the backup creation frequency is configured for the high-frequency method: if the value of the `backup_method` tariff option is `high-frequency`, the tariff plan configuration wizard displays the `High-frequency бекап` group with the `frequency_per_day` tariff option.

The `backup_method` tariff option:

* Can be used in the `when` construct in other groups.
* Must be specified in `parameters` in another group.

The `frequency_per_day` tariff option cannot be used in other groups:

* In the `when` construct, because only one level of dependency hierarchy is supported.
* In `parameters`, because a single tariff option can be specified in only one group.

## The billing section {params[anchor=saas_plan_billing]}

The `billing` section specifies:

* The cost of a specific tariff plan.
* The duration of the reporting period for billing.
* The frequency with which Marketplace requests usage reports from the broker.
* The procedure for handling unused bonuses.
* The custom change step for tariff options of the `integer` type.
* The cost of the plan's tariff options. Paid tariff options can be of the following types:

  * Numeric (`integer`, `number`). Both prepaid and postpaid billing are supported.
  * Boolean (`boolean`). Prepaid billing is supported.

For more information about billing types, see the section [Billing](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing).

<warn>



Within a single tariff plan, only options of one billing type are allowed: a tariff plan with prepaid options or a tariff plan with postpaid options.

</warn>

The applied billing method is determined by the location where the tariff options are described in the `plans.schemas` section (for details, see the section [schemas section](#saas_plan_schema)):

* If the options are described in the `service_instance.create` and `service_instance.update` sections, prepaid billing is applied.
* If the options are described in the `service_instance.resource_usages` section, postpaid billing is applied.

Describe the `billing` section using the following structure:

```json
"billing": {
            "cost": <COST>,
            "billing_cycle_flat": <PERIOD>,
            "billing_cycle_step": <STEP>,
            "refundable": <IS_REFUNDABLE>,
            "options": {
              "<OPTION>": {
                <OPTION_BILLING>
                },
              ...
              }
            }
```

Here:

* The `cost` parameter — defines the cost of the plan for the reporting period `<COST>` excluding paid tariff options. It is set in the currency of the country where the store is deployed. If the plan is free, `0` is specified. Only prepaid billing is supported.
* (Optional) The `billing_cycle_flat` parameter — defines the duration of the reporting period for billing. It can be specified only for a prepaid tariff plan. The default value is `1 mons 0 days`.

  It is set in the format: `<NUMBER_OF_MONTHS> mons <NUMBER_OF_DAYS> days`, for example: `1 mons 15 days`, `30 days`. The number of days in a month `mons` is calculated based on the calendar value, so the periods `1 mons 0 days` and `0 mons 31 days` are not equal to each other.

* (Optional) The `billing_cycle_step` parameter — defines the duration of the period with which the store polls the broker for unprocessed reports (for details, see the section [Billing](../../../concepts/about#xaas_billing)). It can be specified only for a tariff plan with postpaid tariff options. The default value is `1 mons 0 days`.

  It is set in the format: `<NUMBER_OF_MONTHS> mons <NUMBER_OF_DAYS> days`, for example: `1 mons 15 days`, `30 days`. The number of days in a month `mons` is calculated based on the calendar value, so the periods `1 mons 0 days` and `0 mons 31 days` are not equal to each other.

* (Optional) The `refundable` parameter — defines whether to refund the funds for the remaining days of the billing period to the project's bonus account if the user changed the tariff plan or deleted the service instance. It can be specified only for a prepaid tariff plan. The default value is `true`.

  This parameter affects the date of charging the service payment when the user changes the tariff plan (edits the tariff options or switches to a new one):

  * If the value is `true`, the date does not change.
  * If the value is `false`, the date is updated to the date of the tariff plan change.

* (Optional) The `options` section — describes the cost of paid tariff options.

  * `<OPTION>` — name of the tariff option in the JSON file.
  * `<OPTION_BILLING>` — cost of the tariff option and the change step parameters for an option of the `integer` type. The tariff option itself (type, value settings) is described in the section [schemas section](#saas_plan_schema).

<info>



To make effective use of the bonuses provided for testing and debugging the service in the store (for details, see the section [Service testing in the marketplace](../../saas_upload/saas_upload_testmarketplace#saas_upload_testmarketplace)), specify a test cost for the tariff plan and its options.

</info>

### The billing section with a free integer tariff option with a custom change step {params[anchor=option_int_step_free]}

The change step of an `integer` tariff option in `<OPTION_BILLING>` is described by the same parameters as for an image-based application (for details, see the section [The billing section](/en/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_billing)).

To make the option free, specify `0` in the `billing.options.<OPTION>.cost` parameter.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of describing the `billing` section for a plan with a free `integer` tariff option with a change step</div>
<div class="pp-caption-block__content">

```json
"billing": {
  "cost": 2000,  // Стоимость тарифного плана
  "options": {
    "quantity": { // Имя опции в JSON-файле
      "base": 25, // Стандартное значение опции
      "cost": 0, // Стоимость шага изменения опции
      "unit": {
        "size": 100 // Шаг изменения опции
      }
    }
  }
}
```

</div>
</div>

Figures 1, 2, 3 show how the cost of the tariff plan and the option described above will be displayed in the tariff plan configuration wizard.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_prepayed" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_with_user_step_prepayed4.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 2 — Tariff plan with a free integer option with a change step (base = 25, size = 100)</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_free" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_with_user_step_free_SaaS.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 3 — Tariff plan with a free integer option with a change step, the option value increased by 1 step (base = 25, size = 100)</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_free1" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_with_user_step_free_SaaS1.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 4 — Tariff plan with a free integer option with a change step, the option value increased by 2 steps (base = 25, size = 100)</div>
</div>

### The billing section with a prepaid integer tariff option with a change step {params[anchor=option_int_step_prepaid]}

The cost and change step of a prepaid `integer` tariff option in `<OPTION_BILLING>` are described by the same parameters as for an image-based application (for details, see the section [The billing section](/en/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_billing)).

To make the option prepaid, specify the cost per 1 change step in the `billing.options.<OPTION>.cost` parameter.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of describing the `billing` section for a plan with a prepaid `integer` tariff option with a change step</div>
<div class="pp-caption-block__content">

```json
"billing": {
  "cost": 2000, // Стоимость тарифного плана
  "options": {
    "quantity": { // Имя опции в JSON-файле
      "base": 25, // Стандартное значение опции
      "cost": 150, // Стоимость шага изменения опции
      "unit": {
        "size": 100 // Шаг изменения опции
      }
    }
  }
}
```

</div>
</div>

Figures 4, 5, 6 show how the cost of the tariff plan and the option described above will be displayed in the tariff plan configuration wizard.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_prepayed4" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_with_user_step_prepayed4.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 5 — Tariff plan with a prepaid integer option with a change step (base = 25, size = 100)</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_prepayed1" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_with_user_step_prepayed1.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 6 — Tariff plan with a prepaid integer option with a change step, the option value increased by 1 step (base = 25, size = 100)</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_prepayed2" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_with_user_step_prepayed2.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 7 — Tariff plan with a prepaid integer option with a change step, the option value increased by 2 steps (base = 25, size = 100)</div>
</div>

### billing section with a prepaid boolean toggle option {params[anchor=option_boolean]}

For the `boolean` toggle option to be prepaid, specify the cost in the `billing.options.<OPTION>.cost` parameter.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of the `billing` section description for a plan with a prepaid `boolean` toggle option</div>
<div class="pp-caption-block__content">

```json
"billing": {
  "cost": 2000, // Tariff plan cost
  "options": {
    "notifications": { // Option name in the JSON file
      "cost": 50 // Option cost
    }
  }
}
```

</div>
</div>

[Figure 8](#pic_option_bool) shows how the tariff plan cost and the option described above will be displayed in the tariff plan configuration wizard.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_bool" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/option_bool_paid.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 8 — Tariff plan with a prepaid boolean toggle option</div>
</div>

### billing section with a postpaid numeric tariff option {params[anchor=option_number]}

The cost of a postpaid option of the `integer` or `number` type in `<OPTION_BILLING>` is described by the parameters given in [table 3](#tab_option_number).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_option_number" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 3 — Parameters of a numeric postpaid tariff option</div>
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
<th class="tableblock halign-left valign-top">Mandatory</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">cost</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Defines the cost of a unit of the tariff option.

<warn>



If metrics are collected using the pull model, the cost must match the `price` value specified in the broker method for delivering the report to the store (for more details, see the section [Broker for a SaaS application](../../saas_broker#saas_broker)).

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float64, >= 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Defines the measurement units of the option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">Parameters of the `unit` section</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit.size</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Tariffication step of the option. The value must be `1`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit.measurement</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Defines the measurement units of the option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<warn>



Postpaid tariff options can only exist in a free tariff plan.

</warn>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of the `billing` section description for a plan with a postpaid `storage` tariff option</div>
<div class="pp-caption-block__content">

```json
"billing": {
  "cost": 0, // Tariff plan cost
  "options": {
    "storage": { // Option name in the JSON file
      "cost": 7,
      "unit": {
      "size": 1,
      "measurement": "GB"
      }
    }
  }
}
```

</div>
</div>

In the example above, the tariff plan is free, and one unit of the `storage` tariff option costs 7 monetary units ([figure 9](#pic_option_postpaid)).

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_postpaid" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_postpayed_billing.png" alt="pic1" class="pp-img--align-left" width="70%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 9 — Tariff plan with a postpaid option (billing.cost = 7, billing.unit.size = 1)</div>
</div>

## schemas section {params[anchor=saas_plan_schema]}

In the `schemas` section, describe the tariff options of a specific plan (for more details, see the section [Tariff option types](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_option_types)) using the following structure:

```json
"schemas": {
            "service_instance": {
              "create": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                  }
                }
              },
              "update": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                  }
                }
              },
              "resource_usages": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                  }
                }
              }
            },
            "service_binding": {
              "create": {
                "parameters": {
                  "type": "object",
                  "properties": {
                  }
                }
              }
            }
          }
```

Here:

* The `service_instance` section — describes the tariff options of the plan and defines the way funds are charged for paid options.

   * The `service_instance.create` section — describes free and prepaid tariff options that will be active in the tariff plan configuration wizard when the service is connected.
   * The `service_instance.update` section — describes free and prepaid tariff options that will be active in the tariff plan configuration wizard when the service tariff plan is updated.
   * The `service_instance.resource_usages` section — describes postpaid tariff options.

   <warn>

   

   All postpaid tariff options must be described in the broker (for more details, see the section [Broker for a SaaS application](../../saas_broker#saas_broker)).

   

   </warn>
* The `service_binding` section — describes the creation of service bindings.

<warn>



Within a single tariff plan, only options with a single tariffication type can exist. The following can be described:

* Only the `service_instance.create` and `service_instance.update` sections (both or only one).
* Or only the `service_instance.resource_usages` section.

</warn>

All sections inside `schemas` are mandatory to declare in the JSON file. The sections can be empty.

The parameters of tariff options are described by JSON schemas. The cost of paid options, as well as the increment step for an option of the `integer` type, is described in the `plans.billing.options` section (for more details, see the section [The billing section](#saas_plan_billing)).

For a SaaS application, all types of tariff options are supported except `datasource` (for more details, see the section [Tariff option types](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_option_types)). Tariff options are described by the same parameters as for an image-based application (for more details, see the section [The schema section](/en/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_schema)). The cost of an option is described in the section [The billing section](#saas_plan_billing).

Filling in the `schema` section with examples of how different types of options are displayed in the store interface is described in the section [Filling in YAML files of tariff options](/en/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/ibopt_fill_in#IB_option_fill_in).

Examples of describing different types of options in `JSON` format are given below.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of the `schemas` section description for free and prepaid tariff options</div>
<div class="pp-caption-block__content">

```json
"schemas": {
            "service_instance": {
              "create": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                    "int_const": {  // Constant tariff option of the integer type
                      "type": "integer",
                      "description": "System disk size",
                      "hint": "In GB",
                      "const": 20
                    },
                    "int_enum": {  // Tariff option of the integer type with value selection from a list
                      "type": "integer",
                      "description": "Number of servers in the cluster",
                      "enum": [3, 5, 7],
                      "default": 5
                    },
                    "int_step_1": {  // Tariff option of the integer type with an increment step of 1
                      "type": "integer",
                      "description": "Number of participants",
                      "hint": "Number of the customer's employees who can use the testing infrastructure and process reports from VK Testers testers.",
                      "default": 20,
                      "minimum": 20
                    },
                    "int_step_user": {  // Tariff option of the integer type with a custom increment step. Step parameters are described in the billing section
                      "type": "integer",
                      "description": "Volume of uploaded builds",
                      "hint": "Test builds of applications can be uploaded to the platform for distribution to the customer's employees and VK Testers testers. The larger the storage, the more versions of your products can be stored on the testing platform. Supported platforms: iOS, Android, Windows, MacOS, Linux.",
                      "default": 0
                    },
                    "string_const": {  // Constant tariff option of the string type
                      "type": "string",
                      "description": "Administrator login",
                      "const": "admin@example.ru"
                    },
                    "string_input": {  // Tariff option of the string type with value input
                      "type": "string",
                      "description": "Administrator email",
                      "hint": "Email for issuing an SSL certificate"
                    },
                    "string_enum": {  // Tariff option of the string type with value selection from a list
                      "type": "string",
                      "description": "OS type",
                      "hint": "Operating system",
                      "enum": ["Ubuntu 20.4", "Windows 8.1", "Windows 10"],
                      "default": "Windows 8.1"
                    },
                    "boolean_const": {  // Constant tariff option of the boolean type
                      "type": "boolean",
                      "description": "Premium support",
                      "hint": "24/7 technical support",
                      "const": false
                    },
                    "boolean": {  // Toggle tariff option of the boolean type
                      "type": "boolean",
                      "description": "Update notifications",
                      "hint": "Whether to receive email notifications about new service versions.",
                      "default": true
                    }
                  }
                }
              },
              "update": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                  }
                }
              },
              "resource_usages": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                  }
                }
              }
            },
            "service_binding": {
              "create": {
                "parameters": {
                  "type": "object",
                  "properties": {
                  }
                }
              }
            }
}
```

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of the `schemas` section description for postpaid tariff options</div>
<div class="pp-caption-block__content">

```json
"schemas": {
            "service_instance": {
              "create": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                  }
                }
              },
              "update": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                  }
                }
              },
              "resource_usages": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                    "storage": {
                      "description": "Storage at the Cyberprotect data center for Cloud Backup products",
                      "type": "number"
                    }
                  }
                }
              }
            },
            "service_binding": {
              "create": {
                "parameters": {
                  "type": "object",
                  "properties": {
                  }
                }
              }
            }
          }
```

</div>
</div>

<warn>



If metrics are collected using the pull model, the option name in the JSON file must match the `kind` value specified in the broker method for delivering the report to the store (for more details, see the section [Broker for a SaaS application](../../saas_broker#saas_broker)).

If metrics are collected using the push model, the option name in the JSON file must match the `param` value in the API request for delivering metrics (for more details, see the section [Push model of postpaid billing](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#billing_push)).

</warn>