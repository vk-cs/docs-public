# {heading(Cloud Audit)[id=api-spec-audit]}

API {linkto(../../../../monitoring-services/event-log#event-log)[text=Cloud Audit]} позволяет читать события аудита: получать список событий за период с фильтрацией по проекту, источнику, ресурсу, уровню важности и другим параметрам, а также выгружать события в формате TSV.

{cut(Получение эндпоинта, авторизация и аутентификация)}

1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет {var(cloud)}.
1. {linkto(../../../../access/iam/instructions/manage-2fa#iam-manage-2fa-on)[text=Включите]} двухфакторную аутентификацию, если это еще не сделано.
1. {linkto(../../rest-api/enable-api#rest-api-enable-activate)[text=Включите]} доступ по API, если это еще не сделано.
1. Найдите нужный эндпоинт в списке API Endpoints личного кабинета. Если его нет, используйте `https://msk.cloud.vk.com/audit/reader/v2/`.
1. {linkto(../../rest-api/case-keystone-token#rest-api-keystone-token)[text=Получите]} токен доступа `X-Auth-Token`.

{/cut}

{note:info}
Исходную спецификацию в формате JSON вы можете скачать по [ссылке](assets/audit-api-swagger.json "download").
{/note}

![{swagger}](assets/audit-api-swagger.json)
