# Managing a virtual user key {params[number=1;position=prefix;anchor=ai-space-instructions-access-sa-keys]}

In VK AI Space, you can create, disable, enable, reissue, and delete a [virtual user](../../../concepts/api-keys#ai-space-concepts-api-keys) API key.

## Creating a virtual user API key {params[number=1.1;position=prefix;anchor=ai-space-instructions-access-sa-keys-create]}

A request with this key runs with the permissions of the virtual user itself. You cannot create a key for a disabled virtual user.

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
   
   
   

1. Click the project name in the page header and select the project you need in the **Projects** list.
1. Go to the **Project settings** section.
1. Go to the **Virtual users** tab.
1. Click the name of the virtual user.
1. Go to the **AI Space API keys** tab.
1. Click the **Create key** button.
1. Set the parameters:


   - **Name**: keep the suggested name or enter your own.

     Name requirements: 2 to 100 characters; letters, digits, a dot, and the characters `!`, `_`, `(`, `)`, `-`, `[`, `]`, `@`; no spaces.

   - (Optional) **Edit advanced settings**: when enabled, set the parameters:

     - **Description**: specify what the key is for.
     - **Expiration date**: select a date. The default term is 1 year, and the maximum is 100 years.

1. Click the **Create** button.
1. Copy the key.

   <warn>

   
   The generated API key is displayed only once.
   Save it in a secure place.
   

   </warn>

1. Click the **Close** button.


## Disabling a virtual user API key {params[number=1.2;position=prefix;anchor=ai-space-instructions-access-sa-keys-disable]}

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
   
   
   

1. Click the project name in the page header and select the project you need in the **Projects** list.
1. Go to the **Project settings** section.
1. Go to the **Virtual users** tab.
1. Click the name of the virtual user.
1. Go to the **AI Space API keys** tab.
1. Click ![](../../../../assets/more-icon.svg "inline") for the key you need and select **Disable**.
1. Confirm the action.

## Enabling a virtual user API key {params[number=1.3;position=prefix;anchor=ai-space-instructions-access-sa-keys-enable]}

A disabled key with an expired validity period cannot be enabled. It can only be [reissued](#ai-space-instructions-access-sa-keys-reissue) or [deleted](#ai-space-instructions-access-sa-keys-delete). If the keys were disabled together with the virtual user, enable each key separately after activating the virtual user.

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
   
   
   

1. Click the project name in the page header and select the project you need in the **Projects** list.
1. Go to the **Project settings** section.
1. Go to the **Virtual users** tab.
1. Click the name of the virtual user.
1. Go to the **AI Space API keys** tab.
1. Click ![](../../../../assets/more-icon.svg "inline") for the disabled key and select **Enable**.

## Reissuing a virtual user API key {params[number=1.4;position=prefix;anchor=ai-space-instructions-access-sa-keys-reissue]}

Reissuing replaces the key value with a new one. The old value stops working immediately — update it in all applications. The validity period starts over.

A disabled key with an unexpired validity period must be [enabled](#ai-space-instructions-access-sa-keys-enable) before reissuing. A disabled key with an expired validity period can be reissued without enabling.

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
   
   
   

1. Click the project name in the page header and select the project you need in the **Projects** list.
1. Go to the **Project settings** section.
1. Go to the **Virtual users** tab.
1. Click the name of the virtual user.
1. Go to the **AI Space API keys** tab.
1. Start reissuing in one of the following ways:

   - Click ![](../../../../assets/more-icon.svg "inline") for the key you need and select **Reissue**.
   - Open the key page and click the **Reissue** button.

1. Confirm the action.
1. Copy the new key value.

   <warn>

   
   The generated API key is displayed only once.
   Save it in a secure place.
   

   </warn>

1. Close the window.

## Deleting a virtual user API key {params[number=1.5;position=prefix;anchor=ai-space-instructions-access-sa-keys-delete]}

A deleted key stops working permanently. Deletion cannot be undone.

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
   
   
   

1. Click the project name in the page header and select the project you need in the **Projects** list.
1. Go to the **Project settings** section.
1. Go to the **Virtual users** tab.
1. Click the name of the virtual user.
1. Go to the **AI Space API keys** tab.
1. Start deletion in one of the following ways:

   - Click ![](../../../../assets/more-icon.svg "inline") for the key you need and select **Delete**.
   - Open the key page, click ![](../../../../assets/more-icon.svg "inline"), and select **Delete**.

1. Confirm the action.
