# AI consultant VK Cloud {params[number=1;position=prefix;anchor=support-bot]}



<info>


This article was translated with the help of artificial intelligence.

</info>

VK Tech Support is a bot in MAX and Telegram that allows you to manage technical support requests. Using the bot, you can:

- create new requests;
- receive notifications in the chat about changes in your requests;
- find out the current status of requests;
- add comments to requests and view technical support comments;
- return a completed request to work if the issue has not been resolved;
- rate the quality of request handling.

To use these features, register with the chat bot.

## Registration in the chat bot {params[number=1.1;position=prefix;anchor=support-bot-reg]}

1. Go to the [VK Tech technical support portal](https://support.mcs.mail.ru/).
1. Sign in with the username and password received upon registration on the portal.

<tabs>
<tablist>
<tab>MAX</tab>
<tab>Telegram</tab>
</tablist>
<tabpanel>




1. In the left side menu, select **Registration in the chat bot**.
1. Specify the phone number linked to your MAX account. When entering the number, use the format: `+7XXXXXXXXXXX`.
1. Check the **I agree to use the portal data via the MAX bot** option and click **Register**.

    A successful registration message will be displayed.

1. Open MAX and enter `@vk_tech_support_bot` in the search bar.
1. Go to the **VK Tech Support** bot page.
1. To start a dialog with the bot, click **Start** or enter the `/start` command in the input field.
1. On the right in the input field, click the button to send the bot your phone number.
1. Confirm sending the number.

    The bot will send a PIN code to the email linked to your account.

1. Specify the received PIN code in the chat with the bot.

    Registration is complete.
   

</tabpanel>
<tabpanel>




1. In the left side menu, select **Registration in the chat bot**.
1. Specify the phone number linked to your Telegram account. When entering the number, use the format: `+7XXXXXXXXXXX`.
1. Check the **I agree to use the portal data via the Telegram bot** option and click **Register**.

    A successful registration message will be displayed.

1. Open Telegram and enter `@vk_tech_support_bot` in the search bar.
1. Go to the **VK Tech Support** bot page.
1. To start a dialog with the bot, click **Start** or enter the `/start` command in the input field.
1. On the right in the input field, click the button to send the bot your phone number.
1. Confirm sending the number.

    The bot will send a PIN code to the email linked to your account.

1. Specify the received PIN code in the chat with the bot.

    Registration is complete.
   

</tabpanel>
</tabs>

## Creating a technical support request {params[number=1.2;position=prefix;anchor=support-bot-creatе-request]}

<tabs>
<tablist>
<tab>MAX</tab>
<tab>Telegram</tab>
</tablist>
<tabpanel>





1. On the **VK Tech Support** bot page in MAX, select **New request** from the menu or enter the `/new` command in the input field.
1. Select the desired product from the list of available ones.
1. Briefly describe the issue (no more than 60 characters). This text will be used as the request title.
1. Describe the issue in detail.
1. Send the bot a file, photo, or video to be attached to the request, or select the **Leave empty** option.
1. To confirm the request creation, enter `Yes` in the input field.

    The bot will register the request on the VK Tech technical support portal and display its number and content in the chat.

</tabpanel>
<tabpanel>





1. On the **VK Tech Support** bot page in Telegram, select **Create new request** from the menu or enter the `/new` command in the input field.
1. Select the desired product from the list of available ones.
1. Briefly describe the issue (no more than 60 characters). This text will be used as the request title.
1. Describe the issue in detail.
1. Send the bot a file, photo, or video to be attached to the request, or select the **Leave empty** option.
1. To confirm the request creation, enter `Yes` in the input field.

    The bot will register the request on the VK Tech technical support portal and display its number and content in the chat.

</tabpanel>
</tabs>

## Managing requests {params[number=1.3;position=prefix;anchor=support-bot-manage-request]}

Using the bot, you can work with requests and interact with technical support.

1. To request a list of requests, select **List of open requests** from the menu or type the `/tickets` command in the input field.

    The bot will display a list of active requests with their numbers, subjects, and current statuses.

1. To view more detailed information about a request, select its number.

    Additional information about the selected request will be displayed:

    - the customer's email address to which the technical support response will be duplicated;
    - the email address of the request initiator;
    - the current priority;
    - the exact creation time.

Once a request is completed, a notification will arrive in the chat. The bot will offer options for your next action:

<tabs>
<tablist>
<tab>Rate the completion</tab>
<tab>Return to work</tab>
<tab>View the request</tab>
</tablist>
<tabpanel>



1. Select **Rate the completion**.
1. Rate your satisfaction with the request completion on a five-point scale.
1. (Optional) Write a comment.

<info>



After the rating is submitted, the request will automatically change to the **Closed** status, and work on it will be stopped.

</info>

</tabpanel>
<tabpanel>



1. Select **Return to work**.
1. Select the **Yes** option.
1. In the text field that opens, write the reason for the return.

</tabpanel>
<tabpanel>



1. Select **View the request**.
1. Review the information about the request.

</tabpanel>
</tabs>

## Using the technical support chat bot in a group {params[number=1.4;position=prefix;anchor=support-bot-use]}

You can add the chat bot to any group in MAX or Telegram. This allows you to quickly create technical support requests directly from messages in the group.

<tabs>
<tablist>
<tab>MAX</tab>
<tab>Telegram</tab>
</tablist>
<tabpanel>



1. Go to the desired group in MAX.
1. Open the list of group members and add the VK Tech Support bot to it.
1. To allow the bot to register technical support requests, grant it group administrator rights:

   1. Switch to the group editing mode.
   1. Find the VK Tech Support bot in the list of members.
   1. Click ![ ](../../../../assets/more-icon.svg "inline").
   1. Select **Assign as administrator**.
   1. (Optional) Edit the rights for the new administrator.
   1. Click **Done** or **Save**.

1. Configure the chat bot for operation in the group.

   1. Type the `/main` command in the input field.
   1. Select the desired service from the list offered by the bot.

   The bot connection and configuration for use in the group are complete.

</tabpanel>
<tabpanel>



1. Go to the desired group in Telegram.
1. Open the list of group members and add the VK Tech Support bot to it.
1. To allow the bot to register technical support requests, grant it group administrator rights:

   1. Switch to the group editing mode.
   1. Select **Administrators**.
   1. Select **Add administrator** or click the corresponding button.
   1. Select the member — VK Tech Support.
   1. (Optional) Edit the rights for the new administrator.
   1. Click **Done** or **Save**.

1. Configure the chat bot for operation in the group.

   1. On the group page, type the `/config@vk_tech_support_bot` command in the input field.
   1. Select the desired service from the list offered by the bot.

   The bot connection and configuration for use in the group are complete.

</tabpanel>
</tabs>

Create technical support requests in the group in one of the following ways:

- Describe the issue in a message (at least 10 characters) and include a mention of the bot: `@vk_tech_support_bot`.
- Reply to a message describing the issue — your own or another group member's — and include a mention of the bot: `@vk_tech_support_bot`.

<info>



Only group members who have registered with the technical support chat bot can create requests. Other members will be prompted by the bot to register when attempting to create a request.

</info>

When the status of created requests changes, the bot will send notifications to the group and to the personal messages of the request author.