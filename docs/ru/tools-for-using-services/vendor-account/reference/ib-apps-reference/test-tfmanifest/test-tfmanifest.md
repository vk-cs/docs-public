Ниже описаны методы API для тестирования манифеста Terraform с системой развертывания.

## Загрузка манифеста Terraform в систему развертывания {params[anchor=upload_terraform_manifest]}

Запрос загружает манифест Terraform в систему развертывания.

Параметры запроса на загрузку манифеста `plans/<ИМЯ_ПЛАНА>/deployment/deploy.tf`:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Значение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Метод запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`POST`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Путь запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`https://<ХОСТ_VK_CLOUD>/marketplace/api/infra-api/api/v1-public/hoe/config/<ИМЯ_МАНИФЕСТА>`

Здесь:

* `<ХОСТ_VK_CLOUD>` — доменное имя платформы VK Cloud (`https://cloud.vk.ru`).
* `<ИМЯ_МАНИФЕСТА>` — имя манифеста в системе развертывания</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тело запроса (`--data-binary`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Содержимое манифеста `plans/<ИМЯ_ПЛАНА>/deployment/deploy.tf`.

Если для тестирования требуются дополнительные ресурсы провайдеров, их нужно добавить в тело запроса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<ТОКЕН_ДОСТУПА>` — токен доступа к API</p></td>
</tr>
</tbody>
</table>

Пример запроса:

<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 \
-H 'x-auth-token: <ТОКЕН_ДОСТУПА>' \
--data-binary "@deploy.tf"
```

</tabpanel>
<tabpanel>



```console
curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 ^
-H "x-auth-token: <ТОКЕН_ДОСТУПА>" ^
--data-binary "@deploy.tf"
```

</tabpanel>
</tabs>

HTTP-коды ответа:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">201</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Манифест загружен или обновлен</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">400, 500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка выполнения запроса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка авторизации</p></td>
</tr>
</tbody>
</table>

При отправке запроса с именем манифеста, уже существующим в системе развертывания, конфигурация этого манифеста будет обновлена. Все ранее загруженные конфигурации манифеста будут сохранены в системе развертывания, чтобы обеспечить корректную работу Terraform.

## Проверка текущей конфигурации манифеста Terraform {params[anchor=check_terraform_configuration]}

Запрос возвращает текущую конфигурацию указанного в запросе манифеста Terraform.

Параметры запроса:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Значение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Метод запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GET`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Путь запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`https://<ХОСТ_VK_CLOUD>/marketplace/api/infra-api/api/v1-public/hoe/config/<ИМЯ_МАНИФЕСТА>`

Здесь:

* `<ХОСТ_VK_CLOUD>` — доменное имя платформы VK Cloud (`https://cloud.vk.ru`).
* `<ИМЯ_МАНИФЕСТА>` — имя манифеста в системе развертывания</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<ТОКЕН_ДОСТУПА>` — ключ для доступа к API</p></td>
</tr>
</tbody>
</table>

Пример запроса:

<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 \
-H 'x-auth-token: <ТОКЕН_ДОСТУПА>'
```

</tabpanel>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 ^
-H "x-auth-token: <ТОКЕН_ДОСТУПА>"
```

</tabpanel>
</tabs>

HTTP-коды ответа:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрос выполнен.

Ответ на запрос содержит текущую конфигурацию указанного манифеста Terraform</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка авторизации</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Манифест не найден</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка выполнения запроса</p></td>
</tr>
</tbody>
</table>

## Создание инстанса сервиса {params[anchor=create_service_instance]}

Запрос создает ресурсы согласно текущей конфигурации манифеста Terraform.

Параметры запроса на создание инстанса сервиса:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Значение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Метод запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`POST`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Путь запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`https://<ХОСТ_VK_CLOUD>/marketplace/api/infra-api/api/v1-public/hoe/object`

Здесь `<ХОСТ_VK_CLOUD>` — доменное имя платформы VK Cloud (`https://cloud.vk.ru`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Content-Type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`application/json`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тело запроса (`--data`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Должны быть указаны следующие параметры:

* `uuid` — идентификатор инстанса сервиса, сформированный с помощью генератора UUID4.
* `config` — имя манифеста в системе развертывания.
* `vars` — внешние входные переменные манифеста. Задание значений для таких переменных в теле запроса имитирует действия пользователя в мастере конфигурации тарифного плана</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<ТОКЕН_ДОСТУПА>` — ключ для доступа к API</p></td>
</tr>
</tbody>
</table>

Пример запроса:

<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object \
-H "Content-Type: application/json" \
-H 'x-auth-token: <ТОКЕН_ДОСТУПА>' \
--data '{
  "uuid": "675f6f08-XXXX-f02311f795d7",
  "config": "test_1.0",
  "vars": {
    "sub_network": "a793470c-XXXX-67af6c178c8e",
    "image_uuid": "163ff752-XXXX-b0001e3e65d3",
    "volume_type": "ceph-ssd",
    "flavor_uuid": "6e61564f-XXXX-08df5fd84514"
    }
  }'
```

</tabpanel>
<tabpanel>



```console
curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object ^
-H "Content-Type: application/json" ^
-H "x-auth-token: <ТОКЕН_ДОСТУПА>" ^
--data "{\"uuid\": \"675f6f08-XXXX-f02311f795d7\", \"config\": \"test_1.0\", \"vars\": {\"sub_network\": \"a793470c-XXXX-67af6c178c8e\", \"image_uuid\": \"163ff752-XXXX-b0001e3e65d3\", \"volume_type\": \"ceph-ssd\", \"flavor_uuid\": \"6e61564f-XXXX-08df5fd84514\"}}"
```

</tabpanel>
</tabs>

Здесь:

* `sub_network` — ID подсети.
* `image_uuid` — ID образа сервиса.
* `volume_type` — тип диска.
* `flavor_uuid` — ID шаблона конфигурации ВМ.

HTTP-коды ответа:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">201</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстанс сервиса создан</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">400, 500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка выполнения запроса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка авторизации</p></td>
</tr>
</tbody>
</table>

## Удаление инстанса сервиса {params[anchor=delete_service_instance]}

Запрос удаляет инстанс сервиса, созданный в результате выполнения манифеста Terraform

Параметры запроса:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Значение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Метод запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Путь запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`https://<ХОСТ_VK_CLOUD>/marketplace/api/infra-api/api/v1-public/hoe/object/<UUID_ОБЪЕКТА>`

Здесь:

* `<ХОСТ_VK_CLOUD>` — доменное имя платформы VK Cloud (`https://cloud.vk.ru`).
* `<UUID_ОБЪЕКТА>` — идентификатор развертывания инстанса сервиса. Значение соответствует параметру `uuid` в запросе на [создание инстанса сервиса](#create_service_instance)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<ТОКЕН_ДОСТУПА>` — ключ для доступа к API</p></td>
</tr>
</tbody>
</table>

Пример запроса:

<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl -v -X DELETE https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 \
-H 'x-auth-token: <ТОКЕН_ДОСТУПА>'
```

</tabpanel>
<tabpanel>



```console
curl -v -X DELETE https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 ^
-H "x-auth-token: <ТОКЕН_ДОСТУПА>"
```

</tabpanel>
</tabs>

HTTP-коды ответа:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">201</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстанс сервиса удален</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">400, 500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка выполнения запроса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка авторизации</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Манифест не найден</p></td>
</tr>
</tbody>
</table>

## Проверка состояния инстанса сервиса {params[anchor=check_instance_status]}

Запрос возвращает статус инстанса сервиса.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Значение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Метод запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GET`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Путь запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`https://<ХОСТ_VK_CLOUD>/marketplace/api/infra-api/api/v1-public/hoe/object/<UUID_ОБЪЕКТА>`

Здесь:

* `<ХОСТ_VK_CLOUD>` — доменное имя платформы VK Cloud (`https://cloud.vk.ru`).
* `<UUID_ОБЪЕКТА>` — идентификатор развертывания инстанса сервиса. Значение соответствует параметру `uuid` в запросе на [создание инстанса сервиса](#create_service_instance)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<ТОКЕН_ДОСТУПА>` — ключ для доступа к API</p></td>
</tr>
</tbody>
</table>

Пример запроса:

<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 \
-H 'x-auth-token: <ТОКЕН_ДОСТУПА>'
```

</tabpanel>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 ^
-H "x-auth-token: <ТОКЕН_ДОСТУПА>"
```

</tabpanel>
</tabs>

HTTP-коды ответа:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрос выполнен.

Ответ на запрос содержит статус инстанса сервиса (`status`). Возможные статусы:

* `applying` — манифест выполняется, ресурсы в процессе создания.
* `running` — манифест выполнен, инстанс сервиса создан.
* `failed` — манифест завершен с ошибкой, инстанс сервиса не создан.
* `deleted` — инстанс сервиса удален</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка авторизации</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор инстанса сервиса не найден</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка выполнения запроса</p></td>
</tr>
</tbody>
</table>

Пример ответа на запрос, выполненный после удаления инстанса сервиса:

```yaml
{
    "uuid": "675f6f08-XXXX-f02311f795d7",
    "target_status": "deleted",
    "vars": {},
    "out": "{}",
    "status": "deleted",
    "conf_name": "user@vk.team",
    "conf_hash": "75587baeXXXX",
    "pid": "b66dde3dXXXX",
    "create_at": "2023-04-26T13:57:54.849565Z",
    "update_at": "2023-04-26T14:02:42.667399Z",
    "full_deployed": false,
    "attempts": 0,
    "max_attempts": 15
}
```

Здесь:

* `uuid` — идентификатор развертывания инстанса сервиса.
* `target_status` — целевой статус инстанса сервиса (`deleted` или `running`).
* `vars` — входные переменные манифеста.
* `out` — выходные параметры манифеста.
* `status` — текущий статус инстанса сервиса.
* `conf_name` — имя пользователя, развернувшего сервис.
* `conf_hash` — хеш конфигурации инстанса сервиса.
* `pid` — идентификатор проекта пользователя, развернувшего сервис (Project ID).
* `create_at` — дата и время, когда инстанс сервиса был создан.
* `update_at` — дата и время последнего обновления инстанса сервиса системой развертывания.
* `full_deployed` — успешно ли развернут инстанс сервиса (для статуса `deleted` значение равно `false`).
* `attempts` — количество выполненных повторных попыток при развертывании инстанса сервиса.
* `max_attempts` — максимальное количество повторных попыток.

## Просмотр логов инстанса сервиса {params[anchor=deploysystemtest_log]}

Запрос возвращает логи инстанса сервиса.

Параметры запроса:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Значение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Метод запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GET`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Путь запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`https://<ХОСТ_VK_CLOUD>/marketplace/api/infra-api/api/v1-public/logs/instance/<UUID_ОБЪЕКТА>`

Здесь:

* `<ХОСТ_VK_CLOUD>` — доменное имя платформы VK Cloud (`https://cloud.vk.ru`).
* `<UUID_ОБЪЕКТА>` — идентификатор развертывания инстанса сервиса. Значение соответствует параметру `uuid` в запросе на [создание инстанса сервиса](#create_service_instance)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<ТОКЕН_ДОСТУПА>` — ключ для доступа к API</p></td>
</tr>
</tbody>
</table>

Пример запроса:

<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/logs/instance/675f6f08-XXXX-f02311f795d7 \
-H 'x-auth-token: <ТОКЕН_ДОСТУПА>'
```

</tabpanel>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/logs/instance/675f6f08-XXXX-f02311f795d7 ^
-H "x-auth-token: <ТОКЕН_ДОСТУПА>"
```

</tabpanel>
</tabs>

HTTP-коды ответа:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрос выполнен.

В ответе на запрос в параметре `message` отображаются логи инстанса сервиса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка авторизации</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор инстанса сервиса не найден</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка выполнения запроса</p></td>
</tr>
</tbody>
</table>

Пример ответа:

```yaml
[
  {
    "message": " Apply complete! Resources: 1 added, 0 changed, 0 destroyed. ",
    "src": "terraform",
    "level": "debug",
    "created_at": "2024-05-30T08:32:24Z",
    "uuid": "675f6f08-XXXX-f02311f795d7",
    "broker_id": ""
  }
]
```
