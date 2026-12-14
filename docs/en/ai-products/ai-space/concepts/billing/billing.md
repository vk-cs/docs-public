# {heading(Paying for models and spending control)[id=ai-space-concepts-billing]}

{note:warn}
VK AI Space does not use {linkto(../../../../intro/billing#billing)[text=billing]} or the {var(cloud)} wallet.
{/note}

Requests to models in all projects are paid from the organization's billing account. To send requests, top up this account. There is one billing account per organization. Projects and users do not have their own accounts.

Only the {linkto(../roles#ai-space-concepts-roles-org)[text=organization owner and administrators]} can see the balance and account transactions.

## {heading(Payment schemes)[id=ai-space-concepts-balance-payment-scheme]}

VK AI Space has two payment schemes:

- Prepayment — you top up the billing account in advance, and the cost of requests is deducted from the billing account according to the {linkto(../../tariffication#ai-space-tariffication)[text=tariffication rules]}. When the balance reaches zero, models become unavailable to all users of the organization. Requests via the API and in the interface are rejected.
- Postpayment — you use models without topping up in advance and pay for the consumption later. The balance can go negative, and requests are not blocked in this case. In this scheme, spending is limited only by {linkto(#ai-space-concepts-balance-control)[text=spending limits]}.

Prepayment applies by default. To switch to postpayment, contact your personal manager.

## {heading(Top-up and documents)[id=ai-space-concepts-balance-topup]}

The billing account is topped up by a bank transfer from a legal entity or an individual entrepreneur. To get an invoice for payment, {linkto(../../instructions/billing/balance#ai-space-instructions-billing-balance-topup)[text=submit a request]} in the **Balance** section. The manager will contact you and issue an invoice to the {linkto(../../instructions/organization/organization-manage#ai-space-instructions-organization-manage-settings)[text=payer's details]} from the organization's settings.

The top-up amount is specified without VAT; 22% VAT is added on top. For example, to credit 100,000 ₽ to the billing account, you need to pay an invoice for 122,000 ₽. Model prices and deductions are also calculated without VAT.

For each completed calendar month, an act of services rendered is generated for the total deductions of that month. Unspent funds remain on the billing account and carry over to the next month.

## {heading(Spending control)[id=ai-space-concepts-balance-control]}

VK AI Space predicts how many days the funds on the billing account will last. The forecast is calculated based on the average spending over the last 30 days, or over the entire operating time if the organization has existed for less than 30 days. VK AI Space starts showing the forecast a week after the organization is created. If there was no spending in the last 30 days, the forecast is not calculated.

If the funds will last less than 14 days, the service warns that it is time to top up the billing account.

The transaction history shows top-ups and deductions. Each deduction belongs to one project.

To understand what the deductions consist of, {linkto(../../instructions/billing/balance#ai-space-instructions-billing-balance-detail)[text=export a detailed spending statement]} in XLSX format. The detailed statement is available for the last 60 days. Each row of the file represents the spending for one day broken down by project, model, user, and API key. Each row lists input, output, and cached tokens, the number of requests, and the amount in rubles. In the detailed statement, requests from virtual users are shown without a user; they can be identified by the API key.

{linkto(../roles#ai-space-concepts-roles-org)[text=The organization owner and administrators]} can limit the amount in rubles that can be spent on requests to models per day, week, or month. When the spending reaches the limit, requests are rejected until the end of the period. If no limit is set for a period, there is no restriction for that period. With prepayment, spending is also limited by the {linkto(#ai-space-concepts-balance-payment-scheme)[text=billing account balance]}.

A limit can be set for the organization, a project, a user, or a virtual user. These limits apply simultaneously, and if any of them is exhausted, the request is rejected:

- The organization limit restricts all requests in all projects. Until it is set, spending is limited by the limits of projects, users, and virtual users, and with prepayment, also by the balance.
- The project limit restricts the requests of users and virtual users in this project.
- The user limit restricts the user's requests made with personal API keys and from the interface in all projects of the organization.
- The virtual user limit restricts requests made with all of its API keys. Spending with these keys does not count toward the limit of the user who created the account.

You can {linkto(../../instructions/billing/limits#ai-space-instructions-billing-limits-defaults)[text=set limits]} in advance for new projects and users. Only projects and users added to the organization after the settings are saved will receive them.
