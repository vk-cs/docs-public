{includetag(marketplace)}
{linkto({@root}/security/captcha/concepts/about#captcha-concepts-about)[text=VK Капча]} is a service that determines in real time whether an application user is human. The service protects key user interaction points — authorization, registration, API endpoints — from automated attacks. Such attacks include:
{/includetag}
{includetag(captcha-about)}
VK Капча is a service that determines in real time whether an application user is human. The service protects key user interaction points — authorization, registration, API endpoints — from automated attacks. Such attacks include:
{/includetag}
{includetag(all)}
- mass registration of fake accounts;
- brute force password attacks;
- automated message submission via web forms;
- content scraping;
- application-level DDoS attacks.

The service filters out bots and verifies legitimate users with minimal involvement on their part. The service infrastructure includes SDKs for web applications, iOS, and Android, as well as a backend API. Verification can be initiated either by the backend or by the application frontend.
{/includetag}
