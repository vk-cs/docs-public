# {heading(Quick start)[id=ai-space-quick-start]}

Quick start will help you get started with the service and explore its capabilities.

After completing all the quick start steps, you will:

1. Connect to VK AI Space.
1. Create an organization — the workspace for your team in VK AI Space.
1. Top up the organization's billing account with a bank transfer.
1. Set spending limits.
1. Select a model.
1. Issue an API key.
1. Send your first request via the API.

{note:warn}
To send your first request via the API, you will need to pay the invoice by bank transfer. Requests are paid from the billing account in VK AI Space; the {var(cloud)} wallet is not used.
{/note}

## {heading(1. Connect to VK AI Space)[id=ai-space-quick-start-open]}

{note:info}
If your company already uses VK AI Space, you do not need to connect the service again. Ask the organization administrator to {linkto(../instructions/users/org-users#ai-space-instructions-users-invite)[text=invite you]} and {linkto(../instructions/connect#ai-space-instructions-connect-invite)[text=log in with the invitation]}.
{/note}

1. Contact your personal manager to start working with VK AI Space.

   If you have a {var(cloud)} account, the manager will enable access to VK AI Space in the management console.

   If you do not have a {var(cloud)} account, the manager will send you a link to connect to VK AI Space.

1. Log in to VK AI Space:

   {tabs}

   {tab(Management console)}

   1. [Go to](https://msk.cloud.vk.ru/app/) the {var(cloud)} management console.
   1. Go to the **AI Space** section.
   1. In the model catalog card, click the **Go to** button.
   1. Log in with VK Tech ID.

   {/tab}

   {tab(By link)}

   1. Follow the VK AI Space link that your personal manager sent you.
   1. In the authorization window, enter your email address.
   1. Enter the one-time password from the email that will be sent to the specified email address.
   1. Set a new password. Use it for subsequent logins to VK AI Space.

   {/tab}

   {/tabs}

On your first login, the **Set up organization** page opens.

## {heading(2. Create an organization in VK AI Space)[id=ai-space-quick-start-organization]}

1. On the **Set up organization** page, enter the organization name. It can be the name of your company, department, or team.
1. Review the VK AI Space terms of use and accept them.
1. Click the **Continue** button.

The service will create an {linkto(../concepts/organization#ai-space-concepts-organization-org)[text=organization]}, its {linkto(../concepts/billing#ai-space-concepts-billing)[text=billing account]}, and the first {linkto(../concepts/organization#ai-space-concepts-organization-project)[text=project]}. You will become the {linkto(../concepts/roles#ai-space-concepts-roles-org-owner)[text=organization owner]} and the {linkto(../concepts/roles#ai-space-concepts-roles-project-owner)[text=owner]} of this project. You can {linkto(../instructions/users/org-users#ai-space-instructions-users-invite)[text=invite other users to the organization]} later.

## {heading(3. Top up the organization's billing account)[id=ai-space-quick-start-balance]}

Requests to models are paid from the organization's {linkto(../concepts/billing#ai-space-concepts-billing)[text=billing account]}. It is separate from the {var(cloud)} wallet and is topped up by a bank transfer from a legal entity or individual entrepreneur — the payer company. First, specify the details of this company, then request an invoice.

1. Click the project name in the page header and select **Organization settings**.
1. Go to the **General** section.
1. On the **Basic** tab, fill in the payer company details:

   - **INN**: enter 10 digits for a legal entity or 12 digits for an individual entrepreneur. For a legal entity, after you enter the INN, the **KPP**, **Legal entity type**, **Legal entity name**, and **Legal address** fields are filled in automatically from EGRUL — check them.
   - **Email for invoices and acts**: enter the email address that will receive invoices and closing documents.
   - **Phone**: enter the company's contact phone number.

1. Save the changes.
1. Go to the **Balance** section.
1. Click the **Request invoice** button.
1. Check the payer details.
1. Enter the amount excluding VAT. VAT of 22% is added on top.

   A small amount is enough for your first API request — use the model price per 1 million tokens in the catalog as a guide.

1. Click the **Submit request** button.

The manager will contact you, clarify the details, and issue an invoice. After the invoice is paid, the amount excluding VAT is credited to the billing account. Until then, the operation has the `Pending` status, and models cannot be used.

## {heading(4. Set spending limits)[id=ai-space-quick-start-limits]}

A {linkto(../concepts/billing#ai-space-concepts-balance-control)[text=spending limit]} is the amount in rubles that can be spent on requests to models per day, week, or month. When the limit is exhausted, new requests are rejected until the end of the period. The limit protects you from accidental spending. For example, when a faulty script sends requests in a loop.

1. Go to the **General** section.
1. Go to the **Limits** tab.
1. In the **Organization limit** block, enter the amounts in the **24 hours**, **7 days**, and **30 days** fields — these are the limits for a calendar day, week, and month. The limit for a shorter period cannot be greater than the limit for a longer one.

   If you do not yet know how much you will spend, start with small limits. For example:

   - for a month — the amount you are ready to spend on exploring the service, for example, the amount of the first top-up;
   - for a day — a small part of the monthly limit, for example, one tenth.

   To avoid limiting spending for a period, leave the field empty. You can change the limits at any time, for example, when spending statistics become available.

1. Save the changes.

When other projects and users appear in the organization, you can {linkto(../instructions/billing/limits#ai-space-instructions-billing-limits)[text=set separate limits]} for them.

## {heading(5. Select a model)[id=ai-space-quick-start-model]}

The VK AI Space {linkto(../concepts/models#ai-space-concepts-models)[text=catalog]} brings together models from different providers. They differ in the tasks they are best at, context size, and price. For your first request, any inexpensive text model will do.

1. Click the project name in the page header and, in the **Projects** list, select the project that was created together with the organization.
1. In the **Models** section, go to the **Model fleet** tab.
1. Select a model for your task.

   1. (Optional) Above the model list, click the collection that suits your task:

      - **Complex tasks** — if the model needs to reason step by step. For example, to solve problems that involve calculations or find errors in code.
      - **Strict format** — if the response must strictly follow a JSON schema.
      - **Documents and images** — if the model will process scans, screenshots, or photos.
      - **Cheaper options** — if the task is simple and there are many requests. For example, if you need to classify support requests or briefly summarize texts.

      To set your own conditions, click the **Filters** button. If you know the model name, enter it in the **Search** field.

   1. Click the model name and review the {linkto(../concepts/models#ai-space-concepts-models-card)[text=information]} about it: the price per 1 million tokens, context size, and benchmarks.
   1. (Optional) {linkto(../instructions/models/test#ai-space-instructions-models-test)[text=Test the model]} with different settings or {linkto(../instructions/models/comparison#ai-space-instructions-models-comparison)[text=compare several models]} and select a suitable one.

## {heading(6. Issue an API key)[id=ai-space-quick-start-key]}

To make requests to a model, issue an {linkto(../concepts/api-keys#ai-space-concepts-api-keys)[text=API key]}.

1. On the model page, open the **API** tab.
1. In the **AI Space API key** block, click the **Create key** button.
1. Select a personal key.
1. Set the parameters:

{include(../_includes/_api-keys.md)[tags=create-form]}

## {heading(7. Copy and send your first request)[id=ai-space-quick-start-api]}

1. On the model page, on the **API** tab, in the **Request to the model** area, select cURL as the request language.
1. Copy the request.
1. In the request, edit the API key value and the message to the model.

   Example for cURL:

   ```bash
   curl <BASE_URL> \
       -H 'Authorization: Bearer <API_KEY>' \
       -H 'Content-Type: application/json' \
       -d '{
           "model": "<MODEL>",
           "stream": false,
           "messages": [
               {
                   "role": "user",
                   "content": "<YOUR_MESSAGE_TO_THE_MODEL>"
               }
           ]
       }'
   ```

   Here:

   - `<BASE_URL>` — the base URL of the service, the same for all models. It is filled in automatically.
   - `<API_KEY>` — the value of the created personal key. It is filled in manually.
   - `<MODEL>` — the model name. It is filled in automatically.
   - `<YOUR_MESSAGE_TO_THE_MODEL>` — the message to the model. It is filled in manually.

1. Run the request in a terminal.

The model will analyze the request and return a response.

After a successful request, {linkto(../instructions/billing/statistics#ai-space-instructions-billing-statistics-personal)[text=view your personal statistics]}. They show how many tokens the request consumed and how much it cost. You can use this data to estimate the cost of similar requests and adjust the limits.

## {heading(Delete unused resources)[id=ai-space-quick-start-delete]}

With the created API key, you can send {linkto(../tariffication#ai-space-tariffication)[text=paid requests]} to models until the key expires. To control the use of the service:

- {linkto(../instructions/access/personal-keys#ai-space-instructions-access-personal-keys-disable)[text=Temporarily disable]} the key to use it later, or {linkto(../instructions/access/personal-keys#ai-space-instructions-access-personal-keys-delete)[text=delete]} it permanently.
- {linkto(../instructions/billing/limits#ai-space-instructions-billing-limits-org)[text=Adjust the spending limits]} of the organization.

## {heading(What's next?)[id=ai-space-quick-start-next]}

- {linkto(../concepts/about#ai-space-concepts-about)[text=Learn the concepts]} of the VK AI Space service.
- {linkto(../instructions#ai-space-instructions)[text=Explore the step-by-step instructions]} on connecting the service and working with organizations, models, and API keys.
