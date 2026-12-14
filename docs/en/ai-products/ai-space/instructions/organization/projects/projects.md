# {heading(Managing a project)[id=ai-space-instructions-projects]}

In VK AI Space, you can manage {linkto(../../../concepts/organization#ai-space-concepts-organization-project)[text=projects]} and switch between them. Projects cannot be deleted.

## {heading(Creating a project)[id=ai-space-instructions-projects-create]}

When an organization is created, the first project is created automatically. Any user of the organization can create new projects regardless of their {linkto(../../../concepts/roles#ai-space-concepts-roles-org)[text=role in the organization]}. The creator becomes the {linkto(../../../concepts/roles#ai-space-concepts-roles-project)[text=project owner]} and can change the project name and description. Only the organization owner and organization administrators can edit projects in which the user does not have the owner or administrator role, as well as disable and enable projects.

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Follow the steps for your role in the organization:

   {tabs}

   {tab(Organization owner or administrator)}

   1. Click the project name in the page header and select **Organization settings**.
   1. Go to the **Projects** section.
   1. Click the **Create project** button.
   1. Enter a project name.
   1. Save the changes.

   {/tab}

   {tab(Organization member)}

   1. Click the project name in the page header.
   1. Click the **Create project** button.
   1. Enter a project name.
   1. Save the changes.

   {/tab}

   {/tabs}

A new project gets its limits from the {linkto(../../billing/limits#ai-space-instructions-billing-limits-defaults)[text=organization settings]}.

## {heading(Editing project information)[id=ai-space-instructions-projects-edit]}

The project owner and project administrators, as well as the organization owner and organization administrators, can change the project name and description. The procedure depends on the {linkto(../../../concepts/roles#ai-space-concepts-roles)[text=role]}.

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Follow the steps for your role:

   {tabs}

   {tab(Organization owner or administrator)}

   1. Click the project name in the page header and select **Organization settings**.
   1. Go to the **Projects** section.
   1. Click the project name.
   1. Go to the **Settings** tab.
   1. Edit the name or description.
   1. Save the changes.

   {/tab}

   {tab(Project owner or administrator)}

   1. Click the project name in the page header and select the project to edit in the **Projects** list.
   1. Go to the **Project settings** section.
   1. On the **General** tab, click the **Edit** button.
   1. Edit the name or description.
   1. Save the changes.

   {/tab}

   {/tabs}

## {heading(Disabling a project)[id=ai-space-instructions-projects-off]}

Only the organization owner and organization administrators can disable projects. Project owners and project administrators cannot disable a project.

After a project is disabled, it does not accept requests.

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click the project name in the page header and select **Organization settings**.
1. Go to the **Projects** section.
1. Click ![](../../../../assets/more-icon.svg "inline") for the active project and select **Disable**.
1. Confirm the action.

## {heading(Enabling a project)[id=ai-space-instructions-projects-on]}

Only the organization owner and organization administrators can enable projects.

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click the project name in the page header and select **Organization settings**.
1. Go to the **Projects** section.
1. Click ![](../../../../assets/more-icon.svg "inline") for the inactive project and select **Enable**.
1. Confirm the action.

## {heading(Switching between projects)[id=ai-space-instructions-projects-switch]}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click the project name in the page header.
1. Select an organization in the **Organizations** list.
1. Select a project in the **Projects** list.
