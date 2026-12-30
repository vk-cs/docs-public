# Working with the event log {params[number=1;position=prefix;anchor=event-log-manage]}

The Cloud Audit service allows you to:

- [view](#event-log-view) in your management console information about events coming from your cloud services and virtual machines;
- [use](#event-log-filter) filters and search queries to find the necessary events in the log;
- [export](#event-log-export) a filtered list of events.


## Viewing the event log {params[number=1.1;position=prefix;anchor=event-log-view]}

1. [Go to](https://cloud.vk.com/app/en) your VK Cloud management console.
1. Go to the **Monitoring → Event log** section.

   The list of events allowed to be viewed for your [role](../../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions) in the project will be displayed.

1. Select the **Control plane** or **Data plane** tab to view events of the corresponding layer.

   <info>

   
   By default, the data plane displays only events from sources integrated into the service. You can add your own sources by configuring the [audit plugin](../../concepts/audit-plugin#event-log-audit-plugin).
   

   </info>

1. (Optional) Sort the list in ascending or descending order of the event registration time. To do this, use the sort icon in the **Event Date** column header.
1. (Optional) [Use](#event-log-filter) the search tools.
1. Click the row in the list to view the detailed information about the event.

## Using filters and search queries {params[number=1.2;position=prefix;anchor=event-log-filter]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. [Go to](https://cloud.vk.com/app/en) your VK Cloud management console.
1. Go to the **Monitoring → Event log** section.

   The list of events allowed to be viewed for your [role](../../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions) in the project will be displayed.

1. Click the **Search and filters** button.
1. Specify one or more criteria for searching events in the list:

   1. In the search line, specify a substring that must be present in one of the event fields, or formulate a more complex query in the [search query language](../../concepts/search-language#event-log-search-language).
   1. Specify the source — the VK Cloud service whose events you want to display.
   1. Specify the status — the event's severity level. Available values:

      - `DEBUG` — debug message;
      - `INFO` — informational message;
      - `NOTICE` — notification of a significant but non-error condition;
      - `WARNING` — warning;
      - `ERROR` — request execution error;
      - `CRITICAL` — critical error;
      - `ALERT` — event that requires immediate action;
      - `EMERGENCY` — event indicating that the system is inoperable.
   
   1. Specify the event registration time interval you're interested in.

1. Click the **Find** button.

   The list will display events that meet the search criteria.

</tabpanel>
<tabpanel>



1. [Get](../../../../tools-for-using-services/api/api-spec/audit-api#api-spec-audit) the endpoint and the `X-Auth-Token` token to authorize requests to the Cloud Audit API.

1. Request events for the required period:

   <tabs>
   <tablist>
   <tab>cURL (Linux bash \ macOS zsh)</tab>
   <tab>cURL (Windows PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   curl \
     --request GET \
     --url 'https://<API_ENDPOINT>/v2/events?source_id=<SOURCE>&layer=<LAYER>&resource_type=<RESOURCE_TYPE>&action=<ACTION>&user_id=<USER_ID>&username=<USERNAME>&severity=<SEVERITY>&query=<SEARCH_QUERY>&marker=<PAGE_MARKER>&limit=<EVENT_COUNT>&order=<SORT_ORDER>&from=<DATETIME_FROM>&to=<DATETIME_TO>' \
     --header 'X-Auth-Token: <TOKEN>'
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   curl `
     --request GET `
     --url 'https://<API_ENDPOINT>/v2/events?source_id=<SOURCE>&layer=<LAYER>&resource_type=<RESOURCE_TYPE>&action=<ACTION>&user_id=<USER_ID>&username=<USERNAME>&severity=<SEVERITY>&query=<SEARCH_QUERY>&marker=<PAGE_MARKER>&limit=<EVENT_COUNT>&order=<SORT_ORDER>&from=<DATETIME_FROM>&to=<DATETIME_TO>' `
     --header 'X-Auth-Token: <TOKEN>'
   ```

   
   
   </tabpanel>
   </tabs>

   Where:

   - `<API_ENDPOINT>` — the [Cloud Audit API](../../../../tools-for-using-services/api/api-spec/audit-api#api-spec-audit) endpoint.
   - `<SOURCE>` — the identifier of the VK Cloud service whose events you want to get.
   - `<LAYER>` — the event layer: `cp` — control plane, `dp` — data plane.
   - `<DATETIME_FROM>`, `<DATETIME_TO>` — the start and end of the period in RFC3339 format, for example `2026-08-01T00:00:00Z`. The maximum period between them is 45 days.
   - `<TOKEN>` — the `X-Auth-Token` token.
   - (Optional) `<RESOURCE_TYPE>` — the resource type. If not specified, events of all resource types are returned.
   - (Optional) `<ACTION>` — the action performed on the resource.
   - (Optional) `<USER_ID>` — the ID of the user who triggered the event.
   - (Optional) `<USERNAME>` — the name of the user who triggered the event.
   - (Optional) `<SEVERITY>` — the event's severity level:

      - `DEBUG` — debug message;
      - `INFO` — informational message;
      - `NOTICE` — notification of a significant but non-error condition;
      - `WARNING` — warning;
      - `ERROR` — request execution error;
      - `CRITICAL` — critical error;
      - `ALERT` — event that requires immediate action;
      - `EMERGENCY` — event indicating that the system is inoperable.

   - (Optional) `<SEARCH_QUERY>` — advanced text search across events, from 3 to 1000 characters.
   - (Optional) `<PAGE_MARKER>` — the results page marker for pagination.
   - (Optional) `<EVENT_COUNT>` — the number of events in the response, from one to 1000. Default: 100.
   - (Optional) `<SORT_ORDER>` — the sort order of events by time: `asc` — oldest first, `desc` — newest first. Default: `desc`.

1. (Optional) Download the filtered events in TSV format by replacing `/events` with `/tsv` in the request path:

   <tabs>
   <tablist>
   <tab>cURL (Linux bash \ macOS zsh)</tab>
   <tab>cURL (Windows PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   curl \
     --request GET \
     --url 'https://<API_ENDPOINT>/v2/tsv?source_id=<SOURCE>&layer=<LAYER>&resource_type=<RESOURCE_TYPE>&from=<DATETIME_FROM>&to=<DATETIME_TO>' \
     --header 'X-Auth-Token: <TOKEN>'
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   curl `
     --request GET `
     --url 'https://<API_ENDPOINT>/v2/tsv?source_id=<SOURCE>&layer=<LAYER>&resource_type=<RESOURCE_TYPE>&from=<DATETIME_FROM>&to=<DATETIME_TO>' `
     --header 'X-Auth-Token: <TOKEN>'
   ```

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Exporting the event list {params[number=1.3;position=prefix;anchor=event-log-export]}

1. [Go to](https://cloud.vk.com/app/en) your VK Cloud management console.
1. Go to the **Monitoring → Event log** section.

   The list of events allowed to be viewed for your [role](../../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions) in the project will be displayed.

1. (Optional) [Customize](#event-log-filter) the contents of the list using a search query and filters.
1. (Optional) Sort the list in ascending or descending order of the event registration time. Use the sort icon in the **Event Date** column header to do this.
1. Click the **Download** button.

   A TSV file will be downloaded. The log entries in the file will be arranged in the order determined by the search query, filters, and sorting.

   <info>

   

   The maximum number of entries in the saved file is 1000.

   

   </info>

