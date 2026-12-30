# Конфигурации инстансов БД {params[number=1;position=prefix;anchor=dbaas-work-configs]}

На платформе VK Cloud доступны три типа конфигураций инстансов СУБД. Тип конфигурации определяет, какое количество инстансов БД будет создано и их архитектуру.

Для любого типа конфигурации может быть создана реплика — дополнительный инстанс для [репликации](../../instructions/replication#dbaas-replication). Тип диска реплики и его размер может отличаться от мастера и задается отдельно.

Реплика может быть преобразована в мастер. В этом случае репликация прекратится, и инстанс превратится в независимый мастер-инстанс, доступный для чтения и записи. Новый мастер-инстанс будет содержать те же данные, что и реплика до конвертации в мастер.

По умолчанию реплики и мастер размещаются в одном ЦОД. Чтобы перенести один из инстансов в другой ЦОД, обратитесь в [техническую поддержку](/ru/contacts).


## Single {params[number=1.1;position=prefix;anchor=dbaas-work-configs-single]}

Одна виртуальная машина с установленным сервером СУБД выбранного типа. В такой конфигурации инстанс можно останавливать, запускать и перезапускать.

## Master-Replica {params[number=1.2;position=prefix;anchor=dbaas-work-configs-master-replica]}

Две виртуальные машины с установленными серверами СУБД выбранного типа. Инстансы поддерживают синхронную репликацию в режиме `master-replica` (active-passive) и масштабируются отдельно.

Инстанс в конфигурации Master-Replica можно останавливать, запускать и перезапускать.

## Кластер {params[number=1.3;position=prefix;anchor=dbaas-work-configs-cluster]}

Группа виртуальных машин с установленными серверами СУБД выбранного типа, поддерживающие синхронную и асинхронную репликацию данных, с балансировщиком нагрузки. При недоступности мастер-инстанса сработает автоматическое переключение: одна из реплик конвертируется в мастер, а вместо нее будет создана еще одна реплика.

Чтобы повысить отказоустойчивость кластера PostgreSQL, синхронные и асинхронные реплики можно распределять по другим зонам, выбрав [мультизональную конфигурацию](#dbaas-work-configs-multi-az). Для обеспечения высокой доступности кластера PostgreSQL используется служба [Patroni](https://patroni.readthedocs.io/en/latest/index.html).

При увеличении размера диска или вертикальном масштабировании изменения применяются ко всем инстансам кластера.

В этой конфигурации инстанс нельзя запустить, перезапустить или остановить.

## Мультизональный кластер {params[number=1.4;position=prefix;anchor=dbaas-work-configs-multi-az]}

<info>


Конфигурация мультизонального кластера доступна только для инстансов PostgreSQL версий 16 и 18.

</info>

Отказоустойчивое решение, аналогичное конфигурации [Кластер](#dbaas-work-configs-cluster). Группа виртуальных машин с установленными серверами СУБД распределена между [зонами доступности](../../../../start/concepts/architecture#architecture-az).

Такая конфигурация обеспечивает максимальную доступность и автоматическое восстановление даже при сбое всего ЦОД, что критично для высоконагруженных проектов и сохранности данных.

Для обеспечения высокой отказоустойчивости кластер должен содержать нечетное количество узлов, включая master-узел. Это нужно для корректной работы алгоритма согласования данных между узлами (Raft). Согласно этому алгоритму, при выходе из строя ЦОД оставшиеся узлы должны образовывать большинство:

- Если количество оставшихся узлов меньше или равно количеству узлов, вышедших из строя, большинство не образуется. В результате новый master-узел не может быть назначен, а значит, кластер не может принимать новые транзакции. Кластер переходит в режим только для чтения для сохранности данных.
- Если количество оставшихся узлов больше, чем количество вышедших из строя узлов, образуется большинство. Назначается новый master-узел, кластер продолжает работу.

Нечетное количество узлов позволяет минимизировать вероятность возникновения ситуации, при которой большинство не образуется.

## Доступные конфигурации для типов СУБД {params[number=1.5;position=prefix;anchor=dbaas-work-configs-available-configs]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Тип СУБД</th>
<th class="tableblock halign-left valign-top"> Single</th>
<th class="tableblock halign-left valign-top"> Master-Replica</th>
<th class="tableblock halign-left valign-top"> Кластер</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> MySQL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tarantool</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> PostgreSQL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ClickHouse</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Redis</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> MongoDB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> OpenSearch</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>
