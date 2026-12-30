# Настройка HTTP-заголовков {params[number=1;position=prefix;anchor=cdn-http-headers]}

## Добавление заголовков запросов {params[number=1.1;position=prefix;anchor=cdn-http-headers-add-request]}

Опция **Добавление заголовков запросов** позволяет задать собственные HTTP-заголовки, которые CDN-сервер добавит в запрос к серверу-источнику.

Чтобы добавить HTTP-заголовок в запрос:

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


1. Перейдите на вкладку **HTTP-заголовки**.
1. Включите опцию **Добавление заголовков запросов**.
1. Укажите название заголовка и значение. Допустимые символы для полей:

   - **Название заголовка**: латинские буквы, цифры, спецсимволы `_` и `-`;
   - **Значение**: латинские буквы, цифры, спецсимволы `_`, `.`, `/`, `:`, `-`, `=` и пробелы.

1. (Опционально) Нажмите кнопку **Добавить заголовок**, чтобы добавить еще один заголовок запроса. Укажите название заголовка и значение. Вы можете установить до 50 заголовков запроса.
1. (Опционально) Нажмите кнопку ![trash-icon](../../../../../assets/trash-icon.svg "inline"), чтобы удалить заголовок запроса.
1. Нажмите кнопку **Сохранить изменения**.

</tabpanel>
<tabpanel>




- При создании CDN-ресурса воспользуйтесь [методом](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `POST /projects/{project_id}/resources/`.

- Для существующего CDN-ресурса воспользуйтесь [методом](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `PUT /projects/{project_id}/resources/{resources_id}`.


В теле запроса в блоке `options` пропишите параметры `staticRequestHeaders`:

- Для подключения опции укажите `"enabled": true`, для отключения — `"enabled": false`.
- В параметре `value` пропишите заголовки и значения в формате `name: value`. Вы можете указать до 50 заголовков запроса. Допустимые символы для параметров:

  - `name`: латинские буквы, цифры, спецсимволы `_` и `-`.
  - `value`: латинские буквы, цифры, спецсимволы `_`, `.`, `/`, `:`, `-`, `=` и пробелы. Значение не может начинаться со спецсимвола и состоять только из спецсимволов.

Пример запроса:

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
        "staticRequestHeaders": {
            "enabled": true,
            "value": {
                "Header-One": "Value 1",
                "Header-Two": "Value 2"
            }
        },
    }
}'
```

</tabpanel>
</tabs>

## Добавление заголовков ответов {params[number=1.2;position=prefix;anchor=cdn-http-headers-add-response]}

Опция **Добавление заголовков ответов** позволяет задать собственные HTTP-заголовки, которые CDN-сервер добавит в ответ на запрос.

Чтобы добавить HTTP-заголовок в ответ:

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


1. Перейдите на вкладку **HTTP-заголовки**.
1. Включите опцию **Добавление заголовков ответов**.
1. Укажите название заголовка и значение. Допустимые символы для полей:

   - **Название заголовка**: латинские буквы, цифры, спецсимволы `_` и `-`;
   - **Значение**: латинские буквы, цифры, спецсимволы `` ` ``, `~`, `!`, `@`, `#`, `%`, `^`, `&`, `*`, `(`, `)`, `-`, `_`, `=`, `+`, `/`, `|`, `"`, `;`, `:`, `?`, `.`, `>`, `<`, `{`, `}`, `[`, `]` и пробел. Значение не может начинаться со спецсимвола и состоять только из спецсимволов.

1. (Опционально) Нажмите кнопку ![plus-icon](../../../../../assets/plus-icon.svg "inline") **Добавить заголовок**, чтобы добавить еще один заголовок запроса. Укажите название заголовка и значение. Вы можете установить до 50 заголовков ответа.
1. (Опционально) Нажмите кнопку ![Удалить](../../../../../assets/delete-icon.svg "inline"), чтобы удалить заголовок запроса.
1. Нажмите кнопку **Сохранить изменения**.

</tabpanel>
<tabpanel>




- При создании CDN-ресурса воспользуйтесь [методом](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `POST /projects/{project_id}/resources/`.

- Для существующего CDN-ресурса воспользуйтесь [методом](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `PUT /projects/{project_id}/resources/{resources_id}`.


В теле запроса в блоке `options` пропишите параметры `staticHeaders`:

- Для подключения опции укажите `"enabled": true`, для отключения — `"enabled": false`.
- В параметре `value` пропишите заголовки и значения в формате `name: value`. Вы можете указать до 50 заголовков ответа. Допустимые символы для параметров:

  - `name`: латинские буквы, цифры, спецсимволы `_` и `-`.
  - `value`: латинские буквы, цифры, спецсимволы `` ` ``, `~`, `!`, `@`, `#`, `%`, `^`, `&`, `*`, `(`, `)`, `-`, `_`, `=`, `+`, `/`, `|`, `"`, `;`, `:`, `?`, `.`, `>`, `<`, `{`, `}`, `[`, `]` и пробел. Значение не может начинаться со спецсимвола и состоять только из спецсимволов.

Пример запроса:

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
        "staticHeaders": {
            "enabled": true,
            "value": {
                "Header-One": "Value 1",
                "Header-Two": "Value 2"
            }
        },
    }
}'
```

</tabpanel>
</tabs>

## Поддержка заголовков CORS {params[number=1.3;position=prefix;anchor=cdn-http-headers-cors]}

Механизм [Cross-Origin Resource Sharing (CORS)](../../../../../storage/s3/concepts/access/s3-cors#s3-concepts-cors) использует заголовок ответа Access-Control-Allow-Origin, чтобы браузер пользователя получал разрешения на доступ к ресурсам, которые находятся на доменах, отличных от исходного.

Чтобы настроить HTTP-заголовок Access-Control-Allow-Origin:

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


1. Перейдите на вкладку **HTTP-заголовки**.
1. Включите опцию **HTTP-заголовок Access-Control-Allow-Origin**.
1. Выберите вариант настройки заголовка:

   - `*, для всех доменов`: разрешает отображать контент для всех доменов.
   - `"$http_origin", для всех доменов`: разрешает отображать контент для всех доменов, но в заголовке ответа Access-Control-Allow-Origin будет передаваться домен, с которого отправлен запрос.
   - `"$http_origin", если источник указан ниже`: разрешает отображать контент для указанных доменов:

     1. Укажите домен, для которого нужно отображать контент.
     1. (Опционально) Нажмите кнопку ![plus-icon](../../../../../assets/plus-icon.svg "inline") **Добавить домен**, чтобы добавить еще один домен.
     1. (Опционально) Нажмите кнопку ![trash-icon](../../../../../assets/trash-icon.svg "inline"), чтобы удалить домен из списка.

     В заголовке ответа будет передан домен, с которого отправлен запрос.

1. Нажмите кнопку **Сохранить изменения**.

</tabpanel>
<tabpanel>




- При создании CDN-ресурса воспользуйтесь [методом](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `POST /projects/{project_id}/resources/`.

- Для существующего CDN-ресурса воспользуйтесь [методом](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `PUT /projects/{project_id}/resources/{resources_id}`.


В теле запроса в блоке `options` пропишите параметры `cors`:

- Чтобы отключить опцию и не указывать никаких значений, пропишите `cors: null`.
- Для подключения опции укажите `"enabled": true`, для отключения — `"enabled": false`.
- В параметре `value` пропишите домены, для которых будет разрешено отображение контента.

Пример запроса:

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
        "cors": {
            "enabled": true,
            "value": [
                "first.example.com",
                "second.example.com"
            ]
        }
    }
}'
```

</tabpanel>
</tabs>

## Настройка разрешенных HTTP-методов {params[number=1.4;position=prefix;anchor=cdn-security-allowed-http]}

Опция **Разрешенные HTTP-методы** позволяет управлять разрешенными HTTP-методами запросов к CDN-ресурсу. По умолчанию разрешены методы: `GET`, `HEAD`. Чтобы разрешить методы `OPTIONS`, `DELETE`, `POST`, `PUT`, `PATCH`, обратитесь в [техническую поддержку](/ru/contacts).


Чтобы настроить разрешенные методы:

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


1. Перейдите на вкладку **HTTP-заголовки**.
1. Включите опцию **Разрешенные HTTP-методы**.
1. Выберите методы, которые CDN-ресурс должен обрабатывать.
1. Нажмите кнопку **Сохранить изменения**.

</tabpanel>
<tabpanel>




- При создании CDN-ресурса воспользуйтесь [методом](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `POST /projects/{project_id}/resources/`.

- Для существующего CDN-ресурса воспользуйтесь [методом](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `PUT /projects/{project_id}/resources/{resources_id}`.


В теле запроса в блоке `options` пропишите параметры `allowedHttpMethods`:

- для подключения опции укажите `"enabled": true`, для отключения — `"enabled": false`;
- в параметре `value` пропишите методы, которые должны быть доступны.

Пример запроса:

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
        "allowedHttpMethods": {
            "enabled": true,
            "value": [
                "GET",
                "HEAD"
            ]
        },
    }
}'
```

</tabpanel>
</tabs>

Если сервер не распознал указанный метод, вернется ответ с кодом 501 (Not Implemented). Если серверу метод известен, но он не разрешен на CDN-ресурсе, вернется ответ с кодом 405 (Method Not Allowed).
