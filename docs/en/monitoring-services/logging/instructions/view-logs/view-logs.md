# {heading(Working with logs)[id=logging-view-logs]}

## {heading(Viewing logs)[id=logging-view]}

To view the logs, use any convenient method:

{tabs}

{tab(Management console)}

1. {ifdef(public)}[Go to](https://msk.cloud.vk.ru/app/){/ifdef}{ifndef(public)}{linkto(../../../../tools-for-using-services/account/instructions/lk-entry#tools-account-lk-entry)[text=Go to]}{/ifndef} the {var(cloud)} management console.
1. Go to the **Monitoring** → **Logging** section.

   The list of logs and a histogram of log distribution over time will be displayed. It lets you quickly spot spikes in errors or activity.

1. Use the buttons above the log list to select a display mode:

   - `Stream` — the list shows fewer details, but you can expand detailed information without leaving the list.
   - `Table` — a more detailed view that lets you copy brief log data. Detailed information is shown on a separate panel.

1. (Optional) {linkto(#logging-filter)[text=Use]} the search tools.
1. Click the required log in the list. Detailed information about it will be displayed.

{/tab}

{tab(API)}

Use {ifdef(public)}{linkto(../../../../tools-for-using-services/api/api-spec/logging#api-spec-logging)[text=the API methods]}{/ifdef}{ifndef(public)}the Cloud Logging API methods{/ifndef}.

To refine the search results, specify a search expression for the `message` field in the `like` parameter. Use the {linkto(../../concepts/search-tools#logging-search-tools)[text=search query language]} to write the search expression.

Examples of search expressions:

{include(../../../../_includes/_logs_query.md)}

{/tab}

{tab(Grafana)}

1. {linkto(../../../../applications-and-services/marketplace/instructions/pr-instance-add#marketplace-pr-instance-add)[text=Deploy]} the Grafana service from the [Marketplace](https://msk.cloud.vk.ru/app/services/marketplace) to your project.

   When deploying the service, it will be automatically integrated with Cloud Logging:

   - A connection will be established that allows Grafana to receive application logs from the Cloud Logging service.
   - Data sources associated with Cloud Logging will be configured in Grafana.

1. Go to the Grafana console and log in.
1. Create a dashboard and add a visualization to it.
1. Select a data source associated with `{var(cloud)} Logging`.
1. From the list in the upper-right corner, select the `Logs` visualization.
1. (Optional) Configure the visualization parameters:

   - **Time**: display the time column. It contains Cloud Logging system timestamps associated with log entries.
   - **Unique Labels**: display columns with the `group_id` and `stream_id` parameters.
   - **Common Labels**: group logs by the values of the `group_id` and `stream_id` parameters.
   - **Wrap Lines**: enable line wrapping.
   - **Prettify JSON**: enable improved visualization of logs in JSON format.
   - **Enable log details**: display an expandable area with detailed log content.

1. In the **Service** field, specify the identifier of the service whose logs you want to display on the dashboard. Use the service identifiers pre-configured in the {var(cloud)} logging system, or {linkto(../../concepts/logging-plugin#logging-conf-parameters)[text=your own identifiers]}.

   {tabs}
    
   {tab(Pre-configured identifiers)}
        
   - `default` — an identifier that has no services associated with it and is intended for testing and debugging.
   - `containers` — Managed Containers.
   - `databases` — Cloud Databases.
   - `mlplatform` — Cloud ML Platform.

   {/tab}
    
   {tab(Your own identifiers)}
    
   Your own identifiers (`service_ID`) are located on the **Other resources** tab in the settings of the **Monitoring → Logging** section. They consist of lowercase Latin letters, numbers, and the `-` character, for example `a01bc23-d456-7890-a1bc-d2e3f45g6789`.

   {/tab}
    
   {/tabs}

1. Click the **Apply** button.
1. (Optional) In the **Group** field, specify the log group identifier (`group_id`). Use the `group_id` value specified in the {linkto(../../concepts/logging-plugin#logging-conf-parameters)[text=logging plugin settings]} during its installation. If the **Unique Labels** option is enabled, the `group_id` is displayed in the logs of the required service on the dashboard being created.
1. (Optional) In the **Stream** field, specify the log source identifier (`stream_id`). Use the `stream_id` value specified in the {linkto(../../concepts/logging-plugin#logging-conf-parameters)[text=logging plugin settings]} during its installation. If the **Unique Labels** option is enabled, the `stream_id` is displayed in the logs of the required service on the dashboard being created.
1. Save the changes you made.

{/tab}

{/tabs}

## {heading(Table column settings)[id=logging-columns]}

{note:info}
This setting is only available in the `Table` view.
{/note}

{tabs}

{tab(Management console)}

1. {ifdef(public)}[Go to](https://msk.cloud.vk.ru/app/){/ifdef}{ifndef(public)}{linkto(../../../../tools-for-using-services/account/instructions/lk-entry#tools-account-lk-entry)[text=Go to]}{/ifndef} the {var(cloud)} management console.
1. Go to the **Monitoring → Logging** section.
1. Select the `Table` view.
1. In the table header, click the ![settings-icon](../../../../assets/settings-icon.svg "inline") icon. If needed, scroll the table horizontally or change the page zoom level so that the icon is displayed.
1. In the window that opens, configure the column display:

   - Select the columns to display in the table.
   - Drag columns to change their display order.
   - Pin the required columns so they stay visible while scrolling the table.

1. (Optional) Click **Reset** to restore the table to its default settings.
1. Apply the changes.

The column settings are saved and applied automatically the next time you visit the **Logging** section.

{/tab}

{/tabs}

## {heading(Using filters and search queries)[id=logging-filter]}

When working with filters and search queries, you can:

- {linkto(#logging-query-filter)[text=Apply filters or a query]} to find the records you need.
- {linkto(#logging-query-history)[text=Use the query history]} to save or reuse a previously used query.
- {linkto(#logging-share-query)[text=Share a query]} with another user.

### {heading(Applying filters or a query)[id=logging-query-filter]}

{tabs}

{tab(Management console)}
1. {ifdef(public)}[Go to](https://msk.cloud.vk.ru/app/){/ifdef}{ifndef(public)}{linkto(../../../../tools-for-using-services/account/instructions/lk-entry#tools-account-lk-entry)[text=Go to]}{/ifndef} the {var(cloud)} management console.
1. Go to the **Monitoring → Logging** section.

   The list of logs and a histogram of log distribution over time will be displayed. It lets you quickly spot spikes in errors or activity.
1. In the **Query** field, select one or more log search criteria:

   - Select the required filter values.
  
       - **Period**: the period for which logs will be displayed.
       - **Level**: the severity level of the event. All levels are selected by default.
       - **Product**: the {var(cloud)} service the logs are collected from. All services for which logging is configured are selected by default.
   - Formulate and enter a query using the {linkto(../../concepts/search-tools#logging-search-tools)[text=search query language]}, or select a previously entered query from the {linkto(#logging-query-history)[text=query history]} or the **Saved queries** list.

   {cut(Examples of search expressions)}

   {include(../../../../_includes/_logs_query.md)}
   {/cut}

1. Use any parameter of a specific log to find other logs with the same values for that parameter:

   1. Open the detailed information for the required log.
   1. Click the ![Filter](../../../../assets/filter-funnel-icon.svg "inline") icon next to the required parameter in the **General information** and **Recognized fields** blocks to filter logs by this parameter.
   1. Make sure the corresponding search query language expression has been added to the **Query** field.
   1. (Optional) Repeat for another parameter.

1. Click the **Run** button.

   The list will display logs that match the search criteria.

{/tab}

{/tabs}

### {heading(Using the query history)[id=logging-query-history]}

The service remembers the queries you have run in the current project, keeping the query history between page reloads. You can rerun a query from the history or save it to the quick access list.

{tabs}

{tab(Management console)}

1. {ifdef(public)}[Go to](https://msk.cloud.vk.ru/app/){/ifdef}{ifndef(public)}{linkto(../../../../tools-for-using-services/account/instructions/lk-entry#tools-account-lk-entry)[text=Go to]}{/ifndef} the {var(cloud)} management console.
1. Go to the **Monitoring → Logging** section.
1. Above the **Query** field, click the ![more-icon](../../../../assets/more-icon.svg "inline") icon and select **Query history**.

   A list of the most recently run queries with their execution date and time will open.

1. (Optional) Use search to find the required query.
1. Choose an action for the query:

   {tabs}
   {tab(Use the query)}
   Click the required query in the list.

   The query and filter values will be substituted into the **Query** field and applied.
   {/tab}

   {tab(Save the query)}
   1. Click the ![more-icon](../../../../assets/more-icon.svg "inline") icon for the query and select **Save query**.
   1. In the window that opens, enter a name for the query.
   1. (Optional) Edit the query.
   1. (Optional) Enable the **Add to favorites** option. Favorite queries are displayed at the top of the **Saved queries** list.
   1. Confirm saving.

      The query will appear in the **Saved queries** list in the **Query** field.
   {/tab}
   {/tabs}

{/tab}

{/tabs}

### {heading(Sharing a query)[id=logging-share-query]}

To send another user a link with the current search query, period, and filters:

{tabs}

{tab(Management console)}

1. {ifdef(public)}[Go to](https://msk.cloud.vk.ru/app/){/ifdef}{ifndef(public)}{linkto(../../../../tools-for-using-services/account/instructions/lk-entry#tools-account-lk-entry)[text=Go to]}{/ifndef} the {var(cloud)} management console.
1. Go to the **Monitoring → Logging** section.
1. Formulate a query, set the period, and, if needed, {linkto(#logging-filter)[text=filters]}.
1. Above the **Query** field, click the ![more-icon](../../../../assets/more-icon.svg "inline") icon and select **Share**.

   A link to the query will be copied to the clipboard.

1. Send the link to the required user.

The link contains the query text, the selected period, and the active **Level** and **Product** filters. If the period was specified relative to the current moment, it is recalculated when the link is opened. Following the link runs the query automatically.

The link alone does not grant access to the project and logs: the recipient will see the results only if they have the required {linkto(../../concepts/iam-access#logging-concepts-iam)[text=permissions in the service]}.

{/tab}

{/tabs}

## {heading(Working with a log entry)[id=logging-record]}

When working with a log entry, you can:

- {linkto(#logging-copy-record)[text=Copy the full entry]} in JSON format to save it separately, for example, for a report.
- {linkto(#logging-copy-fields)[text=Copy the value of one of the entry's fields]}, for example, to search for the same value in other services.
- {linkto(#logging-share-log)[text=Share the entry]} with another user.

### {heading(Copying the full entry)[id=logging-copy-record]}

To copy the full entry in JSON format:

{tabs}

{tab(Management console)}

1. {ifdef(public)}[Go to](https://msk.cloud.vk.ru/app/){/ifdef}{ifndef(public)}{linkto(../../../../tools-for-using-services/account/instructions/lk-entry#tools-account-lk-entry)[text=Go to]}{/ifndef} the {var(cloud)} management console.
1. Go to the **Monitoring → Logging** section.

   The list of logs and a histogram of log distribution over time will be displayed. It lets you quickly spot spikes in errors or activity.
1. Find the required entry. If needed, {linkto(#logging-filter)[text=use]} the search tools.
1. Copy the entry using one of the following methods:

    - In the `Stream` view, click ![more-icon](../../../../assets/more-icon.svg "inline") for the required entry and select **Copy log details**.
    - In the `Table` view, click the required entry, then click the **Copy log details** button on the panel that opens.

   The full entry will be copied to the clipboard in JSON format.

{/tab}

{/tabs}

### {heading(Copying a field value)[id=logging-copy-fields]}

To copy the value of one of the entry's fields:

{tabs}

{tab(Management console)}

1. {ifdef(public)}[Go to](https://msk.cloud.vk.ru/app/){/ifdef}{ifndef(public)}{linkto(../../../../tools-for-using-services/account/instructions/lk-entry#tools-account-lk-entry)[text=Go to]}{/ifndef} the {var(cloud)} management console.
1. Go to the **Monitoring → Logging** section.
1. Find the required entry. If needed, {linkto(#logging-filter)[text=use]} the search tools.
1. Click the required entry. In the detailed information that opens, copy the required field using the ![copy-icon](../../../../assets/copy-icon.svg "inline") icon.

   Only the required value, without JSON markup, will be copied to the clipboard.

{/tab}

{/tabs}

### {heading(Sharing a log entry)[id=logging-share-log]}

To send another user a link to a specific entry:

{tabs}

{tab(Management console)}

1. {ifdef(public)}[Go to](https://msk.cloud.vk.ru/app/){/ifdef}{ifndef(public)}{linkto(../../../../tools-for-using-services/account/instructions/lk-entry#tools-account-lk-entry)[text=Go to]}{/ifndef} the {var(cloud)} management console.
1. Go to the **Monitoring → Logging** section.
1. Find the required entry. If needed, {linkto(#logging-filter)[text=use]} the search tools.
1. Click the ![more-icon](../../../../assets/more-icon.svg "inline") icon for the entry and select **Share**.

   The link will be copied to the clipboard.
1. Send the link to the required user.

Using the link, a recipient with {linkto(../../concepts/iam-access#logging-concepts-iam)[text=permissions]} to view logs will see the same entry open.

{/tab}

{/tabs}

## {heading(Creating a trigger from a log)[id=event-log-trigger]}

{tabs}

{tab(Management console)}

{include(../../../../_includes/_add-event-trigger.md)[tags=logging]}

{/tab}

{/tabs}
