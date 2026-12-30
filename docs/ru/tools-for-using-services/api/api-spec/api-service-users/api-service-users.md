# Сервисные учетные записи {params[number=1;position=prefix;anchor=api-spec-service-users]}

REST API Service Users поддерживает управление [сервисными учетными записями](../../../../access/iam/concepts/service-accounts#iam-concepts-service-accounts):

- просмотр списка сервисных учетных записей;
- просмотр, создание и удаление сервисных учетных записей;
- скачивание OpenStack RC-файла для авторизации.

<details>
<summary>Получение эндпоинта, авторизация и аутентификация</summary>


1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Включите](../../rest-api/enable-api#rest-api-enable-activate) доступ по API, если это еще не сделано.
1. Нажмите на имя пользователя в шапке страницы и выберите **Настройки проекта**.
1. Перейдите на вкладку **API Endpoints**.
1. Найдите в блоке **Сервис OpenStack** эндпоинт **Service Users**. Если его нет в списке, используйте `https://msk.cloud.vk.ru/service-users/`.
1. [Получите](../../rest-api/case-keystone-token#rest-api-keystone-token) токен доступа `X-Auth-Token`. Используйте токен в заголовке при отправке запросов.
</details>

<info>


Исходную спецификацию в формате JSON вы можете скачать по [ссылке](assets/api-service-users.json "download").

</info>

![{swagger}](assets/api-service-users.json)
