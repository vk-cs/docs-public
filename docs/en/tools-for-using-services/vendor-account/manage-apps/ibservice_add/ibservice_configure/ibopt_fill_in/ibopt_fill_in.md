# Filling in YAML files of tariff options {params[number=1;position=prefix;anchor=IB_option_fill_in]}



<info>


This article was translated with the help of artificial intelligence.

</info>

In the `parameters/<OPTION_NAME>.yaml` files, describe all tariff options (for details, see the section [Tariff option types](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_option_types)) that will be used in at least one tariff plan.

Each separate YAML file corresponds to one tariff option. It describes the tariff option settings, and for paid options — the cost.

A detailed description of the parameters used to describe tariff options is provided in the section [YAML file of a tariff option](../iboption).

## Free constant tariff option of the integer type {params[number=1.1;position=prefix;anchor=option_int_const]}

Fill in the `parameters/<OPTION_NAME>.yaml` file as follows:

1. Specify the `actions` parameter.
1. In the `schema` section, set the following parameters:

   * `description` — the name of the tariff option.
   * `hint` — the description of the tariff option (optional).
   * `type` — the type of the tariff option. Specify `integer`.
   * `const` — the value of the tariff option.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of describing a constant option of the `integer` type, `YAML` format</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: System disk size
  hint: In GB
  type: integer
  const: 20
```

</div>
</div>

[Figure 1](#pic_option_int_const) shows how the option described above will be displayed in the tariff plan configuration wizard.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_const" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_const_example.png" alt="pic1" class="pp-img--align-left" width="40%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 1 — Constant tariff option of the integer type</div>
</div>

## Free tariff option of the integer type with selecting a value from a list {params[number=1.2;position=prefix;anchor=option_int_enum]}

Fill in the `parameters/<OPTION_NAME>.yaml` file as follows:

1. Specify the `actions` parameter.
1. In the `schema` section, set the following parameters:

   * `description` — the name of the tariff option.
   * `hint` — the description of the tariff option (optional).
   * `type` — the type of the tariff option. Specify `integer`.
   * `enum` — the possible values of the tariff option.
   * `default` — the default value.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of describing an option of the `integer` type with selecting a value from a list, `YAML` format</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Number of servers in the cluster
  type: integer
  enum: [3, 5, 7]
  default: 5
```

</div>
</div>

[Figure 2](#pic_option_int_enum) shows how the option described above will be displayed in the tariff plan configuration wizard.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_enum" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_enum_example.png" alt="pic1" class="pp-img--align-left" width="60%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 2 — Tariff option of the integer type with selecting a value from a list</div>
</div>

## Free tariff option of the integer type with a change step of 1 {params[number=1.3;position=prefix;anchor=option_int_step]}

Fill in the `parameters/<OPTION_NAME>.yaml` file as follows:

1. Specify the `actions` parameter.
1. In the `schema` section, set the following parameters:

   * `description` — the name of the tariff option.
   * `hint` — the description of the tariff option (optional).
   * `type` — the type of the tariff option. Specify `integer`.
   * `default` — the default value (optional).

      If the parameter is not set, the default value will be `0`.
   * `minimum` and `maximum` — the maximum and minimum values of the tariff option (optional).

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of describing a free option of the `integer` type with a change step of 1, `YAML` format</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Number of participants
  hint: The number of the customer's employees who can use the testing infrastructure and process reports from VK Testers testers.
  type: integer
  default: 20
  minimum: 20
```

</div>
</div>

Figures 3 and 4 show how the option described above will be displayed in the tariff plan configuration wizard.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../../assets/Option_int_with_step_standart.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 3 — Free tariff option of the integer type with a change step of 1</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_plus" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../../assets/Option_int_with_step_standart1.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 4 — Free tariff option of the integer type with a change step of 1, the value increased by 1 step</div>
</div>

## Free tariff option of the integer type with a custom change step {params[number=1.4;position=prefix;anchor=option_int_with_user_step_free]}

Fill in the `parameters/<OPTION_NAME>.yaml` file as follows:

1. Specify the `actions` parameter.
1. In the `billing` section, set the following parameters:

   * `base` — the standard value.
   * `cost` — the cost of the change step. Specify `0`.
   * `unit.size` — the size of the change step.
   * `unit.measurement` — the units of measurement of the tariff option (optional).

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Example of filling in the `billing` section</div>
   <div class="pp-caption-block__content">

   ```yaml
   billing:
     base: 25
     cost: 0
     unit:
        size: 100
   ```
   
   </div>
   </div>
1. In the `schema` section, set the following parameters:

   * `description` — the name of the tariff option.
   * `hint` — the description of the tariff option (optional).
   * `type` — the type of the tariff option. Specify `integer`.
   * `default` — the default value (optional). It is set relative to the standard value of the option:

      * Do not specify the `default` parameter or specify `0` so that the default value equals the standard value ([figure 5](#pic_option_int_with_user_step_free)).

         <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
         <div id="pic_option_int_with_user_step_free" class="pp-caption-block__anchor"></div>
         <div class="pp-caption-block__content">

         ![pic1](../../../assets/Option_int_with_user_step_free.png)
         
         </div>
         <div class="pp-caption pp-caption--center pp-caption--under">Figure 5 — Free tariff option of the integer type with a custom change step (billing.base = 25, schema.default = 0, billing.unit.size = 100)</div>
         </div>
      * Specify `n` so that the default value is calculated using the formula based on the standard value and the value of `n` ([figure 6](#pic_option_int_with_user_step_free1), [figure 7](#pic_option_int_with_user_step_free2)):

         ```txt
         billing.base + n * billing.unit.size
         ```

         <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
         <div id="pic_option_int_with_user_step_free1" class="pp-caption-block__anchor"></div>
         <div class="pp-caption-block__content">

         ![pic1](../../../assets/Option_int_with_user_step_free1.png)
         
         </div>
         <div class="pp-caption pp-caption--center pp-caption--under">Figure 6 — Free tariff option of the integer type with a custom change step (billing.base = 25, schema.default = 1, billing.unit.size = 100)</div>
         </div>

         <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
         <div id="pic_option_int_with_user_step_free2" class="pp-caption-block__anchor"></div>
         <div class="pp-caption-block__content">

         ![pic1](../../../assets/Option_int_with_user_step_free2.png)
         
         </div>
         <div class="pp-caption pp-caption--center pp-caption--under">Figure 7 — Free tariff option of the integer type with a custom change step (billing.base = 25, schema.default = 2, billing.unit.size = 100)</div>
         </div>

   * `minimum` and `maximum` — the maximum and minimum values of the tariff option (optional). They are set in the same way as the default value.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of describing a free option of the `integer` type with a custom change step, `YAML` format</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

billing:
  base: 25
  cost: 0
  unit:
     size: 100

schema:
  description: Volume of uploaded builds
  hint: Test builds of applications can be uploaded to the platform for distribution to the customer's employees and VK Testers testers. The larger the storage, the more versions of your products can be stored on the testing platform. Supported platforms: iOS, Android, Windows, MacOS, Linux.
  type: integer
  default: 0
```

</div>
</div>

<info>



A detailed description of the parameters of the `billing` and `schema` sections is provided in the sections [The billing section](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_billing) and [The schema section](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_schema) respectively.

</info>

## Prepaid tariff option of the integer type with a change step {params[number=1.5;position=prefix;anchor=option_int_step_prepayed]}

Fill in the `parameters/<OPTION_NAME>.yaml` file as follows:

1. Specify the `actions` parameter.
1. In the `billing` section, set the following parameters ([figure 8](#pic_option_int_step_prepayed), [figure 9](#pic_option_int_step_prepayed1), [figure 10](#pic_option_int_step_prepayed2)):

   * `base` — the standard value. The standard value is included in the cost of the tariff plan.
   * `cost` — the cost of the change step.
   * `unit.size` — the size of the change step.
   * `unit.measurement` — the units of measurement of the tariff option (optional).

      <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
      <div class="pp-caption pp-caption--left pp-caption--above">Example of filling in the `billing` section</div>
      <div class="pp-caption-block__content">

      ```yaml
      billing:
        base: 25
        cost: 150
        unit:
           size: 100
      ```
      
      </div>
      </div>

      In the example above, every 100 units of the option in addition to the standard value cost 150 monetary units.

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_int_step_prepayed" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   ![pic1](../../../assets/Option_int_with_user_step_prepayed.png)
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Figure 8 — Paid tariff option of the integer type with a change step (billing.base = 25, billing.cost = 150, billing.unit.size = 100)</div>
   </div>

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_int_step_prepayed1" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   ![pic1](../../../assets/Option_int_with_user_step_prepayed1.png)
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Figure 9 — Paid tariff option of the integer type with a change step, the value increased by 1 step (billing.base = 25, billing.cost = 150, billing.unit.size = 100)</div>
   </div>

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_int_step_prepayed2" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   ![pic1](../../../assets/Option_int_with_user_step_prepayed2.png)
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Figure 10 — Paid tariff option of the integer type with a change step, the value increased by 2 steps (billing.base = 25, billing.cost = 150, billing.unit.size = 100)</div>
   </div>
1. Fill in the `schema` section in the same way as for a free tariff option with a custom change step (for details, see the section [Free tariff option of the integer type with a custom change step](../ibopt_fill_in#option_int_with_user_step_free)).

   If the default value of a tariff option is not equal to the standard value (`schema.default ≠ 0`), then when the user opens the tariff plan configuration wizard, the cost of such a tariff option will be displayed ([figure 11](#pic_option_int_step_prepayed3)). The user can reduce the option value to the standard one, which is included in the cost of the tariff plan.

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_int_step_prepayed3" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   ![pic1](../../../assets/Option_int_with_user_step_prepayed3.png)
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Figure 11 — Paid tariff option of the integer type with a change step (billing.base = 25, billing.cost = 150, billing.unit.size = 100, schema.default = 1)</div>
   </div>

<info>



A detailed description of the parameters of the `billing` and `schema` sections is provided in the sections [The billing section](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_billing) and [The schema section](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_schema) respectively.

</info>

## Postpaid tariff option of the integer or number type {params[number=1.6;position=prefix;anchor=option_postpayed_ib]}

<warn>



The name of the YAML file of a postpaid tariff option must match the `param` value in the API request for submitting metrics (for details, see the section [Push model of postpaid billing](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#billing_push)).

</warn>

Fill in the `parameters/<OPTION_NAME>.yaml` file as follows:

1. Set the `actions` parameter value — `resource_usages`.
1. In the `billing` section, set the following parameters:

   * `cost` — the cost of one unit of the tariff option.
   * `unit.size` — the billing step. Specify `1`.
   * `unit.measurement` — the units of measurement of the tariff option (optional).

1. In the `schema` section, set the following parameters:

   * `description` — the name of the tariff option.
   * `hint` — the description of the tariff option (optional).
   * `type` — the type of the tariff option. Specify `integer` or `number`.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of describing a postpaid numeric tariff option</div>
<div class="pp-caption-block__content">

```yaml
actions:
- resource_usages

billing:
  cost: 7
  unit:
    size: 1
    measurement: GB

schema:
  description: Storage in the Cyberprotect data center for Cloud Backup products
  type: number
```

</div>
</div>

[Figure 12](#pic_option_postpayed_ib) shows how the option described above will be displayed in the tariff plan configuration wizard. One unit of the tariff option costs 7 monetary units.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_postpayed_ib" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/option_postpayed_ib.png" alt="pic1" class="pp-img--align-left" width="75%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 12 — Postpaid tariff option</div>
</div>

## Free constant tariff option of the string type {params[number=1.7;position=prefix;anchor=option_string]}

Fill in the `parameters/<OPTION_NAME>.yaml` file as follows:

1. Specify the `actions` parameter.
1. In the `schema` section, set the following parameters:

   * `description` — the name of the tariff option.
   * `hint` — the description of the tariff option (optional).
   * `type` — the type of the tariff option. Specify `string`.
   * `const` — the value of the tariff option.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of describing a constant option of the `string` type, `YAML` format</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Administrator login
  type: string
  const: admin@example.ru
```

</div>
</div>

[Figure 13](#pic_option_string) shows how the option described above will be displayed in the tariff plan configuration wizard.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_string" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_string_const_example.png" alt="pic1" class="pp-img--align-left" width="60%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 13 — Constant tariff option of the string type</div>
</div>

## Free tariff option of the string type with value input {params[number=1.8;position=prefix;anchor=option_string_input]}

Fill in the `parameters/<OPTION_NAME>.yaml` file as follows:

1. Specify the `actions` parameter.
1. In the `schema` section, set the following parameters:

   * `description` — the name of the tariff option.
   * `hint` — the description of the tariff option (optional).
   * `type` — the type of the tariff option. Specify `string`.
   * `default` — the default value.
   * Additional parameters provided in the section [The schema section for a tariff option of the string type](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_option_string) (optional).

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of describing an option of the `string` type with value input, `YAML` format</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Administrator email
  hint: Email for issuing an SSL certificate
  type: string
```

</div>
</div>

[Figure 14](#pic_option_string_input) shows how the option described above will be displayed in the tariff plan configuration wizard.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_string_input" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_string_input.png" alt="pic1" class="pp-img--align-left" width="40%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 14 — Tariff option of the string type with value input</div>
</div>

## Free tariff option of the string type with selecting a value from a list {params[number=1.9;position=prefix;anchor=option_string_enum]}

Fill in the `parameters/<OPTION_NAME>.yaml` file as follows:

1. Specify the `actions` parameter.
1. In the `schema` section, set the following parameters:

   * `description` — the name of the tariff option.
   * `hint` — the description of the tariff option (optional).
   * `type` — the type of the tariff option. Specify `string`.
   * `enum` — the possible values of the tariff option.
   * `default` — the default value.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of describing an option of the `string` type with selecting a value from a list, `YAML` format</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: OS type
  hint: Operating system
  type: string
  enum: ["Ubuntu 20.4", "Windows 8.1", "Windows 10"]
  default: Windows 8.1
```

</div>
</div>

[Figure 15](#pic_option_string_enum) shows how the option described above will be displayed in the tariff plan configuration wizard.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_string_enum" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_string_enum_example.png" alt="pic1" class="pp-img--align-left" width="55%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 15 — Tariff option of the string type with selecting a value from a list</div>
</div>

## Free constant tariff option of the boolean type {params[number=1.10;position=prefix;anchor=option_bool_const]}

Fill in the `parameters/<OPTION_NAME>.yaml` file as follows:

1. Specify the `actions` parameter.
1. In the `schema` section, set the following parameters:

   * `description` — the name of the tariff option.
   * `hint` — the description of the tariff option (optional).
   * `type` — the type of the tariff option. Specify `boolean`.
   * `const` — the value of the tariff option.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of describing a constant option of the `boolean` type, `YAML` format</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Premium support
  hint: 24/7 technical support
  type: boolean
  const: false
```

</div>
</div>

[Figure 16](#pic_option_bool_const) shows how the option described above will be displayed in the tariff plan configuration wizard.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_bool_const" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_bool_const.png" alt="pic1" class="pp-img--align-left" width="40%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 16 — Constant tariff option of the boolean type (const = false)</div>
</div>

## Free boolean toggle tariff option {params[number=1.11;position=prefix;anchor=option_bool]}

Fill in the `parameters/<OPTION_NAME>.yaml` file as follows:

1. Specify the `actions` parameter.
1. In the `schema` section, set the following parameters:

   * `description` — the name of the tariff option.
   * `hint` — the description of the tariff option (optional).
   * `type` — the type of the tariff option. Specify `boolean`.
   * `default` — the default value (optional).

      If the `default` parameter is not set, the default value will be `false`.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example description of a free `boolean` toggle option, `YAML` format</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Update notifications
  hint: Whether to receive email notifications about new service versions.
  type: boolean
  default: true
```

</div>
</div>

[Figure 17](#pic_option_bool) shows how the option described above will be displayed in the tariff plan configuration wizard.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_bool" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_bool.png" alt="pic1" class="pp-img--align-left" width="50%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 17 — Boolean toggle tariff option</div>
</div>

## Prepaid boolean toggle tariff option {params[number=1.12;position=prefix;anchor=option_bool_paid]}

Fill in the `parameters/<OPTION_NAME>.yaml` file as follows:

1. Specify the `actions` parameter.
1. In the `schema` section, set the following parameters:

   * `description` — the name of the tariff option.
   * `hint` — the description of the tariff option (optional).
   * `type` — the type of the tariff option. Specify `boolean`.
   * `default` — the default value (optional).

      If the `default` parameter is not set, the default value will be `false`.

1. In the `billing` section, set the `cost` parameter — the cost of the option when the toggle is in the active position.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example description of a paid `boolean` toggle option, `YAML` format</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: New report notifications
  hint: Whether to receive email notifications about new reports
  type: boolean
  default: true

billing:
  cost: 50
```

</div>
</div>

[Figure 18](#pic_option_bool_paid) shows how the option described above will be displayed in the tariff plan configuration wizard.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_bool_paid" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/option_bool_paid.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 18 — Paid boolean toggle tariff option</div>
</div>

## Datasource tariff option (VM type) {params[number=1.13;position=prefix;anchor=option_datasource_flavor]}

Fill in the `parameters/<OPTION_NAME>.yaml` file as follows:

1. Specify the `actions` parameter.
1. In the `schema` section, set the following parameters:

   * `description` — the name of the tariff option.
   * `hint` — the description of the tariff option (optional).
   * `type` — the type of the tariff option. Specify `string`.
   * `datasource.type` — the type of the cloud platform entity. Specify `flavor`.
   * `datasource.filter` — filters (optional). The available filters are described in the section [The schema section for a datasource-type tariff option](/en/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_option_datasource).

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example description of a `datasource` option for the VM type, `YAML` format</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Virtual machine type
  type: string
  datasource:
    type: flavor
```

</div>
</div>

[Figure 19](#pic_option_datasource_flavor) shows how the option described above will be displayed in the tariff plan configuration wizard.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_datasource_flavor" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_datasource_flavor.png" alt="pic1" class="pp-img--align-left" width="45%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 19 — Datasource tariff option (VM type)</div>
</div>

## Datasource tariff option (availability zone) {params[number=1.14;position=prefix;anchor=option_datasource_az]}

Fill in the `parameters/<OPTION_NAME>.yaml` file as follows:

1. Specify the `actions` parameter.
1. In the `schema` section, set the following parameters:

   * `description` — the name of the tariff option.
   * `hint` — the description of the tariff option (optional).
   * `type` — the type of the tariff option. Specify `string`.
   * `default` — the default value (optional). The available values are described in the section [The schema section for a datasource-type tariff option](/en/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_option_datasource).
   * `datasource.type` — the type of the cloud platform entity. Specify `az`.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example description of a `datasource` option for the availability zone, `YAML` format</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Availability zone
  type: string
  default: gz1
  datasource:
    type: az
```

</div>
</div>

[Figure 20](#pic_option_datasource_az) shows how the option described above will be displayed in the tariff plan configuration wizard.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_datasource_az" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_datasource_az.png" alt="pic1" class="pp-img--align-left" width="45%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 20 — Datasource tariff option (availability zone)</div>
</div>

## Datasource tariff option (subnet) {params[number=1.15;position=prefix;anchor=option_datasource_subnet]}

Fill in the `parameters/<OPTION_NAME>.yaml` file as follows:

1. Specify the `actions` parameter.
1. In the `schema` section, set the following parameters:

   * `description` — the name of the tariff option.
   * `hint` — the description of the tariff option (optional).
   * `type` — the type of the tariff option. Specify `string`.
   * `datasource.type` — the type of the cloud platform entity. Specify `subnet`.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example description of a `datasource` option for the subnet, `YAML` format</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Network
  type: string
  datasource:
    type: subnet
```

</div>
</div>

[Figure 21](#pic_option_datasource_subnet) shows how the option described above will be displayed in the tariff plan configuration wizard.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_datasource_subnet" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_datasource_subnet.png" alt="pic1" class="pp-img--align-left" width="40%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 21 — Datasource tariff option (subnet)</div>
</div>

## Datasource tariff option (network) {params[number=1.16;position=prefix;anchor=option_datasource_net]}

Fill in the `parameters/<OPTION_NAME>.yaml` file as follows:

1. Specify the `actions` parameter.
1. In the `schema` section, set the following parameters:

   * `description` — the name of the tariff option.
   * `hint` — the description of the tariff option (optional).
   * `type` — the type of the tariff option. Specify `string`.
   * `datasource.type` — the type of the cloud platform entity. Specify `network`.
   * `datasource.value_is` — the type of information output. The available values are:
      * `uuid` — display the network UUID.
      * `name` — display the network name.
   * `datasource.filter` — filters (optional). The available filters are described in the section [The schema section for a datasource-type tariff option](/en/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_option_datasource).

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example description of a `datasource` option for the network, `YAML` format</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Internal network
  hint: Internal network
  type: string
  datasource:
    type: network
    value_is: name
    filter:
      kind: private
      shared: false
```

</div>
</div>

[Figure 22](#pic_option_datasource_net) shows how the option described above will be displayed in the tariff plan configuration wizard.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_datasource_net" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_datasource_net.png" alt="pic1" class="pp-img--align-left" width="55%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 22 — Datasource tariff option (network)</div>
</div>

## Describing a disk using tariff option files {params[number=1.17;position=prefix;anchor=IBoption_fill_in_volume]}

A disk is described by two tariff options (two separate YAML files):

* Disk type — using a `datasource` type tariff option.
* Disk size — using an `integer` type tariff option with a change step of 1.

To describe a disk:

1. Describe a `datasource` type tariff option that retrieves data about disk types from the cloud platform, in the `parameters/<OPTION_NAME>.yaml` file:

   1. Specify the `actions` parameter.
   1. In the `schema` section, set the following parameters:

      * `description` — the name of the tariff option.
      * `hint` — the description of the tariff option (optional).
      * `type` — the type of the tariff option. Specify `string`.
      * `default` — the default value (optional). The available values are described in the section [The schema section for a datasource-type tariff option](/en/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_option_datasource).
      * `tag` — a tag. The tag links the option describing the disk type with the option describing the disk size.
      * `datasource.type` — the type of the cloud platform entity. Specify `volume_type`.
      * `datasource.filter` — filters (optional). The available filters are described in the section [The schema section for a datasource-type tariff option](/en/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_option_datasource).

         If no filters are specified, all disk types supported by the cloud platform will be displayed.

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Example description of a `datasource` option for the disk type, `YAML` format</div>
   <div class="pp-caption-block__content">

   ```yaml
   actions:
   - create
   - update

   schema:
     description: Disk type
     type: string
     default: ceph-ssd
     tag: disk1
     datasource:
       type: volume_type
       filter:
         disk_class:
           enum: ["ssd", "hdd"]
   ```
   
   </div>
   </div>
1. In a separate `parameters/<OPTION_NAME>.yaml` file, describe the disk size using an `integer` type tariff option with a change step of 1:

   1. Specify the `actions` parameter.
   1. In the `schema` section, set the following parameters:

      * `description` — the name of the tariff option.
      * `hint` — the description of the tariff option (optional).
      * `type` — the type of the tariff option. Specify `integer`.
      * `default` — the default value (optional).
      * `maximum` and `minimum` — the maximum and minimum values (optional).
      * `tag` — a tag. The value must be the same as in the file describing the disk type.

      <info>

      

      Disk size is measured in GB.

      

      </info>

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Example description of the disk size using an `integer` type tariff option with a change step of 1, `YAML` format</div>
   <div class="pp-caption-block__content">

   ```yaml
   actions:
   - create
   - update

   schema:
     description: Disk size
     type: integer
     default: 100
     minimum: 100
     tag: disk1
   ```
   
   </div>
   </div>

<warn>



The cost of the disk is determined by the cloud platform tariffs, so it cannot be set in the tariff option description.

</warn>

[Figure 23](#pic_option_fill_in_volume) shows how the options described above (disk type and size) will be displayed in the tariff plan configuration wizard.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_fill_in_volume" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_datasource_volume.png" alt="pic1" class="pp-img--align-left" width="40%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 23 — Integer and datasource type tariff options that allow configuring the disk size and type</div>
</div>