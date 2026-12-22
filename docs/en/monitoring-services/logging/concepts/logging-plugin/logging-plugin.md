Sending user application logs to the Cloud Logging service is enabled and configured via the `vkcloudlogs-fluent-bit-plugin` logging plugin.
It works with the [Golang plugin](https://docs.fluentbit.io/manual/development/golang-output-plugins) interface provided by [Fluent Bit](https://docs.fluentbit.io/manual).

## Plugin authorization parameters {params[anchor=logging_auth_parameters]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock"> `auth_url`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The Keystone service endpoint</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The Auth URL parameter in your VK Cloud [management console](https://msk.cloud.vk.com/app/en/any/project/keys)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `project_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> An identifier of a VK Cloud project to which logs will be recorded</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The Project ID parameter in your VK Cloud [management console](https://msk.cloud.vk.com/app/en/any/project/keys).

Example: `a1b2c3d4e5f6g7h8i9a1b2c3d4e5f6g7`

Do not confuse with Project Name of the form `mcs1234567890`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `user_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> An identifier of a user on whose behalf logs will be recorded</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Created in your VK Cloud management console on the [User credentials generation](https://msk.cloud.vk.com/app/en/services/monitoring/logging/settings) tab</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `user_name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> A login of a user on whose behalf logs will be recorded</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The Username parameter in your VK Cloud [management console](https://msk.cloud.vk.com/app/en/any/project/keys)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `password`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The password of the user specified in `user_id` or `user_name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> For `user_id`, the password is created in your VK Cloud management console on the [User credentials generation](https://msk.cloud.vk.com/app/en/services/monitoring/logging/settings) tab.

For `user_name`, the password of your VK Cloud management console is used</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `key_file`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> A name of a JSON file that contains the `user_id` and `password` values</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> <!--- no ---!></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `internal`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The parameter indicating whether the recording of technical service logs will be enabled:

* `true` — enabled
* `false` — disabled

By default: `true`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> <!--- no ---!></p></td>
</tr>
</tbody>
</table>

Acceptable options for specifying user credentials:

- `user_id` and `password`;
- `key_file`;
- `user_name` and `password` (for example, your username and password to sign in to your VK Cloud management console).

<warn>



Accounts generated for the Cloud Logging service have only the right to record logs. Therefore, authorization with their use is recommended as more secure.

</warn>

## Plugin configuration parameters {params[anchor=logging_conf_parameters]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock"> `server_host_port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The Cloud Logging service address (`cloudlogs.mcs.mail.ru:443`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `service_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> A service ID in the logging system:

* `databases` — the Cloud Databases service
* `containers` — the Managed Containers service

If not specified, the `default` value will be assigned.

If necessary, create your own IDs through [technical support](mailto:support@mcs.mail.ru) or by yourself on the [Other resources](https://msk.cloud.vk.com/app/en/services/monitoring/logging/settings) tab in the settings of the  **Monitoring → Logging** section</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `group_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> A log group identifier. By default: a [Tag](https://docs.fluentbit.io/manual/concepts/key-concepts#tag) parameter value assigned to an event in Fluent Bit</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `group_id_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> A name of a parameter containing the log group identifier. Used if the `group_id` parameter is not specified</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `stream_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> A log source identifier, for example: an instance ID (`instance_id`) or a VM ID (`vm_id`). By default: empty</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `stream_id_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> A name of a parameter containing the log source identifier. Used if the `stream_id` parameter is not specified</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `message_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> A name of a parameter containing a message that will be added to each log entry. By default: `message`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `level_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> A name of a parameter containing a logging level value. By default: `level`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `default_level`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The logging level value. Used if there is no parameter with the name specified in `level_key`. By default: `debug`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `default_payload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A JSON string containing key/value pairs that will be added to the `payload` field of every log entry.

Example: `{"tag": "example", "case": 3}`

By default: an empty string</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `tls_on`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The parameter indicating whether TLS is enabled for the `server_host_port` address:

* `true` — enabled
* `false` — disabled

By default: `true`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `tls_verify`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The parameter indicating whether the TLS certificate verification is enabled for the `server_host_port` address:

* `true` — enabled
* `false` — disabled

By default: `true`</p></td>
</tr>
</tbody>
</table>

Examples of setting up the plugin using its authorization and configuration parameters are given in the [Plugin installation](../../instructions/connect-plugin) и [Managing the logging agent](../../instructions/manage-vkcloudlogs-plugin#configure_agent) sections.
