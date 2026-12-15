# {heading(VK Капча)[id=api-spec-captcha]}

API VK Капча позволяет создавать капча-сессию и валидировать токен, подтверждающий, что пользователь прошел проверку.

{cut(Получение эндпоинта и сервисного токена)}

1. Получите сервисный токен `service_token` для доступа к VK Капча. Для этого {linkto({@root}/applications-and-services/marketplace/initial-configuration/captcha-start#captcha-start)[text=разверните сервис из Marketplace]}.

   {include(../../../../_includes/_captcha-get-token.md)}

1. Используйте эндпоинт: `https://api.vk.ru/method`.
{/cut}

{note:info}
Исходную спецификацию в формате JSON вы можете скачать по [ссылке](assets/captcha-api.json "download").
{/note}

![{swagger}](assets/captcha-api.json)
