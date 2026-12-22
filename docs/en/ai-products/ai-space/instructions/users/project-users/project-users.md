# Managing project users {params[number=1;position=prefix;anchor=ai-space-instructions-users-project]}

In VK AI Space, you can add a user to a project and remove them from it. Only users who are already members of the organization can be added to a project. Before adding a user, make sure that they have been [added to the organization](../org-users#ai-space-instructions-users-invite).

## Adding a user to a project {params[number=1.1;position=prefix;anchor=ai-space-instructions-users-add-to-project]}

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
   
   
   

1. Add a user to the project:

   <tabs>
   <tablist>
   <tab>Organization settings</tab>
   <tab>Project settings</tab>
   </tablist>
   <tabpanel>
   
   

   1. Click the project name in the page header and select **Organization settings**.
   1. Go to the **Projects** section.
   1. Click the project name.
   1. On the **Users** tab, click the **Add user** button.
   1. Set the parameters:

      - **Organization users**: find the user by name or email in the list.
      - **Role in project**: select the [user's role in the project](../../../concepts/roles#ai-space-concepts-roles-project):

        - `Administrator` — manages the project, its settings, users, and API keys.

          If the `Administrator` role is selected, confirm assigning the role.

        - `Member` — works with models and their own API keys; cannot change the project settings.

      - **Spending limits**: enter the amounts in the **24 hours**, **7 days**, and **30 days** fields — these are the limits for a calendar day, week, and month. The limits restrict the user's total spending across all projects of the organization. An empty field means that there are no limits.

   1. Click the **Add** button.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Click the project name in the page header and, in the **Projects** list, select the desired project.
   1. In the **Project settings** section, go to the **Users** tab.
   1. Click the **Add user** button.
   1. Set the parameters:

      - **Organization users**: find the user by name or email in the list.
      - **Role in project**: select the [user's role in the project](../../../concepts/roles#ai-space-concepts-roles-project):

        - `Administrator` — manages the project, its settings, users, and API keys.

          If the `Administrator` role is selected, confirm assigning the role.

        - `Member` — works with models and their own API keys; cannot change the project settings.

   1. Click the **Add** button.

   
   
   </tabpanel>
   </tabs>

## Removing a user from a project {params[number=1.2;position=prefix;anchor=ai-space-instructions-users-remove-from-project]}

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
   
   
   

1. Remove a user from the project:

   <tabs>
   <tablist>
   <tab>Organization settings</tab>
   <tab>Project settings</tab>
   </tablist>
   <tabpanel>
   
   

   1. Click the project name in the page header and select **Organization settings**.
   1. Go to the **Projects** section.
   1. Click the project name.
   1. If you are removing the [project owner](../../../concepts/roles#ai-space-concepts-roles-project-owner) — the user with the `Owner` role on the **Users** tab — first transfer ownership to another user of the project:

      
      1. On the **Users** tab, click ![](../../../../assets/more-icon.svg "inline") for the project owner and select **Transfer ownership**.
      1. In the **Transfer project ownership** window, set the parameters:
      
         - **New owner**: select a project user.
         - **Previous owner's role**: select the role in which the previous owner will remain in the project.
      
      1. Click the **Transfer ownership** button.
      
      
      

   1. On the **Users** tab, click ![](../../../../assets/more-icon.svg "inline") for the desired user and select **Remove from project**.
   1. Confirm the action.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Click the project name in the page header and, in the **Projects** list, select the desired project.
   1. In the **Project settings** section, go to the **Users** tab.
   1. If you are removing the [project owner](../../../concepts/roles#ai-space-concepts-roles-project-owner) — the user with the `Owner` role — first transfer ownership to another user of the project:

      
      
      1. Click ![](../../../../assets/more-icon.svg "inline") for the project owner and select **Transfer ownership**.
      1. Select the new owner and click the **Transfer ownership** button.
      
      

      Ownership is transferred when the new owner confirms the transfer using the link. Until then, the previous owner cannot be removed.

   1. Click ![](../../../../assets/more-icon.svg "inline") for the desired user and select **Delete**.
   1. Confirm the action.

   
   
   </tabpanel>
   </tabs>

The user will remain in the organization but will be removed from the project.
