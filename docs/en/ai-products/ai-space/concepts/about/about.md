# About the service {params[number=1;position=prefix;anchor=ai-space-concepts-about]}

VK AI Space is a service for accessing generative [models](../models#ai-space-concepts-models) through an API without the need to buy GPUs or maintain the models yourself.

## Tasks the service is suited for {params[number=1.1;position=prefix;anchor=ai-space-about-tasks]}

VK AI Space helps you embed generative models into your company's products and workflows. With the service, you can:

- Create chatbots and technical support assistants.
- Automate document processing: extract data, summarize, and classify texts.
- Recognize and analyze images: scans, screenshots, and photos.
- Connect models to development environments (IDEs) to write and check code.
- Solve problems that require calculations and reasoning.
- Embed models in integrations and automated processes: models can return responses in a strict JSON format.

## Service features {params[number=1.2;position=prefix;anchor=ai-space-about-features]}

- A single [model catalog](../../instructions/models/search-and-view#ai-space-instructions-models-view) from different providers. The catalog shows prices per 1 million tokens, context size, input and output data formats, and benchmark results.

- [Model testing](../../instructions/models/test#ai-space-instructions-models-test) in the interface, without connecting to an application. You can send the same request to several models and [compare](../../instructions/models/comparison#ai-space-instructions-models-comparison) their responses, speed, and cost to choose a model for your task.

- [Connecting models through the API](../../instructions/models/api#ai-space-instructions-api), compatible with the OpenAI API, with ready-made code examples for each model. Applications that already work with the OpenAI API can be moved to VK AI Space without rewriting the code: just replace the base URL, API key, and model ID.

- Separate [API access](../api-keys#ai-space-concepts-api-keys) for employees and external systems. Employees send requests with personal keys, while applications and integrations use the keys of [virtual users](../organization#ai-space-concepts-organization-users).

- Project and user management. Projects are used to separate the work of teams, and [roles](../roles#ai-space-concepts-roles) determine what each user can do in the [organization](../organization#ai-space-concepts-organization-org) and in the [project](../organization#ai-space-concepts-organization-project).

- Spending control. [Spending limits](../billing#ai-space-concepts-balance-control) restrict the amount that an organization, project, user, or external system can spend.

- Pay-as-you-go payment for consumed tokens from the [organization's billing account](../billing#ai-space-concepts-billing), with no subscriptions or fixed packages.

- [Usage statistics](../../instructions/billing/statistics#ai-space-instructions-billing-statistics) by projects, users, and models with export to XLSX.

## What's next {params[number=1.3;position=prefix;anchor=ai-space-about-next]}

- [Complete the Quick start](../../quick-start#ai-space-quick-start).
- [Learn about the model types](../models#ai-space-concepts-models).
- [Learn about the role-based access model](../roles#ai-space-concepts-roles).
- [Learn about spending limits](../billing#ai-space-concepts-balance-control).
