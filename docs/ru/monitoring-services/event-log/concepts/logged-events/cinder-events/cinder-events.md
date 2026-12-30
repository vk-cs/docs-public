# События компонента Cinder {params[number=1;position=prefix;anchor=event-log-cinder]}

События, которые [сервис управления дисками и их снимками](../../../../../computing/iaas/instructions/volumes#iaas-volumes) передает в Cloud Audit.

## События компонента Cinder v2 {params[number=1.1;position=prefix;anchor=event-log-cinder-v2]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 60%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Событие</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`force-delete-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Принудительно удалена резервная копия</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`accept-volume-transfer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Разрешена передача тома (volume transfer) от одного пользователя к другому</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume-transfer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана передача тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-volume-transfer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена передача тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана резервная копия</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена резервная копия</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`restore-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Выполнено восстановление из резервной копии</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`reset-snapshot-status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сброшен статус снимка</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан снимок</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-snapshot-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлены метаданные снимка</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен снимок</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален снимок</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume-type-action`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Выполнено действие с типом тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-consistency-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана группа консистентности для создания снимков</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-consistency-group-from-source`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Группа консистентности создана из источника</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-consistency-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена группа консистентности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-consistency-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена группа консистентности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`extend-volume-size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Увеличен размер тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`manage-existing-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Существующий том передан под управление Cinder</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unset-keys-in-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Отключены ключи спецификации QoS</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`set-keys-in-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установлены ключи спецификации QoS</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена спецификация QoS</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана спецификация QoS</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-quotas-for-user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлены квоты пользователя</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-quotas-for-user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалены квоты пользователя</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-quotas`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлены квоты</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-quotas`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалены квоты</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан том</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен том</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален том</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Созданы метаданные тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-volume-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлены метаданные тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-consistency-group-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален снимок группы консистентности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-consistency-group-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан снимок группы консистентности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-volume-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен тип тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-volume-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален тип тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан тип тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`action-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Выполнено действие с томом</p></td>
</tr>
</tbody>
</table>

## События компонента Cinder v3 {params[number=1.2;position=prefix;anchor=event-log-cinder-v3]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 60%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Событие</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`accept-volume-transfer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Разрешена передача тома (volume transfer) от одного пользователя к другому</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume-transfer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана передача тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-volume-transfer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена передача тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`force-delete-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Принудительно удалена резервная копия</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-group-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален снимок группы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-group-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан снимок группы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана резервная копия</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена резервная копия</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`restore-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Выполнено восстановление из резервной копии</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`add-private-volume-type-access-to-project`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">В проект добавлен доступ к приватному типу тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-consistency-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана группа консистентности для создания снимков</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-consistency-group-from-source`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Группа консистентности создана из источника</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-consistency-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена группа консистентности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-consistency-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена группа консистентности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unset-keys-in-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Отключены ключи спецификации QoS</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`set-keys-in-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установлены ключи спецификации QoS</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена спецификация QoS</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана спецификация QoS</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`extend-volume-size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Увеличен размер тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан том</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен том</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален том</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-metadata-for-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Созданы метаданные тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-volume-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлены метаданные тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`manage-an-existing-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Существующий том передан под управление Cinder</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`reset-snapshot-status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сброшен статус снимка</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-group-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменен тип группы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-group-specs-for-group-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Созданы спецификации группы для типа группы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-group-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален тип группы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-group-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан тип группы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-quotas-for-user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлены квоты пользователя</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-quotas-for-user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалены квоты пользователя</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-quotas-for-project`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлены квоты для проекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-quotas-for-project`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалены квоты для проекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-volume-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен тип тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-volume-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален тип тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан тип тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-an-encryption-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан тип шифрования</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-an-encryption-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен тип шифрования</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана группа</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-group-from-source`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Группа создана из источника</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена группа</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена группа</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан снимок</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-snapshot-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлены метаданные снимка</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен снимок</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален снимок</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-consistency-group-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален снимок группы консистентности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-consistency-group-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан снимок группы консистентности</p></td>
</tr>
</tbody>
</table>
