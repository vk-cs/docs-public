# {heading(Sending a request to the model via API)[id=ai-space-instructions-api]}

In VK AI Space, you can connect a model to an application, bot, or internal service: the API is compatible with OpenAI, so you can use OpenAI SDKs and HTTP clients. The base URL is the same for all models. You can get the connection parameters from the model page.

## {heading(Prerequisites)[id=ai-space-instructions-api-prep]}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. If you work on prepayment, make sure that your {linkto(../../billing/balance#ai-space-instructions-billing-balance-topup)[text=billing account balance]} is positive.

   If there are not enough funds for the request or the spending limit is exhausted, the service rejects the request.

## {heading(1. Choose a model)[id=ai-space-instructions-api-choose]}

1. Click the project name in the page header and select the project you need in the **Projects** list.
1. In the **Models** section, go to the **Model fleet** tab.
1. Find the model and click its name. To find the model faster, enter its name in the **Search** field or click the **Filters** button and set the conditions.

## {heading(2. Select or create an API key)[id=ai-space-instructions-api-key]}

1. On the model page, go to the **API** tab.
1. In the **AI Space API key** block, select an API key.

   If the key you need is missing or you need to create a new one, click the **Create key** button:

   1. Select the key type: a personal key or a virtual user key. The choice is available to the project owner, the project administrator, and the organization administrator. A project member can create only a personal key.

      For a virtual user key, select an existing virtual user or create a new one. For a new virtual user, specify a name, the role (`Administrator` or `Member`), and, if necessary, a description.

   1. Set the key parameters:

   {include(../../../_includes/_api-keys.md)[tags=create-form]}

## {heading(3. Copy the request to the model)[id=ai-space-instructions-api-sample]}

1. In the **Request to the model** area, select the request language: Python, JavaScript, or cURL.
1. Copy the request and insert your key.

   Python example:

   ```python
   from openai import OpenAI
   client = OpenAI(
       base_url="<BASE_URL>",
       api_key="<API_KEY>",
   )

   completion = client.chat.completions.create(
       model="<MODEL>",
       messages=[
           {
               "role": "user",
               "content": "What is the capital of Russia?"
           }
       ],
   )

   print(completion.choices[0].message)
   ```

   Here:

   - `<BASE_URL>` — the base URL of the service, the same for all models. It is filled in automatically.
   - `<API_KEY>` — the value of a personal key or a virtual user key. It is filled in manually.
   - `<MODEL>` — the model name. It is filled in automatically.

   In applications, do not specify the key value directly in the code: pass it through an environment variable or a secrets store.

The model will analyze the request and return a response.

After a successful request, {linkto(../../billing/statistics#ai-space-instructions-billing-statistics-personal)[text=view your personal statistics]}: it shows how many tokens the request consumed and how much it cost.
