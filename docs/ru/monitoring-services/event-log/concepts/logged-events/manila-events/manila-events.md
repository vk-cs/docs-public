# События компонента Manila {params[number=1;position=prefix;anchor=event-log-manila]}

События, которые [сервис файловых хранилищ](../../../../../computing/iaas/concepts/data-storage/file-share#iaas-file-share) передает в Cloud Audit:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 80%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Метод</th>
<th class="tableblock halign-left valign-top">Эндпоинт и генерируемые на нем события, включая неудачные попытки действий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Создание, удаление и изменение параметров файловых хранилищ](https://docs.openstack.org/api-ref/shared-file-system/index.html#create-share)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/shares/`

[Создано](../../../../../computing/iaas/instructions/fs-manage/fs-create#iaas-fs-create) файловое хранилище</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/shares/manage`

Файловое хранилище, созданное вне сервиса файловых хранилищ, передано под управление этого сервиса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/shares/{share_id}`

Изменены параметры файлового хранилища</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/shares/{share_id}`

[Удалено](../../../../../computing/iaas/instructions/fs-manage/fs-operations#iaas-fs-operations-delete) файловое хранилище</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Операции с метаданными файловых хранилищ](https://docs.openstack.org/api-ref/shared-file-system/index.html#delete-share-metadata-item)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/shares/{share_id}/metadata`

* Добавлены новые метаданные в виде пар ключ/значение.
* Изменены значения для существующих метаданных</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/shares/{share_id}/metadata`

Все метаданные файлового хранилища заменены новыми</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/shares/{share_id}/metadata/{key}`

Удален элемент метаданных с заданным ключом</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Дополнительные операции с файловыми хранилищами](https://docs.openstack.org/api-ref/shared-file-system/index.html#grant-access)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/shares/{share_id}/action`

* [Предоставлен](../../../../../computing/iaas/instructions/fs-manage/fs-access-rules#iaas-fs-access-rules-adding) доступ к файловому хранилищу.
* [Отозван](../../../../../computing/iaas/instructions/fs-manage/fs-access-rules#iaas-fs-access-rules-deleting) доступ к файловому хранилищу.
* [Изменен размер](../../../../../computing/iaas/instructions/fs-manage/fs-operations#iaas-fs-operations-size) файлового хранилища</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Операции со снимками файловых хранилищ](https://docs.openstack.org/api-ref/shared-file-system/index.html#share-snapshots)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/snapshots`

[Создан](../../../../../computing/iaas/instructions/fs-manage/fs-snapshots#iaas-fs-snapshots-creating) снимок файлового хранилища</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/snapshots/manage`

Снимок файлового хранилища, которое создано вне сервиса файловых хранилищ, передан под управление этого сервиса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/snapshots/{snapshot_id}/action`

Отменено управление снимком файлового хранилища, которое создано вне сервиса файловых хранилищ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/snapshots/{snapshot_id}`

Изменены параметры снимка файлового хранилища</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/snapshots/{snapshot_id}`

[Удален](../../../../../computing/iaas/instructions/fs-manage/fs-snapshots#iaas-fs-snapshots-deleting) снимок файлового хранилища</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Операции с метаданными снимков файловых хранилищ](https://docs.openstack.org/api-ref/shared-file-system/index.html#snapshot-metadata-since-api-v2-73)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/snapshots/{snapshot_id}/metadata`

* Добавлены новые метаданные в виде пар ключ/значение
* Изменены значения для существующих метаданных</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/snapshots/{snapshot_id}/metadata`

Все метаданные снимка файлового хранилища заменены новыми</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/snapshots/{snapshot_id}/metadata/{key}`

Удален элемент метаданных с заданным ключом</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Управление сетями файловых хранилищ](https://docs.openstack.org/api-ref/shared-file-system/index.html#share-networks)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-networks`

[Создана](../../../../../computing/iaas/instructions/fs-manage/fs-create#iaas-fs-create) сеть файлового хранилища</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-networks/{share_network_id}/action`

Действия со службой безопасности для сети файлового хранилища:

* служба добавлена, удалена или заменена;
* выполнена проверка возможности добавить или заменить службу.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-networks/{share_network_id}`

Изменены параметры сети файлового хранилища</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-networks/{share_network_id}`

[Удалена](../../../../../computing/iaas/instructions/fs-manage/fs-operations#iaas-fs-operations-delete) сеть файлового хранилища</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Управление подсетями в сетях файловых хранилищ](https://docs.openstack.org/api-ref/shared-file-system/index.html#share-network-subnets-since-api-v2-51)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-networks/{share_network_id}/subnets`

Создана подсеть в заданной сети файлового хранилища</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-networks/{share_network_id}/subnets/{share_network_subnet_id}`

Удалена подсеть из заданной сети файлового хранилища</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Управление метаданными сетей файловых хранилищ](https://docs.openstack.org/api-ref/shared-file-system/index.html#share-network-subnets-metadata-since-api-v2-78)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-networks/{share_network_id}/subnets/{share_network_subnet_id}/metadata`

* Добавлены новые метаданные в виде пар ключ/значение.
* Изменены значения для существующих метаданных</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-networks/{share_network_id}/subnets/{share_network_subnet_id}/metadata`

Все метаданные заданной подсети заменены новыми</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-networks/{share_network_id}/subnets/{share_network_subnet_id}/metadata/{key}`

Удален элемент метаданных с заданным ключом</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Операции с типами файловых хранилищ](https://docs.openstack.org/api-ref/shared-file-system/index.html#share-types)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/types`

Создан новый тип файловых хранилищ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/types/{share_type_id}/extra_specs`

Заданному типу файлового хранилища присвоена дополнительная спецификация</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/types/{share_type_id}/extra_specs/{extra-spec-key}`

Отменено присвоение дополнительной спецификации для типа файлового хранилища</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/types/{share_type_id}/action`

* Предоставлен доступ к типу файловых хранилищ.
* Отозван доступ к типу файловых хранилищ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/types/{share_type_id}`

Удален тип файловых хранилищ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/types/{share_type_id}`

Изменены параметры для типа файлового хранилища</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Управление квотами](https://docs.openstack.org/api-ref/shared-file-system/index.html#quota-sets)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/quota-sets/{project_id_quota_request_path}?user_id={user_id}`

Изменены квоты для проекта или пользователя в проекте</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/quota-sets/{project_id_quota_request_path}?user_id={user_id}`

Отменено изменение квот для проекта или пользователя в проекте, т.е. квоты вернулись к значениям по умолчанию</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Операции с метаданными для правил доступа](https://docs.openstack.org/api-ref/shared-file-system/index.html#share-access-rule-metadata-since-api-v2-45)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-access-rules/{access_id}/metadata`

Изменены метаданные для правила доступа к файловому хранилищу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-access-rules/{access_id}/metadata/{key}`

* Отменена настройка метаданных для правила доступа к файловому хранилищу.
* Удалено значение для элемента метаданных с заданным ключом</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Управление резервным копированием файлового хранилища](https://docs.openstack.org/api-ref/shared-file-system/index.html#share-backups-since-api-v2-80)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-backups`

Создана резервная копия файлового хранилища</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-backups/{backup_id}`

Изменены параметры резервной копии файлового хранилища</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-backups/{backup_id}`

Удалена резервная копия файлового хранилища</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-backups/{backup_id}/action`

* Файловое хранилище восстановлено из резервной копии.
* Администратором изменен статус резервной копии</p></td>
</tr>
</tbody>
</table>
