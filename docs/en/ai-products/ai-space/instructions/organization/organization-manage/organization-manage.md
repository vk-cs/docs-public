# {heading(Managing the organization)[id=ai-space-instructions-organization-manage]}

## {heading(Creating an organization)[id=ai-space-instructions-organization-manage-create]}

{note:warn}
You can create an organization only when you log in to VK AI Space for the first time.
{/note}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. On the page that opens, enter the organization name.
1. (Optional) Add users: for each user, specify an email and a {linkto(../../../concepts/roles#ai-space-concepts-roles-org)[text=role]}:

   - `Administrator` — manages the organization and projects, their settings, users, and API keys.
   - `Member` — works with models and their own API keys and does not change the organization or project settings.

   You can invite users when creating the organization or {linkto(../../users/org-users#ai-space-instructions-users-invite)[text=later]}.

1. Review the VK AI Space terms of use and accept them.
1. Click the **Continue** button.

The service will create an organization and a billing account and send invitations to the added users.

When users log in for the first time, they must accept the VK AI Space terms of use.

The first project is created automatically together with the organization. {linkto(../projects#ai-space-instructions-projects-create)[text=Add]} additional projects on your own.

## {heading(Editing organization information)[id=ai-space-instructions-organization-manage-settings]}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click the project name in the page header and select **Organization settings**.
1. Go to the **General** section.
1. On the **Basic** tab, specify or edit the required information:

   - **Organization name**: edit the name if it has changed.
   - **INN**: specify the taxpayer identification number of the organization. The INN must consist of 10 digits (for legal entities) or 12 digits (for individual entrepreneurs).

     After you fill in the INN for a legal entity, the following parameters are filled in automatically from the EGRUL:

     - **KPP**: the tax registration reason code consisting of 9 digits. This field is available only for legal entities.
     - **Legal entity type**: the legal form, for example, `OOO` (LLC) or `AO` (JSC).
     - **Legal entity name**: the organization name from the EGRUL.
     - **Legal address**: the organization's registration address from the EGRUL.

     Check that the data is specified correctly. It will be included in the payment invoice.

   - **Email for invoices and acts**: specify the email address that will receive invoices and closing documents.
   - **Phone**: specify the organization's contact phone number.

1. Save the changes.

The details will be filled in automatically when you {linkto(../../billing/balance#ai-space-instructions-billing-balance-topup)[text=top up the billing account]}.
