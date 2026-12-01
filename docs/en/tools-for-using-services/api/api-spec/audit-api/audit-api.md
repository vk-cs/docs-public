# {heading(Cloud Audit)[id=api-spec-audit]}

{include(/en/_includes/_translated_by_ai_en.md)}

The [Cloud Audit](/en/monitoring-services/event-log) API allows you to read audit events: get a list of events for a period with filtering by project, source, resource, severity, and other parameters, and export events in TSV format.

{cut(Obtaining the endpoint, authorization, and authentication)}

1. [Go](https://msk.cloud.vk.com/app) to your VK Cloud management console.
1. [Enable](/en/access/iam/instructions/manage-2fa) two-factor authentication if not done so already.
1. [Enable](/en/tools-for-using-services/api/rest-api/enable-api) API access if not done so already.
1. Find the required endpoint in the API Endpoints list in the management console. If it is missing, use `https://msk.cloud.vk.com/audit/reader/v2/`.
1. [Get](/en/tools-for-using-services/api/rest-api/case-keystone-token) your `X-Auth-Token` access token.

{/cut}

{note:info}
You can download the original JSON specification via this [link](assets/audit-api-swagger.json "download").
{/note}

![{swagger}](assets/audit-api-swagger.json)
