# Плагин логирования {params[number=1;position=prefix;anchor=logging-logging-plugin]}

Отправка логов пользовательских приложений в сервис Cloud Logging подключается и настраивается с помощью плагина логирования `vkcloudlogs-fluent-bit-plugin`. Он работает с интерфейсом для [Golang-плагинов](https://docs.fluentbit.io/manual/development/golang-output-plugins), который предоставляется сервисом [Fluent Bit](https://docs.fluentbit.io/manual).

## Параметры авторизации плагина {params[number=1.1;position=prefix;anchor=logging-auth-parameters]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock"> `auth_url`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Эндпоинт сервиса Keystone</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Параметр Auth URL в [личном кабинете VK Cloud](https://msk.cloud.vk.ru/app/any/project/keys)</p></td>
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
<td class="tableblock halign-left valign-top"><p class="tableblock"> Создается в личном кабинете VK Cloud на вкладке [Генерация учетных данных](https://msk.cloud.vk.ru/app/services/monitoring/logging/settings)</p></td>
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
<td class="tableblock halign-left valign-top"><p class="tableblock"> Для `user_id` пароль создается в личном кабинете VK Cloud на вкладке [Генерация учетных данных](https://msk.cloud.vk.ru/app/services/monitoring/logging/settings).

Для `user_name` используется пароль для входа в личный кабинет VK Cloud</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `key_file`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> JSON-файл, который содержит значения `user_id` и `password`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> <!--- no ---!></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `internal`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Параметр, указывающий, будет ли включена запись технических логов сервисов:
 
- `true` — включена;
- `false` — отключена.

По умолчанию: `true`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> <!--- no ---!></p></td>
</tr>
</tbody>
</table>
Допустимые варианты указания учетных данных пользователя:

- `user_id` и `password`;
- `key_file`;
- `user_name` и `password` (например, ваш логин и пароль для входа в личный кабинет VK Cloud).

<warn>


Аккаунты, сгенерированные для сервиса Cloud Logging, обладают только правом записывать логи. Поэтому авторизация с их использованием рекомендуется как более безопасная.

</warn>

## Параметры конфигурации плагина {params[number=1.2;position=prefix;anchor=logging-conf-parameters]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock"> `server_host_port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Адрес сервиса Cloud Logging (`cloudlogs.mcs.mail.ru:443`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `service_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Идентификатор сервиса в системе логирования:

- `databases` — сервис Cloud Databases.
- `containers` — сервис Managed Containers.

Если не указан, будет присвоено значение `default`.

Если необходимо, создайте собственные идентификаторы через [техническую поддержку](/ru/contacts) или самостоятельно [на вкладке](https://msk.cloud.vk.ru/app/services/monitoring/logging/settings) **Прочие ресурсы** в настройках раздела **Мониторинг → Логирование**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `group_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Идентификатор группы логов. По умолчанию: значение параметра [Tag](https://docs.fluentbit.io/manual/concepts/key-concepts#tag), присвоенное событию в Fluent Bit</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `group_id_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Имя параметра, содержащего идентификатор группы логов. Используется, если не указан параметр `group_id`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `stream_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Идентификатор источника логов, например, идентификатор инстанса (`instance_id`) или ВМ (`vm_id`). По умолчанию: пустое значение</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `stream_id_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Имя параметра, содержащего идентификатор источника логов. Используется, если не указан параметр `stream_id`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `message_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Имя параметра, содержащего сообщение, которое будет добавляться в каждую запись лога. По умолчанию: `message`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `level_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Имя параметра, содержащего значение уровня логирования. По умолчанию: `level`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `default_level`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Значение уровня логирования. Используется, если не указан параметр с именем, заданным в `level_key`. По умолчанию: `debug`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `default_payload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Строка в формате JSON, содержащая пары ключ/значение, которые будут добавляться в `payload` каждой записи лога.

Пример: `{"tag": "example", "case": 3}`

По умолчанию: пустая строка</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `tls_on`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Параметр, указывающий, включен ли протокол TLS для адреса `server_host_port`:

- `true` — включен;
- `false` — отключен.

По умолчанию: `true`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `tls_verify`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Параметр, указывающий, включена ли проверка сертификата TLS для адреса `server_host_port`:

- `true` — включена;
- `false` — отключена.

По умолчанию: `true`</p></td>
</tr>
</tbody>
</table>

Примеры настройки плагина с помощью параметров авторизации и конфигурации приведены в разделах [Установка плагина](../../instructions/connect-plugin#logging-connect-plugin) и [Управление агентом логирования](../../instructions/manage-vkcloudlogs-plugin#logging-manage-plugin).
