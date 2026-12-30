


<info>


This article was translated with the help of artificial intelligence.

</info>

The `display.yaml` configuration file describes how the tariff plan will be displayed in the [tariff plan matrix](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_wizard) of your application.

Main sections of the file:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`pages`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Describes all [pages](#wizard_pages) of the tariff plan configuration wizard, except the first and last ones.

If the parameter is not specified, the configuration wizard will consist only of automatically generated pages</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Array</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`entities`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Describes the billable [VK Cloud infrastructure items](#wizard_entities):

* VMs;
* load balancers;
* external IP addresses.

The cost of these items will be displayed in the tariff plan configuration wizard. It is calculated automatically in accordance with VK Cloud tariffs</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Array</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

## pages array {params[anchor=wizard_pages]}




















The array describes the pages of the configuration wizard for the tariff plan. Each page displays one or more groups of tariff options. The maximum number of pages is 5.

<warn>



Each tariff option of the plan must belong to one and only one group.

</warn>

Parameters of the `pages` array:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the configuration wizard page, no more than 32 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`groups`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Groups of tariff options displayed on a specific page of the configuration wizard</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Array</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`groups.name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the tariff option group, no more than 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`groups.parameters`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">List of names of the tariff options included in the group.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">List, list item — `string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`groups.parameters.name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the tariff option, matching the name of the YAML file of this option: `<OPTION_NAME>`.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

By default, the tariff plan configuration wizard displays all groups of tariff options (`groups`) specified in the `pages` array. The [when construct](#when_construction) is used to show or hide groups depending on specified conditions.









Below is an example of how the tariff plan configuration wizard from this example will be displayed.

<img src="/en/tools-for-using-services/vendor-account/reference/ib-apps-reference/assets/Wizard_IB_page.png" alt="pic1" class="pp-img--align-left" width="90%" />

## entities array {params[anchor=wizard_entities]}





















The array describes the elements of the VK Cloud infrastructure that will be billed under the tariff plan.

<warn>



The [Terraform manifests](/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/tf-manifest) must contain a description of the infrastructure elements from `entities`.

</warn>

By default, the tariff plan configuration wizard displays the cost of all infrastructure elements described in the `entities` array. The [when construct](#when_construction) is used to show or hide the infrastructure cost depending on specified conditions.

General parameters of the `entities` array:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`entity`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Type of infrastructure element:

* `vm` — VM.
* `load_balancing` — load balancer.
* `floating_ip` — external IP address.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`description`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Description of the infrastructure element</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Example of describing the **Service settings** page in the tariff plan configuration wizard:

```yaml
pages:
- name: Service settings # Page name
  groups:
  - name: Server # Tariff option group name
    parameters:
    - name: network # Tariff option name
    - name: vm
    - name: az

  - name: System disk
    parameters:
    - name: volume_size
    - name: volume_type
```








### VM {params[anchor=IBdisplay_vm]}






















Parameters of the `entities` array for a VM:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`count`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of VMs, specified by the `const` or `param` parameter</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Section</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`count.const`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of VMs</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`count.param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the tariff option (`<OPTION_NAME>`) whose value determines the number of VMs</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM type, specified by the `const` or `param` parameter</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Section</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor.const`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[VM configuration template ID](/ru/tools-for-using-services/cli/openstack-cli#openstack-example)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor.param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the tariff option (`<OPTION_NAME>`) describing the VM type: `datasource.type` = `flavor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM disks. Each disk is described by the `type` and `size` sections</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Array</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline"), if the `pages` array specifies an option of type `datasource.type` = `volume_type`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks.type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk type, specified by the `const` or `param` parameter</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Section</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks.type.const`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk type.

Possible values:

* `ceph-ssd` — SSD disk.
* `ceph-hdd` — HDD disk.
* `high-iops` — High-IOPS SSD disk (SSD with increased performance).</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks.type.param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the tariff option (`<OPTION_NAME>`) describing the disk type: `datasource.type` = `volume_type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks.size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk size, specified by the `const` or `param` parameter</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Section</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks.size.const`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk size</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks.size.param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the tariff option (`<OPTION_NAME>`) whose value determines the disk size</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
</tbody>
</table>

<warn>



The `disks` array in the VM description is required if the tariff plan's `pages` array uses a tariff option of type `datasource` that describes the disk type.

</warn>

Example of describing a VM for the tariff plan configuration wizard:

```yaml
entities:
  - entity: vm
    description: Virtual machine
    count:
      const: 1
    flavor:
      param: ds-flavor # Tariff option name
    disks:
      - type:
          param: root_type
        size:
          param: root_size
      - type:
          param: data_type
        size:
          param: data_size
```







Below is an example of how the infrastructure cost information from this example will be displayed in the tariff plan configuration wizard.

<img src="/en/tools-for-using-services/vendor-account/reference/ib-apps-reference/assets/Wizard_IB_price.png" alt="pic1" class="pp-img--align-left" width="90%" />

### Load balancer {params[anchor=IBdisplay_lb]}























Parameters of the `entities` array for a load balancer:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`count`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of load balancers, specified by the `const` or `param` parameter</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Section</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`count.const`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of load balancers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`count.param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the tariff option (`<OPTION_NAME>`) whose value determines the number of load balancers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
</tbody>
</table>

Example of describing a load balancer for the tariff plan configuration wizard:

```yaml
entities:
  - entity: load_balancing
    count:
      param: number_balancing # Tariff option name
```






### External IP address {params[anchor=IBdisplay_floating_ip]}
























Parameters of the `entities` array for an external IP address:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`count`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of external IP addresses, specified by the `const` or `param` parameter</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Section</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`count.const`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of external IP addresses</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`count.param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the tariff option (`<OPTION_NAME>`) whose value determines the number of external IP addresses</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
</tbody>
</table>

Example of describing an external IP address for the tariff plan configuration wizard:

```yaml
entities:
  - entity: floating_ip
    count:
      const: 1
```





## when construct {params[anchor=when_construction]}

























The `when` construct controls conditional branching when displaying the tariff plan wizard. It contains:

* Condition type:

  * `when.in` — checks equality of the values specified by the `key` and `values` parameters. The condition is met if the value of `key` is equal to at least one of the `values`.
  * `when.not_in` — checks inequality of the values specified by the `key` and `values` parameters. The condition is met if the value of `key` is not equal to any of the `values`.

* Criteria. Specified by the `key` and `values` parameters in one of the following ways:

  * Via the `param` parameter — to use the value of a specific tariff option.
  * Via the `const` parameter — to use a fixed value.

  `key` can be set to one value, `values` — to one or more.

Structure of `when` in YAML format:

```yaml
when:
  in: # or not_in
    key:
      param: <OPTION_NAME> # or const: <VALUE>
    values:
      - const: <VALUE>
      - param: <OPTION_NAME>
      ...
```
Here:

* `<OPTION_NAME>` — the name of the tariff option, matching the name of the YAML file of this option.
* `<VALUE>` — a fixed value.

<warn>



Resources in [Terraform manifests](/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/tf-manifest) must be described taking into account the conditions specified in the `when` constructs.

</warn>




### when construct in the pages array {params[anchor=IBdisplay_when_in_pages]}


























In the `pages` array, the `when` construct is used to set a condition that determines whether a group of tariff options should be displayed in the tariff plan configuration wizard.

<warn>



Only the first level of the hierarchy is supported in the conditions for displaying groups. If a `when` construct is specified for a group of options, the tariff options from this group listed in the `parameters` array cannot be used in a `when` construct in other groups.

</warn>

The same tariff option can be used in `when` constructs in different groups. Depending on the value of the tariff option, different groups will be displayed in the configuration wizard.

When using the `when` construct, a page with groups of tariff options will be hidden if the following conditions are met at the same time:

* All groups on the same page have a `when` construct.
* The tariff plan configuration wizard has tariff option values set such that the conditions in all groups on this page are not met.

Example of using the `when` construct in the `pages` array:

```yaml
pages:
- name: Backup settings # Page name
  groups:
  - name: High-frequency backup # Tariff option group name
    parameters:
    - name: frequency_per_day # Tariff option name
    when:
      in:
        key:
          param: backup_method # Tariff option name
        values:
          - const: high-frequency
```

In this example, the `High-frequency backup` group with the `frequency_per_day` tariff option will be displayed if the user selected the value `high-frequency` for the `backup_method` tariff option in the configuration wizard. The user will then be able to choose the backup frequency.

The `backup_method` tariff option:

* can be used in a `when` construct in other groups;
* must be specified in the `parameters` array in another group.

The `frequency_per_day` tariff option cannot be used in other groups:

* in a `when` construct — because only one level of condition hierarchy is supported;
* in `parameters` — because a single tariff option can be specified in only one group.



### when construct in the entities array {params[anchor=IBdisplay_when_in_entities]}



























In the `entities` array, the `when` construct is used to set a condition that determines whether the cost of the infrastructure element described in the `entities` array should be displayed in the tariff plan configuration wizard.

Example of using the `when` construct in the `entities` array:

```yaml
entities:
  - entity: vm
    description: alkair_software
    when:
      in:
        key:
          param: need_install_alkair_software # Tariff option name
        values:
          - const: true
    flavor:
      const: 6a7a0690-943a-4921-936e-2849970ccfba # VM type (CPU, RAM). In this example, a VM with 2 CPU and 3 GB RAM
    count:
      const: 1
    disks:
      - type:
          const: high-iops # Disk type
        size:
          const: 500 # Disk size
```

This example shows a configuration for displaying the cost of a VM for the Alkair software. If the user selects the value `true` for the `need_install_alkair_software` tariff option, the cost of the VM described in the `entities.entity` element will be displayed in the tariff plan configuration wizard.


<img src="/en/tools-for-using-services/vendor-account/reference/ib-apps-reference/assets/when_entities.png" alt="pic1" class="pp-img--align-left" width="90%" />