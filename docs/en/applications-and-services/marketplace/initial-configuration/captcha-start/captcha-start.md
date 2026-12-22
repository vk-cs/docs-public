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

   - **Domain for CSP from the session creation request**: enable this option so that when a captcha session is created, the value from the `domain` parameter of the [GET /captchaNotRobot.createSession](/en/tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) method is used in the CSP header.

   - **Server IP check**: enable this option so that a captcha session can be created only from the specified IP addresses or CIDRs. If the option is disabled, a captcha session can be created from any IP address.

   - **IP exceptions**: enable this option so that the verification is not performed for the specified IP addresses, and the captcha is considered passed.

   - **Domain for CSP** (only if the **Domain for CSP from the session creation request** option is disabled): list, separated by spaces, the domains where VK Капча will be integrated. They will be linked to your service token and used in the CSP header when creating a captcha session. Example: `app.example.com example.ru *.example.ru`.

   - **Server addresses** (only if the **Server IP check** option is enabled): list, separated by spaces, the IP addresses or CIDRs from which requests for creating a captcha session will come. Example: `203.0.113.10 198.51.100.0/24 10.0.0.0/8`.

   - **IP exceptions** (only if the **IP exceptions** option is enabled): list, separated by spaces, the IP addresses or CIDRs for which the verification will not be performed, and the captcha will be considered passed. Such sessions are not charged. Example: `192.0.2.15 172.16.0.0/12`.

1. Click **Next step**.

1. Review the selected parameters and the service cost, then click **Connect tariff**.

   The deployment will start, and the service properties page will open.

   After a successful deployment, an email with the `service_token` service token for accessing VK Капча will be sent to the email address linked to VK Cloud.

   
   <err>

   
   Do not publish the token publicly or share it with anyone, especially if you did not limit the list of domains and IP addresses when connecting the service. Attackers can use it to gain access to the service at your expense.
   

   </err>
   

1. (Optional) Use the [service documentation](../../../../security/captcha#captcha) to get started.
