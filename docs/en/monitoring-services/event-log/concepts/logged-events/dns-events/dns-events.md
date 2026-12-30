Events that Public DNS sends to Cloud Audit:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Method and endpoint</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Action</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**DNS**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creating a new DNS zone with the specified parameters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_DNS_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Changing DNS zone parameters by its ID</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_DNS_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deleting a DNS zone by its ID</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_DNS_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**A Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/{DnsUuid}/a/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creating an A-record with specified parameters for a DNS zone</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_ARECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}/a/{ARecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Changing A-record parameters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_ARECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}/a/{ARecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deleting an A-record by its ID</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_ARECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**AAAA Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/{DnsUuid}/aaaa/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creating an AAAA-record for a DNS zone using the specified parameters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_AAAA_RECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}/aaaa/{AaaaRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Changing AAAA-record parameters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_AAAA_RECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}/aaaa/{AaaaRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deleting an AAAA-record by its ID</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_AAAA_RECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**CNAME Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/{DnsUuid}/cname/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creating a CNAME-record for a DNS zone using specified parameters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_CNAME_RECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}/cname/{CnameRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Changing CNAME-record parameters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_CNAME_RECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}/cname/{CnameRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deleting a CNAME-record by its ID</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_CNAME_RECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**NS Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/{DnsUuid}/ns/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creating an NS-record for a DNS zone using specified parameters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_NS_RECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}/ns/{NsRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Changing NS-record parameters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_NS_RECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}/ns/{NsRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deleting an NS-record by its ID</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_NS_RECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**SRV Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/{DnsUuid}/srv/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creating an SRV-record for a DNS zone</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_SRV_RECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}/srv/{SrvRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Changing SRV-record parameters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_SRV_RECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}/srv/{SrvRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Removing an SRV-record by its ID</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_SRV_RECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**TXT Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/dns/{DnsUuid}/txt/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creating a TXT-record for a DNS zone using specified parameters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_TXT_RECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/dns/{DnsUuid}/txt/{TxtRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Changing TXT-record parameters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_TXT_RECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/dns/{DnsUuid}/txt/{TxtRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deleting a TXT-record by its ID</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_TXT_RECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Namespace**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/namespaces/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creating a namespace</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_NAMESPACE_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/namespaces/{NamespaceUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Changing a namespace parameters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_NAMESPACE_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/namespaces/{NamespaceUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deleting a namespace by its ID</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_NAMESPACE_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**PTR Record**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/reverse_dns/{ReverseDnsUuid}/ptr/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creating a PTR-record for a DNS zone using specified parameters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_PTR_RECORD_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/reverse_dns/{ReverseDnsUuid}/ptr/{PTRRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Changing PTR-record parameters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_PTR_RECORD_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/reverse_dns/{ReverseDnsUuid}/ptr/{PTRRecordUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deleting a PTR-record by its ID</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_PTR_RECORD_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Purge DNS**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/purge_dns/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creating a PurgeDns</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_PURGE_DNS_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/purge_dns/{PurgeDnsUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Changing a PurgeDns</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_PURGE_DNS_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/purge_dns/{PurgeDnsUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deleting a PurgeDns</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_PURGE_DNS_DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Reverse DNS**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST<br>`/v2/reverse_dns/`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creating a ReverseDns</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_REVERSE_DNS_CREATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT<br>`/v2/reverse_dns/{ReverseDnsUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Changing a ReverseDns</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_REVERSE_DNS_UPDATE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE<br>`/v2/reverse_dns/{ReverseDnsUuid}`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deleting a ReverseDns</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTION_REVERSE_DNS_DELETE`</p></td>
</tr>
</tbody>
</table>
