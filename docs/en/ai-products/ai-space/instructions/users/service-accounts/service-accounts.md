# {heading(Managing virtual users)[id=ai-space-instructions-users-sa]}

In VK AI Space, you can create a project {linkto(../../../concepts/organization#ai-space-concepts-organization-users)[text=virtual user]}, view the virtual users of the organization, and disable, enable, or delete a virtual user. The {linkto(../../../concepts/roles#ai-space-concepts-roles)[text=project owner and administrators]}, as well as organization administrators, can create and manage virtual users.

## {heading(Creating a project virtual user)[id=ai-space-instructions-users-sa-create]}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click the project name in the page header and, in the **Projects** list, select the desired project.
1. In the **Project settings** section, go to the **Virtual users** tab.
1. Click the **Create user** button.
1. Set the parameters:

   - **Name**: enter a name for the virtual user, for example, the name of the system that will send requests.
   - (Optional) **Description**: specify what the virtual user is for.
   - **Role**: select the role of the virtual user in the project. The default role is `Member`.

1. Click the **Create** button.

To allow the virtual user to send requests to models, {linkto(../../access/sa-keys#ai-space-instructions-access-sa-keys-create)[text=create an API key for it]}.

## {heading(Viewing virtual users)[id=ai-space-instructions-users-sa-list]}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. View information about virtual users:

   {tabs}

   {tab(Organization settings)}

   The organization settings bring together the virtual users of all projects. The list is available to the organization owner and administrators.

   1. Click the project name in the page header and select **Organization settings**.
   1. Go to the **Virtual users** section.
   1. (Optional) Find the desired virtual user in the list.

   {/tab}

   {tab(Project settings)}

   1. Click the project name in the page header and, in the **Projects** list, select the desired project.
   1. In the **Project settings** section, go to the **Virtual users** tab.
   1. (Optional) Find the desired virtual user in the list.

   {/tab}

   {/tabs}

The {linkto(../../billing/limits#ai-space-instructions-billing-limits-sa)[text=virtual user limit]} is set separately. To view spending for a period, go to the {linkto(../../billing/statistics#ai-space-instructions-billing-statistics-view)[text=statistics]} on the **By virtual users** tab.

## {heading(Disabling a virtual user)[id=ai-space-instructions-users-sa-disable]}

The API keys of a disabled virtual user do not accept requests.

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Disable the virtual user account:

   {tabs}

   {tab(Organization settings)}

   1. Click the project name in the page header and select **Organization settings**.
   1. Go to the **Virtual users** section.
   1. Click ![](../../../../assets/more-icon.svg "inline") for the desired virtual user and select **Disable**.
   1. Confirm the action.

   {/tab}

   {tab(Project settings)}

   1. Click the project name in the page header and, in the **Projects** list, select the desired project.
   1. In the **Project settings** section, go to the **Virtual users** tab.
   1. Click ![](../../../../assets/more-icon.svg "inline") for the desired virtual user and select **Disable**.
   1. Confirm the action.

   {/tab}

   {/tabs}

## {heading(Enabling a virtual user)[id=ai-space-instructions-users-sa-enable]}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Enable the virtual user account:

   {tabs}

   {tab(Organization settings)}

   1. Click the project name in the page header and select **Organization settings**.
   1. Go to the **Virtual users** section.
   1. Click ![](../../../../assets/more-icon.svg "inline") for the disabled virtual user and select **Activate**.

   {/tab}

   {tab(Project settings)}

   1. Click the project name in the page header and, in the **Projects** list, select the desired project.
   1. In the **Project settings** section, go to the **Virtual users** tab.
   1. Click ![](../../../../assets/more-icon.svg "inline") for the disabled virtual user and select **Activate**.

   {/tab}

   {/tabs}

API keys that were disabled together with the virtual user remain disabled after the user is enabled. {linkto(../../access/sa-keys#ai-space-instructions-access-sa-keys-enable)[text=Enable them separately]}.

## {heading(Deleting a virtual user)[id=ai-space-instructions-users-sa-delete]}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click the project name in the page header and, in the **Projects** list, select the desired project.
1. In the **Project settings** section, go to the **Virtual users** tab.
1. Click ![](../../../../assets/more-icon.svg "inline") for the virtual user and select **Delete**.
1. Confirm the action.

After deletion, all API keys of the virtual user stop working, and integrations that use them can no longer send requests to models. If you only need to stop the keys temporarily, {linkto(#ai-space-instructions-users-sa-disable)[text=disable the virtual user]} instead of deleting it.