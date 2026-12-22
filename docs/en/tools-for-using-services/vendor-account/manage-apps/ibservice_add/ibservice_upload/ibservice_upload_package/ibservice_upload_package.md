# Uploading a service package to the store {params[number=1;position=prefix;anchor=ibservice_upload_package]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Upload scheme {params[number=1.1;position=prefix;anchor=upload_scheme]}

The service package is uploaded to the store using the deployment system via the Infra API service. The upload scheme is shown in [figure 1](#pic_ib_upload).

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_ib_upload" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/IB_upload.png" alt="pic1" class="pp-img--align-left pp-img-noBorder" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Figure 1 — Service package upload scheme</div>
</div>

The description of the main scheme elements is provided in [table 1](#tab_scheme_elements).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_scheme_elements" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 1 — Description of the main scheme elements</div>
<div class="pp-caption-block__content">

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
<td class="tableblock halign-left valign-top"><p class="tableblock">
Infra API</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Serves as the integration point between the store and the cloud platform for deploying image-based applications. Infra API verifies the data of the user uploading a service package or deploying a service instance. After successful verification, Infra API gets access to inter-service communication to create the resources described in the Terraform manifest. Infra API interacts with the deployment system and the configuration management service</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Deployment system</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Provides deployment of an image-based application on VMs in the cloud platform. Manages the service infrastructure and software</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Image-based broker</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Manages the life cycle of a service instance and includes tenants. Tenants combine image-based applications of a single vendor (`vendor`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Configuration management service (Configuration system)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
A server that stores:

* The configuration described in Terraform manifests.
* The results of script execution.
* The current configuration of the service instance.

Provides access to the current version of the agent installed on a VM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Marketplace agent (Agent)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Software installed on a VM during service deployment (for more information, see the section [Marketplace agent](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/vendor-preconditions/ib_image_agent))</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Service package (VK Cloud product package)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
A structured set of YAML files and Terraform manifests</p></td>
</tr>
</tbody>
</table>

</div>
</div>

The test (`NameSpace_test`) and public (`NameSpace_public`) namespaces of the store for each service are specified in the service key.

## Procedure for uploading a service package to the store {params[number=1.2;position=prefix;anchor=upload_actions]}

1. Perform the steps described in [Preparatory operations](../ibservice_upload_prepare#ibservice_upload_prepare).
1. Test the Terraform manifests locally (for more information, see the section [Local testing of the Terraform manifest](../ibservice_upload_localtest#ibservice_upload_localtest)).
1. Test the Terraform manifests with the deployment system (for more information, see the section [Testing manifests with the deployment system](../ibservice_upload_deploysystemtest#ibservice_upload_deploysystemtest)).
1. Make sure the service package files are filled in and their structure matches the version of the JSON file generator in use (for more information, see the section [Service package structure](../../ib_structure#ib_structure)).
1. Make sure the combination of ID and revision of each tariff plan is unique within the service package.
1. Pack the service package (the `<SERVICE_NAME>` directory with the service configuration files and Terraform manifests) into a zip archive. The archive size must not exceed 30 MB.
1. Upload the archive to the store in one of the following ways:

   <tabs>
   <tablist>
   <tab>Vendor dashboard</tab>
   <tab>Infra API</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud personal dashboard.
   1. In the **Application store** section, click the **Go to vendor dashboard** button.
   1. On the **Service management** tab, click the **Add service** button.
   1. Select the zip archive on your device to upload it to the system.
   1. Click the **Add** button.

   After that, the added service appears in the list of services with the `Hidden` status. The uploaded archive file is sent for validation.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   Send a request to the Infra API service with the following parameters:

   * Request method: `POST`.
   * Request path: `https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/product`

      Here `<CLOUD_HOST>` is the domain name of the cloud platform `https://cloud.vk.ru`.
   
   * Request body: zip archive.
   * `x-service-token`: `<SERVICE_TOKEN>` — the service key.

      <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
      <div class="pp-caption pp-caption--left pp-caption--above">Example of a request to upload a service package to the store</div>
      <div class="pp-caption-block__content">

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
      
      </div>
      </div>

      HTTP response codes:

       * 204 — the service package has been uploaded.
       * 400, 404, 500 — request execution error.
       * 401 — authorization error.

      The configuration files describing the service tariff plans and options are passed to the image-based broker, and the Terraform manifests are passed to the deployment system.

   
   
   </tabpanel>
   </tabs>

   A service package uploaded to the store first goes to the test namespace and, after publication, to the public one.

1. After the service upload is complete, log in to the cloud platform dashboard and make sure the service is displayed in the store. The uploaded service will be available only to users of the store test namespaces specified in the service key.

   <info>

   

   If the service is not displayed in the store after upload, log out of the dashboard and log in again.

   

   </info>

## Testing the uploaded service before publication {params[number=1.3;position=prefix;anchor=upload_test]}

To check how the service will operate in the cloud platform, after uploading the service package, test the service in the test namespace of the store:

<info>



Bonuses are granted for service testing. To receive bonuses, send an email to [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com). The bonus funds will be credited to the bonus account of the cloud platform project.

</info>

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud personal dashboard.
1. Make sure the configuration wizard of each tariff plan is displayed correctly.
1. Connect the service. Make sure the service instance has been deployed successfully.

   If a resource described in the manifest fails to be created during service instance deployment, the deployment system will restart the service deployment process. Retry attempts may take up to 1.5 hours and can be disabled in the `settings.yaml` file (for more information, see the section [Файл settings.yaml](../../tf_manifest/tf_manifest_settings#tf_manifest_settings)).

   <warn>

   

   On each new attempt to deploy the service, all existing resources are deleted and created anew.

   

   </warn>

   <info>

   

   If an error occurs when connecting the service, check the logs (for more information, see the section [Viewing the logs of a service instance](#ibservice_upload_package_log)).

   

   </info>
1. Update the service instance:

   1. Change the values of the tariff options of the current tariff plan.
   1. Switch to a new tariff plan.

      Changing the parameters of resources described in the manifest triggers the service instance reinstallation process, during which only the changed resources are updated. If the deployment system fails to update the resources, it will retry updating them. The process of updating the service instance configuration, including retries, may take up to 1.5 hours. Retry attempts can be disabled in the `settings.yaml` file (for more information, see the section [Файл settings.yaml](../../tf_manifest/tf_manifest_settings#tf_manifest_settings)).

   <warn>

   

   When updating the service instance configuration, the deployment system updates only the changed resources.

   

   </warn>
1. Check the main user scenarios of the service.
1. Delete the service instance.
1. If necessary, make changes to the service configuration (for more information, see the section [Updating an image-based application](../../../../instructions/manage-ib-apps/update-ib-app#ibservice_update)).

   <warn>

   

   If test values were set for the service cost in the service configuration for the duration of testing and debugging, edit them.

   

   </warn>
1. If changes were made to the service package during testing, make sure the service revision has been updated.

## Viewing the logs of a service instance {params[number=1.4;position=prefix;anchor=ibservice_upload_package_log]}

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud personal dashboard.
1. Go to the **Application store** section.
1. Open the console and obtain the store authorization JWT token:

   <tabs>
   <tablist>
   <tab>Linux (bash)</tab>
   <tab>Windows (cmd)</tab>
   </tablist>
   <tabpanel>
   
   
      
   ```console
   curl -X POST https://cloud.vk.ru/marketplace/api/um/v1/tokens/sid \
   --cookie 'sid=<SID>'
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   ```console
   curl -X POST https://cloud.vk.ru/marketplace/api/um/v1/tokens/sid ^
   --cookie "sid=<SID>"
   ```

   
   
   </tabpanel>
   </tabs>

   Here `<SID>` is the value of the `sid` cookie file in the web browser.

   The command response will display the JWT token.
1. Get the log of the service instance:

   <tabs>
   <tablist>
   <tab>Linux (bash)</tab>
   <tab>Windows (cmd)</tab>
   </tablist>
   <tabpanel>
   
   
      
   ```console
   curl -v https://cloud.vk.ru/marketplace/api/notifications/api/v1/instance?uuid=<UUID> \
   -H 'Authorization: Bearer <JWT_TOKEN>'
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   ```console
   curl -v https://cloud.vk.ru/marketplace/api/notifications/api/v1/instance?uuid=<UUID> ^
   -H "Authorization: Bearer <JWT_TOKEN>"
   ```

   
   
   </tabpanel>
   </tabs>

   Here:

   * `<UUID>` — the identifier of the service instance. The value is displayed in the cloud platform dashboard on the service instance page — the **ID** parameter.
   * `<JWT_TOKEN>` — the authorization JWT token obtained in the previous step.