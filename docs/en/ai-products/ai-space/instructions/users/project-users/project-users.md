# {heading(Managing project users)[id=ai-space-instructions-users-project]}

In VK AI Space, you can add a user to a project and remove them from it. Only users who are already members of the organization can be added to a project. Before adding a user, make sure that they have been {linkto(../org-users#ai-space-instructions-users-invite)[text=added to the organization]}.

## {heading(Adding a user to a project)[id=ai-space-instructions-users-add-to-project]}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Add a user to the project:

   {tabs}

   {tab(Organization settings)}

   1. Click the project name in the page header and select **Organization settings**.
   1. Go to the **Projects** section.
   1. Click the project name.
   1. On the **Users** tab, click the **Add user** button.
   1. Set the parameters:

      - **Organization users**: find the user by name or email in the list.
      - **Role in project**: select the {linkto(../../../concepts/roles#ai-space-concepts-roles-project)[text=user's role in the project]}:

        - `Administrator` — manages the project, its settings, users, and API keys.

          If the `Administrator` role is selected, confirm assigning the role.

        - `Member` — works with models and their own API keys; cannot change the project settings.

      - **Spending limits**: enter the amounts in the **24 hours**, **7 days**, and **30 days** fields — these are the limits for a calendar day, week, and month. The limits restrict the user's total spending across all projects of the organization. An empty field means that there are no limits.

   1. Click the **Add** button.

   {/tab}

   {tab(Project settings)}

   1. Click the project name in the page header and, in the **Projects** list, select the desired project.
   1. In the **Project settings** section, go to the **Users** tab.
   1. Click the **Add user** button.
   1. Set the parameters:

      - **Organization users**: find the user by name or email in the list.
      - **Role in project**: select the {linkto(../../../concepts/roles#ai-space-concepts-roles-project)[text=user's role in the project]}:

        - `Administrator` — manages the project, its settings, users, and API keys.

          If the `Administrator` role is selected, confirm assigning the role.

        - `Member` — works with models and their own API keys; cannot change the project settings.

   1. Click the **Add** button.

   {/tab}

   {/tabs}

## {heading(Removing a user from a project)[id=ai-space-instructions-users-remove-from-project]}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Remove a user from the project:

   {tabs}

   {tab(Organization settings)}

   1. Click the project name in the page header and select **Organization settings**.
   1. Go to the **Projects** section.
   1. Click the project name.
   1. If you are removing the {linkto(../../../concepts/roles#ai-space-concepts-roles-project-owner)[text=project owner]} — the user with the `Owner` role on the **Users** tab — first transfer ownership to another user of the project:

      {include(../../../_includes/_project-transfer.md)[tags=transfer-org]}

   1. On the **Users** tab, click ![](../../../../assets/more-icon.svg "inline") for the desired user and select **Remove from project**.
   1. Confirm the action.

   {/tab}

   {tab(Project settings)}

   1. Click the project name in the page header and, in the **Projects** list, select the desired project.
   1. In the **Project settings** section, go to the **Users** tab.
   1. If you are removing the {linkto(../../../concepts/roles#ai-space-concepts-roles-project-owner)[text=project owner]} — the user with the `Owner` role — first transfer ownership to another user of the project:

      {include(../../../_includes/_project-transfer.md)[tags=transfer-project]}

      Ownership is transferred when the new owner confirms the transfer using the link. Until then, the previous owner cannot be removed.

   1. Click ![](../../../../assets/more-icon.svg "inline") for the desired user and select **Delete**.
   1. Confirm the action.

   {/tab}

   {/tabs}

The user will remain in the organization but will be removed from the project.
