# Paying for models and spending control {params[number=1;position=prefix;anchor=ai-space-concepts-billing]}

<warn>


VK AI Space does not use [billing](../../../../intro/billing#billing) or the VK Cloud wallet.

</warn>

Requests to models in all projects are paid from the organization's billing account. To send requests, top up this account. There is one billing account per organization. Projects and users do not have their own accounts.

Only the [organization owner and administrators](../roles#ai-space-concepts-roles-org) can see the balance and account transactions.

## Payment schemes {params[number=1.1;position=prefix;anchor=ai-space-concepts-balance-payment-scheme]}

VK AI Space has two payment schemes:

- Prepayment — you top up the billing account in advance, and the cost of requests is deducted from the billing account according to the [tariffication rules](../../tariffication#ai-space-tariffication). When the balance reaches zero, models become unavailable to all users of the organization. Requests via the API and in the interface are rejected.
- Postpayment — you use models without topping up in advance and pay for the consumption later. The balance can go negative, and requests are not blocked in this case. In this scheme, spending is limited only by [spending limits](#ai-space-concepts-balance-control).

Prepayment applies by default. To switch to postpayment, contact your personal manager.

## Top-up and documents {params[number=1.2;position=prefix;anchor=ai-space-concepts-balance-topup]}

The billing account is topped up by a bank transfer from a legal entity or an individual entrepreneur. To get an invoice for payment, [submit a request](../../instructions/billing/balance#ai-space-instructions-billing-balance-topup) in the **Balance** section. The manager will contact you and issue an invoice to the [payer's details](../../instructions/organization/organization-manage#ai-space-instructions-organization-manage-settings) from the organization's settings.

The top-up amount is specified without VAT; 22% VAT is added on top. For example, to credit 100,000 ₽ to the billing account, you need to pay an invoice for 122,000 ₽. Model prices and deductions are also calculated without VAT.

For each completed calendar month, an act of services rendered is generated for the total deductions of that month. Unspent funds remain on the billing account and carry over to the next month.

## Spending control {params[number=1.3;position=prefix;anchor=ai-space-concepts-balance-control]}

VK AI Space predicts how many days the funds on the billing account will last. The forecast is calculated based on the average spending over the last 30 days, or over the entire operating time if the organization has existed for less than 30 days. VK AI Space starts showing the forecast a week after the organization is created. If there was no spending in the last 30 days, the forecast is not calculated.

If the funds will last less than 14 days, the service warns that it is time to top up the billing account.

The transaction history shows top-ups and deductions. Each deduction belongs to one project.

To understand what the deductions consist of, [export a detailed spending statement](../../instructions/billing/balance#ai-space-instructions-billing-balance-detail) in XLSX format. The detailed statement is available for the last 60 days. Each row of the file represents the spending for one day broken down by project, model, user, and API key. Each row lists input, output, and cached tokens, the number of requests, and the amount in rubles. In the detailed statement, requests from virtual users are shown without a user; they can be identified by the API key.

[The organization owner and administrators](../roles#ai-space-concepts-roles-org) can limit the amount in rubles that can be spent on requests to models per day, week, or month. When the spending reaches the limit, requests are rejected until the end of the period. If no limit is set for a period, there is no restriction for that period. With prepayment, spending is also limited by the [billing account balance](#ai-space-concepts-balance-payment-scheme).

A limit can be set for the organization, a project, a user, or a virtual user. These limits apply simultaneously, and if any of them is exhausted, the request is rejected:

- The organization limit restricts all requests in all projects. Until it is set, spending is limited by the limits of projects, users, and virtual users, and with prepayment, also by the balance.
- The project limit restricts the requests of users and virtual users in this project.
- The user limit restricts the user's requests made with personal API keys and from the interface in all projects of the organization.
- The virtual user limit restricts requests made with all of its API keys. Spending with these keys does not count toward the limit of the user who created the account.

You can [set limits](../../instructions/billing/limits#ai-space-instructions-billing-limits-defaults) in advance for new projects and users. Only projects and users added to the organization after the settings are saved will receive them.
