# Аймақтар {params[number=1;position=prefix;anchor=tools-account-concepts-regions]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Аймақ — [қолжетімділік аймақтарын](../../../../start/concepts/architecture#architecture-az) біріктіретін географиялық аймақ.

Аймақ әрбір [жобаларға](../projects#tools-account-concepts-projects) автоматты түрде тағайындалады және жоба иесі аккаунтын [тіркеген](../../../../intro/onboarding/account#onboarding-account) сайттың URL мекенжайына байланысты.

Объекттерді (мысалы, виртуалды машиналарды) жоба жасалған аймақтың қолжетімділік аймағында ғана жасауға болады.

<warn>


Барлық аймақтарда бірыңғай пайдаланушылар базасы бар. Әртүрлі аймақтарда бір электрондық поштамен аккаунттарды тіркеу мүмкін емес.

</warn>

Келесі аймақтар қолжетімді:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Аймақ</th>
<th class="tableblock halign-left valign-top"> Қолжетімділік аймақтары</th>
<th class="tableblock halign-left valign-top"> Сайттың URL мекенжайы</th>
<th class="tableblock halign-left valign-top"> Жобалардың валютасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Мәскеу</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `GZ1`

`MS1`

`ME1`

`PA2`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> https://cloud.vk.ru</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Рубль</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Қазақстан</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `QAZ`

`KTP`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> https://vkcloud.kz

https://kz.cloud.vk.kz</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Теңге</p></td>
</tr>
</tbody>
</table>

Әртүрлі аймақтарда жасалған жобаларда мыналар ерекшеленеді:

- қолжетімді қызметтердің жиынтығы;
- [квоталардың](../quotasandlimits#tools-account-concepts-quotasandlimits) жиынтығы;
- [VK Cloud API эндпоинттерінің](../../../api/rest-api/endpoints#rest-api-endpoints) мекенжайлары;
- [openrc](../../../cli/openstack-cli#openstack-authorize) және [Terraform](../../../terraform/quick-start#terraform-quick-start) конфигурация файлдарындағы аймақ атауы.

<warn>


Әртүрлі аймақтардағы жобалардың виртуалды желілерін стандартты тәсілдермен біріктіру мүмкін емес. Мұндай жобалар арасындағы желілік байланысты [VPN-туннель](../../../../networks/vnet/how-to-guides/onpremise-connect/vpn-tunnel#vnet-vpn-tunnel) көмегімен конфигурациялауға болады.

</warn>