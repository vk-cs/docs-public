# Cloud Databases {params[number=1;position=prefix;anchor=api-spec-dbaas]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The API of the [Cloud Databases](../../../../dbs/dbaas#dbaas-dbaas) service supports working with cloud databases:

- getting information about the capabilities of instances, clusters, and data stores;
- managing databases, data stores, instances, and clusters;
- managing configurations;
- managing backups;
- managing users;
- viewing the billing log.

<details>
<summary>Getting the endpoint, authorization, and authentication</summary>


1. [Go to](https://msk.cloud.vk.ru/app) your VK Cloud management console.
1. [Enable](../../../../access/iam/instructions/manage-2fa#iam-manage-2fa-on) two-factor authentication if it has not been done yet.
1. [Enable](../../rest-api/enable-api#rest-api-enable-activate) API access if it has not been done yet.
1. Click the username in the page header and select **Project settings**.
1. Go to the **API Endpoints** tab.
1. In the **OpenStack service** block, find the **Trove** endpoint.
1. [Obtain](../../rest-api/case-keystone-token#rest-api-keystone-token-gen) the `X-Auth-Token` access token.
</details>

<info>


You can download the source JSON specification via the [link](assets/dbaasapi-swagger.json "download").

</info>

![{swagger}](assets/dbaasapi-swagger.json)