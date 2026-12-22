# Источник данных ivkcs_monitoring_user {params[number=1;position=prefix;anchor=ivkcs_monitoring_user]}

Источник данных `ivkcs_monitoring_user` возвращает атрибуты, приведенные в [таблице 1](#tab_attributes). Атрибуты позволяют настроить output-плагин агента мониторинга (Telegraf), чтобы отправлять метрики в Cloud Monitoring (подробнее — в разделе [Интеграция с Cloud Monitoring облачной платформы](../../../ib_cloud_monitoring)).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_attributes" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Атрибуты источника данных ivkcs_monitoring_user</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 50%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Значение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`user_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор сервисного пользователя в Keycloak облачной платформы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
От провайдера</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`password`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пароль сервисного пользователя в Keycloak облачной платформы. Содержит чувствительные данные</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Генерируется при установке агента мониторинга</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`project_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор проекта (OpenStack PID) облачной платформы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
От провайдера</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`auth_url`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">URL-адрес авторизации в облачной платформе</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://infra.mail.ru/infra/identity/v3/`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`namespace`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Namespace в сервисе Cloud Monitoring</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`mcs/vm`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`endpoint`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">URL-адрес для отправки метрик в Cloud Monitoring</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`monitoring.mcs.mail.ru:443`</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример источника данных `ivkcs_monitoring_user`</div>
<div class="pp-caption-block__content">

```hcl
data "ivkcs_monitoring_user" "write" {}
```

</div>
</div>
