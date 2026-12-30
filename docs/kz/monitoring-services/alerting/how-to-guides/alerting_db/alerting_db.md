# PostgreSQL дерекқорлары метрикаларындағы өзгерістер туралы хабарландыруларды баптау {params[number=1;position=prefix;anchor=alerting-alerting-db]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Бұлттық қосымшалардың тұрақты жұмысын қолдау үшін PostgreSQL дерекқорлары метрикаларының мониторингін және олардағы өзгерістер туралы хабарландыруларды баптаңыз.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=alerting-db-prepare]}

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. [Құрыңыз](../../../../dbs/dbaas/instructions/create/create-single-replica#dbaas-create-single-replica) PostgreSQL БД инстансын, егер бұл әлі жасалмаған болса.

## 1. БД бетіндегі мониторинг деректерін қараңыз {params[number=1.2;position=prefix;anchor=alerting-db-view]}

1. [Қараңыз](../../../../dbs/dbaas/monitoring/postgresql#dbaas-monitoring-postgresql-monitoring-data) БД инстансы бетіндегі мониторинг деректерін. Келесі метрикаларға назар аударыңыз:

   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 25%;">
   <col style="width: 75%;">
   </colgroup>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">**RAM Used**</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Түйіндегі жадтың жалпы көлемінен пайдаланылған жадтың пайызы</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">**Current CPU**</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Түйін процессоры БД инстансы мен онымен байланысты инфрақұрылымның жұмысын қамтамасыз ететін уақыттың пайызы</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">**Current IOWait**</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Енгізу-шығару операцияларының аяқталуын күтуге жұмсалған түйін процессоры ресурстарының жалпы көлемінің пайызы</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">**Free connections**</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Жалпы саннан қолжетімді қосылымдардың пайызы</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">**Disk used**</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Түйіндегі жалпы көлемнен пайдаланылған диск кеңістігінің пайызы</p></td>
   </tr>
   </tbody>
   </table>

1. [Қосыңыз](../../../../dbs/dbaas/monitoring/postgresql#dbaas-monitoring-postgresql-add-monitoring-data) оларға жылдам қол жеткізу үшін мониторинг деректерін өз графиктеріңізге.

## 2. Хабарландыруларды баптаңыз {params[number=1.3;position=prefix;anchor=alerting-db-notifications]}

1. [Құрыңыз](../../instructions/notification#alerting-notification-add) бір немесе бірнеше хабарландыру арнасын.
1. [Құрыңыз](../../instructions/triggers#alerting-triggers-add) келесі параметрлері бар триггерлерді:

   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 33.3333%;">
   <col style="width: 33.3333%;">
   <col style="width: 33.3334%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Метрика атауы</th>
   <th class="tableblock halign-left valign-top">Шекті мән</th>
   <th class="tableblock halign-left valign-top">Сипаттама</th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`mem_used_percent`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`> 85-90%`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Жад жүктемесі жоғары</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_user`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`> 90%`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Қосымша шамадан тыс жүктелген</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_system`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`> 30%`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Жүйелік шақыруларда мәселелер болуы мүмкін</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_iowait`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`> 80%`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Диск операцияларын күту пайызы жоғары</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`postgresql_free_connections_percent`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`< 10-20%`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">БД-ға бос қосылымдар аз қалды</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disk_used_percent`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`> 85-90%`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Дискте бос орын аз қалды</p></td>
   </tr>
   </tbody>
   </table>

Шекті мәнге жеткен кезде инцидент жасалып, көрсетілген хабарландыру арнасына хабарлама жіберіледі.

## 3. Мониторинг деректерін пайдаланыңыз {params[number=1.4;position=prefix;anchor=alerting-db-use]}

CPU (**Current CPU**) және жедел жад (**RAM Used**) утилизациясының жоғары көрсеткіштері, диск ішкі жүйесіне түсетін жүктеме (**Disk used**), сондай-ақ дерекқорға түсетін қарқынды немесе біркелкі емес жүктеме (**Current IOWait**) түйіндерге жоғары жүктеме түскенін немесе индекстер мен сұраулардың оңтайландырылмағанын көрсетеді.

Мысалы, БД әкімшісі атынан PostgreSQL өнімділігін диагностикалаудың кіріктірілген құралдарын пайдаланыңыз:

- Орындалып жатқан сұраулар бойынша статистиканы жинау үшін [pg_stat_activity](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW) жүйелік кестесіне сұраулар орындаңыз.

  Қалғандарының бәрінен ұзақ орындалатын сұрауларға назар аударыңыз.

- Осындай баяу сұраулардағы тар орындарды табу үшін [EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html) пәрменін пайдаланыңыз.

  Индекстерді пайдаланбайтын сұрауларға (`Seq Scan` ішіндегі жолдар саны көп) назар аударыңыз. Қажетті индекстерді [құрыңыз](https://www.postgresql.org/docs/current/sql-createindex.html) немесе [жаңартыңыз](https://www.postgresql.org/docs/current/sql-reindex.html).

Бос қосылымдардың төмен пайызы (**Free connections**) бір мезгілде қосылған клиенттердің көп екенін де, ашық қосылымды тым ұзақ пайдаланатын ұзақ транзакциялар бар екенін де көрсетуі мүмкін.

Ресурстарды пайдалануды оңтайландырыңыз:

- [Параметр мәнін арттырыңыз](../../../../dbs/dbaas/instructions/db-config#dbaas-db-config) `max_connections`.
- Ұзақ транзакциялар болмауы үшін сұрауларды оңтайландырыңыз.
- Серверге түсетін жүктемені азайту және ресурстарды пайдалануды оңтайландыру үшін [PgBouncer](https://www.pgbouncer.org/) пайдаланыңыз.

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.5;position=prefix;anchor=alerting-db-delete]}

Жайылған БД инстансы [тарификацияланады](../../../../dbs/dbaas/tariffication#dbaas-tariffication) және есептеу ресурстарын тұтынады. Егер ол енді қажет болмаса, [жойыңыз](../../../../dbs/dbaas/instructions/manage-instance/postgresql#dbaas-postgresql-disk-delete) оны.
