# {heading(Managing a personal key)[id=ai-space-instructions-access-personal-keys]}

In VK AI Space, you can view, create, disable, enable, reissue, and delete a {linkto(../../../concepts/api-keys#ai-space-concepts-api-keys)[text=personal API key]}.

## {heading(Viewing personal API key information)[id=ai-space-instructions-access-personal-keys-view]}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click your name in the page header and select **My keys**.
1. Go to the **AI Space API keys** tab.
1. Click the name of the key you need.

The key value is not displayed on the key page. It is shown only once, when the key is created or reissued.

## {heading(Creating a personal API key)[id=ai-space-instructions-access-personal-keys-create]}

A personal key works in all organization projects that you are a member of.
1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click your name in the page header and select **My keys**.
1. Go to the **AI Space API keys** tab.
1. Click the **Create key** button.
1. Set the parameters:

{include(../../../_includes/_api-keys.md)[tags=create-form]}

## {heading(Disabling a personal API key)[id=ai-space-instructions-access-personal-keys-disable]}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click your name in the page header and select **My keys**.
1. Go to the **AI Space API keys** tab.
1. Click ![](../../../../assets/more-icon.svg "inline") for the key you need and select **Disable**.
1. Confirm the action.

The organization owner and administrators can see users' personal keys without their values and can also disable them. If a user is removed from the organization, their personal keys are deleted.

## {heading(Enabling a personal API key)[id=ai-space-instructions-access-personal-keys-enable]}

A disabled key with an expired validity period cannot be enabled. It can only be {linkto(#ai-space-instructions-access-personal-keys-reissue)[text=reissued]} or {linkto(#ai-space-instructions-access-personal-keys-delete)[text=deleted]}.

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click your name in the page header and select **My keys**.
1. Go to the **AI Space API keys** tab.
1. Click ![](../../../../assets/more-icon.svg "inline") for the disabled key and select **Enable**.
1. Confirm the action.

The value of the enabled key does not change.

## {heading(Reissuing a personal API key)[id=ai-space-instructions-access-personal-keys-reissue]}

Reissuing replaces the key value with a new one. The old value stops working immediately — update it in all applications. The validity period starts over.

A disabled key with an unexpired validity period must be {linkto(#ai-space-instructions-access-personal-keys-enable)[text=enabled]} before reissuing. A disabled key with an expired validity period can be reissued without enabling.

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click your name in the page header and select **My keys**.
1. Go to the **AI Space API keys** tab.
1. Start reissuing in one of the following ways:

   - Click ![](../../../../assets/more-icon.svg "inline") for the key you need and select **Reissue**.
   - Click the key name and, on its page, click the **Reissue** button.

1. Confirm the action.
1. Copy the new key value.

   {note:warn}
   The generated API key is displayed only once.
   Save it in a secure place.
   {/note}

1. Close the window.

## {heading(Deleting a personal API key)[id=ai-space-instructions-access-personal-keys-delete]}

A deleted key stops working permanently. Deletion cannot be undone.

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click your name in the page header and select **My keys**.
1. Go to the **AI Space API keys** tab.
1. Start deletion in one of the following ways:

   - Click ![](../../../../assets/more-icon.svg "inline") for the key you need and select **Delete**.
   - Open the key page, click ![](../../../../assets/more-icon.svg "inline"), and select **Delete**.

1. Confirm the action.
