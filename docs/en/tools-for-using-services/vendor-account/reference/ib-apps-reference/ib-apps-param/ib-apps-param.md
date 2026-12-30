The `service.yaml` configuration file contains the following information:

- [General application parameters](#app_parameters).
- The [plans array](#ib-apps-param-service-plans) with tariff plan names. These names are used only to describe the service package and are not displayed in the Marketplace interface.
- The [preview section](#service_options_for_matrix) with tariff option names. These names are used only to describe the service package and are not displayed in the Marketplace interface.

## General application parameters {params[anchor=app_parameters]}



<info>


This article was translated with the help of artificial intelligence.

</info>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 20%;">
<col style="width: 20%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">UUID4 service identifier (ID), generated using a UUID4 generator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string (UUID4)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`revision`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Service revision. The combination of the revision and the service ID determines its uniqueness in Marketplace. The remaining parameters describe the characteristics of a specific service revision</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Service name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`short_description`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A brief description of the service that will be displayed on its card:

* in the Marketplace catalog;
* on the **Service description** tab on the service page.

The full description of the service is contained in the [full_description.md file](/ru/tools-for-using-services/vendor-account/reference/ib-apps-full-description)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 120 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`singleton`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Determines whether there is a limit of one service instance per cloud platform project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`auto_bind`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Determines whether a service binding should be created automatically after the service is deployed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`icon`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The name of the service icon file located in the `images` directory of the [service package](../../../instructions/manage-ib-apps/ib-add#service_pack_structure)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 512 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`help`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Service documentation URL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 512 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`bindable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Determines whether service bindings can be created for this service. The value must be `true`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan_updateable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Determines whether the user can switch from one tariff plan to another without deleting the service.

The parameter value applies to all plans of the service.

For image-based applications, the value must be `false`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`deactivatable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Determines whether the use of the service can be temporarily suspended</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`bindings_retrievable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Determines whether the creation of a service binding should be retried for a certain period of time if the previous attempt failed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`instances_retrievable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Determines whether the creation of a service instance should be retried for a certain period of time if the previous attempt failed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plans`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Contains the [names of the tariff plans](/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/ib-apps-param#ib-apps-param-service-plans) of the application</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Array</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`preview`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Contains the [names of the tariff options](/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/ib-apps-param#service_options_for_matrix) for the tariff plan matrix</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Array</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

<warn>



The combination of the `id` and `revision` parameters must be unique within Marketplace. If an application with the same identifier and revision already exists in Marketplace, the service package will not be updated.

</warn>

Based on the tariff plans and options specified in the `plans` and `preview` arrays, a [tariff plan matrix](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix) is generated.


























## plans array {params[anchor=ib-apps-param-service-plans]}



In the `plans` array, the `name` keys list the names of the tariff plans (`<PLAN_NAME>`) that will be available to the Marketplace user.

Example of the `plans` array:

```yaml
plans:
    - name: free
    - name: basic
```

In this example, the `free` and `basic` tariff plans are listed. Their configurations must be described in the `plans/free` and `plans/basic` directories, respectively. In the tariff plan matrix, these plans will be displayed with the names specified in the `description` parameter of the `plans/free/plan.yaml` and `plans/basic/plan.yaml` files.

<warn>



Tariff plans not specified in the `plans` array are not displayed in the [tariff plan matrix](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix) in Marketplace.

</warn>

























## preview section {params[anchor=service_options_for_matrix]}




The `preview` section contains the `parameters` array. In this array, the `name` keys list the names of the tariff options (`<OPTION_NAME>`) that will be available to the Marketplace user. The array can be empty.

Example of the `preview` section:

```yaml
preview:
  parameters:
  - name: groups
  - name: products
```

In this example, the `groups` and `products` tariff options are listed. They must be described in the `parameters` directory in the `groups.yaml` and `products.yaml` files, respectively. In the tariff plan matrix, the options will be displayed with the names specified in the `description` parameter of the specified YAML files.

<warn>



Tariff options not specified in the `preview` section are not displayed in the [tariff plan matrix](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix) in Marketplace.

</warn>
























## Example service.yaml file {params[anchor=ibexample_service]}





```yaml
id: 72b70199-1823-40c8-aa7e-f43a23ddf380
revision: v. 1.0
name: VK Testers
short_description: A crowdtesting program with a community of thousands of beta testers and its own platform for working with data
singleton: false
auto_bind: true
icon: icon.png
help: http://vk.cc/vktesters_po_faq
bindable: true
plan_updateable: false
deactivatable: false
bindings_retrievable: true
instances_retrievable: true

plans:
- name: free
- name: basic

preview:
  parameters:
  - name: api_requests_daily_limit
  - name: groups
  - name: products
```





















