# Event format for SIEM export {params[number=1;position=prefix;anchor=event-log-siem-export-format]}



<info>


This article was translated with the help of artificial intelligence.

</info>

When exporting to a SIEM system, each Cloud Audit event is converted into a message of the selected format: Syslog ([RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424)) or CEF (Common Event Format).

## Syslog format (RFC 5424) {params[number=1.1;position=prefix;anchor=event-log-siem-export-format-syslog]}

A Syslog message consists of a header (`PRI`, `VERSION`, `TIMESTAMP`, `HOSTNAME`, `APP-NAME`, `PROCID`, `MSGID`), structured data (`STRUCTURED-DATA`), and a message text (`MSG`).

Field mapping:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Syslog message part</th>
<th class="tableblock halign-left valign-top">Cloud Audit event field</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PRI`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Calculated from the event severity: `(Facility=13)*8 + severity`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VERSION`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Always `1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`TIMESTAMP`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Event time (`timestamp`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HOSTNAME`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cloud.vk.com`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`APP-NAME`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Event source identifier (`source.id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PROCID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Not populated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`MSGID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Action (`action`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`STRUCTURED-DATA`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Event parameters (see below)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`MSG`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Event description (`message`)</p></td>
</tr>
</tbody>
</table>

The STRUCTURED-DATA block consists of several SD elements:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">SD element</th>
<th class="tableblock halign-left valign-top">Event parameters</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`general@60799`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`event_id`, `request_id`, `status` (status code), `request`, `response`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`resource@60799`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`id` (resource identifier), `name`, `type`, as well as key-value pairs from the resource metadata</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`source@60799`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`address` (event source address)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`subject@60799`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Initiator event data: `address`, `email`, `project_id`, `user_id`, `user_agent`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`target@60799`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Data of the action performed on behalf of another user: `project_id`, `user_id`, `username`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`labels@60799`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Key-value pairs from event labels</p></td>
</tr>
</tbody>
</table>

Example message:

```text
<106>1 2023-07-26T11:14:44Z cloud.vk.com iam - CreateUser [general@60799 event_id="15d53226-74b1-4216-8d22-60e90b8558d8" request_id="15d53226-74b1-1234-8d22-60e90b8558d8" status="200"][resource@60799 id="15d53226-5656-4216-8d22-60e90b8558d8" name="new_user" type="user" accepted_groups="group 1,\"gro,up2\"" roles="mcs_role" target_user_id="test_target_user_id"][source@60799 address="10.10.10.45"][subject@60799 address="10.10.10.33" email="admin@mail.com" project_id="15d53226-74b1-4216-1111-60e90b8558d8" user_id="15d53226-0000-4216-8d22-60e90b8558d8"][target@60799 project_id="target_project_id" user_id="test_target_user_id" username="target@mail.com"][labels@60799 key="value"] User created
```

## CEF format {params[number=1.2;position=prefix;anchor=event-log-siem-export-format-cef]}

A CEF message consists of a header and a block of additional parameters (Extension):

```text
CEF:Version|Device Vendor|Device Product|Device Version|Signature ID|Name|Severity|Extension
```

Header field mapping:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">CEF header field</th>
<th class="tableblock halign-left valign-top">Cloud Audit event field</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Version`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Always `0`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Device Vendor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VK Cloud`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Device Product`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Event source identifier (`source.id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Device Version`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Always `1.0`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Signature ID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Always `0` — a Cloud Audit event</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Event description (`message`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Severity`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Event severity (`severity`), value from `0` to `10`</p></td>
</tr>
</tbody>
</table>

Extension block parameter mapping:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Extension parameter</th>
<th class="tableblock halign-left valign-top">Cloud Audit event field</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`start`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Event time (`timestamp`, unix time)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`act`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Action (`action`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`devicePayloadId`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Event identifier (`event_id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`msg`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Event description (`message`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`outcome`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Status text (`status.message`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`reason`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Status code (`status.code`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`requestContext`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request identifier (`request_id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`sourceServiceName`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Event source identifier (`source.id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`dvc`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Event source address (`source.address`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`reportedResourceType`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Resource type (`resource.type`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`reportedResourceID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Resource identifier (`resource.id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`reportedResourceName`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Resource name (`resource.name`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suid`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Initiator event identifier (`subject.user_id` / `subject.third_party.user_id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`src`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Initiator event address (`subject.address`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suser`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Initiator username (`subject.third_party.username` / `subject.metadata.email`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`requestClientApplication`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Initiator user-agent (`subject.user_agent`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cs1` (with `cs1Label=project_id`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Initiator project identifier (`subject.project_id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cs2` (with `cs2Label=request`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request parameters (`request`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cs3` (with `cs3Label=response`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Response parameters (`response`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`duid`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the user on whose behalf the action was performed (`delegate.user_id` / `resource.metadata.target_user_id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`duser`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Username on whose behalf the action was performed (`delegate.username` / `delegate.metadata.email`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`dpriv`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Resource roles (`resource.metadata.roles`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cs4` (with `cs4Label=destination_project_id`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Project in which the action was performed on behalf of another user (`delegate.project_id` / `resource.metadata.target_project_id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vkcloudAuditResourceMetadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Resource metadata (`resource.metadata`), JSON</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vkcloudAuditLabels`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Event labels (`labels`), JSON</p></td>
</tr>
</tbody>
</table>

Example message:

```text
CEF:0|VK Cloud|iam|1.0|0|User created|2| start=1691136023 act=CreateUser devicePayloadId=15d53226-74b1-4216-8d22-60e90b8558d8 msg=User created outcome=OK reason=200 requestContext=15d53226-74b1-1234-8d22-60e90b8558d8 sourceServiceName=iam dvc=10.10.10.45 reportedResourceType=user reportedResourceID=15d53226-5656-4216-8d22-60e90b8558d8 reportedResourceName=new_user suid=15d53226-0000-4216-8d22-60e90b8558d8 src=10.10.10.33 suser=admin@mail.com cs1=15d53226-74b1-4216-1111-60e90b8558d8 cs1Label=project_id cs4=target_project_id cs4Label=destination_project_id duid=test_target_user_id duser=target@mail.com dpriv=mcs_role vkcloudAuditResourceMetadata={"accepted_groups":"gro\=up 1,\"gro,up2\"", "roles":"mcs_role", "target_project_id":"target_project_id", "target_user_id":"test_target_user_id"} vkcloudAuditLabels={"key":"value"}
```
