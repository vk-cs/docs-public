# Биллинг {params[number=1;position=prefix;anchor=api-spec-billing]}

С помощью API сервиса **Биллинг** вы можете узнать [баланс](../../../../intro/billing/concepts/balance#billing-balance) проекта VK Cloud или получить [гранулярный отчет](../../../../intro/billing/concepts/balance#billing-details) о потреблении ресурсов.

<details>
<summary>Получение эндпоинта, авторизация и аутентификация</summary>


1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Включите](../../rest-api/enable-api#rest-api-enable-activate) доступ по API, если это еще не сделано.
1. [Получите](../../rest-api/case-keystone-token#rest-api-keystone-token) токен доступа `X-Auth-Token`. Используйте токен в заголовке при отправке запросов.
1. Используйте эндпоинт `https://msk.cloud.vk.ru/billing/public/v1/projects/<PID_ПРОЕКТА>/balances/amount` в строке запроса с указанием [идентификатора](/ru/tools-for-using-services/vk-cloud-account/instructions/project-settings/manage#vk-cloud-account-project-pid) (PID) своего проекта.

Пример запроса:

```console
curl -X GET "https://msk.cloud.vk.ru/billing/public/v1/projects/mcs1234567890/balances/amount" \
-H "X-Auth-Token: abcdef1234567890"
```
</details>

<info>


Исходную спецификацию в формате JSON вы можете скачать по [ссылке](assets/api-billing.json "download").

</info>

![{swagger}](assets/api-billing.json)
