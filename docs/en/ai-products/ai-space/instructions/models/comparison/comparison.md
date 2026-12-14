# {heading(Comparing model performance)[id=ai-space-instructions-models-comparison]}

In VK AI Space, you can compare the performance of different {linkto(../../../concepts/models#ai-space-concepts-models)[text=models]} or of one model with different {linkto(../../../concepts/models#ai-space-concepts-models-parameters)[text=generation parameters]}. You can compare up to 10 models at a time.

## {heading(Comparing different models)[id=ai-space-instructions-models-comparison-models]}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. If you work on prepayment, make sure that your {linkto(../../billing/balance#ai-space-instructions-billing-balance-topup)[text=billing account balance]} is positive.

   Model testing is unavailable when the balance is zero.

1. Click the project name in the page header and select the project you need in the **Projects** list.
1. In the **Models** section, open the model chats to compare in one of the following ways:

   - Through the **Model fleet** tab:

     1. Go to the **Model fleet** tab.
     1. Select the check boxes for the models you need.
     1. Click the **Test** button.

   - Through the **Testing** tab:

     1. Open the first model with the **Test** button.
     1. On the **Testing** tab, click the **Add model** button and select the next model.

   The chats of the selected models will open. If more than 10 models are selected, the first 10 will open.

1. (Optional) Configure the {linkto(../../../concepts/models#ai-space-concepts-models-parameters)[text=generation parameters]} in each model's chat:

   {include(../../../_includes/_model-settings.md)[tags=model-settings]}

1. (Optional) In each model's chat, click the **System prompt** button (![](../../../../assets/prompt-icon.svg "inline")) and enter a prompt.

   To make the comparison fair, enter the same prompt for all models.

1. Write a message with any request and send it.

   The message will be sent to all open chats.

1. Evaluate the responses of each model.

To remove a model from the comparison, click ![](../../../../assets/cross-delete.svg "inline") in its chat.

## {heading(Comparing a model with different settings)[id=ai-space-instructions-models-comparison-settings]}

1. Log in to VK AI Space:

   {include(../../../_includes/_ai-login.md)[tags=ai-go]}

1. If you work on prepayment, make sure that your {linkto(../../billing/balance#ai-space-instructions-billing-balance-topup)[text=billing account balance]} is positive.

   Model testing is unavailable when the balance is zero.

1. Click the project name in the page header and select the project you need in the **Projects** list.
1. In the **Models** section, go to the **Testing** tab.
1. Click the **Add model** button and select a model.
1. Add the same model as many times as you need using the same **Add model** button.
1. Configure the {linkto(../../../concepts/models#ai-space-concepts-models-parameters)[text=generation parameters]} in each open chat:

   {include(../../../_includes/_model-settings.md)[tags=model-settings]}

1. (Optional) In each model's chat, click the **System prompt** button (![](../../../../assets/prompt-icon.svg "inline")) and enter a prompt.
1. Write a message with any request and send it.

   The message will be sent to all open chats.

1. Evaluate how the settings affected the response.
