# Управление публичными DNS-зонами {params[number=1;position=prefix;anchor=api-spec-dns]}

REST API [публичного DNS](../../../../../networks/dns/instructions/publicdns#dns-publicdns) поддерживает управление ресурсами:

- просмотр списков DNS-зон и их записей;
- создание DNS-зон и их записей;
- просмотр параметров DNS-зон и их записей;
- изменение DNS-зон и их записей;
- удаление DNS-зон и их записей.

<details>
<summary>Получение эндпоинта, авторизация и аутентификация</summary>


1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Включите](../../../rest-api/enable-api#rest-api-enable-activate) доступ по API, если это еще не сделано.
1. Нажмите на имя пользователя в шапке страницы и выберите **Настройки проекта**.
1. Перейдите на вкладку **API Endpoints**.
1. Найдите в блоке **Сервис OpenStack** эндпоинт **Publicdns**.
1. [Получите](../../../rest-api/case-keystone-token#rest-api-keystone-token) токен доступа `X-Auth-Token`. Используйте токен в заголовке при отправке запросов.

Пример запроса:

```curl
curl --location "https://mcs.mail.ru/public-dns/v2/dns/" \
--header "X-Auth-Token: gAAAAABlLjgzyxXXXX" \
--header "Content-Type: application/json"
```
</details>

<info>


Исходную спецификацию в формате JSON вы можете скачать по [ссылке](assets/public-dns-api.json "download").

</info>

![{swagger}](assets/public-dns-api.json)
