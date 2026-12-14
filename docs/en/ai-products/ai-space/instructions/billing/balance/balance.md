# {heading(Managing a billing account)[id=ai-space-instructions-billing-balance]}

In VK AI Space, you can manage the organization's {linkto(../../../concepts/billing#ai-space-concepts-billing)[text=billing account]}. Models are paid for from this account; the {var(cloud)} wallet is not used.

The {linkto(../../../concepts/roles#ai-space-concepts-roles)[text=organization owner and administrators]} can view the balance, top up the billing account, and export detailed statements.

## {heading(Viewing the balance)[id=ai-space-instructions-billing-balance-view]}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click the project name in the page header and select **Organization settings**.
1. Go to the **Balance** section.

The page shows the {linkto(../../../concepts/billing#ai-space-concepts-billing)[text=balance]}, spending for the last 30 days, and a {linkto(../../../concepts/billing#ai-space-concepts-balance-control)[text=forecast]} of how many days the funds will last.

You can also view the balance and forecast by clicking the balance amount in the page header.

## {heading(Topping up the billing account)[id=ai-space-instructions-billing-balance-topup]}

You can top up the billing account only by bank transfer from a legal entity or an individual entrepreneur.

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Open the **Request invoice** window in one of the following ways:

   - Click the project name in the page header and select **Organization settings**. Go to the **Balance** section and click the **Request invoice** button.
   - Click the balance amount in the page header and click the **Request invoice** button.

1. Set the parameters:

   - **Payer**: check the organization name, **INN**, and **KPP**. If the details were filled in in advance when {linkto(../../organization/organization-manage#ai-space-instructions-organization-manage-settings)[text=editing the organization information]}, they are populated automatically.

     If you need to edit the payer's details, click **Edit** and edit the parameters:

     - **INN**: the organization's taxpayer identification number. It consists of 10 digits (for legal entities) or 12 digits (for individual entrepreneurs).
     - **KPP**: the registration reason code consisting of 9 digits. For legal entities only.
     - **Legal entity type**: legal form. Example: `OOO` (LLC) or `AO` (JSC).
     - **Legal entity name**: the organization name from the EGRUL.
     - **Legal address**: the organization's registration address from the EGRUL.
     - **Email for invoices and acts**: the email address that will receive invoices and closing documents.
     - **Phone**: the organization's contact phone number.

   - (Optional) **Comment**: describe the request or specify the period for issuing the invoice.
   - **Amount excluding VAT**: specify the top-up amount in rubles. A 22% VAT is added on top.

1. Click the **Submit request** button.

The manager will contact you, clarify the details, and issue an invoice. The invoice will be sent to the email address specified in the **Email for invoices and acts** parameter. The top-up appears in the list of transactions with the `Pending` status. Until the payment is received, the amount is not included in the balance. After the payment, the status changes to `Completed`, and the amount excluding VAT is credited to the billing account.

## {heading(Viewing transactions)[id=ai-space-instructions-billing-balance-operations]}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Open the **Balance** section in one of the following ways:

   - Click the project name in the page header and select **Organization settings**. Go to the **Balance** section.
   - Click the balance amount in the page header and select **Transactions**.

1. Go to the **Transactions** tab. By default, transactions for the last month are shown.

## {heading(Exporting a detailed statement)[id=ai-space-instructions-billing-balance-detail]}

The {linkto(../../../concepts/billing#ai-space-concepts-balance-control)[text=detailed statement]} helps you reconcile charges by models, users, and keys.

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. Click the project name in the page header and select **Organization settings**.
1. Go to the **Balance** section.
1. Go to the **Transactions** tab.
1. Click the **Export detailed statement** button.
1. Select the period: **7 days**, **30 days**, or **Period** with custom dates. The last 60 days are available.
1. Click the **Generate Excel** button.

An XLSX file will be downloaded to your computer.
