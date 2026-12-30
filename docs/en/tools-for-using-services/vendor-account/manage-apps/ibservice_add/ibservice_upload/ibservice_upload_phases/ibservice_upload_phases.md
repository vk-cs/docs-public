# Service upload phases {params[number=1;position=prefix;anchor=ibservice_upload_phases]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The upload phases of an image-based application ([figure 1](#pic_upload_phases)):

1. [Local testing of the Terraform manifest](../ibservice_upload_localtest#ibservice_upload_localtest).
1. [Testing manifests with the deployment system](../ibservice_upload_deploysystemtest#ibservice_upload_deploysystemtest).
1. [Uploading a service package to the store](../ibservice_upload_package#ibservice_upload_package).
1. [Publishing a service image](../ibservice_upload_publish_image#ibservice_upload_publish_image).
1. [Publishing a service](../ibservice_upload_publish#ibservice_upload_publish).

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_upload_phases" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/IB_upload_phases.png" alt="pic1" class="pp-img--align-left pp-img-noBorder" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 1 — Phases of uploading an image-based application to the marketplace</div>
</div>

Before testing the Terraform manifests, verify that the parameters of existing cloud platform resources (for example, the VM type or the service image) are correctly specified in the manifests. Use the [VK CS provider data sources](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs/data-sources). Terraform installation and configuration is described in the section [Local testing of the Terraform manifest](../ibservice_upload_localtest#ibservice_upload_localtest).

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of verifying that the specified VM type exists in the cloud platform</div>
<div class="pp-caption-block__content">

```hcl
data "vkcs_compute_flavor" "compute" {
flavor_id = "4e115a9b-XXXX-95cf130d63c7"
}
```

</div>
</div>

<info>



Verifying the parameters of existing cloud platform resources will reduce the manifest testing time and prevent attempts to create resources with an incorrect configuration.

</info>