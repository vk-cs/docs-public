# Managing spending limits {params[number=1;position=prefix;anchor=ai-space-instructions-billing-limits]}

In VK AI Space, you can view your spending limit and set [spending limits](../../../concepts/billing#ai-space-concepts-balance-control) for the organization, projects, users, and virtual users. A limit is an amount in rubles that is set separately for a calendar day, week, and month. Periods are calculated in Moscow time. Spending resets at 00:00 Moscow time (UTC+3).

Only the [organization owner and administrators](../../../concepts/roles#ai-space-concepts-roles-org) can set spending limits, including default limits for new projects and users. Project owners and administrators do not set spending limits.

## Viewing your own limit {params[number=1.1;position=prefix;anchor=ai-space-instructions-billing-limits-own]}

Every user of the organization can see their own limit.

1. Log in to VK AI Space:

   
   <tabs>
   <tablist>
   <tab>Management console</tab>
   <tab>By link</tab>
   </tablist>
   <tabpanel>
   
   
   
   1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
   1. Go to the **AI Space** section.
   1. In the model catalog card, click the **Go to** button.
   1. Log in with VK Tech ID.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Follow the VK AI Space link.
   1. Enter the email address and the password that you set on your first login.
   
   
   
   </tabpanel>
   </tabs>
   
   
   

1. Click your name in the page header.

The **My limit** block shows the amount you have spent in the current month and your monthly spending limit. If no limit is set, **Unlimited** is displayed.

For detailed spending by projects and models, see your [personal statistics](../statistics#ai-space-instructions-billing-statistics-personal).

## Setting the organization limit {params[number=1.2;position=prefix;anchor=ai-space-instructions-billing-limits-org]}

The organization limit restricts the total spending of all organization projects. If you set a limit lower than the amount already spent, requests start being rejected immediately. The organization owner and administrators can set the limit.

1. Log in to VK AI Space:

   
   <tabs>
   <tablist>
   <tab>Management console</tab>
   <tab>By link</tab>
   </tablist>
   <tabpanel>
   
   
   
   1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
   1. Go to the **AI Space** section.
   1. In the model catalog card, click the **Go to** button.
   1. Log in with VK Tech ID.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Follow the VK AI Space link.
   1. Enter the email address and the password that you set on your first login.
   
   
   
   </tabpanel>
   </tabs>
   
   
   

1. Click the project name in the page header and select **Organization settings**.
1. Go to the **General** section.
1. Go to the **Limits** tab.
1. In the **Organization limit** block, enter the amounts in the **24 hours**, **7 days**, and **30 days** fields. To remove the restriction, clear the field.
1. Save the changes.

## Setting limits for new projects and users {params[number=1.3;position=prefix;anchor=ai-space-instructions-billing-limits-defaults]}

Default limits do not apply to already existing projects and users. The organization owner and administrators can set default limits.

1. Log in to VK AI Space:

   
   <tabs>
   <tablist>
   <tab>Management console</tab>
   <tab>By link</tab>
   </tablist>
   <tabpanel>
   
   
   
   1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
   1. Go to the **AI Space** section.
   1. In the model catalog card, click the **Go to** button.
   1. Log in with VK Tech ID.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Follow the VK AI Space link.
   1. Enter the email address and the password that you set on your first login.
   
   
   
   </tabpanel>
   </tabs>
   
   
   

1. Click the project name in the page header and select **Organization settings**.
1. Go to the **General** section.
1. Go to the **Limits** tab.
1. Set the parameters:

   - **Limits for new projects**: enter the amounts in the **24 hours**, **7 days**, and **30 days** fields. The limits will apply to projects created after the settings are saved.
   - **Limits for new users**: enter the amounts in the **24 hours**, **7 days**, and **30 days** fields. The limits will apply to users invited after the settings are saved.

1. Save the changes.

## Setting a project limit {params[number=1.4;position=prefix;anchor=ai-space-instructions-billing-limits-project]}

The project limit applies to requests from all users and virtual users in this project. The organization owner and administrators can set the limit. This action is not available to the project owner and project administrators.

1. Log in to VK AI Space:

   
   <tabs>
   <tablist>
   <tab>Management console</tab>
   <tab>By link</tab>
   </tablist>
   <tabpanel>
   
   
   
   1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
   1. Go to the **AI Space** section.
   1. In the model catalog card, click the **Go to** button.
   1. Log in with VK Tech ID.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Follow the VK AI Space link.
   1. Enter the email address and the password that you set on your first login.
   
   
   
   </tabpanel>
   </tabs>
   
   
   

1. Click the project name in the page header and select **Organization settings**.
1. Go to the **Projects** section.
1. Click the project name.
1. Go to the **Quotas and limits** tab.
1. In the **Spending limits** card, enter the amounts in the **24 hours**, **7 days**, and **30 days** fields. To remove the restriction, clear the field.
1. Save the changes.

## Setting a user limit {params[number=1.5;position=prefix;anchor=ai-space-instructions-billing-limits-user]}

The user limit restricts the user's total spending across all organization projects, both through personal API keys and through the interface. When the limit is exhausted, the user's requests are rejected. The organization owner and administrators can set the limit.

1. Log in to VK AI Space:

   
   <tabs>
   <tablist>
   <tab>Management console</tab>
   <tab>By link</tab>
   </tablist>
   <tabpanel>
   
   
   
   1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
   1. Go to the **AI Space** section.
   1. In the model catalog card, click the **Go to** button.
   1. Log in with VK Tech ID.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Follow the VK AI Space link.
   1. Enter the email address and the password that you set on your first login.
   
   
   
   </tabpanel>
   </tabs>
   
   
   

1. Open the **Users** section in one of the following ways:

   - Click the project name in the page header and select **Organization settings**. Go to the **Users** section.
   - Click the balance amount in the page header and select **User limits**.

1. Open the **Spending limits** window in one of the following ways:

   - Click ![](../../../../assets/more-icon.svg "inline") for the user you need and select **Edit limits**.
   - Click the user's name, go to the **Limits and spending** tab, and click the **Edit** button.

1. Enter the amounts in the **24 hours**, **7 days**, and **30 days** fields. To remove a limit, clear the field and confirm the action.
1. Save the changes.

## Setting a virtual user limit {params[number=1.6;position=prefix;anchor=ai-space-instructions-billing-limits-sa]}

The virtual user limit applies to all requests made with its API keys. The organization owner and administrators can set the limit. This action is not available to the project owner and project administrators.

1. Log in to VK AI Space:

   
   <tabs>
   <tablist>
   <tab>Management console</tab>
   <tab>By link</tab>
   </tablist>
   <tabpanel>
   
   
   
   1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
   1. Go to the **AI Space** section.
   1. In the model catalog card, click the **Go to** button.
   1. Log in with VK Tech ID.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Follow the VK AI Space link.
   1. Enter the email address and the password that you set on your first login.
   
   
   
   </tabpanel>
   </tabs>
   
   
   

1. Click the project name in the page header and select **Organization settings**.
1. Go to the **Virtual users** section.
1. Click ![](../../../../assets/more-icon.svg "inline") for the virtual user you need and select **Edit limits**.
1. Enter the amounts in the **24 hours**, **7 days**, and **30 days** fields. To remove the restriction, clear the field.
1. Save the changes.
