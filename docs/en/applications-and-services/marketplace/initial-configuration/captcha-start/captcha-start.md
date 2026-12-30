# Deployment of VK Капча {params[number=1;position=prefix;anchor=captcha-start]}


[VK Капча](/en/security/captcha/concepts/about#captcha-concepts-about) is a service that determines in real time whether an application user is human. The service protects key user interaction points — authorization, registration, API endpoints — from automated attacks. Such attacks include:
- mass registration of fake accounts;
- brute force password attacks;
- automated message submission via web forms;
- content scraping;
- application-level DDoS attacks.

The service filters out bots and verifies legitimate users with minimal involvement on their part. The service infrastructure includes SDKs for web applications, iOS, and Android, as well as a backend API. Verification can be initiated either by the backend or by the application frontend.


By using the service, you agree to the license agreement of the [Marketplace](../../../../start/legal/offer/private-special-conditions/policy-marketplace) service and the license agreement of the [VK Капча](https://vk-captcha.cdn-vk.ru/legal/v1/vk_captcha_agreement.pdf) service.

To deploy the VK Капча service in a VK Cloud project:

1. [Register](../../../../intro/onboarding/account/create-account#onboarding-create-account) in VK Cloud and [go to](https://msk.cloud.vk.ru/app) your account.

1. Click the **VK Капча** service card.

   If the **VK Капча** service card is not shown on the page, click **All solutions** and find the card in the catalog.

1. On the service description page, click **Connect**.

1. On the **Settings** step, specify the parameters:

   - **Use domain from request for CSP**: enable this option so that when a captcha session is created, the value from the `domain` parameter of the [GET /captchaNotRobot.createSession](/en/tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) method is used in the CSP header.

   - **Domains for CSP** (only if the **Use domain from request for CSP** option is disabled): list, separated by spaces, the domains where VK Капча will be integrated. They will be linked to your service token and used in the CSP header when creating a captcha session. Example: `app.example.com example.ru *.example.ru`.

   - **Restrict session creation by IP addresses**: enable this option so that a captcha session can be created only for the specified IP addresses and subnets. If the option is disabled, a captcha session can be created from any IP address.

   - **IP addresses of servers for session creation** (only if the **Restrict session creation by IP addresses** option is enabled): list, separated by spaces, the IP addresses of the servers and subnets from which requests for creating a captcha session will come. Example: `203.0.113.10 198.51.100.0/24 10.0.0.0/8`.

   - **Enable exclusion from verification**: enable this option so that for the specified IP addresses the verification is not performed, and the captcha is considered passed.

   - **IP addresses excluded from verification** (only if the **Enable exclusion from verification** option is enabled): list, separated by spaces, the IP addresses and subnets for which the verification is not performed, and the captcha is considered passed. Such sessions are not charged. Example: `203.0.113.10 198.51.100.0/24 10.0.0.0/8`.

   - **Enable additional verification**: enable this option so that the service forcibly escalates the difficulty for the specified IP addresses and shows a slider captcha. Without the option, the service offers the slider only if it considers the user untrusted.

     The option works for the checkbox captcha (`checkbox`, the default type) and for the invisible captcha: in this case, the slider is shown immediately instead of the background check. If the `slider` or `sound` type is specified in the captcha session, the option does not apply. For more information about captcha types, see the [Captcha types](../../../../security/captcha/concepts/about#captcha-about-types) section.

   - **IP addresses for additional verification** (only if the **Enable additional verification** option is enabled): list, separated by spaces, the IP addresses and subnets for which the service forcibly escalates the difficulty. Example: `203.0.113.10 198.51.100.0/24 10.0.0.0/8`.

   - **Enable forced blocking**: enable this option so that for the specified IP addresses the captcha is considered failed.

   - **IP addresses for forced blocking** (only if the **Enable forced blocking** option is enabled): list, separated by spaces, the IP addresses and subnets for which the captcha is considered failed. Example: `203.0.113.10 198.51.100.0/24 10.0.0.0/8`.

1. Click **Next step**.

1. Review the selected parameters and the service cost, then click **Connect tariff**.

   The deployment will start, and the service properties page will open.

   After a successful deployment, an email with the `service_token` service token for accessing VK Капча will be sent to the email address linked to VK Cloud.

   
   <err>

   
   Do not publish the token publicly or share it with anyone, especially if you did not limit the list of domains and IP addresses when connecting the service. Attackers can use it to gain access to the service at your expense.
   

   </err>
   

1. (Optional) Use the [service documentation](../../../../security/captcha#captcha) to get started.
