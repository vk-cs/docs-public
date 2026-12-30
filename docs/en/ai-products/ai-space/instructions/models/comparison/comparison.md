# Comparing model performance {params[number=1;position=prefix;anchor=ai-space-instructions-models-comparison]}

In VK AI Space, you can compare the performance of different [models](../../../concepts/models#ai-space-concepts-models) or of one model with different [generation parameters](../../../concepts/models#ai-space-concepts-models-parameters). You can compare up to 10 models at a time.

## Comparing different models {params[number=1.1;position=prefix;anchor=ai-space-instructions-models-comparison-models]}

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

1. (Optional) Configure the [generation parameters](../../../concepts/models#ai-space-concepts-models-parameters) in each model's chat:

   
   1. In the model chat, click the **Parameters** button (![](../../../../assets/settings-icon.svg "inline")).
   1. Set the parameters:
   
      - **Temperature**: affects the randomness of response generation. Low values make responses more accurate and predictable, while high values make them more creative and diverse.
      - **Output tokens**: the maximum length of the response that the model can generate.
      - **Top-p**: limits the choice of the next word to the most likely options with a total probability that does not exceed the specified threshold. The lower the value, the more accurate the response.
      - **Top-k**: limits the choice of the next word to a specified number of the most likely options. A lower value produces more predictable text, while a higher value produces more diverse text.
   
      If the model does not support a [parameter](/en/ai-products/ai-space/concepts/models#ai-space-concepts-models-parameters), its field is unavailable.
   
   1. Apply the changes.
   
   

1. (Optional) In each model's chat, click the **System prompt** button (![](../../../../assets/prompt-icon.svg "inline")) and enter a prompt.

   To make the comparison fair, enter the same prompt for all models.

1. Write a message with any request and send it.

   The message will be sent to all open chats.

1. Evaluate the responses of each model.

To remove a model from the comparison, click ![](../../../../assets/cross-delete.svg "inline") in its chat.

## Comparing a model with different settings {params[number=1.2;position=prefix;anchor=ai-space-instructions-models-comparison-settings]}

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

   Model testing is unavailable when the balance is zero.

1. Click the project name in the page header and select the project you need in the **Projects** list.
1. In the **Models** section, go to the **Testing** tab.
1. Click the **Add model** button and select a model.
1. Add the same model as many times as you need using the same **Add model** button.
1. Configure the [generation parameters](../../../concepts/models#ai-space-concepts-models-parameters) in each open chat:

   
   1. In the model chat, click the **Parameters** button (![](../../../../assets/settings-icon.svg "inline")).
   1. Set the parameters:
   
      - **Temperature**: affects the randomness of response generation. Low values make responses more accurate and predictable, while high values make them more creative and diverse.
      - **Output tokens**: the maximum length of the response that the model can generate.
      - **Top-p**: limits the choice of the next word to the most likely options with a total probability that does not exceed the specified threshold. The lower the value, the more accurate the response.
      - **Top-k**: limits the choice of the next word to a specified number of the most likely options. A lower value produces more predictable text, while a higher value produces more diverse text.
   
      If the model does not support a [parameter](/en/ai-products/ai-space/concepts/models#ai-space-concepts-models-parameters), its field is unavailable.
   
   1. Apply the changes.
   
   

1. (Optional) In each model's chat, click the **System prompt** button (![](../../../../assets/prompt-icon.svg "inline")) and enter a prompt.
1. Write a message with any request and send it.

   The message will be sent to all open chats.

1. Evaluate how the settings affected the response.
