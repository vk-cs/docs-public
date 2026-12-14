# {heading(Managing a virtual user key)[id=ai-space-instructions-access-sa-keys]}

In VK AI Space, you can create, disable, enable, reissue, and delete a {linkto(../../../concepts/api-keys#ai-space-concepts-api-keys)[text=virtual user]} API key.

## {heading(Creating a virtual user API key)[id=ai-space-instructions-access-sa-keys-create]}

A request with this key runs with the permissions of the virtual user itself. You cannot create a key for a disabled virtual user.

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click the project name in the page header and select the project you need in the **Projects** list.
1. Go to the **Project settings** section.
1. Go to the **Virtual users** tab.
1. Click the name of the virtual user.
1. Go to the **AI Space API keys** tab.
1. Click the **Create key** button.
1. Set the parameters:

{include(../../../_includes/_api-keys.md)[tags=create-form]}

## {heading(Disabling a virtual user API key)[id=ai-space-instructions-access-sa-keys-disable]}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click the project name in the page header and select the project you need in the **Projects** list.
1. Go to the **Project settings** section.
1. Go to the **Virtual users** tab.
1. Click the name of the virtual user.
1. Go to the **AI Space API keys** tab.
1. Click ![](../../../../assets/more-icon.svg "inline") for the key you need and select **Disable**.
1. Confirm the action.

## {heading(Enabling a virtual user API key)[id=ai-space-instructions-access-sa-keys-enable]}

A disabled key with an expired validity period cannot be enabled. It can only be {linkto(#ai-space-instructions-access-sa-keys-reissue)[text=reissued]} or {linkto(#ai-space-instructions-access-sa-keys-delete)[text=deleted]}. If the keys were disabled together with the virtual user, enable each key separately after activating the virtual user.

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click the project name in the page header and select the project you need in the **Projects** list.
1. Go to the **Project settings** section.
1. Go to the **Virtual users** tab.
1. Click the name of the virtual user.
1. Go to the **AI Space API keys** tab.
1. Click ![](../../../../assets/more-icon.svg "inline") for the disabled key and select **Enable**.

## {heading(Reissuing a virtual user API key)[id=ai-space-instructions-access-sa-keys-reissue]}

Reissuing replaces the key value with a new one. The old value stops working immediately — update it in all applications. The validity period starts over.

A disabled key with an unexpired validity period must be {linkto(#ai-space-instructions-access-sa-keys-enable)[text=enabled]} before reissuing. A disabled key with an expired validity period can be reissued without enabling.

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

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

   {note:warn}
   The generated API key is displayed only once.
   Save it in a secure place.
   {/note}

1. Close the window.

## {heading(Deleting a virtual user API key)[id=ai-space-instructions-access-sa-keys-delete]}

A deleted key stops working permanently. Deletion cannot be undone.

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click the project name in the page header and select the project you need in the **Projects** list.
1. Go to the **Project settings** section.
1. Go to the **Virtual users** tab.
1. Click the name of the virtual user.
1. Go to the **AI Space API keys** tab.
1. Start deletion in one of the following ways:

   - Click ![](../../../../assets/more-icon.svg "inline") for the key you need and select **Delete**.
   - Open the key page, click ![](../../../../assets/more-icon.svg "inline"), and select **Delete**.

1. Confirm the action.
