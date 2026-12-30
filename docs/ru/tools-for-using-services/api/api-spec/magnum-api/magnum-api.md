# Managed Containers (первое поколение) {params[number=1;position=prefix;anchor=api-spec-magnum]}

С помощью API сервиса **Managed Containers** вы можете управлять кластерами Kubernetes [первого поколения](../../../../kubernetes/k8s#k8s-k8s): создавать и удалять кластеры, изменять их параметры, управлять шаблонами кластеров и группами узлов.

<details>
<summary>Получение эндпоинта, авторизация и аутентификация</summary>


1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Включите](../../rest-api/enable-api#rest-api-enable-activate) доступ по API, если это еще не сделано.
1. [Получите](../../rest-api/case-keystone-token#rest-api-keystone-token) токен доступа `X-Auth-Token`. Используйте токен в заголовке при отправке запросов.
1. В строке запроса используйте эндпоинт `https://msk.cloud.vk.ru/infra/kubernetes/v1/clusters`.

Пример запроса:

```console
curl -X GET "https://msk.cloud.vk.ru/infra/kubernetes/v1/clusters" \
-H "X-Auth-Token: abcdef1234567890"
```
</details>

<info>


Исходную спецификацию в формате JSON вы можете скачать по [ссылке](assets/magnumapi-swagger.json "download").

</info>

![{swagger}](assets/magnumapi-swagger.json)
