# Сети в Bare Metal {params[number=1;position=prefix;anchor=bare-metal-network]}

Все серверы Bare Metal одного [проекта](../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects) находятся в собственной L2-сети, к которой подключены через [сетевые интерфейсы](#bare-metal-network-nic-and-lag). Поверх этой сети создаются отдельные логические сегменты — [VLAN](#bare-metal-network-vlan).

<info>


В сети Bare Metal не поддерживаются [группы безопасности](../../../../networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-secgroups).

</info>

## Сетевые интерфейсы и агрегирование каналов {params[number=1.1;position=prefix;anchor=bare-metal-network-nic-and-lag]}

_Сетевые интерфейсы_ — физические Ethernet-порты. Их количество зависит от количества сетевых карт в конфигурации сервера, [получить](../../instructions/manage-server#bare-metal-server-get-info) информацию о сетевых интерфейсах можно на странице сервера на вкладке **Сеть**. Сетевой интерфейс может или быть самостоятельным участником сети, или входить в состав агрегированного сетевого интерфейса.

_Агрегированный сетевой интерфейс_ (Link Aggregation Group, LAG — агрегирование каналов) объединяет 2 и более сетевых интерфейса в один логический. Это позволяет увеличить общую пропускную способность подключения, а также обеспечить резервирование сети на уровне L2-канала, т.к. каждый сетевой интерфейс, участвующий в агрегировании каналов, подключается к двум разным коммутаторам. Пока сетевые интерфейсы объединены в один логический, использовать их по отдельности нельзя.

Агрегирование интерфейсов настраивается на двух сторонах:

- На стороне сетевой инфраструктуры Bare Metal от VK Cloud: порты независимых коммутаторов, к которым подключен сервер, объединяются в один канал с поддержкой LACP (Link Aggregation Control Protocol).
- В ОС на стороне сервера Bare Metal, чтобы пользоваться этим каналом, тоже нужно объединить физические сетевые интерфейсы в один логический. В Linux он называется `bond` и для него также поддерживается работа через LACP (Link Aggregation Control Protocol). С его помощью сервер и коммутаторы автоматически согласуют работу общего канала и отслеживают состояние отдельных линков. Без настройки в ОС интерфейсы продолжат работать по отдельности, и агрегированный интерфейс не заработает.

Каждый сетевой интерфейс, в т.ч. агрегированный, можно подключить к одному или нескольким VLAN.

## VLAN {params[number=1.2;position=prefix;anchor=bare-metal-network-vlan]}

_VLAN_ (Virtual Local Area Network, стандарт [IEEE 802.1Q](https://www.ieee802.org/1/pages/802.1Q-2014.html)) — это технология, позволяющая создавать независимые и изолированные L2-сети, как если бы они были подключены к разным физическим сегментам сетевой инфраструктуры, например к разным коммутаторам. Устройства в рамках одного VLAN не видят трафик из других VLAN, в т.ч. и широковещательные запросы. Таким образом трафик сегментирован по разным VLAN, что позволяет раздельно работать с сетями разного назначения. Например, разделить клиентскую (production) и тестовую (development, stage) инфраструктуру или изолировать группы хостов разных проектов.

У каждого VLAN есть VLAN ID от `2` до `3999`, уникальный в рамках проекта VK Cloud.

Трафик VLAN передается через сетевой интерфейс одним из двух способов:

- С тегом (tagged): в Ethernet-кадр добавляется тег с VLAN ID, по которому устройства определяют, к какому VLAN относится кадр.
- Без тега (untagged): Ethernet-кадр не содержит VLAN ID, а принимающая сторона относит его к Native VLAN.

    _Native VLAN_ — VLAN, трафик которого передается через интерфейс без тега. Задается при [настройке сети](../../instructions/manage-net#bare-metal-network-config-nic-or-bond), [заказе](../../instructions/manage-service#bare-metal-manage-service-order) нового сервера или [установке](../../instructions/os-setup#bare-metal-os-setup) ОС. Native VLAN присваивается обязательно и только один на каждый сетевой интерфейс.

VLAN в сети Bare Metal от VK Cloud бывают двух типов: `Sprut` и `L2Only`.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 37.5%;">
<col style="width: 37.5%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Sprut</th>
<th class="tableblock halign-left valign-top">L2Only</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Привязка к облачной сети</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VLAN привязан к определенной [сети Cloud Networks](../../../../networks/vnet/concepts/net-types#vnet-net-types) в [SDN Sprut](../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut). Использовать одну сеть в нескольких VLAN нельзя</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Без привязки к облачной сети</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Адресация</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Используются подсети облачной сети, приватные IP-адреса назначаются статически или через DHCP-сервер облачной сети</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пул адресов не зафиксирован, может использоваться любая адресация в рамках приватного пула ([RFC 1918](https://www.rfc-editor.org/info/rfc1918/)). Для автоматического назначения IP-адресов нужен собственный DHCP-сервер</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">С кем обмениваются трафиком серверы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">С сервисами VK Cloud, которые подключены к [сети Cloud Networks](../../../../networks/vnet/concepts/net-types#vnet-net-types)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Только между серверами Bare Metal из одного проекта в собственной L2-сети</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступ в интернет</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Можно настроить с помощью [продвинутого маршрутизатора](../../how-to-guides/configure-public-access#bare-metal-configure-public-access)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Отсутствует, может быть настроен через другой сервер Bare Metal, если он подключен к VLAN типа `Sprut`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Автоматическая настройка сети в ОС</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Поддерживается через [cloud-init](https://cloud-init.io/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Недоступна, сеть настраивается вручную</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Для чего используется</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Гибридная сетевая инфраструктура, когда необходим сетевой доступ к другим облачными сервисами VK Cloud и интернету</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание собственной сетевой инфраструктуры поверх локальной L2-сети с необходимой адресацией и маршрутизацией. Например, своя платформа виртуализации</p></td>
</tr>
</tbody>
</table>
