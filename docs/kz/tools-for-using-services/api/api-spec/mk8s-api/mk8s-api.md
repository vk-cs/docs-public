# Managed Containers (екінші буын) {params[number=1;position=prefix;anchor=api-spec-mk8s]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

**Managed Containers** қызметінің API көмегімен [екінші буын](../../../../kubernetes/mk8s#mk8s-k8s) Kubernetes кластерлерін басқара аласыз: кластерлерді жасау және жою, олардың параметрлерін өзгерту, түйіндер топтарын, аддондар мен қолданбаларды басқару.

<details>
<summary>Эндпоинтті алу, авторизация және аутентификация</summary>


1. VK Cloud жеке кабинетіне [өтіңіз](https://msk.cloud.vk.ru/app).
1. Әзірге жасалмаса, API арқылы қолжетімділікті [қосыңыз](../../rest-api/enable-api#rest-api-enable-activate).
1. `X-Auth-Token` қолжетімділік токенін [алыңыз](../../rest-api/case-keystone-token#rest-api-keystone-token). Сұрауларды жіберген кезде токенді заголовкта пайдаланыңыз.
1. Сұрау жолында `https://msk.cloud.vk.ru/infra/container/managed-kubernetes/v1/clusters` эндпоинтін қолданыңыз және өз жобаңыздың [Project ID](../../rest-api/endpoints#rest-api-endpoints-get-project-id) мәнін көрсетіңіз.

Сұрау мысалы:

```console
curl -X GET "https://msk.cloud.vk.ru/infra/container/managed-kubernetes/v1/clusters?project_id=<PROJECT_ID>" \
-H "X-Auth-Token: abcdef1234567890"
```
</details>

<info>


JSON форматындағы бастапқы спецификацияны [сілтеме](assets/mk8s-swagger.json "download") арқылы жүктеп алуға болады.

</info>

![{swagger}](assets/mk8s-swagger.json)
