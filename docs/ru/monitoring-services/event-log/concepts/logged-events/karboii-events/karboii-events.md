# События компонента Karboii {params[number=1;position=prefix;anchor=event-log-karboii]}

События, которые [сервис резервного копирования](../../../../../storage/backups/concepts/about#backup-about) передает в Cloud Audit.

В таблицах указано краткое имя ресурса. Полное имя содержит префикс `vkcloud.cloud_backup`.

## Доменные события {params[number=1.1;position=prefix;anchor=event-log-domain-events]}



Доменные события фиксируют изменения состояния ресурсов.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 40%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Событие</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Ресурс</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`complete-checkpoint`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Завершено создание резервной копии</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`complete-restore`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Завершено восстановление резервной копии</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`restore`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-checkpoint`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запущено создание резервной копии вручную</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-checkpoint-from-trigger`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запущено создание резервной копии по расписанию</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан план резервного копирования</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-plan-checkpoint`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запущено создание резервных копий плана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint` при успехе операции, `plan` при ошибке</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-plan-resource`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ресурс добавлен в план резервного копирования</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-restore`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запущено восстановление резервной копии</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`restore`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-trigger`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создано расписание резервного копирования</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`trigger`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-trigger`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменено расписание резервного копирования</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`trigger`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-checkpoint-resource`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален ресурс резервной копии</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint_resource`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален план резервного копирования</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-plan-resource`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ресурс удален из плана резервного копирования</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disable-plan-object-lock`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Для плана отключен Object Lock</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`enable-plan-object-lock`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Для плана включен Object Lock</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`extend-checkpoint-lock`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Продлен срок блокировки резервной копии</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mark-checkpoint-for-deletion`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервная копия помечена для удаления</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unlock-checkpoint`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">С резервной копии снята блокировка</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменен план резервного копирования</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-plan-object-lock`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменены параметры плана Object Lock</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
</tbody>
</table>



## События запросов к API {params[number=1.2;position=prefix;anchor=event-log-api-events]}




События запросов к API фиксируют чтение данных, а также результаты аутентификации и авторизации.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 40%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Событие</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Ресурс</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`authenticate-api-request`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка аутентификации API-запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`api`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`authorize-api-request`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка авторизации API-запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`api`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-default-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан план резервного копирования по умолчанию при запросе</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-default-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрошен план резервного копирования по умолчанию</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрошен конкретный план резервного копирования</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list-plans`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрошен список планов резервного копирования</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-checkpoint`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрошена резервная копия</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-checkpoint-consistency-status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрошен статус консистентности копии</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-checkpoint-deleted-status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрошен статус удаления копии</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-checkpoint-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрошены метаданные копии</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list-checkpoints`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрошен список резервных копий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list-checkpoints-by-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрошены резервные копии, сгруппированные по планам</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-trigger`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрошено расписание</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`trigger`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list-triggers`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрошен список расписаний</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`trigger`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-plans-statistics`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрошена статистика по планам</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`statistics`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-checkpoints-statistics`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрошена статистика по резервным копиям</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`statistics`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-restores-statistics`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрошена статистика по восстановлениям</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`statistics`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-provider`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрошен провайдер</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`provider`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-resources-in-use`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрошены ресурсы, используемые в планах</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`resources`</p></td>
</tr>
</tbody>
</table>
