# Настройка уведомлений об изменениях метрик баз данных PostgreSQL {params[number=1;position=prefix;anchor=alerting-alerting-db]}

Настройте мониторинг метрик баз данных PostgreSQL и уведомления об их изменениях, чтобы поддерживать стабильную работу облачных приложений.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=alerting-db-prepare]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. [Создайте](../../../../dbs/dbaas/instructions/create/create-single-replica#dbaas-create-single-replica) инстанс БД PostgreSQL, если это еще не сделано.

## 1. Посмотрите данные мониторинга на странице БД {params[number=1.2;position=prefix;anchor=alerting-db-view]}

1. [Посмотрите](../../../../dbs/dbaas/monitoring/postgresql#dbaas-monitoring-postgresql-monitoring-data) данные мониторинга на странице инстанса БД. Обратите внимание на следующие метрики:

   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 25%;">
   <col style="width: 75%;">
   </colgroup>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">**RAM Used**</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Процент занятой памяти от общего количества памяти на узле</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">**Current CPU**</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Процент времени, в течение которого процессор узла обеспечивает работу инстанса БД и связанной с ним инфраструктуры</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">**Current IOWait**</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Процент от общего количества ресурсов процессора узла, затраченных на ожидание завершения операций ввода-вывода</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">**Free connections**</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Процент доступных подключений от общего числа</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">**Disk used**</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Процент использованного дискового пространства от общего объема на узле</p></td>
   </tr>
   </tbody>
   </table>

1. [Добавьте](../../../../dbs/dbaas/monitoring/postgresql#dbaas-monitoring-postgresql-add-monitoring-data) данные мониторинга в свои графики, чтобы иметь быстрый доступ к ним.

## 2. Настройте оповещения {params[number=1.3;position=prefix;anchor=alerting-db-notifications]}

1. [Создайте](../../instructions/notification#alerting-notification-add) один или несколько каналов уведомлений.
1. [Создайте](../../instructions/triggers#alerting-triggers-add) триггеры со следующими параметрами:

   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 33.3333%;">
   <col style="width: 33.3333%;">
   <col style="width: 33.3334%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Название метрики</th>
   <th class="tableblock halign-left valign-top">Пороговое значение</th>
   <th class="tableblock halign-left valign-top">Описание</th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`mem_used_percent`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`> 85-90%`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Высокая загрузка памяти</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_user`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`> 90%`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Приложение перегружено</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_system`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`> 30%`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Возможны проблемы с системными вызовами</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_iowait`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`> 80%`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Высокий процент ожидания дисковых операций</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`postgresql_free_connections_percent`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`< 10-20%`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Остается мало свободных подключений к БД</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disk_used_percent`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`> 85-90%`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Остается мало места на диске</p></td>
   </tr>
   </tbody>
   </table>

При достижении порогового значения будет создан инцидент и на указанный канал уведомлений будет отправлено сообщение.

## 3. Используйте данные мониторинга {params[number=1.4;position=prefix;anchor=alerting-db-use]}

Высокие показатели утилизации CPU (**Current CPU**) и оперативной памяти (**RAM Used**), нагрузки на дисковую подсистему (**Disk used**), а также интенсивная или неравномерная нагрузка на базу данных (**Current IOWait**) свидетельствуют о высокой нагрузке на узлы или о неоптимальных индексах и запросах.

Воспользуйтесь встроенными инструментами диагностики производительности PostgreSQL от имени администратора БД, например:

- Выполните запросы к системной таблице [pg_stat_activity](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW), чтобы собрать статистику по выполняющимся запросам.

  Обратите внимание на запросы, которые выполняются дольше всех остальных.

- Воспользуйтесь командой [EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html) для поиска узких мест в таких медленных запросах.

  Обратите внимание на запросы, не использующие индексы (большое количество строк в `Seq Scan`). [Создайте](https://www.postgresql.org/docs/current/sql-createindex.html) или [обновите](https://www.postgresql.org/docs/current/sql-reindex.html) необходимые индексы.

Низкий процент свободных подключений (**Free connections**) может свидетельствовать как о большом количестве одновременно подключенных клиентов, так и о том, что есть длинные транзакции, которые используют открытое соединение слишком долго.

Оптимизируйте использование ресурсов:

- [Увеличите значение параметра](../../../../dbs/dbaas/instructions/db-config#dbaas-db-config) `max_connections`.
- Оптимизируйте запросы так, чтобы не было длинных транзакций.
- Используйте [PgBouncer](https://www.pgbouncer.org/) для уменьшения нагрузки на сервер и оптимизации использование ресурсов.

## Удалите неиспользуемые ресурсы {params[number=1.5;position=prefix;anchor=alerting-db-delete]}

Развернутый инстанс БД [тарифицируется](../../../../dbs/dbaas/tariffication#dbaas-tariffication) и потребляет вычислительные ресурсы. Если он вам больше не нужен, [удалите](../../../../dbs/dbaas/instructions/manage-instance/postgresql#dbaas-postgresql-disk-delete) его.