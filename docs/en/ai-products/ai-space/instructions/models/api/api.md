# Sending a request to the model via API {params[number=1;position=prefix;anchor=ai-space-instructions-api]}

In VK AI Space, you can connect a model to an application, bot, or internal service: the API is compatible with OpenAI, so you can use OpenAI SDKs and HTTP clients. The base URL is the same for all models. You can get the connection parameters from the model page.

## Prerequisites {params[number=1.1;position=prefix;anchor=ai-space-instructions-api-prep]}

1. Log in to VK AI Space:

   
   <tabs>
   <tablist>
   <tab>Management console</tab>
   <tab>By link</tab>
   </tablist>
   <tabpanel>
   
   
   
   1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
   1. Go to the **AI Space** section.
   1. In the model catalog card, click the **Go to** button.
   1. Log in with VK Tech ID.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Follow the VK AI Space link.
   1. Enter the email address and the password that you set on your first login.
   
   
   
   </tabpanel>
   </tabs>
   
   
   

1. If you work on prepayment, make sure that your [billing account balance](../../billing/balance#ai-space-instructions-billing-balance-topup) is positive.

   If there are not enough funds for the request or the spending limit is exhausted, the service rejects the request.

## 1. Choose a model {params[number=1.2;position=prefix;anchor=ai-space-instructions-api-choose]}

1. Click the project name in the page header and select the project you need in the **Projects** list.
1. In the **Models** section, go to the **Model fleet** tab.
1. Find the model and click its name. To find the model faster, enter its name in the **Search** field or click the **Filters** button and set the conditions.

## 2. Select or create an API key {params[number=1.3;position=prefix;anchor=ai-space-instructions-api-key]}

1. On the model page, go to the **API** tab.
1. In the **AI Space API key** block, select an API key.

   If the key you need is missing or you need to create a new one, click the **Create key** button:

   1. Select the key type: a personal key or a virtual user key. The choice is available to the project owner, the project administrator, and the organization administrator. A project member can create only a personal key.

      For a virtual user key, select an existing virtual user or create a new one. For a new virtual user, specify a name, the role (`Administrator` or `Member`), and, if necessary, a description.

   1. Set the key parameters:

   
      - **Name**: keep the suggested name or enter your own.
   
        Name requirements: 2 to 100 characters; letters, digits, a dot, and the characters `!`, `_`, `(`, `)`, `-`, `[`, `]`, `@`; no spaces.
   
      - (Optional) **Edit advanced settings**: when enabled, set the parameters:
   
        - **Description**: specify what the key is for.
        - **Expiration date**: select a date. The default term is 1 year, and the maximum is 100 years.
   
   1. Click the **Create** button.
   1. Copy the key.
   
      <warn>

      
      The generated API key is displayed only once.
      Save it in a secure place.
      

      </warn>
   
   1. Click the **Close** button.
   
   

## 3. Copy the request to the model {params[number=1.4;position=prefix;anchor=ai-space-instructions-api-sample]}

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

After a successful request, [view your personal statistics](../../billing/statistics#ai-space-instructions-billing-statistics-personal): it shows how many tokens the request consumed and how much it cost.
