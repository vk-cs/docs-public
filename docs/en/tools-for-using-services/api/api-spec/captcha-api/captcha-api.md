# VK Капча {params[number=1;position=prefix;anchor=api-spec-captcha]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The VK Капча API allows creating a captcha session and validating the token confirming that the user has passed the verification.

<details>
<summary>Getting the endpoint and service token</summary>


1. Get the `service_token` service token to access VK Капча. To do this, [deploy the service from Marketplace](/en/applications-and-services/marketplace/initial-configuration/captcha-start#captcha-start).

   
   <err>

   
   Do not publish the token publicly or share it with anyone, especially if you did not limit the list of domains and IP addresses when connecting the service. Attackers can use it to gain access to the service at your expense.
   

   </err>
   

1. Use the endpoint: `https://api.vk.ru/method`.
</details>

<info>


You can download the source JSON specification via the [link](assets/captcha-api.json "download").

</info>

![{swagger}](assets/captcha-api.json)