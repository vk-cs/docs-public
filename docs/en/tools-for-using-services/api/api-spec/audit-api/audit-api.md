# Cloud Audit {params[number=1;position=prefix;anchor=api-spec-audit]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The [Cloud Audit](/en/monitoring-services/event-log) API allows you to read audit events: get a list of events for a period with filtering by project, source, resource, severity, and other parameters, and export events in TSV format.

<details>
<summary>Obtaining the endpoint, authorization, and authentication</summary>


1. [Go](https://msk.cloud.vk.com/app) to your VK Cloud management console.
1. [Enable](/en/access/iam/instructions/manage-2fa) two-factor authentication if not done so already.
1. [Enable](/en/tools-for-using-services/api/rest-api/enable-api) API access if not done so already.
1. Find the required endpoint in the API Endpoints list in the management console. If it is missing, use `https://msk.cloud.vk.com/audit/reader/v2/`.
1. [Get](/en/tools-for-using-services/api/rest-api/case-keystone-token) your `X-Auth-Token` access token.
</details>

<info>


You can download the original JSON specification via this [link](assets/audit-api-swagger.json "download").

</info>

![{swagger}](assets/audit-api-swagger.json)
