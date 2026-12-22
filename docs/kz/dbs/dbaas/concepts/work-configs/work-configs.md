# ДҚ конфигурацияларының конфигурациялары {params[number=1;position=prefix;anchor=dbaas-work-configs]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Cloud платформасында ДҚБЖ инстанстары конфигурацияларының үш түрі қолжетімді. Конфигурация түрі қандай мөлшерде ДҚ инстанстары жасалатынын және олардың архитектурасын анықтайды.

Кез келген конфигурация түрі үшін [репликацияға](../../instructions/replication#dbaas-replication) арналған қосымша инстанс — реплика жасалуы мүмкін. Реплика дискінің түрі мен оның өлшемі мастерден өзгеше болуы мүмкін және бөлек беріледі.

Реплика мастерге түрлендірілуі мүмкін. Бұл жағдайда репликация тоқтатылады, ал инстанс оқу мен жазуға қолжетімді тәуелсіз мастер-инстансқа айналады. Жаңа мастер-инстанс мастерге түрлендірілгенге дейін репликада болған сол деректерді қамтиды.

Әдепкі бойынша репликалар мен мастер бір ЦОД-та орналастырылады. Инстанстардың бірін басқа ЦОД-қа көшіру үшін [техникалық қолдауға](/kz/contacts) жүгініңіз.

## Single {params[number=1.1;position=prefix;anchor=single]}

Таңдалған типтегі ДҚБЖ сервері орнатылған бір виртуалды машина. Мұндай конфигурацияда инстансты тоқтатуға, іске қосуға және қайта іске қосуға болады.

## Master-Replica {params[number=1.2;position=prefix;anchor=master-replica]}

Таңдалған типтегі ДҚБЖ серверлері орнатылған екі виртуалды машина. Инстанстар `master-replica` (active-passive) режимінде синхронды репликацияны қолдайды және бөлек масштабталады.

Master-Replica конфигурациясындағы инстансты тоқтатуға, іске қосуға және қайта іске қосуға болады.

## Кластер {params[number=1.3;position=prefix;anchor=dbaas-work-configs-cluster]}

Таңдалған типтегі ДҚБЖ серверлері орнатылған, жүктеме теңгергіші бар, деректердің синхронды және асинхронды репликациясын қолдайтын виртуалды машиналар тобы. Мастер-инстанс қолжетімсіз болған кезде автоматты ауысу іске қосылады: репликалардың бірі мастерге түрлендіріледі, ал оның орнына тағы бір реплика жасалады.

PostgreSQL кластерінің істен шығуға төзімділігін арттыру үшін синхронды және асинхронды репликаларды басқа аймақтарға бөлуге болады, ол үшін [көпаймақты конфигурацияны](#dbaas-work-configs-multi-az) таңдау керек. PostgreSQL кластерінің жоғары қолжетімділігін қамтамасыз ету үшін [Patroni](https://patroni.readthedocs.io/en/latest/index.html) қызметі қолданылады.

Диск өлшемін ұлғайтқанда немесе тік масштабтауда өзгерістер кластердің барлық инстанстарына қолданылады.

Бұл конфигурацияда инстансты іске қосуға, қайта іске қосуға немесе тоқтатуға болмайды.

## Көпаймақты кластер {params[number=1.4;position=prefix;anchor=dbaas-work-configs-multi-az]}

<info>



Көпаймақты кластер конфигурациясы тек 16 және 18-нұсқадағы PostgreSQL инстанстары үшін қолжетімді.

</info>

[Кластер](#dbaas-work-configs-cluster) конфигурациясына ұқсас істен шығуға төзімді шешім. ДҚБЖ серверлері орнатылған виртуалды машиналар тобы
[қолжетімділік аймақтары](../../../../start/concepts/architecture#architecture-az) арасында бөлінген.

Мұндай конфигурация бүкіл ЦОД істен шыққан жағдайда да максималды қолжетімділікті және автоматты қалпына келтіруді қамтамасыз етеді, бұл жоғары жүктемелі жобалар мен деректердің сақталуы үшін аса маңызды.

Жоғары істен шығуға төзімділікті қамтамасыз ету үшін кластер master-түйінді қоса алғанда тақ санды түйіндерден тұруы керек. Бұл түйіндер арасындағы деректерді келісу алгоритмінің (Raft) дұрыс жұмыс істеуі үшін қажет. Осы алгоритмге сәйкес, ЦОД істен шыққан кезде қалған түйіндер көпшілік құрауы керек:

- Егер қалған түйіндер саны істен шыққан түйіндер санына тең немесе одан аз болса, көпшілік құрылмайды. Нәтижесінде
  жаңа master-түйін тағайындала алмайды, демек кластер жаңа транзакцияларды қабылдай алмайды. Кластер
  деректердің сақталуы үшін тек оқу режиміне өтеді.
- Егер қалған түйіндер саны істен шыққан түйіндер санынан көп болса, көпшілік құрылады. Жаңа master-түйін
  тағайындалады, кластер жұмысын жалғастырады.

Түйіндердің тақ саны көпшілік құрылмайтын жағдайдың туындау ықтималдығын азайтуға мүмкіндік береді.

## ДҚБЖ түрлері үшін қолжетімді конфигурациялар {params[number=1.5;position=prefix;anchor=dbaas-work-configs-available-configs]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> ДҚБЖ түрі</th>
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
