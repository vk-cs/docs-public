# Список ресурсов {params[number=1;position=prefix;anchor=ivkcs_resources_list]}

Ресурсы провайдера iVK CS приведены в [таблице 1](#tab_provider_resources).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_provider_resources" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Ресурсы провайдера iVK CS</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_ssh_keypair`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Создание ключевой пары, не сохраняющейся в облачной платформе</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_user_data`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Создание cloud-config конфигурации, чтобы настроить ВМ в процессе развертывания инстанса сервиса.

Инициализация агента на хостах и сопряжение агента с сервисом управления конфигурациями.

Используется совместно с ресурсом `vkcs_compute_instance` провайдера VK CS</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_agent_init`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Инициализация агента на хостах и сопряжение агента с сервисом управления конфигурациями.

<warn>



Ресурс выводится из использования. В манифестах Terraform применяйте ресурс `ivkcs_user_data`.

</warn></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_agent_exec`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Запуск скриптов в процессе развертывания сервиса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_agent_check`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Мониторинг состояния инстанса сервиса на хостах</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_s3`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Создание бакетов S3</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_dns`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Создание A-записей в DNS облачной платформы (домены 5-ого и последующих уровней)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_compute_instance_reboot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Перезагрузка хоста в процессе развертывания сервиса</p></td>
</tr>
</tbody>
</table>

</div>
</div>