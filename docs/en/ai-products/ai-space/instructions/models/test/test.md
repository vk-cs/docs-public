# {heading(Testing a model)[id=ai-space-instructions-models-test]}

In VK AI Space, you can check how a {linkto(../../../concepts/models#ai-space-concepts-models)[text=model]} responds during testing: select a model, set parameters and a system prompt, and send a request.

## {heading(Prerequisites)[id=ai-space-instructions-models-test-prep]}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. If you work on prepayment, make sure that your {linkto(../../billing/balance#ai-space-instructions-billing-balance-topup)[text=billing account balance]} is positive.

   When the balance is zero, model testing is unavailable, and API requests are rejected as well.

## {heading(1. Choose a model)[id=ai-space-instructions-models-test-choose]}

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

## {heading(2. Configure the parameters)[id=ai-space-instructions-models-test-settings]}

{include(../../../_includes/_model-settings.md)[tags=model-settings]}

To reset the parameters, open **Parameters** and click the **Reset** button.

## {heading(3. Set a system prompt)[id=ai-space-instructions-models-test-prompt]}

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

The system prompt and examples count toward the {linkto(../../../concepts/models#ai-space-concepts-models-cost)[text=input tokens]} of each request. The longer they are, the more expensive the request and the less space remains in the {linkto(../../../concepts/models#ai-space-concepts-models-card)[text=context]} for the conversation.

To check the prompt, send not only a typical request but also a request that breaks the rules you set. For example, an off-topic question or a request for a discount.

## {heading(4. Send a request)[id=ai-space-instructions-models-test-send]}

1. On the **Testing** tab, enter text in the **Write a request** field.
1. Send the request to the chat.
1. Evaluate the response of the model. The cost of the request is displayed under the response.

   If the response does not suit you, {linkto(#ai-space-instructions-models-test-settings)[text=change the parameters]} or {linkto(#ai-space-instructions-models-test-prompt)[text=set a new system prompt]}.

To clear the history of the current chat, click ![](../../../../assets/more-icon.svg "inline") and select **Clear chat**.
