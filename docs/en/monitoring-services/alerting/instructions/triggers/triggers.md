# Triggers {params[number=1;position=prefix;anchor=alerting-triggers]}

## Creating a trigger {params[number=1.1;position=prefix;anchor=alerting-triggers-add]}

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Add a trigger using one of the following methods:

    - From the **Triggers** tab:
        1. Go to **Monitoring → Alerting**.
        1. Open the **Triggers** tab and click **Add**.
    - From the monitoring page:
        1. Go to **Monitoring**.
        1. In the **Alerting** section, click **Create triggers**.
1. Select a data source:

   - `Monitoring` — based on metrics from the [Cloud Monitoring](../../../monitoring/concepts/architecture#monitoring-architecture) service
   - `Logging` — based on records from the [Cloud Logging](../../../logging/concepts/about#event-log-about) service
   - `Event log` — based on events from the [Cloud Audit](../../../event-log/concepts/about#logging-about) service
Logging
1. Specify the trigger name.
1. (Optional) Click ![plus-icon](../../../../assets/plus-icon.svg "inline") **Add description** and add a trigger description.
1. Specify the trigger parameters:

   <tabs>
   <tablist>
   <tab>Monitoring</tab>
   <tab>Logging</tab>
   <tab>Event log</tab>
   </tablist>
   <tabpanel>
   
   
   - **Resource type**: select from the list the VK Cloud resource type from which monitoring data is collected.
   - **Source**: select from the list a source (VM name, DB, container, etc.).
   - **Metric name**: select the required metric from the list. If the list is empty, monitoring is not enabled for the instance. [Install](../../../monitoring/instructions/mon-setup-current#monitoring-mon-setup-current) the monitoring agent on the required VM.
   - (Optional) ![plus-icon](../../../../assets/plus-icon.svg "inline") **Add label**: click the button and select the [label](../../../monitoring/concepts/architecture#monitoring-label) name and value from the lists.
   - **Trigger condition**: select a comparison operation from the list and specify the threshold value.
   - **Comparison interval**: select from the list the interval during which the condition must be met for the trigger to fire.
   
   
   </tabpanel>
   <tabpanel>
   
   
   - **Service**: select one of the VK Cloud services from the list.
   - **Enter a query to create a trigger**: to find the required log record, enter a query in the [search language](../../../logging/concepts/search-tools) and click **Verify query**.

     If the query is correct, a preview chart of trigger firings based on the records found will be displayed on the right side of the screen.
   
   
   </tabpanel>
   <tabpanel>
   
   
   - **Layer**: select from the list the layer from which events will be collected:
     - `Control plane` — [events](../../../event-log/concepts/logged-events#event-log-logged-events) of internal components responsible for the operation of VK Cloud services
     - `Data plane` — events of data processing and transfer in service components deployed by the user
   - **Product**: select one of the VK Cloud services from the list.
   - **Enter a query to create a trigger**: to find the required event, enter a query in the [search language](../../../logging/concepts/search-tools) and click **Verify query**.

     If the query is correct, a preview chart of trigger firings based on the records found will be displayed on the right side of the screen.
   
   
   </tabpanel>
   </tabs>

1. Select an existing notification channel from the list or the `Create new channel` option. If you are creating a new notification channel, specify its parameters:

   - **Channel name**: enter a name for the channel.
   - **Notification type**: select `Email` or `SMS`.
   - **Recipient**: enter the email address or phone number of the notification recipient.

1. (Optional) Click ![plus-icon](../../../../assets/plus-icon.svg "inline") **Add channel** to add another notification channel and specify its parameters.
1. Click **Create trigger**.

## Creating a trigger from logs {params[number=1.2;position=prefix;anchor=alerting-triggers-events-add]}


1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Monitoring → Logging** section.
1. [Find](../../../logging/instructions/view-logs#logging-view-logs) the required event.
1. Add a trigger using one of the following methods:

    - In the `Stream` view, click ![more-icon](../../../../assets/more-icon.svg "inline") for the required log and select **Create alert**.
    - In the `Table` view, click the required log, then click the **Create trigger** button on the panel that opens.
1. Specify the trigger name.
1. (Optional) Edit the query using the [search query language](../../../logging/concepts/search-tools#logging-search-tools).
1. Click the **Verify query** button.

   If the query is correct, a preview chart of trigger firings based on the records found will be displayed on the right side of the screen.

1. Select an existing notification channel from the list or the `Create new channel` option. If you are creating a new notification channel, specify its parameters:

   - **Channel name**: enter a name for the channel.
   - **Notification type**: select `Email` or `SMS`.
   
   - **Recipient**: enter the email address or phone number of the notification recipient.

1. (Optional) Click ![plus-icon](../../../../assets/plus-icon.svg "inline") **Add channel** to add another notification channel and specify its parameters.
1. Click the **Create trigger** button.


## Editing a trigger {params[number=1.3;position=prefix;anchor=alerting-triggers-edit]}

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to **Monitoring → Alerting**.
1. Click ![more-icon](../../../../assets/more-icon.svg "inline") for the required trigger and select **Edit**.
1. Enter the required changes.
1. Click **Save**.

## Starting a trigger {params[number=1.4;position=prefix;anchor=alerting-triggers-start]}

If a trigger fires more than 100 times within 24 hours, it is automatically disabled. You will receive an email with recommendations.

The most common reason for frequent trigger firings is incorrect configuration. Before starting the trigger, [check](#alerting-triggers-add) that it is configured correctly.

To start a trigger:

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to **Monitoring → Alerting**.
1. Click ![more-icon](../../../../assets/more-icon.svg "inline") for the required trigger, select **Enable**, and confirm the action.

## Deleting a trigger {params[number=1.5;position=prefix;anchor=alerting-triggers-delete]}

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to **Monitoring → Alerting**.
1. Click ![more-icon](../../../../assets/more-icon.svg "inline") for the required trigger and select **Delete**.
1. Confirm the deletion.
