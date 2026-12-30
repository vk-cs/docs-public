# Настройка доступа и параметров безопасности {params[number=1;position=prefix;anchor=cdn-security]}

## Настройка политики доступа по странам {params[number=1.1;position=prefix;anchor=cdn-security-access-policy-country]}

Настройка позволяет защитить контент от несанкционированного доступа из определенных стран.

Чтобы настроить политику безопасности по странам:

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>API</tab>
</tablist>
<tabpanel>




1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](/ru/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный CDN-ресурс.
1. Перейдите в раздел **CDN → CDN-ресурсы**.
1. Нажмите на имя нужного персонального домена в списке.


1. Перейдите на вкладку **Безопасность**.
1. Включите опцию **Настроить политику доступа по странам**.
1. Выберите тип политики:

   - **Разрешающая** — разрешает доступ к контенту всем странам, кроме выбранных;
   - **Блокирующая** — блокирует доступ к контенту всем странам, кроме выбранных.

1. Выберите страны, которым нужно запретить или разрешить доступ к контенту. Страны указаны в списке в формате [ISO 3166-1 alpha-2](https://www.iso.org/ru/iso-3166-country-codes.html). Доступен множественный выбор.
1. Нажмите кнопку **Сохранить изменения**.

</tabpanel>
<tabpanel>




- При создании CDN-ресурса воспользуйтесь [методом](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `POST /projects/{project_id}/resources/`.

- Для существующего CDN-ресурса воспользуйтесь [методом](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `PUT /projects/{project_id}/resources/{resources_id}`.


В теле запроса в блоке `options` пропишите параметры `country_acl`.

Пример запроса для разрешения доступа к контенту только из Российской Федерации и Казахстана:

```json
curl --location --request PUT 'https://msk.cloud.vk.ru/api/cdn/api/v1/projects/examplef8f67/resources/175281'\
--header 'X-Auth-Token: example6UjMOd'\
--header 'Content-Type: application/json'\
--data '{
    "originGroup": 267760,
    "originGroup_name": "exampleorigin",
    "secondaryHostnames": [],
    "options":
        {
        "country_acl": {
            "enabled": true,
            "excepted_values": [
                "RU",
                "KZ"
            ],
            "policy_type": "deny"
        }
    }
}'
```

</tabpanel>
</tabs>

## Настройка политики доступа по домену {params[number=1.2;position=prefix;anchor=cdn-security-access-policy-domain]}

Настройка позволяет защитить контент от публикации на других сайтах.

Чтобы настроить политику безопасности по доменам:

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>API</tab>
</tablist>
<tabpanel>




1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](/ru/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный CDN-ресурс.
1. Перейдите в раздел **CDN → CDN-ресурсы**.
1. Нажмите на имя нужного персонального домена в списке.


1. Перейдите на вкладку **Безопасность**.
1. Включите опцию **Настроить политику доступа по домену**.
1. Выберите тип политики:

   - **Разрешающая** — разрешает доступ к контенту всем доменам, кроме указанных;
   - **Блокирующая** — блокирует доступ к контенту всем доменам, кроме указанных.

1. Введите домен или маску домена без `http://` или `https://`. Например, `example.com`, `*.example.com`. Доступен ввод нескольких доменов.
1. (Опционально) Включите опцию **Обращение по прямой ссылке** для разрешения или запрета указанным сайтам обращаться к CDN-ресурсу по прямой ссылке.
1. Нажмите кнопку **Сохранить изменения**.

</tabpanel>
<tabpanel>




- При создании CDN-ресурса воспользуйтесь [методом](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `POST /projects/{project_id}/resources/`.

- Для существующего CDN-ресурса воспользуйтесь [методом](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `PUT /projects/{project_id}/resources/{resources_id}`.


В теле запроса в блоке `options` пропишите параметры `referrer_acl`.

Пример запроса для разрешения доступа к контенту только для поддоменов домена `vk.ru`:

```json
curl --location --request PUT 'https://msk.cloud.vk.ru/api/cdn/api/v1/projects/examplef8f67/resources/175281'\
--header 'X-Auth-Token: example6UjMOd'\
--header 'Content-Type: application/json'\
--data '{
    "originGroup": 267760,
    "originGroup_name": "exampleorigin",
    "secondaryHostnames": [],
    "options":
        {
        "referrer_acl": {
            "enabled": true,
            "excepted_values": [
                "*.vk.ru"
            ],
            "policy_type": "deny"
        }
      }
}'
```

</tabpanel>
</tabs>

## Настройка политики доступа по IP-адресам {params[number=1.3;position=prefix;anchor=cdn-security-access-policy-ip]}

Настройка позволяет запретить доступ к контенту для определенных IP-адресов.

Чтобы настроить политику безопасности по IP-адресам:

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>API</tab>
</tablist>
<tabpanel>




1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](/ru/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный CDN-ресурс.
1. Перейдите в раздел **CDN → CDN-ресурсы**.
1. Нажмите на имя нужного персонального домена в списке.


1. Перейдите на вкладку **Безопасность**.
1. Включите опцию **Настроить политику доступа по IP-адресам**.
1. Выберите тип политики:

   - **Разрешающая** — разрешает доступ к контенту всем IP-адресам, кроме указанных;
   - **Блокирующая** — блокирует доступ к контенту всем IP-адресам, кроме указанных.

1. Введите IP-адреса с маской подсети. Например, `192.168.3.2/32` или `2a03:d000:2980:7::8/128`. Политика доступа работает по адресам сетей, вычисленных на основе указанных IP-адресов. Если два или более IP-адреса принадлежат одной сети, достаточно указать только один из этих IP-адресов.
1. Нажмите кнопку **Сохранить изменения**.

</tabpanel>
<tabpanel>




- При создании CDN-ресурса воспользуйтесь [методом](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `POST /projects/{project_id}/resources/`.

- Для существующего CDN-ресурса воспользуйтесь [методом](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `PUT /projects/{project_id}/resources/{resources_id}`.


В теле запроса в блоке `options` пропишите параметры `ip_address_acl`.

Пример запроса для запрета доступа к контенту с IP-адресов `192.168.1.100/32` и `10.10.10.10/24`:

```json
curl --location --request PUT 'https://msk.cloud.vk.ru/api/cdn/api/v1/projects/examplef8f67/resources/175281'\
--header 'X-Auth-Token: example6UjMOd'\
--header 'Content-Type: application/json'\
--data '{
    "originGroup": 267760,
    "originGroup_name": "exampleorigin",
    "secondaryHostnames": [],
    "options":
        {
        "ip_address_acl": {
            "enabled": true,
            "excepted_values": [
                "192.168.1.100/32",
                "10.10.10.10/24"
            ],
            "policy_type": "allow"
        }
    }
}'   

```

</tabpanel>
</tabs>

## Выбор версий протокола TLS {params[number=1.4;position=prefix;anchor=cdn-security-tls-versions]}

Настройка позволяет выбрать определенные версии протокола TLS, которые будут использоваться для шифрования HTTPS-трафика, получаемого конечным пользователем через CDN. Если опция отключена, используются все доступные версии:

- SSL 3.0,
- TLS 1.0,
- TLS 1.1,
- TLS 1.2,
- TLS 1.3.

Чтобы выбрать версии протокола TLS:

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>




1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](/ru/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный CDN-ресурс.
1. Перейдите в раздел **CDN → CDN-ресурсы**.
1. Нажмите на имя нужного персонального домена в списке.


1. Перейдите на вкладку **Безопасность**.
1. Включите опцию **Настроить разрешенные версии TLS**.
1. Выберите из списка нужные версии или удалите ненужные. В списке должна быть хотя бы одна версия.
1. Нажмите кнопку **Сохранить изменения**.

</tabpanel>
</tabs>
