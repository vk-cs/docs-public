# Cloud Monitoring {params[number=1;position=prefix;anchor=api-spec-monitoring2]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The REST API of the [Cloud Monitoring](../../../../monitoring-services/monitoring#monitoring) service supports reading metrics collected by the monitoring agent:

- retrieving metrics for a specified point in time;
- retrieving metrics for a specified time range;
- searching metrics by their labels.

Requests for reading metrics are formulated in the [PromQL](https://prometheus.io/docs/prometheus/latest/querying/basics/) language.

<details>
<summary>Getting the endpoint, authorization, and authentication</summary>


1. Make sure that the Cloud Monitoring service is enabled for your project; if necessary, enable it via [technical support](/en/contacts).
1. [Go to](https://msk.cloud.vk.ru/app) your VK Cloud management console.
1. [Enable](../../../../access/iam/instructions/manage-2fa#iam-manage-2fa-on) two-factor authentication if it has not been done yet.
1. [Enable](../../rest-api/enable-api#rest-api-enable-activate) API access if it has not been done yet.
1. Click the username in the page header and select **Project settings**.
1. Go to the **API Endpoints** tab.
1. Find the endpoint for the Cloud Monitoring service. If it is not in the list, use:

   - for the Moscow region — `https://cloud.vk.ru/monitoring/query/v2`;
   - for the Kazakhstan region — `https://kz.cloud.vk.kz/monitoring/query/v2`.

1. [Obtain](../../rest-api/case-keystone-token#rest-api-keystone-token-gen) the `X-Auth-Token` access token.
</details>

<info>


You can download the source JSON specification via the [link](assets/monitoring-api.json "download").

</info>

![{swagger}](assets/monitoring-api.json)