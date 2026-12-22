# Notification channels {params[number=1;position=prefix;anchor=alerting-notification]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Creating a notification channel {params[number=1.1;position=prefix;anchor=alerting-notification-add]}

To receive incident notifications, you need to configure a notification channel. A notification channel contains information about the recipient and delivery methods.

<info>


You can specify multiple notification channels. A single channel can be reused in multiple triggers.

</info>

To create a notification channel:

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Navigate to the **Monitoring → Alerting** section.
1. Open the **Notification channels** tab.
1. Click **Add**.
1. Configure the notification channel parameters:

   - **Channel name**: enter a name for the channel.
   - **Notification type**: select the `Email` or `SMS` option.
   
   - **Recipient**: enter the email address or phone number of the notification recipient.

1. Click **Create channel**.

## Editing a notification channel {params[number=1.2;position=prefix;anchor=alerting-notification-edit]}

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Navigate to the **Monitoring → Alerting** section.
1. Open the **Notification channels** tab.
1. Click ![more-icon](../../../../assets/more-icon.svg "inline") for the desired channel and select **Edit**.
1. Make the necessary changes.
1. Click **Save channel**.

## Deleting a notification channel {params[number=1.3;position=prefix;anchor=alerting-notification-delete]}

<info>


Before deleting a channel, [delete](../triggers#alerting-triggers-delete) all triggers associated with it.

</info>

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Navigate to the **Monitoring → Alerting** section.
1. Open the **Notification channels** tab.
1. Click ![more-icon](../../../../assets/more-icon.svg "inline") for the desired channel and select **Delete**.
1. Confirm the deletion.
