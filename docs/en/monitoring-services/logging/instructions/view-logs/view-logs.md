# Working with logs {params[number=1;position=prefix;anchor=logging-view-logs]}

## Viewing logs {params[number=1.1;position=prefix;anchor=logging-view]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>API</tab>
<tab>Grafana</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Monitoring** → **Logging** section.

   The list of logs and a histogram of log distribution over time will be displayed. It lets you quickly spot spikes in errors or activity.

1. Use the buttons above the log list to select a display mode:

   - `Stream` — the list shows fewer details, but you can expand detailed information without leaving the list.
   - `Table` — a more detailed view that lets you copy individual entry fields. Detailed information is shown on a separate panel.

1. (Optional) [Use](#logging-filter) the search tools.
1. Click the required log in the list. Detailed information about it will be displayed.

</tabpanel>
<tabpanel>



Use [the API methods](../../../../tools-for-using-services/api/api-spec/logging#api-spec-logging).

To refine the search results, specify a search expression for the `message` field in the `like` parameter. Use the [search query language](../../concepts/search-tools#logging-search-tools) to write the search expression.

Examples of search expressions:


- Searching for messages containing `internal error`:

  ```sql
  "internal error"
  ```

- Searching for messages containing `error: "service unavailable"`:

  ```sql
  "error: \"service unavailable\""
  ```

- Using time, logging level and `payload`:

  ```sql
  level >= debug AND (timestamp <= "2023-04-10T10:20:00Z" OR payload.code = 200)
  ```

- Using `NOT`, `EXISTS`:

  ```sql
  service_id <> databases AND NOT message: hello AND payload.status EXISTS
  ```

</tabpanel>
<tabpanel>



1. [Deploy](../../../../applications-and-services/marketplace/instructions/pr-instance-add#marketplace-pr-instance-add) the Grafana service from the [Marketplace](https://msk.cloud.vk.ru/app/services/marketplace) to your project.

   When deploying the service, it will be automatically integrated with Cloud Logging:

   - A connection will be established that allows Grafana to receive application logs from the Cloud Logging service.
   - Data sources associated with Cloud Logging will be configured in Grafana.

1. Go to the Grafana console and log in.
1. Create a dashboard and add a visualization to it.
1. Select a data source associated with `VK Cloud Logging`.
1. From the list in the upper-right corner, select the `Logs` visualization.
1. (Optional) Configure the visualization parameters:

   - **Time**: display the time column. It contains Cloud Logging system timestamps associated with log entries.
   - **Unique Labels**: display columns with the `group_id` and `stream_id` parameters.
   - **Common Labels**: group logs by the values of the `group_id` and `stream_id` parameters.
   - **Wrap Lines**: enable line wrapping.
   - **Prettify JSON**: enable improved visualization of logs in JSON format.
   - **Enable log details**: display an expandable area with detailed log content.

1. In the **Service** field, specify the identifier of the service whose logs you want to display on the dashboard. Use the service identifiers pre-configured in the VK Cloud logging system, or [your own identifiers](../../concepts/logging-plugin#logging-conf-parameters).

   <tabs>
   <tablist>
   <tab>Pre-configured identifiers</tab>
   <tab>Your own identifiers</tab>
   </tablist>
   <tabpanel>
   
   
        
   - `default` — an identifier that has no services associated with it and is intended for testing and debugging.
   - `containers` — Managed Containers.
   - `databases` — Cloud Databases.
   - `mlplatform` — Cloud ML Platform.

   
   
   </tabpanel>
   <tabpanel>
   
   
    
   Your own identifiers (`service_ID`) are located on the **Other resources** tab in the settings of the **Monitoring → Logging** section. They consist of lowercase Latin letters, numbers, and the `-` character, for example `a01bc23-d456-7890-a1bc-d2e3f45g6789`.

   
   
   </tabpanel>
   </tabs>

1. Click the **Apply** button.
1. (Optional) In the **Group** field, specify the log group identifier (`group_id`). Use the `group_id` value specified in the [logging plugin settings](../../concepts/logging-plugin#logging-conf-parameters) during its installation. If the **Unique Labels** option is enabled, the `group_id` is displayed in the logs of the required service on the dashboard being created.
1. (Optional) In the **Stream** field, specify the log source identifier (`stream_id`). Use the `stream_id` value specified in the [logging plugin settings](../../concepts/logging-plugin#logging-conf-parameters) during its installation. If the **Unique Labels** option is enabled, the `stream_id` is displayed in the logs of the required service on the dashboard being created.
1. Save the changes you made.

</tabpanel>
</tabs>

## Table column settings {params[number=1.2;position=prefix;anchor=logging-columns]}

<info>


This setting is only available in the `Table` view.

</info>

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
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

</tabpanel>
</tabs>

## Using filters and search queries {params[number=1.3;position=prefix;anchor=logging-filter]}

When working with filters and search queries, you can:

- [Apply filters or a query](#logging-query-filter) to find the records you need.
- [Use the query history](#logging-query-history) to save or reuse a previously used query.
- [Share a query](#logging-share-query) with another user.

### Applying filters or a query {params[number=1.3.1;position=prefix;anchor=logging-query-filter]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>


1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Monitoring → Logging** section.

   The list of logs and a histogram of log distribution over time will be displayed. It lets you quickly spot spikes in errors or activity.
1. In the **Query** field, select one or more log search criteria:

   - Select the required filter values.
  
       - **Period**: the period for which logs will be displayed.
       - **Level**: the severity level of the event. All levels are selected by default.
       - **Product**: the VK Cloud service the logs are collected from. All services for which logging is configured are selected by default.
   - Formulate and enter a query using the [search query language](../../concepts/search-tools#logging-search-tools), or select a previously entered query from the [query history](#logging-query-history) or the **Saved queries** list.

   <details>
   <summary>Examples of search expressions</summary>


   
   - Searching for messages containing `internal error`:
   
     ```sql
     "internal error"
     ```
   
   - Searching for messages containing `error: "service unavailable"`:
   
     ```sql
     "error: \"service unavailable\""
     ```
   
   - Using time, logging level and `payload`:
   
     ```sql
     level >= debug AND (timestamp <= "2023-04-10T10:20:00Z" OR payload.code = 200)
     ```
   
   - Using `NOT`, `EXISTS`:
   
     ```sql
     service_id <> databases AND NOT message: hello AND payload.status EXISTS
     ```
   
   
   </details>

1. Use any parameter of a specific log to find other logs with the same values for that parameter:

   1. Open the detailed information for the required log.
   1. Click the ![Filter](../../../../assets/filter-funnel-icon.svg "inline") icon next to the required parameter in the **General information** and **Recognized fields** blocks to filter logs by this parameter.
   1. Make sure the corresponding search query language expression has been added to the **Query** field.
   1. (Optional) Repeat for another parameter.

1. Click the **Run** button.

   The list will display logs that match the search criteria.

</tabpanel>
</tabs>

### Using the query history {params[number=1.3.2;position=prefix;anchor=logging-query-history]}

The service remembers the queries you have run in the current project, keeping the query history between page reloads. You can rerun a query from the history or save it to the quick access list.

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Monitoring → Logging** section.
1. Above the **Query** field, click the ![more-icon](../../../../assets/more-icon.svg "inline") icon and select **Query history**.

   A list of the most recently run queries with their execution date and time will open.

1. (Optional) Use search to find the required query.
1. Choose an action for the query:

   <tabs>
   <tablist>
   <tab>Use the query</tab>
   <tab>Save the query</tab>
   </tablist>
   <tabpanel>
   
   
   Click the required query in the list.

   The query and filter values will be substituted into the **Query** field and applied.
   
   
   </tabpanel>
   <tabpanel>
   
   
   1. Click the ![more-icon](../../../../assets/more-icon.svg "inline") icon for the query and select **Save query**.
   1. In the window that opens, enter a name for the query.
   1. (Optional) Edit the query.
   1. (Optional) Enable the **Add to favorites** option. Favorite queries are displayed at the top of the **Saved queries** list.
   1. Confirm saving.

      The query will appear in the **Saved queries** list in the **Query** field.
   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

### Sharing a query {params[number=1.3.3;position=prefix;anchor=logging-share-query]}

To send another user a link with the current search query, period, and filters:

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Monitoring → Logging** section.
1. Formulate a query, set the period, and, if needed, [filters](#logging-filter).
1. Above the **Query** field, click the ![more-icon](../../../../assets/more-icon.svg "inline") icon and select **Share**.

   A link to the query will be copied to the clipboard.

1. Send the link to the required user.

The link contains the query text, the selected period, and the active **Level** and **Product** filters. If the period was specified relative to the current moment, it is recalculated when the link is opened. Following the link runs the query automatically.

The link alone does not grant access to the project and logs: the recipient will see the results only if they have the required [permissions in the service](../../concepts/iam-access#logging-concepts-iam).

</tabpanel>
</tabs>

## Working with a log entry {params[number=1.4;position=prefix;anchor=logging-record]}

When working with a log entry, you can:

- [Copy the full entry](#logging-copy-record) in JSON format to save it separately, for example, for a report.
- [Copy the value of one of the entry's fields](#logging-copy-fields), for example, to search for the same value in other services.
- [Share the entry](#logging-share-log) with another user.

### Copying the full entry {params[number=1.4.1;position=prefix;anchor=logging-copy-record]}

To copy the full entry in JSON format:

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Monitoring → Logging** section.

   The list of logs and a histogram of log distribution over time will be displayed. It lets you quickly spot spikes in errors or activity.
1. Find the required entry. If needed, [use](#logging-filter) the search tools.
1. Copy the entry using one of the following methods:

    - In the `Stream` view, click ![more-icon](../../../../assets/more-icon.svg "inline") for the required entry and select **Copy log details**.
    - In the `Table` view, click the required entry, then click the **Copy log details** button on the panel that opens.

   The full entry will be copied to the clipboard in JSON format.

</tabpanel>
</tabs>

### Copying a field value {params[number=1.4.2;position=prefix;anchor=logging-copy-fields]}

To copy the value of one of the entry's fields:

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Monitoring → Logging** section.
1. Find the required entry. If needed, [use](#logging-filter) the search tools.
1. Click the required entry. In the detailed information that opens, copy the required field using the ![copy-icon](../../../../assets/copy-icon.svg "inline") icon.

   Only the required value, without JSON markup, will be copied to the clipboard.

</tabpanel>
</tabs>

### Sharing a log entry {params[number=1.4.3;position=prefix;anchor=logging-share-log]}

To send another user a link to a specific entry:

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Monitoring → Logging** section.
1. Find the required entry. If needed, [use](#logging-filter) the search tools.
1. Click the ![more-icon](../../../../assets/more-icon.svg "inline") icon for the entry and select **Share**.

   The link will be copied to the clipboard.
1. Send the link to the required user.

Using the link, a recipient with [permissions](../../concepts/iam-access#logging-concepts-iam) to view logs will see the same entry open.

</tabpanel>
</tabs>

## Creating a trigger from a log {params[number=1.5;position=prefix;anchor=event-log-trigger]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>




1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Monitoring → Logging** section.
1. [Find](#logging-filter) the required event.
1. Add a trigger using one of the following methods:

    - In the `Stream` view, click ![more-icon](../../../../assets/more-icon.svg "inline") for the required log and select **Create alert**.
    - In the `Table` view, click the required log, then click the **Create trigger** button on the panel that opens.
1. Enter the trigger name.
1. (Optional) Edit the query using the [search query language](../../../logging/concepts/search-tools#logging-search-tools).
1. Click the **Verify query** button.

   If the query is correct, a preview chart of trigger firings based on the records found will be displayed on the right side of the screen.

1. Select an existing notification channel from the list or the `Create new channel` option. If you are creating a new notification channel, specify its parameters:

   - **Channel name**: enter a name for the channel.
   - **Notification type**: select `Email` or `SMS`.
   
   - **Recipient**: enter the email address or phone number of the notification recipient.

1. (Optional) Click ![plus-icon](../../../../assets/plus-icon.svg "inline") **Add channel** to add another notification channel and specify its parameters.
1. Click the **Create trigger** button.

</tabpanel>
</tabs>
