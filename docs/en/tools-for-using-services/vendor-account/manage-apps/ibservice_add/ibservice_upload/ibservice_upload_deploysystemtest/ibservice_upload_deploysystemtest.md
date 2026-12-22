# Testing manifests with the deployment system {params[number=1;position=prefix;anchor=ibservice_upload_deploysystemtest]}



<info>


This article was translated with the help of artificial intelligence.

</info>

After locally testing the Terraform manifests and before uploading the service package to the store, it is recommended to test the `plans/<PLAN_NAME>/deployment/deploy.tf` manifests with the deployment system. This will make sure that all described resources can be created by the deployment system.

<warn>



Before testing with the deployment system, make sure that the OpenStack PID is added to the list of providers (for more details, see the section [Preparatory operations](../ibservice_upload_prepare#ibservice_upload_prepare)).

</warn>

The testing process will require:

* A key for API access. The key is displayed in the cloud platform management console on the project settings page (the tab with information about API access).
* The domain name of the cloud platform — `https://cloud.vk.ru`.

To test a Terraform manifest with the deployment system:

1. In the cloud platform management console, enable two-factor authentication (2FA) and API access (for more details, see the section [Managing 2FA](/en/access/iam/instructions/manage-2fa)).
1. Perform the API requests:

   1. Upload the manifest to the deployment system.
   1. Check the current configuration of the uploaded manifest.
   1. Create a service instance.
   1. Delete the service instance.

   The API request parameters are described in the following sections.

<info>



During creation, after creation, and after deletion of the service instance, check its state. If the service instance status is `failed`, view the error log (for more details, see the section [Viewing service instance logs](#deploysystemtest_log)).

</info>

## Uploading a Terraform manifest to the deployment system {params[number=1.1;position=prefix;anchor=upload_terraform_manifest]}

To upload the `plans/<PLAN_NAME>/deployment/deploy.tf` manifest to the deployment system, make a request with the parameters given in [table 1](#tab_request_params).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_request_params" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 1 — Manifest upload request parameters</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Value</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request method</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`POST`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request path</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/hoe/config/<MANIFEST_NAME>`

Here:

* `<CLOUD_HOST>` — the domain name of the cloud platform.
* `<MANIFEST_NAME>` — the manifest name</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request body (`--data-binary`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The contents of the `plans/<PLAN_NAME>/deployment/deploy.tf` manifest.

If additional provider resources are required for testing, add them to the request body</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<AUTH_TOKEN>` — the key for API access</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of a manifest upload request</div>
<div class="pp-caption-block__content">


<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 \
-H 'x-auth-token: <AUTH_TOKEN>' \
--data-binary "@deploy.tf"
```

</tabpanel>
<tabpanel>



```console
curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 ^
-H "x-auth-token: <AUTH_TOKEN>" ^
--data-binary "@deploy.tf"
```

</tabpanel>
</tabs>


</div>
</div>

HTTP response codes are given in [table 2](#tab_http_codes).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_codes" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 2 — HTTP response codes</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Code</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">201</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The manifest has been uploaded or updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">400, 500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request execution error</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Authorization error</p></td>
</tr>
</tbody>
</table>

</div>
</div>

When sending a request with a manifest name that already exists in the deployment system, the configuration of that manifest will be updated.

Manifests are uploaded within a single user account.

All previously uploaded manifest configurations are stored in the deployment system to ensure correct Terraform operation. The service instance is deployed with the current manifest configuration, which can be viewed using the GET request `/hoe/config/<MANIFEST_NAME>` (for more details, see the section [Checking the current Terraform manifest configuration](#check_terraform_configuration)).

## Checking the current Terraform manifest configuration {params[number=1.2;position=prefix;anchor=check_terraform_configuration]}

To check the current Terraform manifest configuration stored in the deployment system, make a request with the parameters given in [table 3](#tab_check_terraform_configuration).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_check_terraform_configuration" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 3 — Request parameters for checking the current manifest configuration</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Value</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request method</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`GET`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request path</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/hoe/config/<MANIFEST_NAME>`

Here:

* `<CLOUD_HOST>` — the domain name of the cloud platform.
* `<MANIFEST_NAME>` — the manifest name</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<AUTH_TOKEN>` — the key for API access</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of a request to check the current manifest configuration</div>
<div class="pp-caption-block__content">


<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 \
-H 'x-auth-token: <AUTH_TOKEN>'
```

</tabpanel>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 ^
-H "x-auth-token: <AUTH_TOKEN>"
```

</tabpanel>
</tabs>


</div>
</div>

HTTP response codes are given in [table 4](#tab_http_codes_after_check).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_codes_after_check" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 4 — HTTP response codes</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Code</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The request has been completed.

The response contains the current configuration of the specified Terraform manifest</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Authorization error</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Manifest not found</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request execution error</p></td>
</tr>
</tbody>
</table>

</div>
</div>

## Creating a service instance {params[number=1.3;position=prefix;anchor=create_service_instance]}

To create a service instance, make a request with the parameters given in [table 5](#tab_create_service_instance). The resources of the current Terraform manifest configuration will be created.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_create_service_instance" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 5 — Service instance creation request parameters</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Value</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request method</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`POST`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request path</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/hoe/object`

Here `<CLOUD_HOST>` is the domain name of the cloud platform</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`Content-Type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`application/json`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request body (`--data`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Specify the following parameters:

* `uuid` — the service instance identifier generated using the UUID4 generator.
* `config` — the manifest name.
* `vars` — external input variables of the manifest. Setting values for these variables in the request body imitates user actions in the tariff plan configuration wizard.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<AUTH_TOKEN>` — the key for API access</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of a service instance creation request</div>
<div class="pp-caption-block__content">


<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object \
-H "Content-Type: application/json" \
-H 'x-auth-token: <AUTH_TOKEN>' \
--data '{
  "uuid": "675f6f08-XXXX-f02311f795d7",
  "config": "test_1.0",
  "vars": {
    "sub_network": "a793470c-XXXX-67af6c178c8e",
    "image_uuid": "163ff752-XXXX-b0001e3e65d3",
    "volume_type": "ceph-ssd",
    "flavor_uuid": "6e61564f-XXXX-08df5fd84514"
  }
  }'
```

</tabpanel>
<tabpanel>



```console
curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object ^
-H "Content-Type: application/json" ^
-H "x-auth-token: <AUTH_TOKEN>" ^
--data "{\"uuid\": \"675f6f08-XXXX-f02311f795d7\", \"config\": \"test_1.0\", \"vars\": {\"sub_network\": \"a793470c-XXXX-67af6c178c8e\", \"image_uuid\": \"163ff752-XXXX-b0001e3e65d3\", \"volume_type\": \"ceph-ssd\", \"flavor_uuid\": \"6e61564f-XXXX-08df5fd84514\"}}"
```

</tabpanel>
</tabs>

Here:

* `sub_network` — the subnet ID.
* `image_uuid` — the service image ID.
* `volume_type` — the disk type.
* `flavor_uuid` — the VM flavor ID.


</div>
</div>

HTTP response codes are given in [table 6](#tab_http_codes_after_create).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_codes_after_create" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 6 — HTTP response codes</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Code</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">201</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The service instance has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">400, 500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request execution error</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Authorization error</p></td>
</tr>
</tbody>
</table>

</div>
</div>

## Deleting a service instance {params[number=1.4;position=prefix;anchor=delete_service_instance]}

To delete the service instance created as a result of executing the Terraform manifest, make a request with the parameters given in [table 7](#tab_delete_service_instance).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_delete_service_instance" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 7 — Service instance deletion request parameters</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Value</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request method</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request path</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/hoe/object/<OBJECT_UUID>`

Here:

* `<CLOUD_HOST>` — the domain name of the cloud platform.
* `<OBJECT_UUID>` — the service instance deployment identifier. The value corresponds to the `uuid` parameter in the service instance deployment request</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<AUTH_TOKEN>` — the key for API access</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of a service instance deletion request</div>
<div class="pp-caption-block__content">


<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl -v -X DELETE https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 \
-H 'x-auth-token: <AUTH_TOKEN>'
```

</tabpanel>
<tabpanel>



```console
curl -v -X DELETE https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 ^
-H "x-auth-token: <AUTH_TOKEN>"
```

</tabpanel>
</tabs>


</div>
</div>

HTTP response codes are given in [table 8](#tab_http_codes_after_delete).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_codes_after_delete" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 8 — HTTP response codes</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Code</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">201</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The service instance has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">400, 500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request execution error</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Authorization error</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Manifest not found</p></td>
</tr>
</tbody>
</table>

</div>
</div>

## Checking the service instance state {params[number=1.5;position=prefix;anchor=check_instance_status]}

To check the service instance state, make a request with the parameters given in [table 9](#tab_check_instance_status).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_check_instance_status" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 9 — Service instance state check request parameters</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Value</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request method</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`GET`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request path</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/hoe/object/<OBJECT_UUID>`

Here:

* `<CLOUD_HOST>` — the domain name of the cloud platform.
* `<OBJECT_UUID>` — the service instance deployment identifier. The value corresponds to the `uuid` parameter in the service instance deployment request</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<AUTH_TOKEN>` — the key for API access</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of a service instance state check request</div>
<div class="pp-caption-block__content">


<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 \
-H 'x-auth-token: <AUTH_TOKEN>'
```

</tabpanel>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 ^
-H "x-auth-token: <AUTH_TOKEN>"
```

</tabpanel>
</tabs>


</div>
</div>

HTTP response codes are given in [table 10](#tab_http_codes_status).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_codes_status" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 10 — HTTP response codes</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Code</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The request has been completed.

The response contains the service instance status (`status`). Possible statuses:

* `applying` — the manifest is being executed, resources are in the process of being created.
* `running` — the manifest has been executed, the service instance has been created.
* `failed` — the manifest has completed with an error, the service instance has not been created.
* `deleted` — the service instance has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Authorization error</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Service instance identifier not found</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request execution error</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of a response to a request made after service instance deletion</div>
<div class="pp-caption-block__content">

```yaml
{
    "uuid": "675f6f08-XXXX-f02311f795d7",
    "target_status": "deleted",
    "vars": {},
    "out": "{}",
    "status": "deleted",
    "conf_name": "user@vk.team",
    "conf_hash": "75587baeXXXX",
    "pid": "b66dde3dXXXX",
    "create_at": "2023-04-26T13:57:54.849565Z",
    "update_at": "2023-04-26T14:02:42.667399Z",
    "full_deployed": false,
    "attempts": 0,
    "max_attempts": 15
}
```

</div>
</div>

Here:

* `uuid` — the service instance deployment identifier.
* `target_status` — the target status of the service instance (`deleted` or `running`).
* `vars` — the input variables of the manifest.
* `out` — the output parameters of the manifest.
* `status` — the current status of the service instance.
* `conf_name` — the name of the user who deployed the service.
* `conf_hash` — the configuration hash of the service instance.
* `pid` — the identifier of the project of the user who deployed the service (OpenStack PID).
* `create_at` — the date and time when the service instance was created.
* `update_at` — the date and time of the last service instance update by the deployment system.
* `full_deployed` — whether the service instance has been successfully deployed (for the `deleted` status the value is `false`).
* `attempts` — the number of retries performed when deploying the service instance.
* `max_attempts` — the maximum number of retries.

## Viewing service instance logs {params[number=1.6;position=prefix;anchor=deploysystemtest_log]}

To view the service instance log, make a request with the parameters given in [table 11](#tab_log_request).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_log_request" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 11 — Service instance log output request parameters</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Value</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request method</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`GET`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request path</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/logs/instance/<OBJECT_UUID>`

Here:

* `<CLOUD_HOST>` — the domain name of the cloud platform.
* `<OBJECT_UUID>` — the service instance deployment identifier. The value corresponds to the `uuid` parameter in the service instance deployment request</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<AUTH_TOKEN>` — the key for API access</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of a service instance log output request</div>
<div class="pp-caption-block__content">


<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/logs/instance/675f6f08-XXXX-f02311f795d7 \
-H 'x-auth-token: <AUTH_TOKEN>'
```

</tabpanel>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/logs/instance/675f6f08-XXXX-f02311f795d7 ^
-H "x-auth-token: <AUTH_TOKEN>"
```

</tabpanel>
</tabs>


</div>
</div>

HTTP response codes are given in [table 12](#tab_http_codes_log).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_codes_log" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 12 — HTTP response codes</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Code</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
The request has been completed.

The response to the request contains the service instance logs in the `message` parameter</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Authorization error</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Service instance identifier not found</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request execution error</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of a response to the request</div>
<div class="pp-caption-block__content">

```yaml
[
  {
    "message": " Apply complete! Resources: 1 added, 0 changed, 0 destroyed. ",
    "src": "terraform",
    "level": "debug",
    "created_at": "2024-05-30T08:32:24Z",
    "uuid": "675f6f08-XXXX-f02311f795d7",
    "broker_id": ""
  }
]
```

</div>
</div>

## Viewing agent logs and results {params[number=1.7;position=prefix;anchor=agent_log]}

To view the agent logs and results:

1. Connect to the VM where the agent is installed via a remote access protocol (for more details, see the section [Connecting to a VM](/en/computing/iaas/instructions/vm/vm-connect)) or using the VNC console in the cloud platform management console.

   <info>

   

   The name of the VM where the agent was installed is specified in the `ivkcs_agent_init` or `ivkcs_user_data` resource in the `plans/<PLAN_NAME>/deployment/deploy.tf` manifest.

   

   </info>
1. To view the logs, run the `journalctl -u sower` command.
1. To view the results, go to the `/etc/sower/result` directory.