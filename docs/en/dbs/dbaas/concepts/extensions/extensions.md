VK Cloud supports the installation of extensions on already deployed DB instances. Extensions — a software package that allows you to expand the basic functionality of the DBMS, for example, add the collection of metrics.

Available extensions:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 44.4444%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1112%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Extension</th>
<th class="tableblock halign-center valign-top"> Postgres</th>
<th class="tableblock halign-center valign-top"> MySQL</th>
<th class="tableblock halign-center valign-top"> ClickHouse</th>
<th class="tableblock halign-center valign-top"> Redis</th>
<th class="tableblock halign-center valign-top"> MongoDB</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Prometheus for the server</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Prometheus for server metrics (node_exporter)</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Zabbix Agent (zabbix)</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Popular Hints for the PostgreSQL glider (pg_hint_plan)</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Set of extensions (postgres_extensions)</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> A tool for SQL traffic analysis and charting (pgbadger)</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Extension for storing time series data (timescaledb)</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Extension for creating and managing sets of table partitions (pg_partman)</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> An extension that collects statistics on system metrics (pg_stat_kcache) (pg_stat_kcache)</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> An extension that supports the jsonb data query language (jsquery)</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Support for geographical objects in Postgres (postgis)</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tracking SQL statement execution statistics (pg_stat_statements)</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-center valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

For some extensions, mandatory parameters must be added — without them, the installation will fail with an error. [Learn more](../../extensions) about extensions and their parameters.

The number of extensions installed per DB instance is limited and depends on the type of DBMS.

Learn more about working with extensions in VK Cloud in the article [Managing extensions](../../instructions/managing-extensions).

<info>



The extension is installed on all instance databases.

</info>
