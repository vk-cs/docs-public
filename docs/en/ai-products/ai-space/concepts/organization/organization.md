# {heading(Organization, projects, and users)[id=ai-space-concepts-organization]}

{note:warn}
VK AI Space organizations and projects are not linked to {var(cloud)} projects: they have their own users, roles, and billing account.
{/note}

In VK AI Space, work with generative models takes place within an *organization* — your workspace in the service. *Projects* are created inside the organization — separate work areas for teams and products.

This structure allows you to separate the work of users and keep track of expenses and statistics for each team separately. Permissions are granted only for the required project, and expenses are limited by spending limits.

A user can belong to several organizations and projects. In the interface, the user works in one selected project of one organization and {linkto(../../instructions/organization/projects#ai-space-instructions-projects-switch)[text=switches]} between them in the page header. The actions available to the user depend on the user's {linkto(../roles#ai-space-concepts-roles)[text=role in the organization and in the project]}.

## {heading(Organization)[id=ai-space-concepts-organization-org]}

You can {linkto(../../instructions/organization/organization-manage#ai-space-instructions-organization-manage-create)[text=create an organization]} only on {linkto(../../quick-start#ai-space-quick-start-open)[text=your first login to VK AI Space]}. To get access to an existing organization, you need an invitation from its owner or administrator.

Organizations are isolated from each other. Users of one organization cannot see the members, projects, statistics, and request data of another.

In an organization, you can manage:

- {linkto(../../instructions/organization/projects#ai-space-instructions-projects)[text=projects]};
- {linkto(../../instructions/users/org-users#ai-space-instructions-users-org)[text=users]} and their {linkto(../../instructions/access/org-role#ai-space-instructions-access-org-role)[text=roles in the organization]};
- the {linkto(../billing#ai-space-concepts-billing)[text=billing account]} and {linkto(../billing#ai-space-concepts-balance-control)[text=spending limits]};
- the {linkto(../../instructions/organization/organization-manage#ai-space-instructions-organization-manage-settings)[text=payer's details]}.

There is a single billing account for the entire organization. It is topped up at the organization level, and requests from all projects are paid from it. Projects and users do not have their own billing accounts. You can view {linkto(../../instructions/billing/statistics#ai-space-instructions-billing-statistics)[text=usage statistics]} by projects, users, and virtual users.

The set of {linkto(../models#ai-space-concepts-models)[text=models]} is the same for the entire organization. The same models are available in all projects at the same price.

## {heading(Project)[id=ai-space-concepts-organization-project]}

A *project* is a work area of a team or product within the organization. Projects of the same organization are isolated from each other. Users of one project cannot see the members, statistics, and request data of another.

In a project, you can manage:

- {linkto(../../instructions/users/project-users#ai-space-instructions-users-project)[text=project users]} and their roles in the project;
- {linkto(#ai-space-concepts-organization-users)[text=virtual users]} and their {linkto(../api-keys#ai-space-concepts-api-keys)[text=API keys]};
- the project's {linkto(../billing#ai-space-concepts-balance-control)[text=spending limit]}.

When an organization is created, the first project is created automatically. All users of the organization can create new projects; the project creator becomes its owner. Only the organization owner and administrators can disable a project.

## {heading(Users and virtual users)[id=ai-space-concepts-organization-users]}

Models are accessed by *users* (people) and *virtual users* (service accounts for integrating external services). Both send requests with API keys; users can also work in the service interface.

A user can access models only from the projects they were added to. A virtual user belongs to one project.

Choose the access type depending on the scenario:

- For integrations that should not depend on an individual employee, use a virtual user.
- For experiments or your own work from an IDE or scripts, use a personal key.
