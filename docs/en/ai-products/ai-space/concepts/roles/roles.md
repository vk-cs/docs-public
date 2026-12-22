# Access management {params[number=1;position=prefix;anchor=ai-space-concepts-roles]}

<info>


Access in VK AI Space is defined by its own role-based model for the organization and project. The service does not use VK Cloud IAM roles and permissions.

</info>

Roles in VK AI Space are predefined sets of permissions. They determine which actions a user can perform in the [organization and project](../organization#ai-space-concepts-organization): manage staff and finances, configure a project, or only access models.

There are two levels of roles:

- [Roles in the organization](#ai-space-concepts-roles-org) — actions at the organization level: projects, invitations, spending limits, billing account, and statistics.
- [Roles in the project](#ai-space-concepts-roles-project) — actions within the project: project members, virtual users, API keys, and working with models.

Roles in the organization and in the project are independent of each other and are not inherited. The exception is the organization administrator: this user can perform project administrator actions in any project of the organization, even without being a member of it. The project administrator role does not include any organization-level actions.

Organization roles are assigned by the organization owner and administrators. Project roles are assigned by the project owner and administrators, as well as organization administrators. New permissions take effect immediately after the role selection is saved.

<info>


When choosing roles, follow the principle of least privilege: grant users only the permissions without which they cannot complete their tasks.

</info>

## Roles in the organization {params[number=1.1;position=prefix;anchor=ai-space-concepts-roles-org]}

The `Owner`, `Administrator`, and `Member` roles are available in an organization. The role is determined separately for each organization. If a user belongs to several organizations, the user can have a different role in each.

### Owner {params[number=1.1.1;position=prefix;anchor=ai-space-concepts-roles-org-owner]}

The role with the maximum set of permissions in the organization. There is always only one owner in an organization. This is the user who created the organization. This role cannot be assigned through an invitation or a status change. It can be passed to another user only manually.

A user with this role can:

- Perform all organization administrator actions.
- Transfer organization ownership to another user.

The owner cannot be demoted or removed from the organization.

### Administrator {params[number=1.1.2;position=prefix;anchor=ai-space-concepts-roles-org-admin]}

A user with this role can:

- Create, disable, and enable projects.
- Manage the users of any project in the organization and transfer project ownership.
- Invite users to the organization, revoke and resend invitations, assign roles in the organization to users, and remove them from the organization.
- Set spending limits for the organization, projects, users, and virtual users, as well as default limits for new projects and users.
- View the balance, top up the billing account, export detailed spending statements, and change the payer's details.
- View the organization's usage statistics and export reports.
- View and disable the personal API keys of organization users. Key values are not available.
- Manage the virtual users of all projects, set limits for them, and disable and enable them.
- Work with models, test them, and manage API keys in any project of the organization, as a project administrator.

A user with this role cannot:

- Transfer organization ownership.
- Change their own role — this is done by another administrator or the organization owner.
- Remove themselves or the owner from the organization.

### Member {params[number=1.1.3;position=prefix;anchor=ai-space-concepts-roles-org-member]}

The default role for invited users.

A user with this role can:

- Work in the projects they were added to, with the permissions of their role in each project.
- Create new projects — the creator becomes the project owner.
- Create and manage their own personal API keys.
- View their spending limit and their usage in all projects of the organization.

A user with this role cannot:

- Manage the organization: other users' projects, invitations, spending limits, and organization statistics.
- View the balance and top up the organization's billing account.
- Disable and enable projects.

If a user has been invited to an organization but has not yet been added to any project, the user cannot access models until they are added to a project or create their own.

## Roles in the project {params[number=1.2;position=prefix;anchor=ai-space-concepts-roles-project]}

The `Owner`, `Administrator`, and `Member` roles are available in a project. When the `Administrator` role is assigned, the service asks the assigning user for additional confirmation.

### Owner {params[number=1.2.1;position=prefix;anchor=ai-space-concepts-roles-project-owner]}

There is always only one owner in a project. This is the user who created the project or the user to whom ownership was transferred. The role cannot be assigned manually, but it can be [transferred](../../instructions/access/project-transfer#ai-space-instructions-access-project-transfer) to another active user of the project. Through the organization settings, ownership is transferred immediately; through the project settings, after the new owner confirms via the link.

A user with this role can:

- Perform all project administrator actions.
- Transfer project ownership.

The owner cannot be removed from a project. To remove a project owner from the organization, first transfer ownership of all their projects to another user. The project owner's permissions in the organization are determined only by their role in the organization.

### Administrator {params[number=1.2.2;position=prefix;anchor=ai-space-concepts-roles-project-admin]}

A user with this role can:

- Change the project name and description.
- Add organization users to the project (including invited users), change their roles, and remove them from the project.
- Create, edit, disable, enable, and delete the virtual users of the project and manage their API keys.
- View the usage of the entire project.
- Work with models, test them, and manage personal API keys.

A user with this role cannot:

- Transfer project ownership.
- Invite new users to the organization.
- Set spending limits in rubles — this is done by the organization owner and administrators.
- Manage the organization.
- View the balance.

### Member {params[number=1.2.3;position=prefix;anchor=ai-space-concepts-roles-project-member]}

The default role when a user is added to a project.

A user with this role can:

- View the model catalog and access models, test them, and send requests through the API.
- Create and manage personal API keys.
- View the project members, user roles, and their own spending limits. Other users' limits are not available to a member.
- View their usage in all projects of the organization.

A user with this role cannot:

- Change the project settings.
- Add users to the project, change their roles, or remove them from the project.
- Create and manage virtual users and their API keys.
- View the usage of the entire project.

## Virtual users {params[number=1.3;position=prefix;anchor=ai-space-concepts-roles-sa]}

[Virtual user](../../instructions/users/service-accounts#ai-space-instructions-users-sa-create) — a service account for integrations. The integration is not tied to a specific employee, so it continues to work even if the employee leaves the team. A virtual user does not work through the service interface and accesses models only with its own API keys.

A virtual user has its own role in the project (`Member` by default) and its own spending limits. Keys act with the virtual user's permissions and continue to work after employees leave, as long as the account is active. If the virtual user is disabled, all of its keys stop working.

The project owner and administrators, as well as organization administrators, can create virtual users and manage their keys. An organization administrator can set spending limits for the virtual users of all projects, and disable and enable them.

## Relationship between organization and project roles {params[number=1.4;position=prefix;anchor=ai-space-concepts-roles-examples]}

A user's resulting permissions consist of the user's role in the organization and role in each project. Typical combinations are given below.

<tabs>
<tablist>
<tab>Organization management</tab>
<tab>Project administration</tab>
<tab>Working with models</tab>
</tablist>
<tabpanel>



Role in the organization: `Owner` or `Administrator`.

Suitable for those who top up the billing account, invite users, and set limits.

A user with these roles can:

- Manage the organization's projects, users, virtual users, limits, and statistics.
- Perform project administrator actions in any project of the organization, even without being a member of it.
- View the balance and top up the organization's billing account.

</tabpanel>
<tabpanel>



Role in the organization: `Member`. Role in the project: `Administrator` or `Owner`.

Suitable for those who manage a single product and do not control the organization's budget.

A user with these roles can:

- Manage the project's users and virtual users.
- View the project's usage.
- Work with models and personal API keys.

A user with these roles cannot:

- Manage the organization and the billing account.
- Invite new users to the organization.

</tabpanel>
<tabpanel>



Role in the organization: `Member`. Role in the project: `Member`.

Suitable for those who access models and do not change the team's settings.

A user with these roles can:

- Test models and send requests through the API in their projects.
- Create new projects.
- Create and manage personal API keys.
- Work within their limits and the balance of the organization's billing account.

A user with these roles cannot:

- Change the project settings.
- Manage virtual users.
- Manage the organization and the billing account.

</tabpanel>
</tabs>
