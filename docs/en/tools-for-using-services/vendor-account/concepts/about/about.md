


<info>


This article was translated with the help of artificial intelligence.

</info>

Solution providers are companies and developers offering ready-made software products and services for deployment in VK Cloud.

The *Vendor Cabinet* of VK Cloud is a separate tool for service providers from the [application store](/en/applications-and-services/marketplace/concepts/about) that allows you to:

* add new services;
* update existing services;
* move services to the archive;
* view statistics on key metrics;
* download service usage reports.

For a vendor, access to the listed capabilities is defined by the [role model](#xaas_vendor_roles).

Services added through the vendor cabinet are displayed in the **Application Store** section in the management console of the cloud platform.

## User Roles {params[anchor=xaas_vendor_roles]}

Depending on the role assigned to them, vendors get access to different sections of the cabinet:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6669%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Section</th>
<th class="tableblock halign-left valign-top"> Developer</th>
<th class="tableblock halign-left valign-top"> Billing Administrator</th>
<th class="tableblock halign-left valign-top"> Administrator</th>
<th class="tableblock halign-left valign-top"> Super Administrator</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Dashboard</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Service Management</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> User Management</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Reports</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

The role of other vendor users can be changed only if you have an administrative role:
- Vendor users with the `Super Administrator` role can assign any of the roles to others.
- Vendor users with the `Administrator` role can assign only the `Developer` and `Administrator` roles to others.