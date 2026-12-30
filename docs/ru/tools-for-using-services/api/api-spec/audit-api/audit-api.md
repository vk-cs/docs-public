# Cloud Audit {params[number=1;position=prefix;anchor=api-spec-audit]}

API [Cloud Audit](../../../../monitoring-services/event-log#event-log) позволяет читать события аудита: получать список событий за период с фильтрацией по проекту, источнику, ресурсу, уровню важности и другим параметрам, а также выгружать события в формате TSV.

<details>
<summary>Получение эндпоинта, авторизация и аутентификация</summary>


1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Включите](../../../../access/iam/instructions/manage-2fa#iam-manage-2fa-on) двухфакторную аутентификацию, если это еще не сделано.
1. [Включите](../../rest-api/enable-api#rest-api-enable-activate) доступ по API, если это еще не сделано.
1. Найдите нужный эндпоинт в списке API Endpoints личного кабинета. Если его нет, используйте `https://msk.cloud.vk.com/audit/reader/v2/`.
1. [Получите](../../rest-api/case-keystone-token#rest-api-keystone-token) токен доступа `X-Auth-Token`.
</details>

<info>


Исходную спецификацию в формате JSON вы можете скачать по [ссылке](assets/audit-api-swagger.json "download").

</info>

![{swagger}](assets/audit-api-swagger.json)
