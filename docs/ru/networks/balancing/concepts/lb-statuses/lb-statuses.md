# Статусы балансировщиков нагрузки {params[number=1;position=prefix;anchor=balancing-lb-statuses]}

## Статусы развертывания {params[number=1.1;position=prefix;anchor=balancing-lb-statuses-provisioning]}

Статус развертывания (`provisioning_status`) — это статус, отображающий этап жизненного цикла, на котором находится балансировщик. Показывает состояние и успешность создания, обновления или удаления балансировщика.

Возможные статусы развертывания:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Название в личном кабинете</th>
<th class="tableblock halign-left valign-top">Техническое название</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Активный</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTIVE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Балансировщик успешно создан и готов ĸ работе, конфигурация применена</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ERROR`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Возникла ошибка при создании или изменении настроек балансировщика. Его точное состояние неизвестно. Обратитесь в [техническую поддержку](/ru/contacts)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создается</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PENDING_CREATE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Балансировщик создается</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновление</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PENDING_UPDATE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Балансировщик обновляется</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PENDING_DELETE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Балансировщик удаляется</p></td>
</tr>
</tbody>
</table>

## Статусы состояния {params[number=1.2;position=prefix;anchor=balancing-lb-statuses-operating]}

Статусы состояния (`operating_status`) бывают двух видов:

- основные — отображаются на верхнем уровне, например, в личном кабинете;
- специальные — отображаются только на уровне [пула и бэкендов](../about#balancing-load-balancer-objects), можно просмотреть с помощью OpenStack CLI.

### Основные статусы состояния {params[number=1.2.1;position=prefix;anchor=balancing-lb-statuses-operating-common]}

Основной статус балансировщика может меняться в зависимости от комбинации специальных статусов состояния, специфичных для отдельно взятого участника пула (бэкенда). Под бэкендом понимается один или несколько серверов, принимающих запрос, которые находятся за балансировщиком нагрузки.

Возможные основные статусы состояния:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Название</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ONLINE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Статус присваивается при выполнении хотя бы одного из условий:
- Балансировщик работает нормально (все системные процессы балансировщика работают исправно и принимают соединения). Условие проверяется, даже если к пулу балансировки не добавлено ни одного бэкенда.
- Все бэкенды находятся в исправном состоянии и отвечают на пробу доступности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DEGRADED`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Статус присваивается при выполнении хотя бы одного из условий:
- Один или несколько бэкендов находятся в состоянии `ERROR` (не отвечает на пробу доступности).
- Один из узлов кластера [Amphora](https://docs.openstack.org/octavia/latest/admin/amphora-image-build.html) в составе кластера высокой доступности `Active`-`Standby` перестал отвечать на пробу доступности, сервис продолжает обслуживать запросы на узле, находящемся в режиме `Active`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ERROR`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Статус присваивается при выполнении хотя бы одного из условий:
- Все бэкенды не отвечают на пробу доступности.
- Все бэкенды получили весовой коэффициент 0 (администратор активировал `DRAINING` на всех бэкендах).
- Произошел инфраструктурный сбой, в результате которого оба узла кластера Amphora не отвечают на пробы доступности.
- Все бэкенды выключены (администратор перевел все бэкенды в состояние `OFFLINE`).
- Произошел инфраструктурный сбой из-за того, что демон HAProxy не смог применить конфигурацию</p></td>
</tr>
</tbody>
</table>

### Специальные статусы состояния {params[number=1.2.2;position=prefix;anchor=balancing-lb-statuses-operating-special]}

Специальные статусы отображают состояние пула балансировки или его участников (бэкендов). Вы можете [управлять](../../instructions/manage-pools#balancing-manage-pools) пулами и бэкендами с помощью Openstack CLI.

Пул или бэкенд также может принимать значение одного из основных статусов, в этом случае такой статус участвует в формировании основного статуса, отображаемого на верхнем уровне. Подробнее — в [матрице соответствия статусов](#balancing-lb-statuses-operating-matrix).

Возможные специальные статусы состояния:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Название</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DRAINING`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Администратор определил, что один или несколько бэкендов не принимает новые соединения</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`OFFLINE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Администратор перевел пул или бэкенд в неактивное состояние</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NO_MONITOR`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Для пула не настроен механизм проверки состояния бэкендов</p></td>
</tr>
</tbody>
</table>

### Матрица соответствия статусов состояния {params[number=1.2.3;position=prefix;anchor=balancing-lb-statuses-operating-matrix]}

Ниже приведен пример зависимости основных статусов состояния балансировщика от статусов состояния бэкендов пула балансировки, состоящего из двух участников.

В этом примере бэкенд в состоянии `ERROR` отображает сбой на уровне веб-приложения, когда HTTP-проба доступности завершается ошибкой. Бэкенд в состоянии `ONLINE` означает нормально работающий бэкенд, отвечающий на пробу доступности.

| Статус бэкенда-1    | Статус бэкенда-2    | Основной статус        |
| ------------------- | ------------------- | ---------------------- |
| `ONLINE`            | `ONLINE`            | `ONLINE`               |
| `ONLINE`            | `ERROR`             | `DEGRADED`             |
| `ERROR`             | `ERROR`             | `ERROR`                |
| `ONLINE`            | `DRAINING`          | `ONLINE`               |
| `DRAINING`          | `DRAINING`          | `ERROR`                |
| `ONLINE`            | `OFFLINE`           | `ONLINE`               |
| `OFFLINE`           | `OFFLINE`           | `ERROR`                |