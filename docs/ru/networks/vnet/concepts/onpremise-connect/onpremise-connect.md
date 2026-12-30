# Варианты подключения к удаленной инфраструктуре {params[number=1;position=prefix;anchor=vnet-onpremise-connect]}

VK Cloud позволяет настроить разные варианты подключения к удаленной инфраструктуре, используя VPN-туннель. Выбор варианта подключения зависит от следующих факторов:

- [тип SDN](../../../../networks/vnet/concepts/sdn#vnet-sdn) проекта;
- наличие доступа к интернету из удаленной инфраструктуры;
- требования к отказоустойчивости соединения.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 50%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Подключение</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Ограничения</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Через стандартный маршрутизатор](../../../../networks/vnet/how-to-guides/onpremise-connect/vpn-tunnel#vnet-vpn-tunnel)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаленная инфраструктура подключается к VK Cloud через VPN-туннель на базе [стандартного маршрутизатора](../../../../networks/vnet/concepts/router#vnet-router-standard). Этот вариант подходит для простых сценариев: связь между облаком и небольшой удаленной сетью</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 
* Только в SDN Neutron.
* Нет поддержки BGP-маршрутизации и Direct Connect</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Через Cloud Direct Connect](../../../../networks/vnet/how-to-guides/onpremise-connect/dc-advanced-router#vnet-dc-advanced-router)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаленная инфраструктура подключается к VK Cloud через сеть Cloud Direct Connect по протоколу BGP. VPN-туннель создается на основе [продвинутого маршрутизатора](../../../../networks/vnet/concepts/router#vnet-router-advanced), к которому подключается сеть с инфраструктурой проекта в облаке. Удаленная инфраструктура может не иметь доступа в интернет.

Этот вариант используется для размещения в облаке приложения, не требующего отказоустойчивой сетевой связности, а также для доступа в интернет из закрытой инфраструктуры Оn-premises</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 
* Только в SDN Sprut.
* Не обеспечивает доступ к Floating IP-адресам и PaaS-сервисам из удаленной сети</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Через Cloud Direct Connect и стандартный маршрутизатор](../../../../networks/directconnect/how-to-guides/dc-standard-router#directconnect-dc-standard-router)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаленная инфраструктура подключается к VK Cloud через сеть Cloud Direct Connect по протоколу BGP. VPN-туннель создается на основе продвинутого маршрутизатора. Облачная инфраструктура проекта расположена в сети, подключенной к стандартному маршрутизатору, который связан с продвинутым статическими маршрутами. Удаленная инфраструктура может не иметь доступа в интернет.

Этот вариант позволяет подключить инфраструктуру Оn-premises к уже существующему проекту VK Cloud, а также к проектам с IP-адресами Floating и PaaS-сервисами</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Только в SDN Sprut</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Отказоустойчивое подключение через два канала Direct Connect](../../../../networks/directconnect/how-to-guides/dc-two-channels#directconnect-dc-two-channels)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаленная инфраструктура подключается к VK Cloud по протоколу BGP через два независимых канала связи Cloud Direct Connect, проложенных до двух разных зон доступности. Продвинутый маршрутизатор подключается к обоим каналам и к стандартному маршрутизатору, который направляет трафик до объектов внутри проекта в VK Cloud. Удаленная инфраструктура может не иметь доступа в интернет.

Этот вариант обеспечивает отказоустойчивую сетевую связность удаленной инфраструктуры и проекта в VK Cloud с минимальным временем простоя при переключении между каналами связи</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Только в SDN Sprut</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Отказоустойчивое подключение через два канала Direct Connect и VRRP](../../../directconnect/how-to-guides/dc-vrrp#directconnect-dc-vrrp)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаленная инфраструктура подключается к VK Cloud по протоколу BGP через два независимых канала связи Cloud Direct Connect, проложенных до двух разных зон доступности. К каждому из каналов связи подключаются отдельные продвинутые маршрутизаторы, связанные со стандартным маршрутизатором проекта через VRRP (виртуальный IP-адрес). Удаленная инфраструктура может не иметь доступа в интернет.

Этот вариант обеспечивает бесшовную отказоустойчивую сетевую связность удаленной инфраструктуры с проектом в VK Cloud</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Только в SDN Sprut</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Через IPsec и продвинутый маршрутизатор](../../how-to-guides/onpremise-connect/site-to-site-vpn#vnet-site-to-site-vpn)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаленная инфраструктура подключается к VK Cloud через VPN по протоколу IPsec. VPN-туннель создается на основе продвинутого маршрутизатора, к которому подключается сеть с инфраструктурой проекта в облаке. Удаленная инфраструктура должна иметь доступ в интернет.

Этот вариант обеспечивает защищенный доступ от инфраструктуры Оn-premises к VK Cloud без технологии Cloud Direct Connect.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
* Только в SDN Sprut.
* Не может использоваться для подключения к Floating IP-адресам и PaaS-сервисам.
* Требуется доступ в интернет из инфраструктуры Оn-premises</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Через IPsec, продвинутый и стандартный маршрутизатор**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаленная инфраструктура подключается к VK Cloud через VPN по протоколу IPsec. VPN-туннель создается на основе продвинутого маршрутизатора. Облачная инфраструктура проекта расположена в сети, подключенной к стандартному маршрутизатору, который связан с продвинутым статическими маршрутами. Удаленная инфраструктура должна иметь доступ в интернет.

Этот вариант позволяет подключить инфраструктуру Оn-premises к уже существующему проекту VK Cloud, а также к проектам с Floating IP-адресами и PaaS-сервисами, без технологии Cloud Direct Connect</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
* Только в SDN Sprut.
* Требуется доступ в интернет из инфраструктуры Оn-premises</p></td>
</tr>
</tbody>
</table>
