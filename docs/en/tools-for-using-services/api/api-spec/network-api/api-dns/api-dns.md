# Managing public DNS zones {params[number=1;position=prefix;anchor=api-spec-dns]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The REST API of [public DNS](../../../../../networks/dns/instructions/publicdns#dns-publicdns) supports resource management:

- viewing lists of DNS zones and their records;
- creating DNS zones and their records;
- viewing parameters of DNS zones and their records;
- modifying DNS zones and their records;
- deleting DNS zones and their records.

<details>
<summary>Getting the endpoint, authorization, and authentication</summary>


1. [Go to](https://msk.cloud.vk.ru/app) your VK Cloud management console.
1. [Enable](../../../../../access/iam/instructions/manage-2fa#iam-manage-2fa-on) two-factor authentication if it has not been done yet.
1. [Enable](../../../rest-api/enable-api#rest-api-enable-activate) API access if it has not been done yet.
1. Click the username in the page header and select **Project settings**.
1. Go to the **API Endpoints** tab.
1. In the **OpenStack service** block, find the **Publicdns** endpoint.
1. [Obtain](../../../rest-api/case-keystone-token#rest-api-keystone-token-gen) the `X-Auth-Token` access token. Use the token in the header when sending requests.

Request example:

```curl
curl --location "https://mcs.mail.ru/public-dns/v2/dns/" \
--header "X-Auth-Token: gAAAAABlLjgzyxXXXX" \
--header "Content-Type: application/json"
```
</details>

<info>


You can download the source JSON specification via the [link](assets/public-dns-api.json "download").

</info>

![{swagger}](assets/public-dns-api.json)