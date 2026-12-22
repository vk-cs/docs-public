# Тестирование манифестов с системой развертывания {params[number=1;position=prefix;anchor=ibservice_upload_deploysystemtest]}

После локального тестирования манифестов Terraform и перед загрузкой сервисного пакета в магазин рекомендуется протестировать манифесты `plans/<PLAN_NAME>/deployment/deploy.tf` с системой развертывания. Это позволит убедиться в том, что все описанные ресурсы могут быть созданы системой развертывания.

<warn>



Перед тестированием с системой развертывания убедитесь, что OpenStack PID внесен в список поставщиков (подробнее — в разделе [Подготовительные операции](../ibservice_upload_prepare#ibservice_upload_prepare)).

</warn>

В процессе тестирования потребуются:

* Ключ для доступа к API. Ключ отображается в ЛК облачной платформы на странице настроек проекта (вкладка с информацией о доступе по API).
* Доменное имя облачной платформы — `https://cloud.vk.ru`.

Чтобы протестировать манифест Terraform с системой развертывания:

1. В ЛК облачной платформы включите двухфакторную аутентификацию (2FA) и доступ по API (подробнее — в разделе [Управление 2FA](/ru/access/iam/instructions/manage-2fa)).
1. Выполните API-запросы:

   1. Загрузите манифест в систему развертывания.
   1. Проверьте текущую конфигурацию загруженного манифеста.
   1. Создайте инстанс сервиса.
   1. Удалите инстанс сервиса.

   Параметры API-запросов описаны в следующих разделах.

<info>



В процессе создания, после создания и после удаления инстанса сервиса проверьте его состояние. Если статус инстанса сервиса `failed`, посмотрите лог ошибки (подробнее — в разделе [Просмотр логов инстанса сервиса](#deploysystemtest_log)).

</info>

## Загрузка манифеста Terraform в систему развертывания {params[number=1.1;position=prefix;anchor=upload_terraform_manifest]}

Чтобы загрузить манифест `plans/<PLAN_NAME>/deployment/deploy.tf` в систему развертывания, выполните запрос с параметрами, приведенными в [таблице 1](#tab_request_params).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_request_params" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Параметры запроса на загрузку манифеста</div>
<div class="pp-caption-block__content">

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
<td class="tableblock halign-left valign-top"><p class="tableblock">
Метод запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`POST`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Путь запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/hoe/config/<MANIFEST_NAME>`

Здесь:

* `<CLOUD_HOST>` — доменное имя облачной платформы.
* `<MANIFEST_NAME>` — имя манифеста</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тело запроса (`--data-binary`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Содержимое манифеста `plans/<PLAN_NAME>/deployment/deploy.tf`.

Если для тестирования требуются дополнительные ресурсы провайдеров, то добавьте их в тело запроса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<AUTH_TOKEN>` — ключ для доступа к API</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример запроса на загрузку манифеста</div>
<div class="pp-caption-block__content">


<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 \
-H 'x-auth-token: <AUTH_TOKEN>' \
--data-binary "@deploy.tf"
```

</tabpanel>
<tabpanel>



```console
curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 ^
-H "x-auth-token: <AUTH_TOKEN>" ^
--data-binary "@deploy.tf"
```

</tabpanel>
</tabs>


</div>
</div>

HTTP-коды ответа приведены в [таблице 2](#tab_http_codes).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_codes" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 2 — HTTP-коды ответа</div>
<div class="pp-caption-block__content">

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

</div>
</div>

При отправке запроса с именем манифеста, уже существующим в системе развертывания, конфигурация этого манифеста будет обновлена.

Манифесты загружаются в рамках одного аккаунта пользователя.

Все ранее загруженные конфигурации манифеста сохраняются в системе развертывания, чтобы обеспечить корректную работу Terraform. Инстанс сервиса развертывается с текущей конфигурацией манифеста, которую можно просмотреть с помощью GET-запроса `/hoe/config/<MANIFEST_NAME>` (подробнее — в разделе [Проверка текущей конфигурации манифеста Terraform](#check_terraform_configuration)).

## Проверка текущей конфигурации манифеста Terraform {params[number=1.2;position=prefix;anchor=check_terraform_configuration]}

Чтобы проверить текущую конфигурацию манифеста Terraform, находящуюся в системе развертывания, выполните запрос с параметрами, приведенными в [таблице 3](#tab_check_terraform_configuration).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_check_terraform_configuration" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 3 — Параметры запроса на проверку текущей конфигурации манифеста</div>
<div class="pp-caption-block__content">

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
<td class="tableblock halign-left valign-top"><p class="tableblock">
Метод запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`GET`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Путь запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/hoe/config/<MANIFEST_NAME>`

Здесь:

* `<CLOUD_HOST>` — доменное имя облачной платформы.
* `<MANIFEST_NAME>` — имя манифеста</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<AUTH_TOKEN>` — ключ для доступа к API</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример запроса на проверку текущей конфигурации манифеста</div>
<div class="pp-caption-block__content">


<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 \
-H 'x-auth-token: <AUTH_TOKEN>'
```

</tabpanel>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 ^
-H "x-auth-token: <AUTH_TOKEN>"
```

</tabpanel>
</tabs>


</div>
</div>

HTTP-коды ответа приведены в [таблице 4](#tab_http_codes_after_check).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_codes_after_check" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 4 — HTTP-коды ответа</div>
<div class="pp-caption-block__content">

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
<td class="tableblock halign-left valign-top"><p class="tableblock">
Запрос выполнен.

Ответ на запрос содержит текущую конфигурацию указанного манифеста Terraform</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Ошибка авторизации</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Манифест не найден</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Ошибка выполнения запроса</p></td>
</tr>
</tbody>
</table>

</div>
</div>

## Создание инстанса сервиса {params[number=1.3;position=prefix;anchor=create_service_instance]}

Чтобы создать инстанс сервиса, выполните запрос с параметрами, приведенными в [таблице 5](#tab_create_service_instance). Будут созданы ресурсы текущей конфигурации манифеста Terraform.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_create_service_instance" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 5 — Параметры запроса на создание инстанса сервиса</div>
<div class="pp-caption-block__content">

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
<td class="tableblock halign-left valign-top"><p class="tableblock">
Метод запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`POST`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Путь запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/hoe/object`

Здесь `<CLOUD_HOST>` — доменное имя облачной платформы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`Content-Type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`application/json`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тело запроса (`--data`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Укажите следующие параметры:

* `uuid` — идентификатор инстанса сервиса, сформированный с помощью генератора UUID4.
* `config` — имя манифеста.
* `vars` — внешние входные переменные манифеста. Задание значений для таких переменных в теле запроса имитирует действия пользователя в мастере конфигурации тарифного плана.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<AUTH_TOKEN>` — ключ для доступа к API</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример запроса на создание инстанса сервиса</div>
<div class="pp-caption-block__content">


<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object \
-H "Content-Type: application/json" \
-H 'x-auth-token: <AUTH_TOKEN>' \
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
-H "x-auth-token: <AUTH_TOKEN>" ^
--data "{\"uuid\": \"675f6f08-XXXX-f02311f795d7\", \"config\": \"test_1.0\", \"vars\": {\"sub_network\": \"a793470c-XXXX-67af6c178c8e\", \"image_uuid\": \"163ff752-XXXX-b0001e3e65d3\", \"volume_type\": \"ceph-ssd\", \"flavor_uuid\": \"6e61564f-XXXX-08df5fd84514\"}}"
```

</tabpanel>
</tabs>

Здесь:

* `sub_network` — ID подсети.
* `image_uuid` — ID образа сервиса.
* `volume_type` — тип диска.
* `flavor_uuid` — ID шаблона конфигурации ВМ.


</div>
</div>

HTTP-коды ответа приведены в [таблице 6](#tab_http_codes_after_create).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_codes_after_create" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 6 — HTTP-коды ответа</div>
<div class="pp-caption-block__content">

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

</div>
</div>

## Удаление инстанса сервиса {params[number=1.4;position=prefix;anchor=delete_service_instance]}

Чтобы удалить инстанс сервиса, созданный в результате выполнения манифеста Terraform, выполните запрос с параметрами, приведенными в [таблице 7](#tab_delete_service_instance).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_delete_service_instance" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 7 — Параметры запроса на удаление инстанса сервиса</div>
<div class="pp-caption-block__content">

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
<td class="tableblock halign-left valign-top"><p class="tableblock">
Метод запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Путь запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/hoe/object/<OBJECT_UUID>`

Здесь:

* `<CLOUD_HOST>` — доменное имя облачной платформы.
* `<OBJECT_UUID>` — идентификатор развертывания инстанса сервиса. Значение соответствует параметру `uuid` в запросе на развертывание инстанса сервиса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<AUTH_TOKEN>` — ключ для доступа к API</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример запроса на удаление инстанса сервиса</div>
<div class="pp-caption-block__content">


<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl -v -X DELETE https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 \
-H 'x-auth-token: <AUTH_TOKEN>'
```

</tabpanel>
<tabpanel>



```console
curl -v -X DELETE https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 ^
-H "x-auth-token: <AUTH_TOKEN>"
```

</tabpanel>
</tabs>


</div>
</div>

HTTP-коды ответа приведены в [таблице 8](#tab_http_codes_after_delete).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_codes_after_delete" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 8 — HTTP-коды ответа</div>
<div class="pp-caption-block__content">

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

</div>
</div>

## Проверка состояния инстанса сервиса {params[number=1.5;position=prefix;anchor=check_instance_status]}

Чтобы проверить состояние инстанса сервиса, выполните запрос с параметрами, приведенными в [таблице 9](#tab_check_instance_status).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_check_instance_status" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 9 — Параметры запроса на проверку состояния инстанса сервиса</div>
<div class="pp-caption-block__content">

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
<td class="tableblock halign-left valign-top"><p class="tableblock">
Метод запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`GET`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Путь запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/hoe/object/<OBJECT_UUID>`

Здесь:

* `<CLOUD_HOST>` — доменное имя облачной платформы.
* `<OBJECT_UUID>` — идентификатор развертывания инстанса сервиса. Значение соответствует параметру `uuid` в запросе на развертывание инстанса сервиса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<AUTH_TOKEN>` — ключ для доступа к API</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример запроса на проверку состояния инстанса сервиса</div>
<div class="pp-caption-block__content">


<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 \
-H 'x-auth-token: <AUTH_TOKEN>'
```

</tabpanel>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 ^
-H "x-auth-token: <AUTH_TOKEN>"
```

</tabpanel>
</tabs>


</div>
</div>

HTTP-коды ответа  приведены в [таблице 10](#tab_http_codes_status).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_codes_status" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 10 — HTTP-коды ответа</div>
<div class="pp-caption-block__content">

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
<td class="tableblock halign-left valign-top"><p class="tableblock">
Запрос выполнен.

Ответ на запрос содержит статус инстанса сервиса (`status`). Возможные статусы:

* `applying` — манифест выполняется, ресурсы в процессе создания.
* `running` — манифест выполнен, инстанс сервиса создан.
* `failed` — манифест завершен с ошибкой, инстанс сервиса не создан.
* `deleted` — инстанс сервиса удален</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Ошибка авторизации</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Идентификатор инстанса сервиса не найден</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Ошибка выполнения запроса</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример ответа на запрос, выполненный после удаления инстанса сервиса</div>
<div class="pp-caption-block__content">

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

</div>
</div>

Здесь:

* `uuid` — идентификатор развертывания инстанса сервиса.
* `target_status` — целевой статус инстанса сервиса (`deleted` или `running`).
* `vars` — входные переменные манифеста.
* `out` — выходные параметры манифеста.
* `status` — текущий статус инстанса сервиса.
* `conf_name` — имя пользователя, развернувшего сервис.
* `conf_hash` — хеш конфигурации инстанса сервиса.
* `pid` — идентификатор проекта пользователя, развернувшего сервис (OpenStack PID).
* `create_at` — дата и время, когда инстанс сервиса был создан.
* `update_at` — дата и время последнего обновления инстанса сервиса системой развертывания.
* `full_deployed` — успешно ли развернут инстанс сервиса (для статуса `deleted` значение равно `false`).
* `attempts` — количество выполненных повторных попыток при развертывании инстанса сервиса.
* `max_attempts` — максимальное количество повторных попыток.

## Просмотр логов инстанса сервиса {params[number=1.6;position=prefix;anchor=deploysystemtest_log]}

Чтобы просмотреть лог инстанса сервиса, выполните запрос с параметрами, приведенными в [таблице 11](#tab_log_request).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_log_request" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 11 — Параметры запроса на вывод лога инстанса сервиса</div>
<div class="pp-caption-block__content">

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
<td class="tableblock halign-left valign-top"><p class="tableblock">
Метод запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`GET`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Путь запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/logs/instance/<OBJECT_UUID>`

Здесь:

* `<CLOUD_HOST>` — доменное имя облачной платформы.
* `<OBJECT_UUID>` — идентификатор развертывания инстанса сервиса. Значение соответствует параметру `uuid` в запросе на развертывание инстанса сервиса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<AUTH_TOKEN>` — ключ для доступа к API</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример запроса на вывод лога инстанса сервиса</div>
<div class="pp-caption-block__content">


<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/logs/instance/675f6f08-XXXX-f02311f795d7 \
-H 'x-auth-token: <AUTH_TOKEN>'
```

</tabpanel>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/logs/instance/675f6f08-XXXX-f02311f795d7 ^
-H "x-auth-token: <AUTH_TOKEN>"
```

</tabpanel>
</tabs>


</div>
</div>

HTTP-коды ответа приведены в [таблице 12](#tab_http_codes_log).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_codes_log" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 12 — HTTP-коды ответа</div>
<div class="pp-caption-block__content">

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
<td class="tableblock halign-left valign-top"><p class="tableblock">
Запрос выполнен.

В ответе на запрос в параметре `message` отображаются логи инстанса сервиса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Ошибка авторизации</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Идентификатор инстанса сервиса не найден</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Ошибка выполнения запроса</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример ответа на запрос</div>
<div class="pp-caption-block__content">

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

</div>
</div>

## Просмотр логов и результатов работы агента {params[number=1.7;position=prefix;anchor=agent_log]}

Чтобы посмотреть логи и результаты работы агента:

1. Подключитесь к ВМ, на которой установлен агент, по протоколу удаленного доступа (подробнее — в разделе [Подключение к ВМ](/ru/computing/iaas/instructions/vm/vm-connect)) или с помощью VNC-консоли в ЛК облачной платформы.

   <info>

   

   Имя ВМ, на которой был установлен агент, задано в ресурсе `ivkcs_agent_init` или `ivkcs_user_data` в манифесте `plans/<PLAN_NAME>/deployment/deploy.tf`.

   

   </info>
1. Чтобы просмотреть логи, выполните команду `journalctl -u sower`.
1. Чтобы просмотреть результаты, перейдите в директорию `/etc/sower/result`.
