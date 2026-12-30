# Менеджер ключей {params[number=1;position=prefix;anchor=api-spec-km]}

API [менеджера ключей](../../../../security/key-manager#security-key-manager) позволяет управлять ключами шифрования и их версиями.

<details>
<summary>Получение эндпоинта, авторизация и аутентификация</summary>


1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Включите](../../../../access/iam/instructions/manage-2fa#iam-manage-2fa-on) двухфакторную аутентификацию, если это еще не сделано.
1. [Включите](../../rest-api/enable-api#rest-api-enable-activate) доступ по API, если это еще не сделано.
1. Нажмите на имя пользователя в шапке страницы и выберите **Настройки проекта**.
1. Перейдите на вкладку **API Endpoints**.
1. Найдите эндпоинт для менеджера ключей. Если его нет в списке, используйте `https://msk.cloud.vk.ru/kms/user/v1/`.
1. [Получите](../../rest-api/case-keystone-token#rest-api-keystone-token) токен доступа `X-Auth-Token`.
</details>

<info>


Исходную спецификацию в формате JSON вы можете скачать по [ссылке](assets/key-manager-api.json "download").

</info>

![{swagger}](assets/key-manager-api.json)
