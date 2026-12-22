# Мониторинг PostgreSQL {params[number=1;position=prefix;anchor=dbaas-monitoring-postgresql]}

## Просмотр данных мониторинга {params[number=1.1;position=prefix;anchor=dbaas-monitoring-postgresql-monitoring-data]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный инстанс БД.
1. Перейдите в раздел **Базы данных → Инстансы баз данных**.
1. Нажмите на имя узла инстанса БД.
1. Перейдите на вкладку **Мониторинг**.

Будет выведено несколько [счетчиков и графиков](#dbaas-monitoring-postgresql-metrics):

- Счетчики отражают текущее значение метрик.
- Графики отражают динамику изменения значений метрик в рамках определенного временного периода.

На счетчиках и графиках отображаются данные за указанный период. По умолчанию — 12 часов.

## Добавление данных мониторинга БД в свои графики {params[number=1.2;position=prefix;anchor=dbaas-monitoring-postgresql-add-monitoring-data]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный инстанс БД.
1. Перейдите в раздел **Базы данных → Инстансы баз данных**.
1. Нажмите на имя узла инстанса БД.
1. Перейдите на вкладку **Мониторинг**.
1. Нажмите ![](../../../../assets/more-icon.svg "inline") для нужного счетчика или графика и выберите пункт **Добавить в мои графики**.
1. Выберите раздел, в котором будет отображаться счетчик или график, и нажмите **Добавить**.
1. Убедитесь, что счетчик или график добавлен в раздел:

    1. Перейдите в раздел **Мониторинг → Дашборды**.
    1. Перейдите на вкладку **Мои графики**.
    1. Раскройте раздел, на который добавлен счетчик или график.
    1. Убедитесь, что в разделе есть добавленный счетчик или график.

## Доступные метрики мониторинга {params[number=1.3;position=prefix;anchor=dbaas-monitoring-postgresql-metrics]}


### Счетчики {params[number=1.3.1;position=prefix;anchor=dbaas-monitoring-postgresql-counters]}
Метрики CPU

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Current IOWait**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Процент от общего количества ресурсов процессора узла, затраченных на ожидание завершения операций ввода-вывода</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Current CPU**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Процент времени, в течение которого процессор узла обеспечивает работу инстанса БД и связанной с ним инфраструктуры</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**RAM Used**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Процент занятой памяти от общего количества памяти на узле</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Free connections**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Процент доступных подключений от общего числа</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**PostgreSQL Uptime**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время непрерывной работы БД без перезагрузки или остановки в секундах</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Replication lag**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время отставания реплики от источника репликации в секундах. Эта метрика показывается только при просмотре данных мониторинга узлов-реплик</p></td>
</tr>
</tbody>
</table>

### Графики {params[number=1.3.2;position=prefix;anchor=dbaas-monitoring-postgresql-graph]}
Нагрузка на CPU

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Database size**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объем данных, хранящихся в БД, включая таблицы, индексы, представления и другие объекты</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**CPU IOWait**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Процент от общего количества ресурсов процессора узла, затраченных на ожидание завершения операций ввода-вывода</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**CPU User**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Процент времени, в течение которого процессор узла обеспечивает работу инстанса БД и связанной с ним инфраструктуры</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**RAM Used**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Процент занятой памяти от общего количества памяти на узле</p></td>
</tr>
</tbody>
</table>
Нагрузка на базу данных

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Fetch Data (Select)**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Интенсивность чтения из базы данных: количество строк, извлеченных в ходе выполнения запросов, в секунду</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Returned Data**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Интенсивность ответов от базы данных: количество строк, возвращенных в результате выполнения запросов, в секунду</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Update Data**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Интенсивность обновления данных в базе данных: количество строк, измененное запросами `UPDATE`, в секунду</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Insert Data**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Интенсивность вставки данных в базу данных: количество строк, вставленное запросами `INSERT`, в секунду</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Deleted Data**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Интенсивность удаления данных из базы данных: количество строк, удаленное запросами `DELETE`, в секунду</p></td>
</tr>
</tbody>
</table>
Нагрузка на дисковую подсистему

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Disk Read Time**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время, затраченное на операции чтения с диска, в секундах</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Disk Write Time**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время, затраченное на операции записи на диск, в секундах</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Disk used**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Процент использованного дискового пространства от общего объема на узле. Отображаются столбчатые диаграммы заполненности некоторых разделов, например связанных с PostgreSQL и журналом транзакций WAL</p></td>
</tr>
</tbody>
</table>

## Использование сведений мониторинга {params[number=1.4;position=prefix;anchor=dbaas-monitoring-postgresql-using-monitoring-data]}

Высокие показатели утилизации CPU и оперативной памяти, нагрузки на дисковую подсистему, а также интенсивная или неравномерная нагрузка на базу данных свидетельствуют о высокой нагрузке на узлы или о неоптимальных индексах и запросах.

Воспользуйтесь встроенными инструментами диагностики производительности PostgreSQL, например:

- Выполните запросы к системной таблице [pg_stat_activity](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW), чтобы собрать статистику по выполняющимся запросам.

   Обратите внимание на запросы, которые выполняются дольше всех остальных.

   Информация отображается только для базы данных, к которой подключен пользователь и для которой ему предоставлен доступ.

- Воспользуйтесь командой [EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html) для поиска узких мест в таких медленных запросах.

   Обратите внимание на запросы, не использующие индексы (большое количество строк в `Seq Scan`). [Создайте](https://www.postgresql.org/docs/current/sql-createindex.html) или [обновите](https://www.postgresql.org/docs/current/sql-reindex.html) необходимые индексы.

Низкий процент свободных подключений (**Free connections**) может свидетельствовать как о большом количестве одновременно подключенных клиентов, так и о том, что есть длинные транзакции, которые используют открытое соединение слишком долго.

Оптимизируйте использование ресурсов:

- [Увеличите значение параметра](../../instructions/db-config#dbaas-db-config) `max_connections`.
- Оптимизируйте запросы так, чтобы не было длинных транзакций.
- Используйте [PgBouncer](https://www.pgbouncer.org/) для уменьшения нагрузки на сервер и оптимизации использование ресурсов.

При возникновении проблем, связанных с отставанием реплики, обратитесь к официальной документации [Patroni](https://patroni.readthedocs.io/en/latest/replication_modes.html) и [PostgreSQL](https://www.postgresql.org/docs/current/warm-standby.html#STREAMING-REPLICATION).