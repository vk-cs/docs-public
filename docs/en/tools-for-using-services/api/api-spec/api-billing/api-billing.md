Use the **Billing** service API to learn the [balance](/en/intro/billing/concepts/balance) of your VK Cloud project.

<details>
<summary>Getting the endpoint, authorization, and authentication</summary>


1. [Go to](https://msk.cloud.vk.com/app) your VK Cloud management console.
1. [Enable](../../rest-api/enable-api#rest-api-enable-activate) API access if it has not been done yet.
1. [Obtain](../../rest-api/case-keystone-token#rest-api-keystone-token-gen) the `X-Auth-Token` access token. Use the token in the header when sending requests.
1. In the query string, use the endpoint `https://msk.cloud.vk.com/billing/public/v1/projects/<PID>/balances/amount`, where `<PID>` is your [project ID](/en/tools-for-using-services/vk-cloud-account/instructions/project-settings/manage).

Request example:

```console
curl -X GET "https://msk.cloud.vk.com/billing/public/v1/projects/mcs1234567890/balances/amount" \
-H "X-Auth-Token: abcdef1234567890"
```
</details>

<info>


You can download the source JSON specification via the [link](assets/api-billing.json "download").

</info>

![{swagger}](assets/api-billing.json)
