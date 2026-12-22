


<info>


This article was translated with the help of artificial intelligence.

</info>

The parameters given in the table are specified in the [service configuration JSON file](../../../instructions/manage-saas-apps/saas-add#service_config).

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 50%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">
The service UUID4 identifier (ID) generated using the UUID4 generator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string (UUID4)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`revision`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The service revision. The combination of the revision and the service ID determines its uniqueness in the store. The other parameters describe the characteristics of a specific service revision.

<err>



The combination of the service ID and revision must be unique within the store. If a service with the same ID and revision already exists in the store, the service configuration will not be updated

</err></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The service name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`short_description`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
A short description of the service that will be displayed in its card:

- in the Marketplace catalog;
- on the **Service description** tab on the service page</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 120 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`full_description`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The [full description of the service](../../ib-apps-full-description) that will be displayed on its Marketplace page</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`singleton`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Specifies whether there is a limit of one service instance per cloud platform project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`auto_bind`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Specifies whether a service binding should be created automatically after the service is deployed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`icon`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The URL of the service icon [obtained from Marketplace](../../../instructions/manage-saas-apps/saas-add#preparatory_steps)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 512 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`help`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The URL of the service documentation</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 512 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`bindable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Specifies whether service bindings can be created for this service</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan_updateable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Specifies whether the user can switch from one service plan to another without deleting the service.

The parameter value applies to all service plans.

The value can be overridden for a specific [plan](../saas-plan)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`deactivatable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Specifies whether the service can be temporarily suspended</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`bindings_retrievable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Specifies whether the service binding creation attempt should be retried for some time if the previous attempt failed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`instances_retrievable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Specifies whether the service instance creation attempt should be retried for some time if the previous attempt failed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Specifies the test and public store namespaces in which the service plans will be available.

Test namespaces are specified in the `test_ns` key.

Public namespaces are specified in the `prod_ns` key.

The value can be overridden for a specific service plan.

If the parameter is not set, specify the parameter with the same name for each service plan separately in the [plans section](../saas-plan).

<warn>



If `metadata` is not set in the service parameters or in the service plan parameters, such a plan will not be displayed in Marketplace

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">map, keys — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>