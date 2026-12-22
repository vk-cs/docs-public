# Public DNS оқиғалары {params[number=1;position=prefix;anchor=event-log-dns]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Public DNS Cloud Audit жүйесіне жіберетін оқиғалар:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Әдіс және эндпоинт</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Әрекет атауы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**DNS**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Берілген параметрлермен жаңа DNS зонасын жасау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_DNS_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DNS зонасының параметрлерін оның идентификаторы бойынша өзгерту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_DNS_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DNS зонасын оның идентификаторы бойынша өшіру</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_DNS_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**A Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/{DnsUuid}/a/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DNS зонасы үшін берілген параметрлермен A типті жазбаны жасау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_ARECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}/a/{ARecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A-жазбаның параметрлерін өзгерту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_ARECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}/a/{ARecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A типті жазбаны оның идентификаторы бойынша өшіру</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_ARECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**AAAA Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/{DnsUuid}/aaaa/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DNS зонасы үшін берілген параметрлермен AAAA типті жазбаны жасау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_AAAA_RECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}/aaaa/{AaaaRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">AAAA-жазбаның параметрлерін өзгерту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_AAAA_RECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}/aaaa/{AaaaRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">AAAA-жазбаны оның идентификаторы бойынша өшіру</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_AAAA_RECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**CNAME Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/{DnsUuid}/cname/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DNS зонасы үшін берілген параметрлермен CNAME типті жазбаны жасау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_CNAME_RECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}/cname/{CnameRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">CNAME-жазбаның параметрлерін өзгерту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_CNAME_RECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}/cname/{CnameRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">CNAME-жазбаны оның идентификаторы бойынша өшіру</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_CNAME_RECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**NS Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/{DnsUuid}/ns/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DNS зонасы үшін берілген параметрлермен NS типті жазбаны жасау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_NS_RECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}/ns/{NsRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">NS-жазбаның параметрлерін өзгерту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_NS_RECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}/ns/{NsRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">NS-жазбаны оның идентификаторы бойынша өшіру</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_NS_RECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**SRV Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/{DnsUuid}/srv/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DNS зонасы үшін SRV типті жазбаны жасау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_SRV_RECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}/srv/{SrvRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">SRV-жазбаның параметрлерін өзгерту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_SRV_RECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}/srv/{SrvRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">SRV-жазбаны оның идентификаторы бойынша өшіру</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_SRV_RECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**TXT Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/{DnsUuid}/txt/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DNS зонасы үшін берілген параметрлермен TXT типті жазбаны жасау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_TXT_RECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}/txt/{TxtRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">TXT-жазбаның параметрлерін өзгерту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_TXT_RECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}/txt/{TxtRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">TXT-жазбаны оның идентификаторы бойынша өшіру</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_TXT_RECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Namespace**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/namespaces/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Атаулар кеңістігін жасау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_NAMESPACE_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/namespaces/{NamespaceUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Атаулар кеңістігін өзгерту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_NAMESPACE_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/namespaces/{NamespaceUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Атаулар кеңістігін идентификатор бойынша өшіру</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_NAMESPACE_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Purge DNS**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/purge_dns/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PurgeDns жасау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_PURGE_DNS_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/purge_dns/{PurgeDnsUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PurgeDns өзгерту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_PURGE_DNS_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/purge_dns/{PurgeDnsUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">PurgeDns өшіру</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_PURGE_DNS_DELETE`</p></td>
</tr>
</tbody>
</table>