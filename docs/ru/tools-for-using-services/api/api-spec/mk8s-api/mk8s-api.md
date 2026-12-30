# Managed Containers (второе поколение) {params[number=1;position=prefix;anchor=api-spec-mk8s]}

С помощью API сервиса **Managed Containers** вы можете управлять кластерами Kubernetes [второго поколения](../../../../kubernetes/mk8s#mk8s-k8s): создавать и удалять кластеры, изменять их параметры, управлять группами узлов, аддонами и приложениями.

<details>
<summary>Получение эндпоинта, авторизация и аутентификация</summary>


1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Включите](../../rest-api/enable-api#rest-api-enable-activate) доступ по API, если это еще не сделано.
1. [Получите](../../rest-api/case-keystone-token#rest-api-keystone-token) токен доступа `X-Auth-Token`. Используйте токен в заголовке при отправке запросов.
1. В строке запроса используйте эндпоинт `https://msk.cloud.vk.ru/infra/container/managed-kubernetes/v1/clusters` и передайте [Project ID](../../rest-api/endpoints#rest-api-endpoints-get-project-id) своего проекта.

Пример запроса:

```console
curl -X GET "https://msk.cloud.vk.ru/infra/container/managed-kubernetes/v1/clusters?project_id=<PROJECT_ID>" \
-H "X-Auth-Token: abcdef1234567890"
```
</details>

<info>


Исходную спецификацию в формате JSON вы можете скачать по [ссылке](assets/mk8s-swagger.json "download").

</info>

![{swagger}](assets/mk8s-swagger.json)
