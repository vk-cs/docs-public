# Organization, projects, and users {params[number=1;position=prefix;anchor=ai-space-concepts-organization]}

<warn>


VK AI Space organizations and projects are not linked to VK Cloud projects: they have their own users, roles, and billing account.

</warn>

In VK AI Space, work with generative models takes place within an *organization* — your workspace in the service. *Projects* are created inside the organization — separate work areas for teams and products.

This structure allows you to separate the work of users and keep track of expenses and statistics for each team separately. Permissions are granted only for the required project, and expenses are limited by spending limits.

A user can belong to several organizations and projects. In the interface, the user works in one selected project of one organization and [switches](../../instructions/organization/projects#ai-space-instructions-projects-switch) between them in the page header. The actions available to the user depend on the user's [role in the organization and in the project](../roles#ai-space-concepts-roles).

## Organization {params[number=1.1;position=prefix;anchor=ai-space-concepts-organization-org]}

You can [create an organization](../../instructions/organization/organization-manage#ai-space-instructions-organization-manage-create) only on [your first login to VK AI Space](../../quick-start#ai-space-quick-start-open). To get access to an existing organization, you need an invitation from its owner or administrator.

Organizations are isolated from each other. Users of one organization cannot see the members, projects, statistics, and request data of another.

In an organization, you can manage:

- [projects](../../instructions/organization/projects#ai-space-instructions-projects);
- [users](../../instructions/users/org-users#ai-space-instructions-users-org) and their [roles in the organization](../../instructions/access/org-role#ai-space-instructions-access-org-role);
- the [billing account](../billing#ai-space-concepts-billing) and [spending limits](../billing#ai-space-concepts-balance-control);
- the [payer's details](../../instructions/organization/organization-manage#ai-space-instructions-organization-manage-settings).

There is a single billing account for the entire organization. It is topped up at the organization level, and requests from all projects are paid from it. Projects and users do not have their own billing accounts. You can view [usage statistics](../../instructions/billing/statistics#ai-space-instructions-billing-statistics) by projects, users, and virtual users.

The set of [models](../models#ai-space-concepts-models) is the same for the entire organization. The same models are available in all projects at the same price.

## Project {params[number=1.2;position=prefix;anchor=ai-space-concepts-organization-project]}

A *project* is a work area of a team or product within the organization. Projects of the same organization are isolated from each other. Users of one project cannot see the members, statistics, and request data of another.

In a project, you can manage:

- [project users](../../instructions/users/project-users#ai-space-instructions-users-project) and their roles in the project;
- [virtual users](#ai-space-concepts-organization-users) and their [API keys](../api-keys#ai-space-concepts-api-keys);
- the project's [spending limit](../billing#ai-space-concepts-balance-control).

When an organization is created, the first project is created automatically. All users of the organization can create new projects; the project creator becomes its owner. Only the organization owner and administrators can disable a project.

## Users and virtual users {params[number=1.3;position=prefix;anchor=ai-space-concepts-organization-users]}

Models are accessed by *users* (people) and *virtual users* (service accounts for integrating external services). Both send requests with API keys; users can also work in the service interface.

A user can access models only from the projects they were added to. A virtual user belongs to one project.

Choose the access type depending on the scenario:

- For integrations that should not depend on an individual employee, use a virtual user.
- For experiments or your own work from an IDE or scripts, use a personal key.
