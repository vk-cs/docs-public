# Setting up notifications about PostgreSQL database metric changes {params[number=1;position=prefix;anchor=alerting-alerting-db]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Set up monitoring of PostgreSQL database metrics and notifications about their changes to maintain stable operation of cloud applications.

## Preparation steps {params[number=1.1;position=prefix;anchor=alerting-db-prepare]}

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Select a project.
1. [Create](../../../../dbs/dbaas/instructions/create/create-single-replica#dbaas-create-single-replica) a PostgreSQL DB instance, if this has not been done yet.

## 1. View monitoring data on the DB page {params[number=1.2;position=prefix;anchor=alerting-db-view]}

1. [View](../../../../dbs/dbaas/monitoring/postgresql#dbaas-monitoring-postgresql-monitoring-data) the monitoring data on the DB instance page. Pay attention to the following metrics:

   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 25%;">
   <col style="width: 75%;">
   </colgroup>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">**RAM Used**</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Percentage of used memory relative to the total memory on the node</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">**Current CPU**</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Percentage of time during which the node's processor ensures the operation of the DB instance and its related infrastructure</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">**Current IOWait**</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Percentage of the node's total CPU resources spent waiting for I/O operations to complete</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">**Free connections**</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Percentage of available connections out of the total number</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">**Disk used**</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Percentage of used disk space relative to the total volume on the node</p></td>
   </tr>
   </tbody>
   </table>

1. [Add](../../../../dbs/dbaas/monitoring/postgresql#dbaas-monitoring-postgresql-add-monitoring-data) the monitoring data to your dashboards for quick access to them.

## 2. Configure alerts {params[number=1.3;position=prefix;anchor=alerting-db-notifications]}

1. [Create](../../instructions/notification#alerting-notification-add) one or more notification channels.
1. [Create](../../instructions/triggers#alerting-triggers-add) triggers with the following parameters:

   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 33.3333%;">
   <col style="width: 33.3333%;">
   <col style="width: 33.3334%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Metric name</th>
   <th class="tableblock halign-left valign-top">Threshold value</th>
   <th class="tableblock halign-left valign-top">Description</th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`mem_used_percent`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`> 85-90%`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">High memory load</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_user`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`> 90%`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">The application is overloaded</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_system`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`> 30%`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Possible issues with system calls</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_iowait`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`> 80%`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">High percentage of waiting for disk operations</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`postgresql_free_connections_percent`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`< 10-20%`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Few free DB connections remain</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disk_used_percent`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`> 85-90%`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Little space remains on the disk</p></td>
   </tr>
   </tbody>
   </table>

When the threshold value is reached, an incident will be created and a message will be sent to the specified notification channel.

## 3. Use the monitoring data {params[number=1.4;position=prefix;anchor=alerting-db-use]}

High CPU utilization (**Current CPU**) and RAM usage (**RAM Used**) values, disk subsystem load (**Disk used**), as well as intensive or uneven load on the database (**Current IOWait**) indicate a high load on the nodes or suboptimal indexes and queries.

Use the built-in PostgreSQL performance diagnostic tools as the database administrator, for example:

- Run queries against the system table [pg_stat_activity](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW) to collect statistics on the queries being executed.

  Pay attention to the queries that take longer than all the others to execute.

- Use the [EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html) command to find bottlenecks in such slow queries.

  Pay attention to queries that do not use indexes (a large number of rows in `Seq Scan`). [Create](https://www.postgresql.org/docs/current/sql-createindex.html) or [update](https://www.postgresql.org/docs/current/sql-reindex.html) the necessary indexes.

A low percentage of free connections (**Free connections**) may indicate either a large number of simultaneously connected clients or the presence of long transactions that hold an open connection for too long.

Optimize resource usage:

- [Increase the value of the](../../../../dbs/dbaas/instructions/db-config#dbaas-db-config) `max_connections` parameter.
- Optimize queries so that there are no long transactions.
- Use [PgBouncer](https://www.pgbouncer.org/) to reduce the load on the server and optimize resource usage.

## Delete unused resources {params[number=1.5;position=prefix;anchor=alerting-db-delete]}

The deployed DB instance [is billed](../../../../dbs/dbaas/tariffication#dbaas-tariffication) and consumes computing resources. If you no longer need it, [delete](../../../../dbs/dbaas/instructions/manage-instance/postgresql#dbaas-postgresql-disk-delete) it.