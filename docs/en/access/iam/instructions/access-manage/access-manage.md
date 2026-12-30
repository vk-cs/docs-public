Access control operations are available only to the following [roles](/en/access/iam/concepts/rolesandpermissions) of management console: owner, superadministrator and user Administrator (IAM). Viewing of project members is also available to the project administrator and viewer.

## Viewing project members {params[anchor=iam-access-manage-view-user]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Click on the user's name in the header of the page.
1. From the drop-down list, select **Manage access**.

Login, assigned roles and status are displayed for each member (**Yes** — the user has joined the project, **No** — the user did not accept the invitation sent to him).

</tabpanel>
</tabs>

## Viewing the roles involved in the project {params[anchor=iam-access-manage-view-role]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Click on the user's name in the header of the page, from the drop-down list, select **Manage access**.
1. On the access management page, go to the tab **Roles**.

    The project owner sees in the list all roles except his own, the superadministrator — everything except his own and the owner, the user administrator (IAM) — everything except his own, the owner and the superadministrator.

1. Click on the role to see who it was assigned to.

    The list shows all the members invited to the role, including those who did not accept the invitation.

</tabpanel>
</tabs>

## Inclusion of mandatory 2FA in the project {params[anchor=iam-access-manage-2fa]}

For security reasons, you can make two-factor authentication (2FA) mandatory for project members:

1. [Enable](/en/access/iam/instructions/manage-2fa) 2FA for your account, if it is not already enabled.
1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Click on the user's name in the header of the page, from the drop-down list, select **Manage access**.
1. On the access management page, enable the option **Mandatory two-factor authentication**.

The option can be turned on and off at any stage of the project's life.

## Inviting a new member to the project {params[anchor=iam-access-manage-invite-user]}

You can invite both a user who already has an account in VK Cloud, and an unregistered user.

If the user enters the project by invitation, he does not need to confirm the phone number and link the card.

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Click on the user's name in the header of the page, from the drop-down list, select **Manage access**.
1. On the access management page, click **Add member**.
1. Enter the email address of the member and select from the list the role you want to assign to him.

    The role of superadministrator can be assigned only by the project owner. The role of User Administrator (IAM) can be assigned only by the project owner or superadministrator. You cannot invite a member to the role of the project owner.

    If a member is assigned multiple roles, their permissions are summed up.

1. Click the **Add user** button.

</tabpanel>
</tabs>

An invitation will be sent to the specified email address, it is valid for 24 hours.

After [logging in to the project](/en/tools-for-using-services/account/instructions/project-invitation) the new member's status in the column **Activated** will change to **Yes**.

<info>



The member's email is not editable, and the invitation cannot be resent to it. If you have entered an incorrect email address or the invitation has expired, [delete](#iam-access-manage-delete-user) the member and invite him again.

</info>

## Changing member role {params[anchor=iam-access-manage-user-role-edit]}

A project member cannot change the role for:

- the owner of the project;
- myself;
- a member with the same role as himself.

Only the project owner can assign another role to the superadministrator.

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Click on the user's name in the header of the page, from the drop-down list, select **Manage access**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required project member and select **Edit**.
1. In the window that opens, specify the list of new roles in the field **User role**.

    At least one role should remain in the list.

1. Click the **Save changes** button.

</tabpanel>
</tabs>

## Deleting member {params[anchor=iam-access-manage-delete-user]}

The member cannot delete:

- the owner of the project;
- myself;
- a member with the same role as himself.

Only the project owner can delete the superadministrator.

<warn>



Do not delete service users whose names begin with `mpl_user_`. They are required for VK Data Platform services and are used to create and renew certificates.

Deleting these users will make the service inoperable.

</warn>

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



This is a group operation: if necessary, you can delete several members at once by selecting them using the checkboxes.

1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Click on the user's name in the header of the page, from the drop-down list, select **Manage access**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required project member and select **Delete**.
1. Confirm the deletion.

</tabpanel>
</tabs>
