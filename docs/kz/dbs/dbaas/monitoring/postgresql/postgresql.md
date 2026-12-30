# PostgreSQL мониторингі {params[number=1;position=prefix;anchor=dbaas-monitoring-postgresql]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Мониторинг деректерін қарау {params[number=1.1;position=prefix;anchor=dbaas-monitoring-postgresql-monitoring-data]}

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті БД инстансы орналасқан жобаны таңдаңыз.
1. **Дерекқорлар → Дерекқор инстанстары** бөліміне өтіңіз.
1. БД инстансы торабының атауын басыңыз.
1. **Мониторинг** қойындысына өтіңіз.

Бірнеше [есептегіштер мен графиктер](#dbaas-monitoring-postgresql-metrics) көрсетіледі:

- Есептегіштер метрикалардың ағымдағы мәнін көрсетеді.
- Графиктер белгілі бір уақыт кезеңі шеңберіндегі метрика мәндерінің өзгеру динамикасын көрсетеді.

Есептегіштер мен графиктерде көрсетілген кезеңдегі деректер бейнеленеді. Әдепкі бойынша — 12 сағат.

## БД мониторингі деректерін өз графиктеріңізге қосу {params[number=1.2;position=prefix;anchor=dbaas-monitoring-postgresql-add-monitoring-data]}

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті БД инстансы орналасқан жобаны таңдаңыз.
1. **Дерекқорлар → Дерекқор инстанстары** бөліміне өтіңіз.
1. БД инстансы торабының атауын басыңыз.
1. **Мониторинг** қойындысына өтіңіз.
1. Қажетті есептегіш немесе график үшін ![](../../../../assets/more-icon.svg "inline") белгішесін басып, **Менің
   графиктеріме қосу** тармағын таңдаңыз.
1. Есептегіш немесе график көрсетілетін бөлімді таңдап, **Қосу** түймесін басыңыз.
1. Есептегіштің немесе графиктің бөлімге қосылғанына көз жеткізіңіз:

    1. **Мониторинг → Дашбордтар** бөліміне өтіңіз.
    1. **Менің графиктерім** қойындысына өтіңіз.
    1. Есептегіш немесе график қосылған бөлімді ашыңыз.
    1. Бөлімде қосылған есептегіш немесе график бар екеніне көз жеткізіңіз.

## Қолжетімді мониторинг метрикалары {params[number=1.3;position=prefix;anchor=dbaas-monitoring-postgresql-metrics]}

### Есептегіштер {params[number=1.3.1;position=prefix;anchor=dbaas-monitoring-postgresql-counters]}

CPU метрикалары

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Current IOWait**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Енгізу-шығару операцияларының аяқталуын күтуге жұмсалған торап процессоры ресурстарының жалпы көлемінің пайызы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Current CPU**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Торап процессоры БД инстансы мен онымен байланысты инфрақұрылымның жұмысын қамтамасыз ететін уақыттың пайызы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**RAM Used**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тораптағы жадтың жалпы көлемінен пайдаланылған жад пайызы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Free connections**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жалпы саннан қолжетімді қосылымдар пайызы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**PostgreSQL Uptime**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қайта жүктеусіз немесе тоқтаусыз БД-ның үздіксіз жұмыс істеу уақыты, секундпен</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Replication lag**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Репликаның репликация көзіне қатысты кідіріс уақыты, секундпен. Бұл метрика тек реплика-тораптардың мониторинг
деректерін қарау кезінде көрсетіледі</p></td>
</tr>
</tbody>
</table>

### Графиктер {params[number=1.3.2;position=prefix;anchor=dbaas-monitoring-postgresql-graph]}

CPU жүктемесі

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Database size**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кестелерді, индекстерді, көріністерді және басқа объектілерді қоса алғанда, БД-де сақталатын деректер көлемі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**CPU IOWait**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Енгізу-шығару операцияларының аяқталуын күтуге жұмсалған торап процессоры ресурстарының жалпы көлемінің пайызы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**CPU User**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Торап процессоры БД инстансы мен онымен байланысты инфрақұрылымның жұмысын қамтамасыз ететін уақыттың пайызы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**RAM Used**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тораптағы жадтың жалпы көлемінен пайдаланылған жад пайызы</p></td>
</tr>
</tbody>
</table>

Дерекқорға түсетін жүктеме

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Fetch Data (Select)**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дерекқордан оқу қарқындылығы: сұрауларды орындау барысында алынған жолдар саны, секундына</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Returned Data**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дерекқор жауаптарының қарқындылығы: сұрауларды орындау нәтижесінде қайтарылған жолдар саны, секундына</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Update Data**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дерекқордағы деректерді жаңарту қарқындылығы: `UPDATE` сұраулары өзгерткен жолдар саны, секундына</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Insert Data**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дерекқорға деректерді енгізу қарқындылығы: `INSERT` сұраулары енгізген жолдар саны, секундына</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Deleted Data**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дерекқордан деректерді жою қарқындылығы: `DELETE` сұраулары жойған жолдар саны, секундына</p></td>
</tr>
</tbody>
</table>

Дискілік ішкі жүйеге түсетін жүктеме

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Disk Read Time**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дискіден оқу операцияларына жұмсалған уақыт, секундпен</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Disk Write Time**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дискіге жазу операцияларына жұмсалған уақыт, секундпен</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Disk used**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тораптағы жалпы көлемнен пайдаланылған дискілік кеңістіктің пайызы. Кейбір бөлімдердің, мысалы PostgreSQL мен WAL
транзакция журналына қатысты бөлімдердің толу деңгейінің бағандық диаграммалары көрсетіледі</p></td>
</tr>
</tbody>
</table>

## Мониторинг мәліметтерін пайдалану {params[number=1.4;position=prefix;anchor=dbaas-monitoring-postgresql-using-monitoring-data]}

CPU мен жедел жадты пайдалану көрсеткіштерінің, дискілік ішкі жүйеге түсетін жүктеменің жоғары болуы, сондай-ақ
дерекқорға түсетін қарқынды немесе біркелкі емес жүктеме тораптарға жоғары жүктеме түсіп тұрғанын немесе индекстер мен
сұраулардың оңтайландырылмағанын білдіреді.

Мысалы, PostgreSQL өнімділігін диагностикалауға арналған кіріктірілген құралдарды пайдаланыңыз:

- Орындалып жатқан сұраулар бойынша статистика жинау
  үшін [pg_stat_activity](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW)
  жүйелік кестесіне сұраулар орындаңыз.

  Қалғандарының бәрінен ұзағырақ орындалатын сұрауларға назар аударыңыз.

  Ақпарат тек пайдаланушы қосылған және оған қолжетімділік берілген дерекқор үшін көрсетіледі.

- Осындай баяу сұраулардағы тар орындарды табу үшін [EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
  командасын пайдаланыңыз.

  Индекстерді пайдаланбайтын сұрауларға назар аударыңыз (`Seq Scan` ішіндегі жолдар саны көп). Қажетті
  индекстерді [жасаңыз](https://www.postgresql.org/docs/current/sql-createindex.html)
  немесе [жаңартыңыз](https://www.postgresql.org/docs/current/sql-reindex.html).

Бос қосылымдардың төмен пайызы (**Free connections**) бір мезетте қосылған клиенттер санының көптігін де, сондай-ақ ашық
қосылымды тым ұзақ пайдаланатын ұзын транзакциялардың бар екенін де көрсетуі мүмкін.

Ресурстарды пайдалануды оңтайландырыңыз:

- [Параметр мәнін арттырыңыз](../../instructions/db-config#dbaas-db-config) `max_connections`.
- Ұзын транзакциялар болмауы үшін сұрауларды оңтайландырыңыз.
- Серверге түсетін жүктемені азайту және ресурстарды пайдалануды оңтайландыру
  үшін [PgBouncer](https://www.pgbouncer.org/) пайдаланыңыз.

Репликаның артта қалуына байланысты мәселелер туындаған
жағдайда, [Patroni](https://patroni.readthedocs.io/en/latest/replication_modes.html)
және [PostgreSQL](https://www.postgresql.org/docs/current/warm-standby.html#STREAMING-REPLICATION) ресми құжаттамасына
жүгініңіз.
