Marketplace is a VK Cloud subsystem that provides customers with access to third-party services of various kinds:

- provided by the vendor;
- open source solutions;
- self-developed services.

All details on infrastructure deployment and software or creating a tenant (account) remain on the VK Cloud side. The user receives a prepared instance of the service (an instance of the service), which, if necessary, can be customized to their needs. All deployed instances of the service are [charged](../../tariffication) and [managed](../../instructions/pr-instance-manage) within the VK Cloud project. The Marketplace helps you launch services faster and simplifies their support.

<warn>



By using the services from the Marketplace, you agree to the [user Agreement](/ru/start/legal/offer/private-special-conditions/policy-marketplace "change-lang").

</warn>

## Types of services

VK Cloud supports two types of services:

- SaaS services — centrally installed [multi-tenant](https://habr.com/en/companies/microsoft/articles/145027) products. The vendor deploys the service either on its own infrastructure, or on the infrastructure in its project in VK Cloud. The user is granted access to the service through a separate account (tenant). The service and its instances are managed on the VK Cloud side.
- Image-based services — a product that is deployed based on virtual machine images in the VK Cloud project. Additional infrastructure can be used to maintain the product: virtual networks, load balancers, DBaaS clusters, S3 object storage, backup. The service, its instances, and infrastructure are managed on the VK Cloud side.

Each type of service is initialized in VK Cloud differently:

<tabs>
<tablist>
<tab>SaaS</tab>
<tab>Image-based</tab>
</tablist>
<tabpanel>



1. The user [connects](../../instructions/pr-instance-add) the service to the project.
1. VK Cloud sends a request to the supplier to create a tenant account in his product.
1. The supplier registers a new account, sends the VK Cloud details.
1. VK Cloud creates a service instance for [management](../../instructions/pr-instance-manage) and sends the access details to the user.

</tabpanel>
<tabpanel>



1. The user [connects](../../instructions/pr-instance-add) the service to the project.
1. VK Cloud creates the necessary infrastructure in the user's project.
1. VK Cloud installs the service on the created infrastructure.
1. VK Cloud creates a service instance for [management](../../instructions/pr-instance-manage) and sends the access details to the user.

</tabpanel>
</tabs>

Key differences for SaaS and image-based services:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Feature / Type</th>
<th class="tableblock halign-left valign-top"> SaaS</th>
<th class="tableblock halign-left valign-top"> Image-based</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Infrastructure location</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> A separate account (tenant) on the side of the supplier company</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Project in VK Cloud</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Management of the deployed infrastructure via VK Cloud</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Service instance monitoring</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Integration with VK Cloud services</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Tariffication](../../tariffication)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Product Usage</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Product usage + deployed infrastructure in the project</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Changing the tariff plan</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Setting up tariff plan options</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

## Information for vendors

Vendors can add their software to VK Cloud by writing to `marketplace@cloud.vk.com`.
