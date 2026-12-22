# Karboii component events {params[number=1;position=prefix;anchor=event-log-karboii]}

Events that the [backup service](../../../../../storage/backups/concepts/about#backup-about) reports to Cloud Audit.

The tables list the short resource name. The full name includes the `vkcloud.cloud_backup` prefix.

## Domain events {params[number=1.1;position=prefix;anchor=event-log-domain-events]}


Domain events record changes in resources states.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 40%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Event</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Resource</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`complete-checkpoint`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup creation completed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`complete-restore`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup restore completed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`restore`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-checkpoint`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Manual backup creation started</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-checkpoint-from-trigger`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Scheduled backup creation started</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup plan created</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-plan-checkpoint`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup creation for the plan started</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint` on success, `plan` on error</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-plan-resource`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Resource added to the backup plan</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-restore`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup restore started</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`restore`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-trigger`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup schedule created</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`trigger`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-trigger`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup schedule updated</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`trigger`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-checkpoint-resource`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup resource deleted</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint_resource`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup plan deleted</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-plan-resource`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Resource removed from the backup plan</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disable-plan-object-lock`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Object Lock disabled for the plan</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`enable-plan-object-lock`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Object Lock enabled for the plan</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`extend-checkpoint-lock`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup lock period extended</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mark-checkpoint-for-deletion`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup marked for deletion</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unlock-checkpoint`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup unlocked</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup plan updated</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-plan-object-lock`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Object Lock plan parameters updated</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
</tbody>
</table>



## API request events {params[number=1.2;position=prefix;anchor=event-log-api-events]}



API request events record data reads as well as authentication and authorization results.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 40%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Event</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Resource</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`authenticate-api-request`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">API request authentication error</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`api`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`authorize-api-request`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">API request authorization error</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`api`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-default-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Default plan created on request</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-default-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Default plan requested</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Specific plan requested</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list-plans`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">List of plans requested</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-checkpoint`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup requested</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-checkpoint-consistency-status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup consistency status requested</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-checkpoint-deleted-status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup deletion status requested</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-checkpoint-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup metadata requested</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list-checkpoints`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">List of backups requested</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list-checkpoints-by-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backups grouped by plans requested</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-trigger`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Schedule requested</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`trigger`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list-triggers`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">List of schedules requested</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`trigger`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-plans-statistics`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Plan statistics requested</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`statistics`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-checkpoints-statistics`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup statistics requested</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`statistics`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-restores-statistics`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Restore statistics requested</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`statistics`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-provider`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Provider requested</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`provider`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-resources-in-use`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Resources used in plans requested</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`resources`</p></td>
</tr>
</tbody>
</table>

