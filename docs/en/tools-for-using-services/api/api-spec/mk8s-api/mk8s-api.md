# Managed Containers (second generation) {params[number=1;position=prefix;anchor=api-spec-mk8s]}

Use the **Managed Containers** service API to manage [second-generation](/en/kubernetes/mk8s) Kubernetes clusters: create and delete clusters, change their parameters, and manage node groups, add-ons, and applications.

<details>
<summary>Getting the endpoint, authorization, and authentication</summary>


1. [Go to](https://msk.cloud.vk.ru/app) your VK Cloud management console.
1. [Enable](../../rest-api/enable-api#rest-api-enable-activate) API access if it has not been done yet.
1. [Obtain](../../rest-api/case-keystone-token#rest-api-keystone-token-gen) the `X-Auth-Token` access token. Use the token in the header when sending requests.
1. In the query string, use the endpoint `https://msk.cloud.vk.ru/infra/container/managed-kubernetes/v1/clusters`, and specify the [Project ID](/en/tools-for-using-services/api/rest-api/endpoints#getting_project_id) of your project.

Request example:

```console
curl -X GET "https://msk.cloud.vk.ru/infra/container/managed-kubernetes/v1/clusters?project_id=<PROJECT_ID>" \
-H "X-Auth-Token: abcdef1234567890"
```
</details>

<info>


You can download the source JSON specification via the [link](assets/mk8s-swagger.json "download").

</info>

![{swagger}](assets/mk8s-swagger.json)
