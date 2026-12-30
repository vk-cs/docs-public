# Managing organization users {params[number=1;position=prefix;anchor=ai-space-instructions-users-org]}

In VK AI Space, you can invite a user to an organization, revoke or resend an invitation, and remove a user from the organization.

## Adding a user to an organization {params[number=1.1;position=prefix;anchor=ai-space-instructions-users-invite]}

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
1. Go to the **Users** section.
1. Click the **Invite user** button.
1. In the **Email** field, specify an email address.
1. (Optional) Fill in the **First name** and **Last name** fields.
1. In the **Role in the organization** block, assign a [role](../../../concepts/roles#ai-space-concepts-roles-org) to the user. The `Member` role is selected by default; if necessary, change it to `Administrator`.
1. Click the **Invite** button. If the `Administrator` role is selected, confirm assigning the role.

Until the first login, the user has the `Invited` status. After the first login, the status changes to `Active`.

The user will receive an invitation email, [follow the link in it](../../connect#ai-space-instructions-connect-invite), and set a password. A VK Tech ID account is not required for this. The user will join your organization; a separate organization will not be created for them.

Until the user logs in to the service, you can [revoke](#ai-space-instructions-users-invite-revoke) the invitation or [resend it](#ai-space-instructions-users-invite-resend).

## Revoking an invitation {params[number=1.2;position=prefix;anchor=ai-space-instructions-users-invite-revoke]}

You can revoke an invitation while the user has the `Invited` status. If the user has already logged in for the first time, the invitation cannot be revoked, but you can [remove the user](#ai-space-instructions-users-remove) from the organization.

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
1. Go to the **Users** section.
1. Click ![](../../../../assets/more-icon.svg "inline") for the user with the `Invited` status and select **Revoke invitation**.
1. Confirm the action.

The link in the email will stop working. To invite the user again, [send a new invitation](#ai-space-instructions-users-invite).

## Resending an invitation {params[number=1.3;position=prefix;anchor=ai-space-instructions-users-invite-resend]}

Resend the invitation if the user did not receive the email or lost it.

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
1. Go to the **Users** section.
1. Click ![](../../../../assets/more-icon.svg "inline") for the user with the `Invited` status and select **Resend invitation**.

The user will receive a new email. The link in the previous email will stop working.

## Removing a user from the organization {params[number=1.4;position=prefix;anchor=ai-space-instructions-users-remove]}

You cannot remove a user with the `Invited` status, but you can [revoke the invitation](#ai-space-instructions-users-invite-revoke). You cannot remove yourself or the organization owner.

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
1. Go to the **Users** section.
1. Click the user's name.
1. On the **Projects** tab, check whether there are projects where the user has the `Owner` role. If there are such projects, [transfer ownership](../../access/project-transfer#ai-space-instructions-access-project-transfer) of each of them to another project user.

   As long as the user owns at least one project, the service will not remove them from the organization and will prompt you to transfer ownership first.

1. Return to the **Users** section.
1. Click ![](../../../../assets/more-icon.svg "inline") for the user and select **Delete from organization**.
1. Confirm the action.

After the removal, the personal API keys of this user are deleted. You can restore a user only by sending a new invitation.
