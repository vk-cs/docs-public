# Broker registration {params[number=1;position=prefix;anchor=saas_upload_registration]}



<info>


This article was translated with the help of artificial intelligence.

</info>

To register a broker, send an email to [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com). In the email, provide:

* Company information:

   * Company name.
   * Contact person.
   * Phone number.

* The email of the user who will receive notifications about errors when creating service instances.
* The broker parameters listed in [table 1](#tab_registration).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_registration" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 1 — Broker parameters for registration in the marketplace</div>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Broker name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">url</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The URL to which requests from the marketplace will be sent</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Broker description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">osb_version</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
VK OSB protocol version</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">username</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The marketplace name for inter-service communication with the broker.

Must match the value of the environment variable in the `.env` file</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">password</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The marketplace password for inter-service communication with the broker.

Must match the value of the environment variable in the `.env` file</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

After the broker is registered, the SaaS application will be available in the test namespace of the marketplace. In the public namespace of the marketplace, the service will be available only after publication (for more details, see the section [Service publication](../saas_upload_publish#saas_upload_publish)).