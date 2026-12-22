


<info>


This article was translated with the help of artificial intelligence.

</info>

Uploading the service package of an image-based application to the Marketplace is performed using the deployment system via the Infra API service. The process involves the following VK Cloud platform components:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Infra API</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Is the integration point between the marketplace and the VK Cloud platform for deploying image-based applications. Infra API validates the data of the user uploading a service package or deploying a service instance. After successful validation, Infra API gains access to interservice communication to create the resources described in the Terraform manifest. Infra API interacts with the deployment system and the configuration management service</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deployment system</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Provides deployment of the image-based application on VMs in VK Cloud. Manages the infrastructure and software of the service</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Image-based broker</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Manages the lifecycle of a service instance, including tenants. Tenants group image-based applications of a single vendor (`vendor`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Configuration system</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A server that stores:

* The configuration described in Terraform manifests.
* The results of script execution.
* The current configuration of the service instance.

Provides access to the current version of the agent installed on the VM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Marketplace Agent</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Software installed on the VM during service deployment. For more details, see the section [Marketplace Agent](/en/tools-for-using-services/vendor-account/manage-apps/concepts/vendor-preconditions/ib_image_agent)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Service package (VK Cloud product package)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A structured set of YAML files and Terraform manifests</p></td>
</tr>
</tbody>
</table>

Below is a diagram of the interaction between the listed components during the upload of an image-based application.

<img src="../../assets/IB_upload.png" alt="pic1" class="pp-img--align-left pp-img-noBorder" />

In the diagram, `NameSpace_test` and `NameSpace_public` are the test and public namespaces of the Marketplace. They are specified for each service in the service key, which the vendor receives from the Marketplace when preparing for the upload.