# Data plane audit plugin {params[number=1;position=prefix;anchor=event-log-audit-plugin]}

Sending data plane logs to the Cloud Audit service is enabled and configured using the `vkcloudaudit-fluent-bit-plugin` logging plugin. It works with the [Golang plugin interface](https://docs.fluentbit.io/manual/development/golang-output-plugins) provided by the [Fluent Bit](https://docs.fluentbit.io/manual) service.

Examples of event sources for the data plane:

- Kubernetes (Kubernetes auditing);
- PostgreSQL (pgAudit extension);
- Operating system (auditd service).

Event collection from some sources, such as Kubernetes, is already integrated into the audit service.
You can add any other sources by [installing and configuring](../../instructions/connect-plugin#event-log-connect-plugin) the plugin yourself.

## Plugin authorization parameters {params[number=1.1;position=prefix;anchor=event-log-auth-parameters]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 33.3333%;">
<col style="width: 33.3335%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Required</th>
<th class="tableblock halign-left valign-top"> Description</th>
<th class="tableblock halign-left valign-top"> Where to find</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `auth_type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Authentication type:

- `keystone`;
- `disabled`.

Default: `keystone`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><!--- no ---!></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `auth_url`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Keystone service endpoint</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Auth URL parameter in the [VK Cloud management console](https://msk.cloud.vk.ru/app/any/project/keys)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `auth_timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Maximum time the application waits for a response from the authentication service when validating the user's credentials.

Default: `5s`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><!--- no ---!></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `project_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ID of the VK Cloud project where logs will be written</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Project ID parameter in the [VK Cloud management console](https://msk.cloud.vk.ru/app/any/project/keys).

Example: `a1b2c3d4e5f6g7h8i9a1b2c3d4e5f6g7`

Do not confuse it with a Project Name like `mcs1234567890`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `user_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> User ID on whose behalf logs will be written</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> <!--- no ---></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `user_name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Username on whose behalf logs will be written</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Username parameter in the [VK Cloud management console](https://msk.cloud.vk.ru/app/any/project/keys)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `password`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Password of the user on whose behalf logs will be written</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> For `user_name`, use the password you use to sign in to the VK Cloud management console</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `key_file`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> JSON file that contains the `user_id` and `password` values</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> <!--- no ---></p></td>
</tr>
</tbody>
</table>

Allowed ways to specify user credentials:

- `user_id` and `password`;
- `key_file`;
- `user_name` and `password` (for example, your username and password for signing in to the VK Cloud management console).

## Plugin configuration parameters {params[number=1.2;position=prefix;anchor=event-log-conf-parameters]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 60%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Required</th>
<th class="tableblock halign-left valign-top"> Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `server_host`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> API endpoint for receiving audit data:

- `https://msk.cloud.vk.ru/audit/c2s` — for the Moscow region;
- `https://kz.cloud.vk.kz/audit/c2s` — for the Kazakhstan region</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `source_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Audit event source ID (for example, `databases` for the Cloud Databases service). Set by the user</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Maximum request timeout. Default: `5s`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `idle_timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Time after which an inactive keepalive connection will be closed. Default: `1s`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `max_conns`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Maximum number of connections. Default: `512`</p></td>
</tr>
</tbody>
</table>