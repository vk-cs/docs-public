# Формат событий при экспорте в SIEM {params[number=1;position=prefix;anchor=event-log-siem-export-format]}

При экспорте в SIEM-систему каждое событие Cloud Audit преобразуется в сообщение выбранного формата: Syslog ([RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424)) или CEF (Common Event Format). 

## Формат Syslog (RFC 5424) {params[number=1.1;position=prefix;anchor=event-log-siem-export-format-syslog]}

Syslog-сообщение состоит из заголовка (`PRI`, `VERSION`, `TIMESTAMP`, `HOSTNAME`, `APP-NAME`, `PROCID`, `MSGID`), структурированных данных (`STRUCTURED-DATA`) и текста сообщения (`MSG`).

Сопоставление полей:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Часть сообщения Syslog</th>
<th class="tableblock halign-left valign-top">Поле события Cloud Audit</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PRI`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Вычисляется из важности события: `(Facility=13)*8 + severity`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VERSION`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Всегда `1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`TIMESTAMP`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время события (`timestamp`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HOSTNAME`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cloud.vk.com`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`APP-NAME`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор источника события (`source.id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PROCID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Не заполняется</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`MSGID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Действие (`action`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`STRUCTURED-DATA`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Параметры события (см. ниже)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`MSG`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Описание события (`message`)</p></td>
</tr>
</tbody>
</table>

Блок STRUCTURED-DATA состоит из нескольких SD-элементов:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">SD-элемент</th>
<th class="tableblock halign-left valign-top">Параметры события</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`general@60799`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`event_id`, `request_id`, `status` (код статуса), `request`, `response`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`resource@60799`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`id` (идентификатор ресурса), `name`, `type`, а также пары «ключ-значение» из метаданных ресурса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`source@60799`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`address` (адрес источника события)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`subject@60799`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Данные инициатора события: `address`, `email`, `project_id`, `user_id`, `user_agent`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`target@60799`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Данные действия, выполненного от имени другого пользователя: `project_id`, `user_id`, `username`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`labels@60799`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пары «ключ-значение» из меток события</p></td>
</tr>
</tbody>
</table>

Пример сообщения:

```text
<106>1 2023-07-26T11:14:44Z cloud.vk.com iam - CreateUser [general@60799 event_id="15d53226-74b1-4216-8d22-60e90b8558d8" request_id="15d53226-74b1-1234-8d22-60e90b8558d8" status="200"][resource@60799 id="15d53226-5656-4216-8d22-60e90b8558d8" name="new_user" type="user" accepted_groups="group 1,\"gro,up2\"" roles="mcs_role" target_user_id="test_target_user_id"][source@60799 address="10.10.10.45"][subject@60799 address="10.10.10.33" email="admin@mail.com" project_id="15d53226-74b1-4216-1111-60e90b8558d8" user_id="15d53226-0000-4216-8d22-60e90b8558d8"][target@60799 project_id="target_project_id" user_id="test_target_user_id" username="target@mail.com"][labels@60799 key="value"] User created
```

## Формат CEF {params[number=1.2;position=prefix;anchor=event-log-siem-export-format-cef]}

CEF-сообщение состоит из заголовка и блока дополнительных параметров (Extension):

```text
CEF:Version|Device Vendor|Device Product|Device Version|Signature ID|Name|Severity|Extension
```

Сопоставление полей заголовка:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Поле заголовка CEF</th>
<th class="tableblock halign-left valign-top">Поле события Cloud Audit</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Version`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Всегда `0`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Device Vendor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VK Cloud`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Device Product`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор источника события (`source.id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Device Version`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Всегда `1.0`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Signature ID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Всегда `0` — событие Cloud Audit</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Описание события (`message`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Severity`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Важность события (`severity`), значение от `0` до `10`</p></td>
</tr>
</tbody>
</table>

Сопоставление параметров блока Extension:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр Extension</th>
<th class="tableblock halign-left valign-top">Поле события Cloud Audit</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`start`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время события (`timestamp`, unix time)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`act`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Действие (`action`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`devicePayloadId`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор события (`event_id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`msg`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Описание события (`message`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`outcome`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Текст статуса (`status.message`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`reason`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Код статуса (`status.code`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`requestContext`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор запроса (`request_id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`sourceServiceName`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор источника события (`source.id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`dvc`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Адрес источника события (`source.address`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`reportedResourceType`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип ресурса (`resource.type`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`reportedResourceID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор ресурса (`resource.id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`reportedResourceName`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя ресурса (`resource.name`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suid`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор инициатора события (`subject.user_id` / `subject.third_party.user_id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`src`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Адрес инициатора события (`subject.address`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suser`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя пользователя инициатора (`subject.third_party.username` / `subject.metadata.email`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`requestClientApplication`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">User-agent инициатора события (`subject.user_agent`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cs1` (с `cs1Label=project_id`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор проекта инициатора (`subject.project_id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cs2` (с `cs2Label=request`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Параметры запроса (`request`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cs3` (с `cs3Label=response`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Параметры ответа (`response`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`duid`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор пользователя, от имени которого выполнено действие (`delegate.user_id` / `resource.metadata.target_user_id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`duser`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя пользователя, от имени которого выполнено действие (`delegate.username` / `delegate.metadata.email`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`dpriv`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Роли ресурса (`resource.metadata.roles`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cs4` (с `cs4Label=destination_project_id`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Проект, в котором выполнено действие от имени другого пользователя (`delegate.project_id` / `resource.metadata.target_project_id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vkcloudAuditResourceMetadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Метаданные ресурса (`resource.metadata`), JSON</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vkcloudAuditLabels`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Метки события (`labels`), JSON</p></td>
</tr>
</tbody>
</table>

Пример сообщения:

```text
CEF:0|VK Cloud|iam|1.0|0|User created|2| start=1691136023 act=CreateUser devicePayloadId=15d53226-74b1-4216-8d22-60e90b8558d8 msg=User created outcome=OK reason=200 requestContext=15d53226-74b1-1234-8d22-60e90b8558d8 sourceServiceName=iam dvc=10.10.10.45 reportedResourceType=user reportedResourceID=15d53226-5656-4216-8d22-60e90b8558d8 reportedResourceName=new_user suid=15d53226-0000-4216-8d22-60e90b8558d8 src=10.10.10.33 suser=admin@mail.com cs1=15d53226-74b1-4216-1111-60e90b8558d8 cs1Label=project_id cs4=target_project_id cs4Label=destination_project_id duid=test_target_user_id duser=target@mail.com dpriv=mcs_role vkcloudAuditResourceMetadata={"accepted_groups":"gro\=up 1,\"gro,up2\"", "roles":"mcs_role", "target_project_id":"target_project_id", "target_user_id":"test_target_user_id"} vkcloudAuditLabels={"key":"value"}
```
