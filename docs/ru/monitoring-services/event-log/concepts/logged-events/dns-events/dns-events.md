# События Public DNS {params[number=1;position=prefix;anchor=event-log-dns]}

События, которые Public DNS передает в Cloud Audit:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Метод и эндпоинт</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Название действия</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**DNS**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание новой зоны DNS с заданными параметрами</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_DNS_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменение параметров DNS-зоны по ее идентификатору</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_DNS_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление DNS-зоны по ее идентификатору</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_DNS_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**A Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/{DnsUuid}/a/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание записи типа A с заданными параметрами для DNS-зоны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_ARECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}/a/{ARecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменение параметров A-записи</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_ARECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}/a/{ARecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление записи типа A по ее идентификатору</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_ARECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**AAAA Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/{DnsUuid}/aaaa/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание записи типа AAAA для DNS-зоны по заданным параметрам</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_AAAA_RECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}/aaaa/{AaaaRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменение параметров AAAA-записи</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_AAAA_RECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}/aaaa/{AaaaRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление AAAA-записи по ее идентификатору</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_AAAA_RECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**CNAME Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/{DnsUuid}/cname/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание записи типа CNAME для DNS-зоны по заданным параметрам</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_CNAME_RECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}/cname/{CnameRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменение параметров CNAME-записи</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_CNAME_RECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}/cname/{CnameRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление CNAME-записи по ее идентификатору</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_CNAME_RECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**NS Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/{DnsUuid}/ns/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание записи типа NS для DNS-зоны по заданным параметрам</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_NS_RECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}/ns/{NsRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменение параметров NS-записи</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_NS_RECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}/ns/{NsRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление NS-записи по ее идентификатору</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_NS_RECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**SRV Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/{DnsUuid}/srv/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание записи типа SRV для DNS-зоны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_SRV_RECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}/srv/{SrvRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменение параметров SRV-записи</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_SRV_RECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}/srv/{SrvRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление SRV-записи по ее идентификатору</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_SRV_RECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**TXT Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/{DnsUuid}/txt/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание записи типа TXT для DNS-зоны по заданным параметрам</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_TXT_RECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}/txt/{TxtRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменение параметров TXT-записи</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_TXT_RECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}/txt/{TxtRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление TXT-записи по ее идентификатору</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_TXT_RECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Namespace**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/namespaces/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание пространства имен</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_NAMESPACE_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/namespaces/{NamespaceUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменение пространства имен</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_NAMESPACE_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/namespaces/{NamespaceUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление пространства имен по идентификатору</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_NAMESPACE_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Purge DNS**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/purge_dns/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание PurgeDns</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_PURGE_DNS_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/purge_dns/{PurgeDnsUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменение PurgeDns</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_PURGE_DNS_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/purge_dns/{PurgeDnsUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление PurgeDns</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_PURGE_DNS_DELETE`</p></td>
</tr>
</tbody>
</table>
