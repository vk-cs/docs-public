# {heading(VK Капча)[id=api-spec-captcha]}

{include(/en/_includes/_translated_by_ai_en.md)}

The VK Капча API allows creating a captcha session and validating the token confirming that the user has passed the verification.

{cut(Getting the endpoint and service token)}

1. Get the `service_token` service token to access VK Капча. To do this, {linkto({@root}/applications-and-services/marketplace/initial-configuration/captcha-start#captcha-start)[text=deploy the service from Marketplace]}.

   {include(../../../../_includes/_captcha-get-token.md)}

1. Use the endpoint: `https://api.vk.ru/method`.
{/cut}

{note:info}
You can download the source JSON specification via the [link](assets/captcha-api.json "download").
{/note}

![{swagger}](assets/captcha-api.json)