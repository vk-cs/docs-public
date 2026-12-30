


<info>


This article was translated with the help of artificial intelligence.

</info>

The full description of the service is displayed on the **Service description** tab of the service page in Marketplace.

The description text is specified in the service configuration:

* For an image-based application — in the `full_description.md` file of the service package.
* For a SaaS application — in the `full_description` parameter in the JSON file.

In general, the full description of the service contains the following sections:

* [Service information](#service_description_info).
* [Tariffication rules](#service_description_tariffication).
* [Useful links](#service_description_links).
* [Technical support](#service_description_support).
* [License agreement](#service_description_license).

## Service information {params[anchor=service_description_info]}

<tabs>
<tablist>
<tab>Image-based</tab>
<tab>SaaS</tab>
</tablist>
<tabpanel>








The section specifies the following information:

* A brief overview of the service: what the service is, what tasks it helps solve (main use cases).
* Who the provider is:

  * Vendor.
  * Distributor.
  * VK.

   <info>

   

   For open-source solutions, the provider is VK.

   

   </info>
* Provider information (optional).

   <info>

   

   For open-source solutions, provider information is not specified.

   

   </info>
* Service characteristics, preferably in table form.

  * Service type: Image-based.

  * Service version (if any). For example, Usergate 7.01.

      <info>

      

      The service version is not the service revision specified in its configuration.

      

      </info>
  * OS version. For example, Ubuntu 22.04.
  * Service category. Examples:

    * Analytics.
    * Databases.
    * Security.
    * Development tools.
    * VPN.

* Service deployment options:

  * A single VM.
  * A cluster.

* Which cloud platform infrastructure is used. For example, VMs, virtual networks, DNS.
* Network requirements:

  * The VM must have access to the external network.
  * Private DNS must be disabled in the subnet settings.

* (Optional) Service diagrams and interface screenshots.

<details>
<summary>Example of filling in the service information section (Markdown format)</summary>


```markdown
UserGate NGFW contains all the functions of UTM (Unified Threat Management) class solutions, providing protection against all kinds of internet threats and internet access management. UserGate NGFW provides attack protection, traffic management, authentication of internet users, and also ensures the security of employees' access to internet resources, protecting them from downloading dangerous and malicious content.

Service provider: UserGate.

## Tasks solved

### As a firewall

* Separating the external internet space from the internal or corporate network at the physical border.
* A VPN gateway for organizing access and authentication of specific remote users to specific information systems.
* Organizing a hybrid environment of the local infrastructure-cloud type via Site-to-Site VPN L2TP IPSec and combining branches with the head office and the VK Cloud cloud.

## Service characteristics:
|                      |                  |
|----------------------|------------------|
| Service type         |       Image-based|
| OS                   |              UGOS|
| Service version      |     Usergate 7.01|
| Service category     |          Security|

> Image-based — a type of service deployed based on virtual machine images on the VK Cloud infrastructure.
<br>The following are used for this product to function:
> * Virtual machine.
> * Virtual networks.
> * Floating IP addresses.

**Minimum infrastructure requirements**
Virtual machines:
* vCPU: 2.
* RAM: 8 GB.
* Disk size: at least 100 GB.
* Network:
    * The VM must have access to the external network.
    * Private DNS must be **disabled** in the subnet settings.
```
</details>

</tabpanel>
<tabpanel>









The section specifies the following information:

* A brief overview of the service: what the service is, what tasks it helps solve (main use cases).
* Who the provider is:

  * Vendor.
  * Distributor.
  * VK.

   <info>

   

   For open-source solutions, the provider is VK.

   

   </info>
* Provider information (optional).

   <info>

   

   For open-source solutions, provider information is not specified.

   

   </info>
* Service characteristics, preferably in table form.

  * Service type: SaaS.

  * Service version (if any). For example, Usergate 7.01.

      <info>

      

      The service version is not the service revision specified in its configuration.

      

      </info>
  * Service category. Examples:

    * Analytics.
    * Databases.
    * Security.
    * Development tools.
    * VPN.

* (Optional) Service diagrams and interface screenshots.

<details>
<summary>Example of filling in the service information section (Markdown format)</summary>


```markdown
UserGate NGFW contains all the functions of UTM (Unified Threat Management) class solutions, providing protection against all kinds of internet threats and internet access management. UserGate NGFW provides attack protection, traffic management, authentication of internet users, and also ensures the security of employees' access to internet resources, protecting them from downloading dangerous and malicious content.

Service provider: UserGate.

## Tasks solved

### As a firewall

* Separating the external internet space from the internal or corporate network at the physical border.
* A VPN gateway for organizing access and authentication of specific remote users to specific information systems.
* Organizing a hybrid environment of the local infrastructure-cloud type via Site-to-Site VPN L2TP IPSec and combining branches with the head office and the VK Cloud cloud.

## Service characteristics:
|                      |                  |
|----------------------|------------------|
| Service type         |       Image-based|
| OS                   |              UGOS|
| Service version      |     Usergate 7.01|
| Service category     |          Security|

> Image-based — a type of service deployed based on virtual machine images on the VK Cloud infrastructure.
<br>The following are used for this product to function:
> * Virtual machine.
> * Virtual networks.
> * Floating IP addresses.

**Minimum infrastructure requirements**
Virtual machines:
* vCPU: 2.
* RAM: 8 GB.
* Disk size: at least 100 GB.
* Network:
    * The VM must have access to the external network.
    * Private DNS must be **disabled** in the subnet settings.
```
</details>

</tabpanel>
</tabs>

## Tariffication rules {params[anchor=service_description_tariffication]}

<tabs>
<tablist>
<tab>Image-based</tab>
<tab>SaaS</tab>
</tablist>
<tabpanel>










Billing rules are described in free form. It is recommended to:

* Specify the [billing type](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing).
* Specify where the tariff plans can be viewed, if there are several. Example: "The billing rules can be found in the tariff plan matrix on the service page."
* Mention that paid tariff options, if any, are billed in addition to the cost of the tariff plan.
* Describe tariff plans with a negotiated price, if any.
* Explain that the cost of the cloud platform infrastructure is billed separately.

<warn>



If an image-based application uses cloud platform infrastructure whose volume and cost cannot be determined at the time the service is connected (for example, storage of information accumulated during operation — backups), this must be stated in the billing rules description.

</warn>

Example of filling in the billing rules subsection (Markdown format):

```markdown
# Billing rules
The service is provided under the Bring Your Own License model. Billing applies only to the consumed VK Cloud infrastructure. Its cost can be estimated in the **Details** block in the tariff plan configuration wizard. The final cost will be displayed on the last page of the tariff plan configuration wizard.
```

</tabpanel>
<tabpanel>











Billing rules are described in free form. It is recommended to:

* Specify the [billing type](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing).
* Specify where the tariff plans can be viewed, if there are several. Example: "The billing rules can be found in the tariff plan matrix on the service page."
* Mention that paid tariff options, if any, are billed in addition to the cost of the tariff plan.
* Describe tariff plans with a negotiated price, if any.

Example of filling in the billing rules subsection (Markdown format):

```markdown
# Billing rules
The service is provided under the Bring Your Own License model. Billing applies only to the consumed VK Cloud infrastructure. Its cost can be estimated in the **Details** block in the tariff plan configuration wizard. The final cost will be displayed on the last page of the tariff plan configuration wizard.
```

</tabpanel>
</tabs>

## Useful links {params[anchor=service_description_links]}










* A link to the brief documentation describing getting started with the service — a link to the [Configuring app store services](/ru/applications-and-services/marketplace/initial-configuration) article.
* A link to the full documentation published by the service developer.

Example of filling in the useful links section (Markdown format):

```markdown
# Useful links
- [Getting started documentation](<LINK_TO_VK_CLOUD_DOCUMENTATION_PORTAL> "On the VK Cloud documentation portal") — instructions for gaining access, initial setup, and getting started with the service after deploying an instance.
- [Full service documentation](<LINK_TO_DEVELOPER_DOCUMENTATION> "On the provider's website").
```


















## Technical support {params[anchor=service_description_support]}

<tabs>
<tablist>
<tab>Image-based</tab>
<tab>SaaS</tab>
</tablist>
<tabpanel>













The section provides:

* Rules for obtaining technical support for the service.
* Rules for obtaining technical support for the cloud platform infrastructure.
* Technical support contacts.

Example of filling in the technical support section (Markdown format):

```markdown
# Technical support
The UserGate NGFW technical support service is purchased together with the product license. Support is provided by the provider on the [Technical Support Portal](https://support.usergate.com/ru) in accordance with the [Technical Support Regulations](https://support.usergate.com/ru/technical-support-regulations).
Upon request, the VK Cloud [Professional Services team](https://cloud.vk.ru/professional-services/) provides extended technical support for UserGate NGFW.

The VK Cloud team provides technical support on issues related to the operation of the VK Cloud infrastructure. Information about the terms of support and how to contact support is available on the [Support terms](/ru/start/support/support-info) page.
```

</tabpanel>
<tabpanel>














The section provides:

* Rules for obtaining technical support for the service.
* Technical support contacts.

Example of filling in the technical support section (Markdown format):

```markdown
# Technical support
The UserGate NGFW technical support service is purchased together with the product license. Support is provided by the provider on the [Technical Support Portal](https://support.usergate.com/ru) in accordance with the [Technical Support Regulations](https://support.usergate.com/ru/technical-support-regulations).
Upon request, the VK Cloud [Professional Services team](https://cloud.vk.ru/professional-services/) provides extended technical support for UserGate NGFW.

The VK Cloud team provides technical support on issues related to the operation of the VK Cloud infrastructure. Information about the terms of support and how to contact support is available on the [Support terms](/ru/start/support/support-info) page.
```

</tabpanel>
</tabs>

## License agreement {params[anchor=service_description_license]}













The section specifies:

* Links:

  * To the [app store user agreement](/ru/start/legal/offer/private-special-conditions/policy-marketplace)
  * To the service's user agreement.

* For open-source solutions — a disclaimer about open-source licenses.

Example of filling in the license agreement section (Markdown format):

```markdown
# License agreement
By using the UserGate NGFW service, you agree to:
- The [app store user agreement](https://cloud.vk.ru/docs/ru/start/legal/offer/private-special-conditions/policy-marketplace).
- The [UserGate NGFW license agreement](https://www.usergate.com/ru/usergate-eula).
```













