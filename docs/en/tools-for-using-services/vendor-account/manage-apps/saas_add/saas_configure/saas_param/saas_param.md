# Service parameters {params[number=1;position=prefix;anchor=saas_param]}



<info>


This article was translated with the help of artificial intelligence.

</info>

In the JSON file, specify the service parameters listed in [table 1](#tab_params).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_params" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 1 — Service parameters</div>
<div class="pp-caption-block__content">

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
<td class="tableblock halign-left valign-top"><p class="tableblock">id</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Service identifier UUID4 (ID) generated using the UUID4 generator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string (UUID4)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">revision</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Service revision. The combination of the revision and the service ID determines its uniqueness in the store. The remaining parameters describe the characteristics of a specific service revision</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Service name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">short_description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Brief description of the service that will be displayed on its card in the store</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 120 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">full_description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Full description of the service that will be displayed on its page (for more details, see the section [Full service description](/en/tools-for-using-services/vendor-account/manage-apps/service_description#service_description_full))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">singleton</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Determines whether there is a limit of one service instance per cloud platform project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">auto_bind</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Determines whether a service binding should be created automatically after the service is deployed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">icon</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
URL of the service icon (for more details, see the section [Icon](/en/tools-for-using-services/vendor-account/manage-apps/service_description#service_description_icon)).

The icon file size must not exceed 1 MB. The image size must be at least 62×62 pixels</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 512 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">help</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
URL of the service documentation</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 512 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">bindable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Determines whether service bindings can be created for this service</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">plan_updateable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Determines whether a user can switch from one tariff plan to another without deleting the service.

The parameter value applies to all service plans.

The value can be overridden for a specific plan (for more details, see the section — [Tariff plan parameters](../saas_plan#saas_plan_param))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">deactivatable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Determines whether the use of the service can be temporarily suspended</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">bindings_retrievable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Determines whether the attempt to create a service binding should be retried for a certain period of time if the previous attempt failed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">instances_retrievable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Determines whether the attempt to create a service instance should be retried for a certain period of time if the previous attempt failed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">metadata</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Determines the test and public store namespaces in which the service tariff plans will be available.

Test namespaces are specified in the `test_ns` key.

Public namespaces are specified in the `prod_ns` key.

To obtain the namespace names, send an email to [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com).

The value can be overridden for a specific tariff plan.

If the parameter is not set, specify the parameter of the same name for each tariff plan separately in the `plans` section (for more details, see the section — [Tariff plan parameters](../saas_plan#saas_plan_param)).

<warn>



If `metadata` is not set in the service parameters or in the tariff plan parameters, such a plan will not be displayed in the store.

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">map, keys — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<err>



The combination of the service ID and revision must be unique within the store. If a service with the same identifier and revision already exists in the store, the service configuration will not be updated.

</err>