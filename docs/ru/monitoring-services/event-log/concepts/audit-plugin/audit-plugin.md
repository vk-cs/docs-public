# Плагин аудита слоя данных {params[number=1;position=prefix;anchor=event-log-audit-plugin]}

Отправка логов слоя данных (data plane) в сервисе Cloud Audit подключается и настраивается с помощью плагина логирования `vkcloudaudit-fluent-bit-plugin`. Он работает с интерфейсом для [Golang-плагинов](https://docs.fluentbit.io/manual/development/golang-output-plugins), который предоставляется сервисом [Fluent Bit](https://docs.fluentbit.io/manual).

Примеры источников событий для слоя данных:

- Kubernetes (Kubernetes auditing);
- Операционная система (служба auditd).

Сбор событий из некоторых источников, например Kubernetes, уже интегрирован в сервис аудита.
Вы можете добавить любые другие источники, самостоятельно [установив и настроив](../../instructions/connect-plugin#event-log-connect-plugin) плагин.

## Параметры авторизации плагина {params[number=1.1;position=prefix;anchor=event-log-auth-parameters]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 33.3333%;">
<col style="width: 33.3335%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Обязательный</th>
<th class="tableblock halign-left valign-top"> Описание</th>
<th class="tableblock halign-left valign-top"> Где найти</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `auth_type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Тип аутентификации:

- `keystone`;
- `disabled`.

По умолчанию: `keystone`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><!--- no ---!></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `auth_url`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Эндпоинт сервиса Keystone</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Параметр Auth URL в [личном кабинете VK Cloud](https://msk.cloud.vk.ru/app/any/project/keys)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `auth_timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Максимальное время, которое приложение ждет ответа от сервиса аутентификации при проверке учетных данных пользователя.

По умолчанию: `5s`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><!--- no ---!></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `project_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Идентификатор проекта VK Cloud, в который будут записываться логи</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Параметр Project ID в [личном кабинете VK Cloud](https://msk.cloud.vk.ru/app/any/project/keys).

Пример: `a1b2c3d4e5f6g7h8i9a1b2c3d4e5f6g7`

Не путайте с Project Name вида `mcs1234567890`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `user_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ID пользователя, от имени которого будут записываться логи</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> <!--- no ---></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `user_name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Логин пользователя, от имени которого будут записываться логи</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Параметр Username в [личном кабинете VK Cloud](https://msk.cloud.vk.ru/app/any/project/keys)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `password`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Пароль пользователя, от имени которого будут записываться логи</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Для `user_name` используется пароль для входа в личный кабинет VK Cloud</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `key_file`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> JSON-файл, который содержит значения `user_id` и `password`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> <!--- no ---></p></td>
</tr>
</tbody>
</table>

Допустимые варианты указания учетных данных пользователя:

- `user_id` и `password`;
- `key_file`;
- `user_name` и `password` (например, ваш логин и пароль для входа в личный кабинет VK Cloud).

## Параметры конфигурации плагина {params[number=1.2;position=prefix;anchor=event-log-conf-parameters]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 60%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Обязательный</th>
<th class="tableblock halign-left valign-top"> Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `server_host`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Эндпоинт API для получения данных аудита:

- `https://msk.cloud.vk.ru/audit/c2s` — для региона Москва;
- `https://kz.cloud.vk.kz/audit/c2s` — для региона Казахстан</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `source_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Идентификатор источника событий аудита (например, `databases` для сервиса Cloud Databases). Задается пользователем</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Максимальное время ожидания запроса. По умолчанию: `5s`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `idle_timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Время, через которое неактивное keepalive-соединение будет закрыто. По умолчанию: `1s`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `max_conns`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Максимальное количество соединений. По умолчанию: `512`</p></td>
</tr>
</tbody>
</table>
