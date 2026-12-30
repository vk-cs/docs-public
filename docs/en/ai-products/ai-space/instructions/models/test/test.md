# Testing a model {params[number=1;position=prefix;anchor=ai-space-instructions-models-test]}

In VK AI Space, you can check how a [model](../../../concepts/models#ai-space-concepts-models) responds during testing: select a model, set parameters and a system prompt, and send a request.

## Prerequisites {params[number=1.1;position=prefix;anchor=ai-space-instructions-models-test-prep]}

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

   When the balance is zero, model testing is unavailable, and API requests are rejected as well.

## 1. Choose a model {params[number=1.2;position=prefix;anchor=ai-space-instructions-models-test-choose]}

1. Click the project name in the page header and select the project you need in the **Projects** list.
1. In the **Models** section, select a model in one of the following ways:

   - Through the **Model fleet** tab:

     1. (Optional) Find the model: enter its name in the **Search** field or click the **Filters** button and set the conditions.
     1. In the model card, click the **Test** button.

   - Through the **Testing** tab:

     1. Go to the **Testing** tab.
     1. Click the **Add model** button.
     1. Select a model.

After you select a model, its chat will open.

## 2. Configure the parameters {params[number=1.3;position=prefix;anchor=ai-space-instructions-models-test-settings]}


1. In the model chat, click the **Parameters** button (![](../../../../assets/settings-icon.svg "inline")).
1. Set the parameters:

   - **Temperature**: affects the randomness of response generation. Low values make responses more accurate and predictable, while high values make them more creative and diverse.
   - **Output tokens**: the maximum length of the response that the model can generate.
   - **Top-p**: limits the choice of the next word to the most likely options with a total probability that does not exceed the specified threshold. The lower the value, the more accurate the response.
   - **Top-k**: limits the choice of the next word to a specified number of the most likely options. A lower value produces more predictable text, while a higher value produces more diverse text.

   If the model does not support a [parameter](/en/ai-products/ai-space/concepts/models#ai-space-concepts-models-parameters), its field is unavailable.

1. Apply the changes.


To reset the parameters, open **Parameters** and click the **Reset** button.

## 3. Set a system prompt {params[number=1.4;position=prefix;anchor=ai-space-instructions-models-test-prompt]}

A system prompt is an instruction that the model receives with each request in the chat. Use it to define how the model behaves in your product, for example, in a support chatbot.

1. In the model chat, click the **System prompt** button (![](../../../../assets/prompt-icon.svg "inline")).
1. Enter the prompt. Describe the role of the model, the task, the response format, and the constraints. For example:

   ```text
   You are a support assistant for an online store. Answer in English, politely, and in no more than three sentences. Answer only questions about orders, delivery, and returns; for all other questions, suggest contacting an operator. Do not promise discounts or compensation.
   ```

1. (Optional) Add example conversations: click the **Add example** button and specify a user message and the response you expect from the model. Examples show the model the required response format and style more precisely than a description. For example:

   - user message: `Where is my order 12345?`;
   - model response: `Order 12345 has been handed over for delivery. You can track it in the store's personal account in the "My orders" section.`

   To add another example, click the **Add example** button again.

1. Save the changes.

The system prompt and examples count toward the [input tokens](../../../concepts/models#ai-space-concepts-models-cost) of each request. The longer they are, the more expensive the request and the less space remains in the [context](../../../concepts/models#ai-space-concepts-models-card) for the conversation.

To check the prompt, send not only a typical request but also a request that breaks the rules you set. For example, an off-topic question or a request for a discount.

## 4. Send a request {params[number=1.5;position=prefix;anchor=ai-space-instructions-models-test-send]}

1. On the **Testing** tab, enter text in the **Write a request** field.
1. Send the request to the chat.
1. Evaluate the response of the model. The cost of the request is displayed under the response.

   If the response does not suit you, [change the parameters](#ai-space-instructions-models-test-settings) or [set a new system prompt](#ai-space-instructions-models-test-prompt).

To clear the history of the current chat, click ![](../../../../assets/more-icon.svg "inline") and select **Clear chat**.
