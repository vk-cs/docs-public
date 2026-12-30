# Certificate Manager {params[number=1;position=prefix;anchor=api-spec-cm]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The API of the [Certificate Manager](../../../../security/certificate-manager#security-certificate-manager) allows you to manage certificates: import them with a chain and a private key, view, export, and delete them.

<details>
<summary>Getting the endpoint, authorization, and authentication</summary>


1. [Go to](https://msk.cloud.vk.ru/app) your VK Cloud management console.
1. [Enable](../../rest-api/enable-api#rest-api-enable-activate) API access if it has not been done yet.
1. Click the username in the page header and select **Project settings**.
1. Go to the **API Endpoints** tab.
1. Find the endpoint for the Certificate Manager. If it is not in the list, use `https://msk.cloud.vk.ru/kms/user/v1/`.
1. [Obtain](../../rest-api/case-keystone-token#rest-api-keystone-token-gen) the `X-Auth-Token` access token.
</details>

<info>


You can download the source JSON specification via the [link](assets/certificate-manager-api.json "download").

</info>

![{swagger}](assets/certificate-manager-api.json)
