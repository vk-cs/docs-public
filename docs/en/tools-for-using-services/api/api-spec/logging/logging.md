# Cloud Logging {params[number=1;position=prefix;anchor=api-spec-logging]}



<info>


This article was translated with the help of artificial intelligence.

</info>

<details>
<summary>Getting the endpoint, authorization, and authentication</summary>


1. Make sure the Cloud Logging service is enabled for the project; if necessary, enable it via [technical support](/en/contacts).
1. [Go to](https://msk.cloud.vk.ru/app) your VK Cloud management console.
1. [Enable](../../../../access/iam/instructions/manage-2fa#iam-manage-2fa-on) two-factor authentication if it has not been done yet.
1. [Enable](../../rest-api/enable-api#rest-api-enable-activate) API access if it has not been done yet.
1. Click the username in the page header and select **Project settings**.
1. Go to the **API Endpoints** tab.
1. Find the endpoint for the Cloud Logging service. If it is not in the list, use `https://mcs.mail.ru/cloudlogs`.
1. Find out the `service_id` — it can be a basic one or one created via [technical support](/en/contacts). Basic values:

   - `default` — the default value.
   - `databases` — logging of Cloud Databases service resources.
   - `containers` — logging of Managed Containers service resources.
   - `vdi` — logging of Cloud Desktop service resources.

1. [Obtain](../../rest-api/case-keystone-token#rest-api-keystone-token-gen) the `X-Auth-Token` access token.
</details>

<info>


You can download the source JSON specification via the [link](assets/loggingapi-swagger.json "download").

</info>

![{swagger}](assets/loggingapi-swagger.json)