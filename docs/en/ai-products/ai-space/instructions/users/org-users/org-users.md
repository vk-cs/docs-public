# {heading(Managing organization users)[id=ai-space-instructions-users-org]}

In VK AI Space, you can invite a user to an organization, revoke or resend an invitation, and remove a user from the organization.

## {heading(Adding a user to an organization)[id=ai-space-instructions-users-invite]}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click the project name in the page header and select **Organization settings**.
1. Go to the **Users** section.
1. Click the **Invite user** button.
1. In the **Email** field, specify an email address.
1. (Optional) Fill in the **First name** and **Last name** fields.
1. In the **Role in the organization** block, assign a {linkto(../../../concepts/roles#ai-space-concepts-roles-org)[text=role]} to the user. The `Member` role is selected by default; if necessary, change it to `Administrator`.
1. Click the **Invite** button. If the `Administrator` role is selected, confirm assigning the role.

Until the first login, the user has the `Invited` status. After the first login, the status changes to `Active`.

The user will receive an invitation email, {linkto(../../connect#ai-space-instructions-connect-invite)[text=follow the link in it]}, and set a password. A VK Tech ID account is not required for this. The user will join your organization; a separate organization will not be created for them.

Until the user logs in to the service, you can {linkto(#ai-space-instructions-users-invite-revoke)[text=revoke]} the invitation or {linkto(#ai-space-instructions-users-invite-resend)[text=resend it]}.

## {heading(Revoking an invitation)[id=ai-space-instructions-users-invite-revoke]}

You can revoke an invitation while the user has the `Invited` status. If the user has already logged in for the first time, the invitation cannot be revoked, but you can {linkto(#ai-space-instructions-users-remove)[text=remove the user]} from the organization.

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click the project name in the page header and select **Organization settings**.
1. Go to the **Users** section.
1. Click ![](../../../../assets/more-icon.svg "inline") for the user with the `Invited` status and select **Revoke invitation**.
1. Confirm the action.

The link in the email will stop working. To invite the user again, {linkto(#ai-space-instructions-users-invite)[text=send a new invitation]}.

## {heading(Resending an invitation)[id=ai-space-instructions-users-invite-resend]}

Resend the invitation if the user did not receive the email or lost it.

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click the project name in the page header and select **Organization settings**.
1. Go to the **Users** section.
1. Click ![](../../../../assets/more-icon.svg "inline") for the user with the `Invited` status and select **Resend invitation**.

The user will receive a new email. The link in the previous email will stop working.

## {heading(Removing a user from the organization)[id=ai-space-instructions-users-remove]}

You cannot remove a user with the `Invited` status, but you can {linkto(#ai-space-instructions-users-invite-revoke)[text=revoke the invitation]}. You cannot remove yourself or the organization owner.

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click the project name in the page header and select **Organization settings**.
1. Go to the **Users** section.
1. Click the user's name.
1. On the **Projects** tab, check whether there are projects where the user has the `Owner` role. If there are such projects, {linkto(../../access/project-transfer#ai-space-instructions-access-project-transfer)[text=transfer ownership]} of each of them to another project user.

   As long as the user owns at least one project, the service will not remove them from the organization and will prompt you to transfer ownership first.

1. Return to the **Users** section.
1. Click ![](../../../../assets/more-icon.svg "inline") for the user and select **Delete from organization**.
1. Confirm the action.

After the removal, the personal API keys of this user are deleted. You can restore a user only by sending a new invitation.
