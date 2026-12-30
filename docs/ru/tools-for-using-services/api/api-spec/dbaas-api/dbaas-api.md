# Cloud Databases {params[number=1;position=prefix;anchor=api-spec-dbaas]}

API сервиса [Cloud Databases](../../../../dbs/dbaas#dbaas-dbaas) поддерживает работу с облачными базами данных:

- получение информации о возможностях инстансов, кластеров и хранилищ данных;
- управление базами данных, хранилищами данных, инстансами и кластерами;
- управление конфигурациями;
- управление резервным копированием;
- управление пользователями;
- просмотр журнала биллинга.

<details>
<summary>Получение эндпоинта, авторизация и аутентификация</summary>


1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Включите](../../rest-api/enable-api#rest-api-enable-activate) доступ по API, если это еще не сделано.
1. Нажмите на имя пользователя в шапке страницы и выберите **Настройки проекта**.
1. Перейдите на вкладку **API Endpoints**.
1. Найдите эндпоинт **Trove** в блоке **Сервис OpenStack**.
1. [Получите](../../rest-api/case-keystone-token#rest-api-keystone-token) токен доступа `X-Auth-Token`.
</details>

<info>


Исходную спецификацию в формате JSON вы можете скачать по [ссылке](assets/dbaasapi-swagger.json "download").

</info>

![{swagger}](assets/dbaasapi-swagger.json)
