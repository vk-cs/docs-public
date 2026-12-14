# {heading(About the service)[id=ai-space-concepts-about]}

VK AI Space is a service for accessing generative {linkto(../models#ai-space-concepts-models)[text=models]} through an API without the need to buy GPUs or maintain the models yourself.

## {heading(Tasks the service is suited for)[id=ai-space-about-tasks]}

VK AI Space helps you embed generative models into your company's products and workflows. With the service, you can:

- Create chatbots and technical support assistants.
- Automate document processing: extract data, summarize, and classify texts.
- Recognize and analyze images: scans, screenshots, and photos.
- Connect models to development environments (IDEs) to write and check code.
- Solve problems that require calculations and reasoning.
- Embed models in integrations and automated processes: models can return responses in a strict JSON format.

## {heading(Service features)[id=ai-space-about-features]}

- A single {linkto(../../instructions/models/search-and-view#ai-space-instructions-models-view)[text=model catalog]} from different providers. The catalog shows prices per 1 million tokens, context size, input and output data formats, and benchmark results.

- {linkto(../../instructions/models/test#ai-space-instructions-models-test)[text=Model testing]} in the interface, without connecting to an application. You can send the same request to several models and {linkto(../../instructions/models/comparison#ai-space-instructions-models-comparison)[text=compare]} their responses, speed, and cost to choose a model for your task.

- {linkto(../../instructions/models/api#ai-space-instructions-api)[text=Connecting models through the API]}, compatible with the OpenAI API, with ready-made code examples for each model. Applications that already work with the OpenAI API can be moved to VK AI Space without rewriting the code: just replace the base URL, API key, and model ID.

- Separate {linkto(../api-keys#ai-space-concepts-api-keys)[text=API access]} for employees and external systems. Employees send requests with personal keys, while applications and integrations use the keys of {linkto(../organization#ai-space-concepts-organization-users)[text=virtual users]}.

- Project and user management. Projects are used to separate the work of teams, and {linkto(../roles#ai-space-concepts-roles)[text=roles]} determine what each user can do in the {linkto(../organization#ai-space-concepts-organization-org)[text=organization]} and in the {linkto(../organization#ai-space-concepts-organization-project)[text=project]}.

- Spending control. {linkto(../billing#ai-space-concepts-balance-control)[text=Spending limits]} restrict the amount that an organization, project, user, or external system can spend.

- Pay-as-you-go payment for consumed tokens from the {linkto(../billing#ai-space-concepts-billing)[text=organization's billing account]}, with no subscriptions or fixed packages.

- {linkto(../../instructions/billing/statistics#ai-space-instructions-billing-statistics)[text=Usage statistics]} by projects, users, and models with export to XLSX.

## {heading(What's next)[id=ai-space-about-next]}

- {linkto(../../quick-start#ai-space-quick-start)[text=Complete the Quick start]}.
- {linkto(../models#ai-space-concepts-models)[text=Learn about the model types]}.
- {linkto(../roles#ai-space-concepts-roles)[text=Learn about the role-based access model]}.
- {linkto(../billing#ai-space-concepts-balance-control)[text=Learn about spending limits]}.
