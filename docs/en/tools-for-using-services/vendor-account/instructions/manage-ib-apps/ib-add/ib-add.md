


<info>


This article was translated with the help of artificial intelligence.

</info>

To add your image-based application to the Marketplace service, complete the [preparatory steps](#preparatory_steps). Then:

1. [Create the basis for the file structure of the service package](#service_pack_structure).
1. [Describe the service configuration (tariff plans, options)](#service_config).
1. [Create Terraform manifests describing the infrastructure configuration for your service](#service_infrastructure).
1. (Optional) [Verify that existing resources are correctly specified in the Terraform manifests](#check_existing_resources).
1. (Optional) [Test the Terraform manifests locally](#test_manifest_locally).
1. (Optional) [Test the Terraform manifests with the deployment system](#test_manifest_with_deploy_system).
1. (Optional) [Review the logs and results of the Marketplace agent](#agent_log).
1. [Upload the service package to Marketplace](#upload_package).
1. [Test the uploaded service before publication](#upload_test).
1. [Publish the service image](#publish_service_image).
1. [Publish the service in Marketplace](#publish_service).

## Preparatory steps {params[anchor=preparatory_steps]}

1. Make sure your application meets the [Marketplace service requirements](/en/tools-for-using-services/vendor-account/manage-apps/concepts/vendor-preconditions/image_based).
1. [Create and upload](../create-ib-app-image) the image-based application image to VK Cloud.
1. Decide on the [billing type](/en/tools-for-using-services/vendor-account/manage-apps/concepts/vendor-preconditions/billing) for your application, and develop tariff [plans](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing) and [options](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_option_types).
1. [Connect](../../../connect) to the vendor account.

## 1. Create the basis for the file structure of the service package {params[anchor=service_pack_structure]}

All information required to upload an image-based application to Marketplace is prepared as a service package with a specific file structure.

<details>
<summary>Example of the service package file structure</summary>


```text
image_based_service
├── images
│   └── icon.png
├── parameters
│   ├── api_requests_daily_limit.yaml
│   ├── checklists_per_product.yaml
│   ├── export_issues.yaml
│   ├── groups.yaml
│   ├── members.yaml
│   └── report_notifications.yaml
├── plans
│   ├── advanced
│   ├── basic
│   └── free
│       └── deployment
│           ├── deploy.tf
│           ├── settings.yaml
│       ├── display.yaml
│       └── plan.yaml
├── full_description.md
├── service.yaml
└── version.yaml
```
</details>

<warn>


Use only Latin letters and the `_` character for the names of files and directories in the service package.

</warn>

To prepare the file structure:

1. Create a service directory named `<SERVICE_NAME>`.
1. In the service directory, create a `version.yaml` file. In this file, specify:

   ```yaml
   version: 0.0.1
   ```

1. In the `<SERVICE_NAME>` directory, create the `images`, `parameters` and `plans` directories.
1. Place a service icon file in `.png` or `.svg` format into the `images` directory. The file size must not exceed 1 MB. The image resolution must be at least 62 × 62 pixels.

   The service icon will be displayed on the service card:

   - in the Marketplace catalog;
   - on the **Service description** tab of the service page.

## 2. Describe the service configuration (tariff plans, options) {params[anchor=service_config]}

The service configuration is described using `.yaml` and `.md` format files.

1. In the `<SERVICE_NAME>` directory, create a `service.yaml` file and fill it in.

   The `service.yaml` file contains:
   - general service parameters;
   - names of tariff plans (hereinafter `<PLAN_NAME>`) as a `plans` array;
   - names of tariff options (hereinafter `<OPTION_NAME>`) as a `parameters` array in the `preview` section.
   
   `<PLAN_NAME>` and `<OPTION_NAME>` are used only inside the service package and are not displayed in the Marketplace interface.

   File structure:

   ```yaml

# General service parameters
   id: XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX
   revision: v. X.X
   name: <SERVICE_NAME>
   short_description: <SHORT_DESCRIPTION>
   singleton: <FLAG>                        # true | false
   auto_bind: <FLAG>                        # true | false
   icon: <FILE>                             # Name of the file with the service icon
   help: <URL>                              # Link to the service documentation
   bindable: <FLAG>                         # true | false
   plan_updateable: <FLAG>                  # true | false
   deactivatable: <FLAG>                    # true | false
   bindings_retrievable: <FLAG>             # true | false
   instances_retrievable: <FLAG>            # true | false

# plans array
   plans:
   - name: <PLAN_NAME_1>
   - name: <PLAN_NAME_2>

# preview section
   preview:
   parameters:
   - name: <OPTION_NAME_1>
   - name: <OPTION_NAME_2>
   - name: <OPTION_NAME_3>
   ```

   <details>
   <summary>General service parameters</summary>


   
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
   <th class="tableblock halign-left valign-top">Required
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`id`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">UUID4 service identifier (ID), generated using a UUID4 generator</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">string (UUID4)</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`revision`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Service revision. The combination of the revision and the service ID determines its uniqueness in Marketplace. The remaining parameters describe the characteristics of a specific service revision</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Service name</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 255 characters</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`short_description`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">A brief description of the service that will be displayed on its card:
   
   * in the Marketplace catalog;
   * on the **Service description** tab on the service page.
   
   The full description of the service is contained in the [full_description.md file](/ru/tools-for-using-services/vendor-account/reference/ib-apps-full-description)</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 120 characters</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`singleton`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Determines whether there is a limit of one service instance per cloud platform project</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`auto_bind`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Determines whether a service binding should be created automatically after the service is deployed</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`icon`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">The name of the service icon file located in the `images` directory of the [service package](../../../instructions/manage-ib-apps/ib-add#service_pack_structure)</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 512 characters</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`help`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Service documentation URL</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">string, up to 512 characters</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`bindable`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Determines whether service bindings can be created for this service. The value must be `true`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`plan_updateable`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Determines whether the user can switch from one tariff plan to another without deleting the service.
   
   The parameter value applies to all plans of the service.
   
   For image-based applications, the value must be `false`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`deactivatable`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Determines whether the use of the service can be temporarily suspended</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`bindings_retrievable`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Determines whether the creation of a service binding should be retried for a certain period of time if the previous attempt failed</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`instances_retrievable`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Determines whether the creation of a service instance should be retried for a certain period of time if the previous attempt failed</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`plans`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Contains the [names of the tariff plans](/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/ib-apps-param#ib-apps-param-service-plans) of the application</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Array</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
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
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>plans array</summary>


   
   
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
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>preview section</summary>


   
   
   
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
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Example of the service.yaml file</summary>


   
   
   
   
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
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

1. In the `<SERVICE_NAME>` directory, create a `full_description.md` file and fill it in with a description of the service in Markdown format. The file content will be displayed on the service page in Marketplace.

   File structure:

    ```md
   <!--A brief general description of the service in 2-3 sentences-->

   <!--Vendor name-->

## Tasks solved

   <!--What tasks the service can be used to solve-->

## Service characteristics:
   
   <!--Technical specifications, preferably in the form of a table-->

   <!--Infrastructure requirements, which resources can be used-->

# Billing rules

   <!--Which model the service is billed under, what tariff plans are available-->

# Useful links

   <!--Link to the Marketplace section in the VK Cloud documentation + link to the documentation on the vendor portal-->

# Technical support

   <!--Information about the service technical support, VK Cloud technical support, service technical support contacts-->

# License agreement
   <!--Link to the legal documents of VK Cloud and the vendor's service-->
    ```

   <details>
   <summary>Service information</summary>


   
   
   
   
   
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
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Billing rules</summary>


   
   
   
   
   
   
   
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
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Useful links</summary>


   
   
   
   
   
   
   
   
   
   * A link to the brief documentation describing getting started with the service — a link to the [Configuring app store services](/ru/applications-and-services/marketplace/initial-configuration) article.
   * A link to the full documentation published by the service developer.
   
   Example of filling in the useful links section (Markdown format):
   
   ```markdown
   # Useful links
   - [Getting started documentation](<LINK_TO_VK_CLOUD_DOCUMENTATION_PORTAL> "On the VK Cloud documentation portal") — instructions for gaining access, initial setup, and getting started with the service after deploying an instance.
   - [Full service documentation](<LINK_TO_DEVELOPER_DOCUMENTATION> "On the provider's website").
   ```
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Technical support</summary>


   
   
   
   
   
   
   
   
   
   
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
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>License agreement</summary>


   
   
   
   
   
   
   
   
   
   
   
   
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
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

1. In the `parameters` directory, for each [tariff option](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_option_types), create a `<OPTION_NAME>.yaml` file and fill it in according to the [examples](/en/tools-for-using-services/vendor-account/reference/ib-apps-reference/tariff-options-examples).

   For paid tariff options during the testing period, specify the minimum service cost to avoid excessive spending.

1. In the `plans` directory, for each tariff plan, create a `<PLAN_NAME>` directory. In each `<PLAN_NAME>` directory, create and fill in a `plan.yaml` file:

   File structure:

   ```yaml

# General tariff plan parameters
   id: XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX
   revision: v. X.X
   name: <PLAN_NAME>
   description: <SHORT_DESCRIPTION>
   free: <FLAG> # true | false

# billing section
   billing:
   cost: <COST>
   refundable: <FLAG> # true | false
   billing_cycle_flat: <BILLING_PERIOD_LENGTH>

# parameters_patch section
   parameters_patch:
   users:
      schema.const: 5000
   volume_data_size:
      schema.default: 550
      schema.minimum: 550
   ```

   <details>
   <summary>General tariff plan parameters</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 18.1818%;">
   <col style="width: 45.4545%;">
   <col style="width: 18.1818%;">
   <col style="width: 18.1819%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top"> Name</th>
   <th class="tableblock halign-left valign-top"> Description</th>
   <th class="tableblock halign-left valign-top"> Format</th>
   <th class="tableblock halign-left valign-top"> Required
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `id`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> UUID4 tariff plan identifier (ID), generated using a UUID4 generator</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `string (UUID4)`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `revision`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Tariff plan revision. The combination of the revision and the tariff plan ID determines its uniqueness within the service. The remaining parameters describe the characteristics of a specific tariff plan revision.
   
   <warn>

   
   
   If a tariff plan with the same identifier and revision already exists for this service, the plan will not be updated
   
   

   </warn></p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `string`, up to 255 characters</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `name`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Technical name of the tariff plan, which is not displayed in the Marketplace interface. Can contain only Latin letters and the `_` character</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `string`, up to 255 characters</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `description`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Name of the tariff plan, which is displayed in the Marketplace interface</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `string`, up to 255 characters</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `free`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Determines whether the tariff plan is free</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `boolean`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `billing`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> [The billing section of the tariff plan](#plan_billing), determines the cost of the tariff plan excluding paid tariff options</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `parameters_patch`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> [The parameters_patch section](#plan_options), selectively overrides tariff option parameters for a specific plan</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `resource_usages`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> List of postpaid tariff options.
   
   <warn>

   
   
   Cannot be specified for a tariff plan with prepaid tariff options
   
   

   </warn></p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Array</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Yes — for a plan with postpaid options</p></td>
   </tr>
   </tbody>
   </table>
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   (Optional) If the tariff plan is free, list the postpaid tariff options in the [resource_usage section](../../../reference/ib-apps-reference/ib-plan#plan_parameters).

      Within a single tariff plan, only options of one [billing type](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing) are allowed: a tariff plan with prepaid options or a tariff plan with postpaid options.

   
   </details>

   <details>
   <summary>billing section of the tariff plan</summary>

   
   Specify the tariff plan cost per billing period excluding paid tariff options.

   A non-zero tariff plan cost can be specified only for the prepaid [billing type](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing). To make efficient use of the [allocated bonus funds](#preparatory_steps), specify a test cost for the tariff plan during the service testing period in Marketplace.

   <warn>

   

   The cost of using VK Cloud platform computing resources is not included in the cost of the service tariff plan.

   

   </warn>

   
   
   
   
   
   
   
   
   
   
   
   
   
   
   Section parameters:
   
   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 23.0769%;">
   <col style="width: 38.4615%;">
   <col style="width: 15.3846%;">
   <col style="width: 7.6923%;">
   <col style="width: 15.3847%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Name</th>
   <th class="tableblock halign-left valign-top">Description</th>
   <th class="tableblock halign-left valign-top">Format</th>
   <th class="tableblock halign-left valign-top">Required</th>
   <th class="tableblock halign-left valign-top">Default value
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`cost`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Cost of the tariff plan for the billing period, excluding paid tariff options. Specified in the currency of the country where Marketplace is deployed.
   
   For a free tariff plan — `0`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`float`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`refundable`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Determines whether funds are refunded to the project's bonus account for the remaining days of the billing period if the user changed the tariff plan or deleted the service instance.
   
   The parameter affects the date the payment for the service is charged when the user changes the tariff plan (edits the tariff options or switches to a new one):
   
   - If `true`, the date does not change.
   - If `false`, the date is updated to the date the tariff plan was changed
   </p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`true`
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`billing_cycle_flat`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Duration of the billing period for the billing.
   
   Record format: `<NUMBER_OF_MONTHS> mons <NUMBER_OF_DAYS> days`. For example, `1 mons 15 days`, `30 days`.
   
   <info>

   
   
   The number of days in a `mons` month is calculated based on the calendar value, so the periods `1 mons 0 days` and `0 mons 31 days` are not equal to each other.
   
   

   </info></p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`1 mons 0 days`</p></td>
   </tr>
   </tbody>
   </table>
   
   Example of filling in the `billing` section:
   
   ```yaml
   billing:
     cost: 2000
     refundable: true
     billing_cycle_flat: 1 mons 0 days
   ```
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>parameters_patch section</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   This section selectively overrides tariff option parameters for the tariff plan: individual parameters or entire sections of the tariff option description.
   
   <tabs>
   <tablist>
   <tab>Overriding individual tariff option parameters</tab>
   <tab>Overriding an entire tariff option section</tab>
   </tablist>
   <tabpanel>
   
   
   
   For each parameter being overridden, its name is specified with the path to the root section. The parameter name and the names of its parent sections are separated by dots.
   
   Example of overriding tariff option parameters:
   
   ```yaml
   parameters_patch:
     users:
       schema.const: 5000
     volume_data_size:
       schema.default: 550
       schema.minimum: 550
   ```
   
   In this example, new values are assigned to:
   
   - the `cost` parameter in the `schema` section of the `users` tariff option;
   - the `default` and `minimum` parameters in the `schema` section of the `volume_data_size` tariff option.
   
   The possible parameters, depending on the type of tariff option, are provided in the [Tariff option YAML file](/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/tariff-options) section.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   The tariff option section being overridden is specified in the same format as in the tariff option YAML file.
   
   Example of overriding the `billing` section of a tariff option:
   
   ```yaml
   parameters_patch:
     assemblies_size:
       billing:
         base: 25
         cost: 0
         unit:
           size: 100
   ```
   
   In this example, the entire `billing` section of the `assemblies_size` tariff option is replaced with a new one.
   
   
   
   </tabpanel>
   </tabs>
   
   <warn>

   
   Simultaneously overriding an entire section and an individual parameter from that section is not allowed.
   

   </warn>
   
   The parameter values specified in the `parameters_patch` section take precedence over the values from the tariff option YAML files.
   
   If the tariff plans use options that differ significantly from each other:
   
   - It is recommended to describe each option in a separate YAML file in the `parameters` directory.
   - It is not recommended to describe a single tariff option for all tariff plans and override most of its parameters in different tariff plans.
   
   
   
   
   
   
   
   
   
   
   
   
   

   (Optional) In the [parameters_patch section](../../../reference/ib-apps-reference/ib-plan#plan_options), override the required tariff option parameters for the `<PLAN_NAME>` tariff plan.

   
   </details>

   <details>
   <summary>Example of the plan.yaml file</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   ```yaml
   id: b2b42648-XXXX-b4cddbf010b2
   revision: v. 1.0
   name: basic
   description: Basic
   free: false
   
   billing:
     cost: 2000
     refundable: true
     billing_cycle_flat: 1 mons
   
   parameters_patch:
     users:
       schema.const: 5000
     volume_data_size:
       schema.default: 550
       schema.minimum: 550
   ```
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

1. In the `<PLAN_NAME>` directory, create and fill in a `display.yaml` file describing the tariff plan configuration wizard. The tariff plan configuration wizard will be displayed in Marketplace when connecting the service or updating the tariff plan.

   <details>
   <summary>pages array</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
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
   <th class="tableblock halign-left valign-top">Required
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Name of the configuration wizard page, no more than 32 characters</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`groups`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Groups of tariff options displayed on a specific page of the configuration wizard</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Array</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`groups.name`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Name of the tariff option group, no more than 255 characters</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`groups.parameters`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">List of names of the tariff options included in the group.</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">List, list item — `string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")
   </p></td>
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
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>entities array</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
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
   <th class="tableblock halign-left valign-top">Required
   </th>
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
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")
   </p></td>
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
   
   
   
   
   
   
   
   
   

   <details>
   <summary>VM</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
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
   <th class="tableblock halign-left valign-top">Required
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Number of VMs, specified by the `const` or `param` parameter</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Section</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count.const`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Number of VMs</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count.param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Name of the tariff option (`<OPTION_NAME>`) whose value determines the number of VMs</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`flavor`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">VM type, specified by the `const` or `param` parameter</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Section</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`flavor.const`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">[VM configuration template ID](/ru/tools-for-using-services/cli/openstack-cli#openstack-example)</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`flavor.param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Name of the tariff option (`<OPTION_NAME>`) describing the VM type: `datasource.type` = `flavor`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">VM disks. Each disk is described by the `type` and `size` sections</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Array</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline"), if the `pages` array specifies an option of type `datasource.type` = `volume_type`
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks.type`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Disk type, specified by the `const` or `param` parameter</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Section</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks.type.const`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Disk type.
   
   Possible values:
   
   * `ceph-ssd` — SSD disk.
   * `ceph-hdd` — HDD disk.
   * `high-iops` — High-IOPS SSD disk (SSD with increased performance).</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks.type.param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Name of the tariff option (`<OPTION_NAME>`) describing the disk type: `datasource.type` = `volume_type`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks.size`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Disk size, specified by the `const` or `param` parameter</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Section</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks.size.const`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Disk size</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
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
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Load balancer</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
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
   <th class="tableblock halign-left valign-top">Required
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Number of load balancers, specified by the `const` or `param` parameter</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Section</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count.const`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Number of load balancers</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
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
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Public IP address</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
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
   <th class="tableblock halign-left valign-top">Required
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Number of external IP addresses, specified by the `const` or `param` parameter</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Section</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count.const`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Number of external IP addresses</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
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
   
   
   
   
   
   

   
   </details>

   
   </details>

   <details>
   <summary>when construct</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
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
   
   
   
   
   

   <details>
   <summary>when construct in the pages array</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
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
   
   
   
   

   
   </details>

   <details>
   <summary>when construct in the entities array</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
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
   
   
   

   
   </details>

   
   </details>

## 3. Create Terraform manifests describing the infrastructure configuration for the service {params[anchor=service_infrastructure]}

   1. In the `plans/<PLAN_NAME>` directory, create a `deployment` directory.
   1. In the `deployment` directory, create and fill in:

      - A `deploy.tf` file with a [Terraform manifest](../../../reference/ib-apps-reference/tf-manifest) describing the infrastructure and the process of deploying the `<PLAN_NAME>` tariff plan in Marketplace.

         <info>

         

         Working with multiple manifests is also supported.

         

         </info>

      - (Optional) A [settings.yaml file](../../../reference/ib-apps-reference/tfmanifest_settings) with the manifest execution settings. If the service package does not contain a `settings.yaml` file, default parameter values will be applied to the Terraform manifests.

## 4. (Optional) Verify that existing resources are correctly specified in the Terraform manifests {params[anchor=check_existing_resources]}

To reduce the time for testing the Terraform manifests and to avoid attempts to create resources with an incorrect configuration, before testing the manifests it is recommended to verify that the parameters of already existing VK Cloud resources are correctly specified in them, for example: the VM type, the service image, etc.

1. [Install Terraform and configure the environment](/en/tools-for-using-services/terraform/quick-start), if this has not been done earlier.
1. In the working directory, run the command:

   ```console
   terraform init
   ```

1. In the working directory, create a `main.tf` file.
1. Place in the `main.tf` file the requests to the required [VK CS provider data sources](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs/data-sources).

   Example of a request to the [vkcs_compute_flavor](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs/data-sources) data source:

   ```hcl
   data "vkcs_compute_flavor" "compute" {
   flavor_id = "4e115a9b-XXXX-95cf130d63c7"
   }
   ```

   In this example, it is verified that a VM type with ID `4e115a9b-XXXX-95cf130d63c7` exists in VK Cloud.

1. In the working directory, run the command:

   ```console
   terraform apply
   ```

   When prompted for confirmation, enter `yes`.

1. Wait for the operation to complete. Make sure that no errors occurred when requesting the data sources.

## 5. (Optional) Test the Terraform manifests locally {params[anchor=test_manifest_locally]}

Test the Terraform manifests `plans/<PLAN_NAME>/deployment/deploy.tf` locally for each tariff plan of your application, using the [instruction](../local-tfmanifest-testing).

## 6. (Optional) Test the Terraform manifests with the deployment system {params[anchor=test_manifest_with_deploy_system]}

Before uploading the service package to Marketplace, test each Terraform manifest `plans/<PLAN_NAME>/deployment/deploy.tf` for each plan of your application using the deployment system API:

1. [Activate](/en/tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate) API access, if this has not been done earlier.
1. [Obtain](/en/tools-for-using-services/api/rest-api/case-keystone-token#rest-api-keystone-token-gen) an API access token.
1. [Upload](../../../reference/ib-apps-reference/test-tfmanifest#upload_terraform_manifest) one of the `plans/<PLAN_NAME>/deployment/deploy.tf` manifests to the deployment system.
1. [Check](../../../reference/ib-apps-reference/test-tfmanifest#check_terraform_configuration) the current configuration of the uploaded manifest.
1. [Create](../../../reference/ib-apps-reference/test-tfmanifest#create_service_instance) a service instance.
1. During creation and after creating the instance, [check](../../../reference/ib-apps-reference/test-tfmanifest#check_instance_status) its status. If the status is `failed`, [find](../../../reference/ib-apps-reference/test-tfmanifest#deploysystemtest_log) the error description in the instance logs.
1. [Delete](../../../reference/ib-apps-reference/test-tfmanifest#delete_service_instance) the service instance.
1. [Check](../../../reference/ib-apps-reference/test-tfmanifest#check_instance_status) the status of the deleted service instance. If the status is `failed`, [find](../../../reference/ib-apps-reference/test-tfmanifest#deploysystemtest_log) the error description in the instance logs.

Similarly, test the manifests for the remaining tariff plans of your application.

## 7. (Optional) Review the logs and results of the Marketplace agent {params[anchor=agent_log]}

You can identify errors when deploying a service instance by reviewing the logs and results of the Marketplace agent. They are available if [scripts](../../../reference/ib-apps-reference/tfmanifest_script) executed using the [ivkcs_agent_exec](/en/tools-for-using-services/vendor-account/manage-apps/ivkcs/ivkcs_resources/ivkcs_agent_exec) resource are used when deploying your application.

To view the agent logs and results:

1. [Connect to the VM](/en/computing/iaas/instructions/vm/vm-connect) where the agent is installed using a remote access protocol or via the VNC console in the VK Cloud management console.

   The name of the VM where the agent was installed is specified in the `ivkcs_agent_init` or `ivkcs_user_data` resource in the `plans/<PLAN_NAME>/deployment/deploy.tf` manifest.

1. To view the logs, run the command `journalctl -u sower`.
1. To view the results, go to the `/etc/sower/result` directory.

## 8. Upload the service package to Marketplace {params[anchor=upload_package]}

1. Pack the service package, i.e. the `<SERVICE_NAME>` directory with the service configuration files and Terraform manifests, into a zip archive. The archive size must not exceed 30 MB.
1. Upload the archive to Marketplace in one of the following ways:

   <tabs>
   <tablist>
   <tab>Vendor account</tab>
   <tab>Infra API</tab>
   </tablist>
   <tabpanel>
   
   

   1. [Go](https://msk.cloud.vk.ru/app/) to the VK Cloud management console.
   1. In the **Application store** section, click the **Go to vendor account** button.
   1. On the **Service management** tab, click the **Add service** button.
   1. Select the zip archive on your device for uploading to the system.
   1. Click the **Add** button.

   After that, the added service will appear in the list of services with the `Hidden` status. The uploaded archive file will be sent for validation.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Send a request to the Infra API service with the following parameters:

   - Request method: `POST`.
   - Request path: `https://<VK_CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/product`.

      Here `<VK_CLOUD_HOST>` is the domain name of the VK CLOUD platform `https://cloud.vk.ru`.

   - Request body: zip archive.
   - `x-service-token`: `<SERVICE_KEY>` — the service key received from Marketplace at the [preparation stage](#preparatory_steps).

   Example of a request to upload a service package to Marketplace:

   <tabs>
   <tablist>
   <tab>Linux (bash)</tab>
   <tab>Windows (cmd)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/product \
   -H 'x-service-token: <SERVICE_TOKEN>' \
   -F "upload=@/home/VKservice.zip"
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/product ^
   -H "x-service-token: <SERVICE_TOKEN>" ^
   -F "upload=@/home/VKservice.zip"
   ```

   
   
   </tabpanel>
   </tabs>

   HTTP response codes:

      - `204` — the service package has been uploaded.
      - `400`, `404`, `500` — request execution error.
      - `401` — authorization error.

   The configuration files describing the tariff plans and service options will be passed to the image-based broker, and the Terraform manifests — to the deployment system.

   
   
   </tabpanel>
   </tabs>

   A service package uploaded to Marketplace will first go to a test namespace, and after publication — to a public one.

1. After the service upload is complete, log in to the VK Cloud management console and make sure the service is displayed in Marketplace. The uploaded service will be available only to users of the Marketplace test namespaces specified in the [service key](#preparatory_steps).

   If the service is not displayed in Marketplace after uploading, log out of the management console and log in again.

## 9. Test the uploaded service before publication {params[anchor=upload_test]}

<info>


To test the service, use the bonuses received from Marketplace at the [preparation stage](#preparatory_steps).

</info>

To check how the service will function in the Marketplace test namespace:

1. [Go to](https://msk.cloud.vk.ru/app/services/marketplace) the **App Store** section of the VK Cloud management console.
1. Click the **All solutions** button.
1. Click on your service card and go to the **Tariff plans** tab.
1. Make sure that the configuration wizard of each tariff plan is displayed correctly.
1. Connect the service. Make sure that the service instance deployment is completed successfully.

   If during service instance deployment the resource described in the manifest failed to be created, the deployment system will restart the service deployment process. Repeated attempts may take up to 1.5 hours and can be disabled in the [settings.yaml file](../../../reference/ib-apps-reference/tfmanifest_settings).

   <warn>

   

   Each new attempt to deploy the service deletes all existing resources and creates them anew.

   

   </warn>

1. If an error occurred when connecting the service, view the logs using the [instructions](../service-logs).
1. Update the service instance:

   1. Change the values of the tariff options of the current tariff plan.
   1. Switch to a new tariff plan.

   Changing the parameters of resources described in the manifest will start the service instance reinstallation process.

   <warn>

   

   When updating the service instance configuration, the deployment system updates only the changed resources.

   

   </warn>

   If the deployment system fails to update the resources, it will retry. The process of updating the service instance configuration, taking retries into account, may take up to 1.5 hours. Retries can be disabled in the [settings.yaml file](../../../reference/ib-apps-reference/tfmanifest_settings).

1. Test the main user scenarios of the service.
1. [Delete](/en/applications-and-services/marketplace/instructions/pr-instance-manage#marketplace-pr-instance-manage-delete) the service instance.
1. (Optional) [Update](/en/tools-for-using-services/vendor-account/instructions/manage-ib-apps/update-ib-app) the service configuration.

   1. Change the service configuration if testing revealed such a need.
   1. If test values for the service cost were set in the service configuration for the time of testing and debugging, edit them.

   <warn>

   

   If you updated the service package, make sure that the service revision ([revision parameter](../../../reference/ib-apps-reference/ib-apps-param)) is also updated.

   

   </warn>

## 10. Publish the service image {params[anchor=publish_service_image]}

1. Send an email to [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com).

   Specify the service image ID in the email.

   The specified image will be published and available to all users of the cloud platform. A reply email will contain the ID of the public service image.

1. In the [Terraform manifests](../../../reference/ib-apps-reference/tf-manifest) `plans/<PLAN_NAME>/deployment/deploy.tf`, replace the service image ID with the public service image ID.
1. In the [service.yaml file](../../../reference/ib-apps-reference/ib-apps-param), specify a new service revision.
1. [Upload](#upload_package) the service package with the public service image ID to Marketplace via the vendor dashboard or using a request to the Infra API service.

## 11. Publish the service in Marketplace {params[anchor=publish_service]}

Send an email to [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com). Specify the service ID and its revision in the email.

The service package will be moderated. After that, the service will be published on Marketplace.

The service revision being published will be moved from the Marketplace test namespace to the open one specified in the [service key](#preparatory_steps). The service will become available to all users who have access to this open namespace.

<warn>



In open namespaces, only the last published service revision is available.

</warn>