# Managed Containers (бірінші буын) {params[number=1;position=prefix;anchor=api-spec-magnum]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

**Managed Containers** қызметінің API көмегімен [бірінші буын](../../../../kubernetes/k8s#k8s-k8s) Kubernetes кластерлерін басқара аласыз: кластерлерді жасау және жою, олардың параметрлерін өзгерту, кластер шаблондары мен түйіндер топтарын басқару.

<details>
<summary>Эндпоинтті алу, авторизация және аутентификация</summary>


1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).
1. Әзірге жасалмаса, API арқылы қолжетімділікті [қосыңыз](../../rest-api/enable-api#rest-api-enable-activate).
1. `X-Auth-Token` қолжетімділік токенін [алыңыз](../../rest-api/case-keystone-token#rest-api-keystone-token). Сұрауларды жіберген кезде токенді заголовкта пайдаланыңыз.
1. Сұрау жолында `https://msk.cloud.vk.ru/infra/kubernetes/v1/clusters` эндпоинтін қолданыңыз.

Сұрау мысалы:

```console
curl -X GET "https://msk.cloud.vk.ru/infra/kubernetes/v1/clusters" \
-H "X-Auth-Token: abcdef1234567890"
```
</details>

<info>


JSON форматындағы бастапқы спецификацияны [сілтеме](assets/magnumapi-swagger.json "download") арқылы жүктеп алуға болады.

</info>

![{swagger}](assets/magnumapi-swagger.json)
