# {heading(Frequently asked questions)[id=ai-space-faq]}

{cut(Do I need to sign separate contracts with model providers?)}

No. VK AI Space brings together models from different providers in a single {linkto(../instructions/models/search-and-view#ai-space-instructions-models-view)[text=catalog]}. Access to all models and payments go through VK AI Space.

{/cut}

{cut(Why does the service reject a request to a model?)}

For one of these reasons:

- There are not enough funds on the billing account with {linkto(../concepts/billing#ai-space-concepts-balance-payment-scheme)[text=prepayment]}. {linkto(../instructions/billing/balance#ai-space-instructions-billing-balance-topup)[text=Top up the account]}. With postpayment, the balance can go negative, and requests are not blocked.
- The {linkto(../concepts/billing#ai-space-concepts-balance-control)[text=spending limit]} of the organization, project, user, or virtual user is exhausted. {linkto(../instructions/billing/limits#ai-space-instructions-billing-limits-own)[text=Check your limit]} in the **My limit** block or the {linkto(../instructions/billing/limits#ai-space-instructions-billing-limits)[text=organization limits]} in the settings. {linkto(../instructions/billing/limits#ai-space-instructions-billing-limits)[text=Increase the limit]} or wait until the end of the period. Spending resets after a day, week, or month.
- The project is disabled. The organization owner and administrators can {linkto(../instructions/organization/projects#ai-space-instructions-projects-on)[text=enable it]}.
- The {linkto(../concepts/organization#ai-space-concepts-organization-users)[text=virtual user]} whose key was used to send the request is disabled. {linkto(../instructions/users/service-accounts#ai-space-instructions-users-sa-enable)[text=Enable the account]}, then separately {linkto(../instructions/access/sa-keys#ai-space-instructions-access-sa-keys-enable)[text=enable its keys]} — after the virtual user is enabled, the keys remain disabled.
- The API key is disabled, deleted, reissued, or expired. Check the personal key in the **My keys** {linkto(../instructions/access/personal-keys#ai-space-instructions-access-personal-keys-view)[text=section]} or the virtual user key on the **AI Space API keys** tab by the **Status** and **Expires** columns. A personal key can be {linkto(../instructions/access/personal-keys#ai-space-instructions-access-personal-keys-enable)[text=enabled]}, {linkto(../instructions/access/personal-keys#ai-space-instructions-access-personal-keys-reissue)[text=reissued]}, or {linkto(../instructions/access/personal-keys#ai-space-instructions-access-personal-keys-create)[text=created again]}. For virtual user keys — {linkto(../instructions/access/sa-keys#ai-space-instructions-access-sa-keys-enable)[text=enabling]}, {linkto(../instructions/access/sa-keys#ai-space-instructions-access-sa-keys-reissue)[text=reissuing]}, and {linkto(../instructions/access/sa-keys#ai-space-instructions-access-sa-keys-create)[text=creation]}. If the key was reissued, substitute the new value in your application.
- The request was sent with the personal key of a user who was removed from the organization. {linkto(../instructions/access/personal-keys#ai-space-instructions-access-personal-keys-create)[text=Create your own personal key]} or {linkto(../instructions/access/sa-keys#ai-space-instructions-access-sa-keys-create)[text=a virtual user key]}.

{/cut}

{cut(Why can't an invited user work with models?)}

An invitation only adds the user to the organization. To let the user work with models, {linkto(../instructions/users/project-users#ai-space-instructions-users-add-to-project)[text=add them to a project]}.

The user can also {linkto(../instructions/organization/projects#ai-space-instructions-projects-create)[text=create]} their own project and become its owner.

{/cut}

{cut(Why can't a project administrator invite a new user?)}

A project administrator can add to a project only users who are already members of the organization. To invite external users to the organization, contact its {linkto(../concepts/roles#ai-space-concepts-roles-org)[text=owner or administrator]}.

{/cut}

{cut(Why can't I remove a user from the organization?)}

Most likely, the user owns projects. First, {linkto(../instructions/access/project-transfer#ai-space-instructions-access-project-transfer)[text=transfer ownership]} of each of their projects to another user.

You also cannot remove yourself or the organization owner from the organization. If the user has the `Invited` status, {linkto(../instructions/users/org-users#ai-space-instructions-users-invite-revoke)[text=revoke the invitation]}.

{/cut}

{cut(Can I delete a project?)}

No, but you can {linkto(../instructions/organization/projects#ai-space-instructions-projects-off)[text=disable]} a project. A disabled project does not accept requests. You can enable it again later.

{/cut}

{cut(Why don't a virtual user's keys work after the virtual user is enabled?)}

When a virtual user is disabled, all of its keys are disabled as well. After the virtual user is enabled again, the keys remain disabled — {linkto(../instructions/access/sa-keys#ai-space-instructions-access-sa-keys-enable)[text=enable them separately]}.

{/cut}

{cut(Why can't I see the organization's balance?)}

Only the {linkto(../concepts/roles#ai-space-concepts-roles-org)[text=organization owner and administrators]} can see the balance and billing account transactions. The project owner or project administrator role does not give access to the balance.

{/cut}

{cut(How do I top up the billing account? Can I pay with a bank card?)}

You can {linkto(../instructions/billing/balance#ai-space-instructions-billing-balance-topup)[text=top up]} the billing account only by a bank transfer from a legal entity or individual entrepreneur. Payment by card is not supported.

The top-up amount is specified excluding VAT. A tax of 22% is added on top. The invoice including VAT is sent to the email address specified in the **Email for invoices and acts** parameter in the {linkto(../instructions/organization/organization-manage#ai-space-instructions-organization-manage-settings)[text=organization settings]}. After payment, the amount excluding VAT is credited to the billing account.

{/cut}

{cut(Why has the invoice been paid, but the balance has not changed?)}

Check the top-up status on the **Transactions** tab in the {linkto(../instructions/billing/balance#ai-space-instructions-billing-balance-operations)[text=Balance]} section. The `Pending` status means that the payment has not been received yet.

As soon as the payment is credited, the status automatically changes to `Completed`, and the amount excluding VAT is credited to the billing account.

{/cut}

{cut(What happens when the balance is zero? Can the balance go negative?)}

It depends on the {linkto(../concepts/billing#ai-space-concepts-balance-payment-scheme)[text=payment scheme]}:

- With prepayment, the balance cannot go negative. When the balance is zero, the **Testing** tab is unavailable, and API requests are rejected. If there are not enough funds for a request, the service also rejects the request.
- With postpayment, the balance can go negative, and requests continue to run.

With any payment scheme, the service rejects a request if the {linkto(../concepts/billing#ai-space-concepts-balance-control)[text=spending limit]} is exhausted.

{/cut}

{cut(Is a request charged if the model returned an error for it?)}

No. If a streaming response is interrupted, only the part of the response that was actually received is charged.

{/cut}

{cut(When does the spending limit reset?)}

At the beginning of a new calendar day, week, or month Moscow time (UTC+3) — depending on the limit period. For example, the **24 hours** limit resets at 00:00 Moscow time. The limit is set separately for each period.

{/cut}

{cut(What happens if I set a limit lower than the amount already spent?)}

New requests to the model will be rejected until the current limit period ends.

{/cut}

{cut(Why is the total spending by users less than the organization's total?)}

The spending of virtual users is not included in the user statistics. It is tracked separately and is available on the **By virtual users** tab in the {linkto(../instructions/billing/statistics#ai-space-instructions-billing-statistics-view)[text=organization statistics]}.

{/cut}
