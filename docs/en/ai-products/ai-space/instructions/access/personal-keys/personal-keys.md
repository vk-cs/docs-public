# Managing a personal key {params[number=1;position=prefix;anchor=ai-space-instructions-access-personal-keys]}

In VK AI Space, you can view, create, disable, enable, reissue, and delete a [personal API key](../../../concepts/api-keys#ai-space-concepts-api-keys).

## Viewing personal API key information {params[number=1.1;position=prefix;anchor=ai-space-instructions-access-personal-keys-view]}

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
   
   
   

1. Click your name in the page header and select **My keys**.
1. Go to the **AI Space API keys** tab.
1. Click the name of the key you need.

The key value is not displayed on the key page. It is shown only once, when the key is created or reissued.

## Creating a personal API key {params[number=1.2;position=prefix;anchor=ai-space-instructions-access-personal-keys-create]}

A personal key works in all organization projects that you are a member of.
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
   
   
   

1. Click your name in the page header and select **My keys**.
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


## Disabling a personal API key {params[number=1.3;position=prefix;anchor=ai-space-instructions-access-personal-keys-disable]}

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
   
   
   

1. Click your name in the page header and select **My keys**.
1. Go to the **AI Space API keys** tab.
1. Click ![](../../../../assets/more-icon.svg "inline") for the key you need and select **Disable**.
1. Confirm the action.

The organization owner and administrators can see users' personal keys without their values and can also disable them. If a user is removed from the organization, their personal keys are deleted.

## Enabling a personal API key {params[number=1.4;position=prefix;anchor=ai-space-instructions-access-personal-keys-enable]}

A disabled key with an expired validity period cannot be enabled. It can only be [reissued](#ai-space-instructions-access-personal-keys-reissue) or [deleted](#ai-space-instructions-access-personal-keys-delete).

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
   
   
   

1. Click your name in the page header and select **My keys**.
1. Go to the **AI Space API keys** tab.
1. Click ![](../../../../assets/more-icon.svg "inline") for the disabled key and select **Enable**.
1. Confirm the action.

The value of the enabled key does not change.

## Reissuing a personal API key {params[number=1.5;position=prefix;anchor=ai-space-instructions-access-personal-keys-reissue]}

Reissuing replaces the key value with a new one. The old value stops working immediately — update it in all applications. The validity period starts over.

A disabled key with an unexpired validity period must be [enabled](#ai-space-instructions-access-personal-keys-enable) before reissuing. A disabled key with an expired validity period can be reissued without enabling.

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
   
   
   

1. Click your name in the page header and select **My keys**.
1. Go to the **AI Space API keys** tab.
1. Start reissuing in one of the following ways:

   - Click ![](../../../../assets/more-icon.svg "inline") for the key you need and select **Reissue**.
   - Click the key name and, on its page, click the **Reissue** button.

1. Confirm the action.
1. Copy the new key value.

   <warn>

   
   The generated API key is displayed only once.
   Save it in a secure place.
   

   </warn>

1. Close the window.

## Deleting a personal API key {params[number=1.6;position=prefix;anchor=ai-space-instructions-access-personal-keys-delete]}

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
   
   
   

1. Click your name in the page header and select **My keys**.
1. Go to the **AI Space API keys** tab.
1. Start deletion in one of the following ways:

   - Click ![](../../../../assets/more-icon.svg "inline") for the key you need and select **Delete**.
   - Open the key page, click ![](../../../../assets/more-icon.svg "inline"), and select **Delete**.

1. Confirm the action.
