# Managing virtual users {params[number=1;position=prefix;anchor=ai-space-instructions-users-sa]}

In VK AI Space, you can create a project [virtual user](../../../concepts/organization#ai-space-concepts-organization-users), view the virtual users of the organization, and disable, enable, or delete a virtual user. The [project owner and administrators](../../../concepts/roles#ai-space-concepts-roles), as well as organization administrators, can create and manage virtual users.

## Creating a project virtual user {params[number=1.1;position=prefix;anchor=ai-space-instructions-users-sa-create]}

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
   
   
   

1. Click the project name in the page header and, in the **Projects** list, select the desired project.
1. In the **Project settings** section, go to the **Virtual users** tab.
1. Click the **Create user** button.
1. Set the parameters:

   - **Name**: enter a name for the virtual user, for example, the name of the system that will send requests.
   - (Optional) **Description**: specify what the virtual user is for.
   - **Role**: select the role of the virtual user in the project. The default role is `Member`.

1. Click the **Create** button.

To allow the virtual user to send requests to models, [create an API key for it](../../access/sa-keys#ai-space-instructions-access-sa-keys-create).

## Viewing virtual users {params[number=1.2;position=prefix;anchor=ai-space-instructions-users-sa-list]}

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
   
   
   

1. View information about virtual users:

   <tabs>
   <tablist>
   <tab>Organization settings</tab>
   <tab>Project settings</tab>
   </tablist>
   <tabpanel>
   
   

   The organization settings bring together the virtual users of all projects. The list is available to the organization owner and administrators.

   1. Click the project name in the page header and select **Organization settings**.
   1. Go to the **Virtual users** section.
   1. (Optional) Find the desired virtual user in the list.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Click the project name in the page header and, in the **Projects** list, select the desired project.
   1. In the **Project settings** section, go to the **Virtual users** tab.
   1. (Optional) Find the desired virtual user in the list.

   
   
   </tabpanel>
   </tabs>

The [virtual user limit](../../billing/limits#ai-space-instructions-billing-limits-sa) is set separately. To view spending for a period, go to the [statistics](../../billing/statistics#ai-space-instructions-billing-statistics-view) on the **By virtual users** tab.

## Disabling a virtual user {params[number=1.3;position=prefix;anchor=ai-space-instructions-users-sa-disable]}

The API keys of a disabled virtual user do not accept requests.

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
   
   
   

1. Disable the virtual user account:

   <tabs>
   <tablist>
   <tab>Organization settings</tab>
   <tab>Project settings</tab>
   </tablist>
   <tabpanel>
   
   

   1. Click the project name in the page header and select **Organization settings**.
   1. Go to the **Virtual users** section.
   1. Click ![](../../../../assets/more-icon.svg "inline") for the desired virtual user and select **Disable**.
   1. Confirm the action.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Click the project name in the page header and, in the **Projects** list, select the desired project.
   1. In the **Project settings** section, go to the **Virtual users** tab.
   1. Click ![](../../../../assets/more-icon.svg "inline") for the desired virtual user and select **Disable**.
   1. Confirm the action.

   
   
   </tabpanel>
   </tabs>

## Enabling a virtual user {params[number=1.4;position=prefix;anchor=ai-space-instructions-users-sa-enable]}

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
   
   
   

1. Enable the virtual user account:

   <tabs>
   <tablist>
   <tab>Organization settings</tab>
   <tab>Project settings</tab>
   </tablist>
   <tabpanel>
   
   

   1. Click the project name in the page header and select **Organization settings**.
   1. Go to the **Virtual users** section.
   1. Click ![](../../../../assets/more-icon.svg "inline") for the disabled virtual user and select **Activate**.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Click the project name in the page header and, in the **Projects** list, select the desired project.
   1. In the **Project settings** section, go to the **Virtual users** tab.
   1. Click ![](../../../../assets/more-icon.svg "inline") for the disabled virtual user and select **Activate**.

   
   
   </tabpanel>
   </tabs>

API keys that were disabled together with the virtual user remain disabled after the user is enabled. [Enable them separately](../../access/sa-keys#ai-space-instructions-access-sa-keys-enable).

## Deleting a virtual user {params[number=1.5;position=prefix;anchor=ai-space-instructions-users-sa-delete]}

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
   
   
   

1. Click the project name in the page header and, in the **Projects** list, select the desired project.
1. In the **Project settings** section, go to the **Virtual users** tab.
1. Click ![](../../../../assets/more-icon.svg "inline") for the virtual user and select **Delete**.
1. Confirm the action.

After deletion, all API keys of the virtual user stop working, and integrations that use them can no longer send requests to models. If you only need to stop the keys temporarily, [disable the virtual user](#ai-space-instructions-users-sa-disable) instead of deleting it.