# Блокировка объектов (object lock) {params[number=1;position=prefix;anchor=s3-concepts-object-lock]}

VK Object Storage позволяет защитить объекты, заблокировав их удаление или перезапись (object lock). Блокировка объектов в VK Object Storage призвана обеспечивать:

- Устойчивость к киберугрозам. Неизменяемые резервные копии позволят восстановить нескомпрометированное состояние объектов.
- Целостность данных и защита от ошибок. Неизменяемость объектов защищает критически важную информацию от случайного или злонамеренного удаления или повреждения, вызванного человеческим фактором или программными сбоями.
- Соблюдение нормативных требований. Для обеспечения аудита и юридической значимости закон может требовать, чтобы данные сохранялись без изменений в течение заданного времени.

В VK Object Storage поддерживается два типа блокировки: 

- [временная](#s3-concepts-object-lock-retention-period) (retention period);
- [бессрочная](#s3-concepts-object-lock-legal-hold) (legal hold).

Эти типы могут применяться как по отдельности, так и совместно для одного объекта, обеспечивая гибкие сценарии защиты.

Блокировку объектов можно включить только в бакете с включенным [версионированием](../versioning#s3-concepts-versioning). Пока блокировка включена, приостановить версионирование в бакете нельзя.

## Временная блокировка {params[number=1.1;position=prefix;anchor=s3-concepts-object-lock-retention-period]}

Временная блокировка действует фиксированное время. Поддерживаются два режима временной блокировки: управляемый режим (`GOVERNANCE`) и строгий режим (`COMPLIANCE`).

В обоих режимах:

- Объект не может быть удален до истечения установленного срока.
- Срок блокировки не может быть сокращен, только увеличен.

### Управляемый режим временной блокировки {params[number=1.1.1;position=prefix;anchor=s3-concepts-object-lock-governance]}

Управляемый режим (`GOVERNANCE`) подходит для реализации внутренних политик защиты данных. Он предотвращает случайное удаление критических файлов разработчиками или автоматизированными скриптами, но оставляет возможность администраторам выполнять необходимые операции по управлению данными.

В режиме `GOVERNANCE` пользователь, обладающий [правами на запись](../access/s3-acl#s3-concepts-acl-permissions) (`WRITE`), может обойти блокировку:

- удалить объект до истечения установленного срока;
- сократить срок блокировки;
- изменить режим на `COMPLIANCE`.

### Строгий режим временной блокировки {params[number=1.1.2;position=prefix;anchor=s3-concepts-object-lock-compliance]}

Строгий режим блокировки (`COMPLIANCE`) обеспечивает максимальный уровень защиты. Заблокированный в этом режиме объект не может быть перезаписан или удален ни одним пользователем, включая администратора проекта, до истечения срока хранения.

Строгий режим подходит для выполнения строгих нормативных или законодательных требований (например, 152-ФЗ), где неизменяемость данных должна быть гарантирована на техническом и процедурном уровне.

## Бессрочная блокировка {params[number=1.2;position=prefix;anchor=s3-concepts-object-lock-legal-hold]}

Бессрочная блокировка не имеет срока истечения и действует, пока не будет снята явно. Такую блокировку может в любой момент применить к объекту или снять с объекта пользователь, обладающий [правами на запись](../access/s3-acl#s3-concepts-acl-permissions) (`WRITE`).

Бессрочная блокировка действует независимо от установленного для объекта периода временной блокировки и имеет приоритет над ней.

Бессрочная блокировка применяется в ситуациях с неопределенным сроком хранения данных, таких как судебные разбирательства, внутренние аудиты или расследования. Данные остаются защищенными до завершения соответствующего процесса, после чего блокировка может быть снята.

## Удаление заблокированных объектов {params[number=1.3;position=prefix;anchor=s3-concepts-object-lock-delete]}

Попытка удаления объекта с включенной блокировкой даст разные результаты, в зависимости от того, использовался ли идентификатор версии:

- в параметре `versionId` при запросе API с методами `DeleteObject`, `DeleteMultipleObjects` или командах AWS CLI `delete-object`, `delete-objects`;
- при [удалении](../../instructions/objects/manage-object#s3-instructions-manage-object-delete) в личном кабинете VK Cloud с включенной опцией **Показать версии объектов**.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Использование идентификатора версии</th>
<th class="tableblock halign-left valign-top"> Что происходит</th>
<th class="tableblock halign-left valign-top"> Возможность обхода</th>
<th class="tableblock halign-left valign-top"> Результат</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Без идентификатора версии</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Защищенная версия не удаляется, вместо этого создается [маркер удаления](../versioning#s3-concepts-versioning-delete-marker), который станет текущей версией объекта</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Не применимо, поскольку фактически удаление не происходит</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Текущей версией становится [маркер удаления](../versioning#s3-concepts-versioning-delete-marker), предыдущая версия не удаляется</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> С идентификатором заблокированной версии</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Выполняется попытка удалить указанную версию</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Только для [управляемого режима временной блокировки](#s3-concepts-object-lock-governance) (`GOVERNANCE`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Операция отклоняется, удаление недоступно до истечения срока [временной блокировки](#s3-concepts-object-lock-retention-period) или снятия [бессрочной блокировки](#s3-concepts-object-lock-legal-hold)</p></td>
</tr>
</tbody>
</table>

[Маркер удаления](../versioning#s3-concepts-versioning-delete-marker) заблокировать нельзя, а при его удалении предыдущая версия объекта становится текущей.

## Сравнение типов блокировки {params[number=1.4;position=prefix;anchor=s3-concepts-object-comparison]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">**Характеристика**</p></td>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Временная блокировка**</p></td>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">**Бессрочная блокировка**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Управляемый режим**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Строгий режим**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип защиты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Временная (на заданный период)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Временная (на заданный период)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бессрочная (требуется явное снятие)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возможность обхода или снятия</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Да (при наличии прав)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нет</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Да (при наличии прав)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменение срока блокировки</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Можно изменить (при наличии прав)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Можно только продлить</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Неприменимо</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Основной сценарий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Защита от случайных удалений, внутренние политики</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нормативные и законодательные требования</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Судебные и аудиторские требования</p></td>
</tr>
</tbody>
</table>