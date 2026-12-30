# Frequently asked questions {params[number=1;position=prefix;anchor=ai-space-faq]}

<details>
<summary>Do I need to sign separate contracts with model providers?</summary>


No. VK AI Space brings together models from different providers in a single [catalog](../instructions/models/search-and-view#ai-space-instructions-models-view). Access to all models and payments go through VK AI Space.
</details>

<details>
<summary>Why does the service reject a request to a model?</summary>


For one of these reasons:

- There are not enough funds on the billing account with [prepayment](../concepts/billing#ai-space-concepts-balance-payment-scheme). [Top up the account](../instructions/billing/balance#ai-space-instructions-billing-balance-topup). With postpayment, the balance can go negative, and requests are not blocked.
- The [spending limit](../concepts/billing#ai-space-concepts-balance-control) of the organization, project, user, or virtual user is exhausted. [Check your limit](../instructions/billing/limits#ai-space-instructions-billing-limits-own) in the **My limit** block or the [organization limits](../instructions/billing/limits#ai-space-instructions-billing-limits) in the settings. [Increase the limit](../instructions/billing/limits#ai-space-instructions-billing-limits) or wait until the end of the period. Spending resets after a day, week, or month.
- The project is disabled. The organization owner and administrators can [enable it](../instructions/organization/projects#ai-space-instructions-projects-on).
- The [virtual user](../concepts/organization#ai-space-concepts-organization-users) whose key was used to send the request is disabled. [Enable the account](../instructions/users/service-accounts#ai-space-instructions-users-sa-enable), then separately [enable its keys](../instructions/access/sa-keys#ai-space-instructions-access-sa-keys-enable) — after the virtual user is enabled, the keys remain disabled.
- The API key is disabled, deleted, reissued, or expired. Check the personal key in the **My keys** [section](../instructions/access/personal-keys#ai-space-instructions-access-personal-keys-view) or the virtual user key on the **AI Space API keys** tab by the **Status** and **Expires** columns. A personal key can be [enabled](../instructions/access/personal-keys#ai-space-instructions-access-personal-keys-enable), [reissued](../instructions/access/personal-keys#ai-space-instructions-access-personal-keys-reissue), or [created again](../instructions/access/personal-keys#ai-space-instructions-access-personal-keys-create). For virtual user keys — [enabling](../instructions/access/sa-keys#ai-space-instructions-access-sa-keys-enable), [reissuing](../instructions/access/sa-keys#ai-space-instructions-access-sa-keys-reissue), and [creation](../instructions/access/sa-keys#ai-space-instructions-access-sa-keys-create). If the key was reissued, substitute the new value in your application.
- The request was sent with the personal key of a user who was removed from the organization. [Create your own personal key](../instructions/access/personal-keys#ai-space-instructions-access-personal-keys-create) or [a virtual user key](../instructions/access/sa-keys#ai-space-instructions-access-sa-keys-create).
</details>

<details>
<summary>Why can't an invited user work with models?</summary>


An invitation only adds the user to the organization. To let the user work with models, [add them to a project](../instructions/users/project-users#ai-space-instructions-users-add-to-project).

The user can also [create](../instructions/organization/projects#ai-space-instructions-projects-create) their own project and become its owner.
</details>

<details>
<summary>Why can't a project administrator invite a new user?</summary>


A project administrator can add to a project only users who are already members of the organization. To invite external users to the organization, contact its [owner or administrator](../concepts/roles#ai-space-concepts-roles-org).
</details>

<details>
<summary>Why can't I remove a user from the organization?</summary>


Most likely, the user owns projects. First, [transfer ownership](../instructions/access/project-transfer#ai-space-instructions-access-project-transfer) of each of their projects to another user.

You also cannot remove yourself or the organization owner from the organization. If the user has the `Invited` status, [revoke the invitation](../instructions/users/org-users#ai-space-instructions-users-invite-revoke).
</details>

<details>
<summary>Can I delete a project?</summary>


No, but you can [disable](../instructions/organization/projects#ai-space-instructions-projects-off) a project. A disabled project does not accept requests. You can enable it again later.
</details>

<details>
<summary>Why don't a virtual user's keys work after the virtual user is enabled?</summary>


When a virtual user is disabled, all of its keys are disabled as well. After the virtual user is enabled again, the keys remain disabled — [enable them separately](../instructions/access/sa-keys#ai-space-instructions-access-sa-keys-enable).
</details>

<details>
<summary>Why can't I see the organization's balance?</summary>


Only the [organization owner and administrators](../concepts/roles#ai-space-concepts-roles-org) can see the balance and billing account transactions. The project owner or project administrator role does not give access to the balance.
</details>

<details>
<summary>How do I top up the billing account? Can I pay with a bank card?</summary>


You can [top up](../instructions/billing/balance#ai-space-instructions-billing-balance-topup) the billing account only by a bank transfer from a legal entity or individual entrepreneur. Payment by card is not supported.

The top-up amount is specified excluding VAT. A tax of 22% is added on top. The invoice including VAT is sent to the email address specified in the **Email for invoices and acts** parameter in the [organization settings](../instructions/organization/organization-manage#ai-space-instructions-organization-manage-settings). After payment, the amount excluding VAT is credited to the billing account.
</details>

<details>
<summary>Why has the invoice been paid, but the balance has not changed?</summary>


Check the top-up status on the **Transactions** tab in the [Balance](../instructions/billing/balance#ai-space-instructions-billing-balance-operations) section. The `Pending` status means that the payment has not been received yet.

As soon as the payment is credited, the status automatically changes to `Completed`, and the amount excluding VAT is credited to the billing account.
</details>

<details>
<summary>What happens when the balance is zero? Can the balance go negative?</summary>


It depends on the [payment scheme](../concepts/billing#ai-space-concepts-balance-payment-scheme):

- With prepayment, the balance cannot go negative. When the balance is zero, the **Testing** tab is unavailable, and API requests are rejected. If there are not enough funds for a request, the service also rejects the request.
- With postpayment, the balance can go negative, and requests continue to run.

With any payment scheme, the service rejects a request if the [spending limit](../concepts/billing#ai-space-concepts-balance-control) is exhausted.
</details>

<details>
<summary>Is a request charged if the model returned an error for it?</summary>


No. If a streaming response is interrupted, only the part of the response that was actually received is charged.
</details>

<details>
<summary>When does the spending limit reset?</summary>


At the beginning of a new calendar day, week, or month Moscow time (UTC+3) — depending on the limit period. For example, the **24 hours** limit resets at 00:00 Moscow time. The limit is set separately for each period.
</details>

<details>
<summary>What happens if I set a limit lower than the amount already spent?</summary>


New requests to the model will be rejected until the current limit period ends.
</details>

<details>
<summary>Why is the total spending by users less than the organization's total?</summary>


The spending of virtual users is not included in the user statistics. It is tracked separately and is available on the **By virtual users** tab in the [organization statistics](../instructions/billing/statistics#ai-space-instructions-billing-statistics-view).
</details>
