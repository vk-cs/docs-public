# Managed Containers (first generation) {params[number=1;position=prefix;anchor=api-spec-magnum]}

Use the **Managed Containers** service API to manage [first-generation](/en/kubernetes/k8s) Kubernetes clusters: create and delete clusters, change their parameters, and manage cluster templates and node groups.

<details>
<summary>Getting the endpoint, authorization, and authentication</summary>


1. [Go to](https://msk.cloud.vk.ru/app) your VK Cloud management console.
1. [Enable](../../rest-api/enable-api#rest-api-enable-activate) API access if it has not been done yet.
1. [Obtain](../../rest-api/case-keystone-token#rest-api-keystone-token-gen) the `X-Auth-Token` access token. Use the token in the header when sending requests.
1. In the query string, use the endpoint `https://msk.cloud.vk.ru/infra/kubernetes/v1/clusters`.

Request example:

```console
curl -X GET "https://msk.cloud.vk.ru/infra/kubernetes/v1/clusters" \
-H "X-Auth-Token: abcdef1234567890"
```
</details>

<info>


You can download the source JSON specification via the [link](assets/magnumapi-swagger.json "download").

</info>

![{swagger}](assets/magnumapi-swagger.json)
