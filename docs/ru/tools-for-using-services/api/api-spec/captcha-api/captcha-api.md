# VK Капча {params[number=1;position=prefix;anchor=api-spec-captcha]}

API VK Капча позволяет создавать капча-сессию и валидировать токен, подтверждающий, что пользователь прошел проверку.

<details>
<summary>Получение эндпоинта и сервисного токена</summary>


1. Получите сервисный токен `service_token` для доступа к VK Капча. Для этого [разверните сервис из Marketplace](/ru/applications-and-services/marketplace/initial-configuration/captcha-start#captcha-start).

   
   <err>

   
   Не публикуйте токен в открытом доступе и никому не передавайте его, особенно если при подключении сервиса вы не ограничили список доменов и IP-адресов. С его помощью злоумышленники могут получить доступ к сервису за ваш счет.
   

   </err>

1. Используйте эндпоинт: `https://api.vk.ru/method`.
</details>

<info>


Исходную спецификацию в формате JSON вы можете скачать по [ссылке](assets/captcha-api.json "download").

</info>

![{swagger}](assets/captcha-api.json)
