# Сетевая адресация и доступ в интернет {params[number=1;position=prefix;anchor=vnet-ips-and-inet]}

## Сетевая адресация {params[number=1.1;position=prefix;anchor=vnet-ips-and-inet-network-addressing]}


<info>


В виртуальных сетях VK Cloud адресация IPv6 не поддерживается. Подсети, порты и Floating IP-адреса используют только IPv4.

</info>

При создании подсети задаются:

- имя подсети;
- адрес подсети;
- пул DHCP IP-адресов (даже если DHCP выключен для подсети);
- (опционально) статические маршруты в формате `<АДРЕС_ПОДСЕТИ> - <NEXT_HOP>`.

При этом действуют следующие правила:

1. Если для подсети включен DHCP, то в ней размещаются два DHCP-сервера, которые занимают первые два адреса из пула DHCP-адресов.

   Например, если для подсети `192.168.0.0/24` задан пул DHCP-адресов `192.168.0.11–192.168.0.254`, то DHCP-серверы будут использовать порты с адресами `192.168.0.11` и `192.168.0.12`.

1. Если к подсети подключен маршрутизатор с публичным адресом, то порту `SNAT` маршрутизатора будет назначен случайный адрес из оставшегося пула DHCP IP-адресов.

## Организация доступа в интернет {params[number=1.2;position=prefix;anchor=vnet-ips-and-inet-internet-access]}

Чтобы объекты в подсети имели доступ в интернет, нужно подключить к подсети [маршрутизатор](../../../../networks/vnet/concepts/router#vnet-router) с доступом к [внешней сети](../../../../networks/vnet/concepts/net-types#vnet-net-types-external-net).

Сетевые объекты, которым необходим маршрутизатор с доступом к внешней сети:

- VPN-туннель.
- Балансировщик нагрузки с доступом в интернет.

Для [виртуальной машины](../../../../computing/iaas/concepts/vm#iaas-concepts-vm) доступ в интернет можно обеспечить разными способами:

- Подключить ВМ к внешней сети. При этом ей будут автоматически назначены подсеть и внешний IP-адрес.
- Подключить ВМ к приватной подсети, которая подключена к маршрутизатору с доступом к внешней сети, и назначить ей Floating IP-адрес. При этом IP-адрес можно задать вручную или автоматически.

  <warn>

  
  Из эксплуатации выведены все диапазоны адресов, которые используются сервисами и сайтами, указанными в перечнях Минцифры России как доступные во время ограничений работы мобильного интернета. Это сделано для предотвращения их несанкционированного и неправомерного использования.

  Попытки подбора, сканирования или перебора таких адресов будут автоматически блокироваться.
  

  </warn>
  

## Floating IP-адрес {params[number=1.3;position=prefix;anchor=vnet-ips-and-inet-floating-ip]}

Floating IP-адрес (DNAT, плавающий) — это статический IP-адрес, который можно динамически переназначать между ресурсами в облачной среде. Floating IP-адрес используется через [SDN](../../../../networks/vnet/concepts/sdn#vnet-sdn), что позволяет администратору сети перемещать IP-адреса между устройствами, не меняя физическую или виртуальную сетевую конфигурацию. Таким образом переключать трафик между различными серверами можно без изменения конфигурации самих серверов.

Преимущества использования Floating IP-адресов:

- Обеспечение отказоустойчивости — если основной сервер выходит из строя, IP-адрес может быть быстро перенаправлен на резервный сервер, что минимизирует простои.
- Балансировка нагрузки — Floating IP-адрес может использоваться для распределения трафика между несколькими серверами, увеличивая тем самым производительность и надежность системы.
- Гибкая переконфигурация сети — в средах с часто меняющимися требованиями Floating IP-адреса позволяют оперативно перераспределять ресурсы, не изменяя IP-адресации и связанных с ней настроек.

Floating IP-адреса принадлежат [внешним сетям](../../../../networks/vnet/concepts/net-types#vnet-net-types-external-net) `ext-net` или `internet`. Чтобы [привязать](../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-associate) Floating IP-адрес к порту инстанса, порт должен находиться в подсети, которая подключена к маршрутизатору. Этот маршрутизатор должен быть подключен к той же внешней сети, к которой относится Floating IP-адрес. Если маршрутизатор не имеет доступа к внешней сети, привязать Floating IP-адрес к объектам в его подсетях не удастся.

Количество Floating IP-адресов на одном проекте ограничено [квотами](../../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-nets-subnets-ips).

Если на проекте квота на Floating IP-адреса больше нуля, то максимальное количество не привязанных к виртуальным машинам Floating IP-адресов — 1.

## Anycast IP-адрес {params[number=1.4;position=prefix;anchor=vnet-ips-and-inet-anycast-ip]}

<warn>


Anycast IP-адрес работает только в [SDN Sprut](../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut).

</warn>

Сервис Anycast IP позволяет создавать отказоустойчивую инфраструктуру с оптимальной маршрутизацией.

_Anycast_ — это метод маршрутизации, при котором один IP-адрес назначается нескольким серверам в разных [зонах доступности](../../../../start/concepts/architecture#architecture-az). При этом трафик через Anycast IP-адрес автоматически направляется к ближайшему или наименее загруженному узлу на основе метрик BGP.

Anycast IP-адрес выполняет задачи:

- Распределяет нагрузку между серверами, обеспечивая производительность приложения.
- Если недоступны сервер или зона доступности, перенаправляет трафик на другой сервер или зону доступности, обеспечивая отказоустойчивость приложения.

Различия между Floating и Anycast IP-адресами:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"></th>
<th class="tableblock halign-left valign-top">Floating IP-адрес</th>
<th class="tableblock halign-left valign-top">Anycast IP-адрес</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">С чем связывается</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Связан с приватным IP-адресом виртуальной машины, балансировщика или другого облачного ресурса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Связан с другими публичными IP-адресами</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип привязки</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Один к одному</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Один ко многим</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Основная задача</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Локальная отказоустойчивость: позволяет перенести нагрузку на запасной экземпляр ресурса в случае проблем с основным</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Региональная отказоустойчивость: автоматически перераспределяет трафик в случае отказа одной из зон доступности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Предварительная проверка</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нет предварительной проверки доступности ресурса, поэтому перераспределение занимает время</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Проводит предварительную проверку доступности ресурса, трафик сразу направляется по оптимальному маршруту</p></td>
</tr>
</tbody>
</table>

Anycast IP-адрес может быть связан со следующими IP-адресами:

- Публичные IP-адреса виртуальных машин во [внешних сетях](../../../../networks/vnet/concepts/net-types#vnet-net-types-external-net).
- IP-адреса балансировщиков нагрузки. Балансировщик должен размещаться в сети с доступом в интернет и не иметь привязки к [Floating IP-адресу](#vnet-ips-and-inet-floating-ip).
- Интерфейс [продвинутого маршрутизатора](../../../../networks/vnet/concepts/router#vnet-router-advanced) с публичным IP-адресом во внешней сети (должна быть подключена опция **SNAT**).

К одному Anycast IP-адресу можно привязать до восьми IP-адресов, все IP-адреса должны быть только одного типа.

Количество Anycast IP-адресов на одном проекте ограничено [квотами](../../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-nets-other).

Если на проекте квота на Anycast IP-адреса больше нуля, то максимальное количество не привязанных к виртуальным машинам Anycast IP-адресов — 1.

## Пул публичных IP-адресов внешней сети internet {params[number=1.5;position=prefix;anchor=vnet-ips-and-inet-internet-address-pool]}

Все проекты в SDN Sprut подключены к внешней сети `internet`.

Во всех подсетях внешней сети `internet`:

- DHCP выключен;
- используются DNS-серверы `5.61.237.120` и `5.61.237.127`.

<!-- prettier-ignore-start -->
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 12.5%;">
<col style="width: 25%;">
<col style="width: 37.5%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя подсети</th>
<th class="tableblock halign-left valign-top">Адрес подсети</th>
<th class="tableblock halign-left valign-top">Доступный для использования диапазон IP-адресов</th>
<th class="tableblock halign-left valign-top">Шлюз</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.216.0/24</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.216.1–89.208.216.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.216.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.111.84.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.111.84.1–212.111.87.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.111.87.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">90.156.212.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">90.156.212.1–90.156.215.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">90.156.215.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">90.156.216.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">90.156.216.1–90.156.219.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">90.156.219.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">91.219.226.0/23</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">91.219.226.1–91.219.227.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">91.219.227.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub6</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">83.166.232.0/21</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">83.166.232.1–83.166.239.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">83.166.239.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub7</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">83.166.248.0/21</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">83.166.248.1–83.166.255.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">83.166.255.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub8</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">217.16.16.0/21</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">217.16.16.1–217.16.23.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">217.16.23.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub9</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">90.156.150.0/23</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">90.156.150.1–90.156.150.254</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">90.156.151.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub9</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">217.16.24.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">217.16.24.1–217.16.27.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">217.16.27.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub11</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">85.192.32.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">85.192.32.1–85.192.35.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">85.192.35.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub12</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">37.139.40.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">37.139.40.1–37.139.43.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">37.139.43.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub13</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">213.219.212.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">213.219.212.1–213.219.215.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">213.219.215.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub14</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">146.185.208.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">146.185.208.1–146.185.211.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">146.185.211.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub15</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.220.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.220.1–89.208.223.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.223.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub16</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.208.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.208.1–89.208.211.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.211.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub17</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">109.120.188.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">109.120.188.1–109.120.191.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">109.120.191.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub18</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">185.86.144.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">185.86.144.1–185.86.147.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">185.86.147.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub19</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.228.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.228.1–89.208.231.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.231.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub20</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">109.120.180.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">109.120.180.1–109.120.183.25</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">109.120.183.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub21</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">185.241.192.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">185.241.192.1–185.241.195.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">185.241.195.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">94.139.244.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">94.139.245.0–94.139.247.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">94.139.247.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub23</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.196.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.196.1–89.208.199.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.199.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub24</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5.188.140.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5.188.140.1–5.188.143.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5.188.143.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub25</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.96.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.96.1–212.233.99.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.99.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub26</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.212.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.212.1–95.163.215.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.215.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub27</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.120.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.120.1–212.233.123.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.123.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub28</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.72.0/21</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.72.1–212.233.79.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.79.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub29</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.84.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.84.1–89.208.87.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.87.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub30</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">185.130.112.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">185.130.112.1–185.130.115.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">185.130.115.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub31</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">87.239.104.0/21</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">87.239.104.1–87.239.111.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">87.239.111.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub32</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">146.185.240.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">146.185.240.1–146.185.243.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">146.185.243.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub33</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.180.0/23</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.180.1–95.163.181.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.181.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub34</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">84.23.52.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">84.23.52.1–84.23.55.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">84.23.55.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub35</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.248.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.248.10–95.163.251.250</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.251.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub36</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">79.137.174.0/23</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">79.137.174.5–79.137.175.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">79.137.175.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub37</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">37.139.32.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">37.139.32.1–37.139.35.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">37.139.35.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub38</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.88.0/21</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.88.1–212.233.95.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.95.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub39</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.208.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.208.1–95.163.211.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.211.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-sub40</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.182.0/23</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.182.1–95.163.183.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.183.254</p></td>
</tr>
</tbody>
</table>
<!-- prettier-ignore-end -->

## Пул публичных IP-адресов внешней сети ext-net {params[number=1.6;position=prefix;anchor=vnet-ips-and-inet-extnet-address-pool]}

Все проекты в SDN Neutron подключены к внешней сети `ext-net`.

Во всех подсетях внешней сети `ext-net`:

- DHCP выключен;
- используются DNS-серверы `5.61.237.120` и `5.61.237.127`.

<!-- prettier-ignore-start -->
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 12.5%;">
<col style="width: 25%;">
<col style="width: 37.5%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя подсети</th>
<th class="tableblock halign-left valign-top">Адрес подсети</th>
<th class="tableblock halign-left valign-top">Доступный для использования диапазон IP-адресов</th>
<th class="tableblock halign-left valign-top">Шлюз</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.248.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.248.10–95.163.251.250</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.251.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">79.137.174.0/23</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">79.137.174.5–79.137.175.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">79.137.175.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.212.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.212.1–95.163.215.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.215.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.208.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.208.1–95.163.211.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.211.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet6</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.180.0/23</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.180.1–95.163.181.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.181.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet7</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.84.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.84.1–89.208.87.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.87.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet8</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.196.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.196.1–89.208.199.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.199.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet9</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.182.0/23</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.182.1–95.163.183.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">95.163.183.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet10</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">85.192.32.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">85.192.32.1–85.192.35.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">85.192.35.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet11</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.208.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.208.1–89.208.211.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.211.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet12</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.220.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.220.1–89.208.223.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.223.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet13</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">213.219.212.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">213.219.212.1–213.219.215.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">213.219.215.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet14</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.228.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.228.1–89.208.231.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.231.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet15</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">185.241.192.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">185.241.192.1–185.241.195.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">185.241.195.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet17</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">87.239.104.0/21</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">87.239.104.1–87.239.111.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">87.239.111.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet18</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">185.86.144.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">185.86.144.1–185.86.147.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">185.86.147.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet19</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">37.139.32.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">37.139.32.1–37.139.35.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">37.139.35.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet20</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">37.139.40.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">37.139.40.1–37.139.43.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">37.139.43.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet21</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">146.185.240.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">146.185.240.1–146.185.243.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">146.185.243.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5.188.140.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5.188.140.1–5.188.143.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5.188.143.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet23</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">146.185.208.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">146.185.208.1–146.185.211.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">146.185.211.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet24</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">84.23.52.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">84.23.52.1–84.23.55.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">84.23.55.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet25</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">109.120.180.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">109.120.180.1–109.120.183.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">109.120.183.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet26</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">109.120.188.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">109.120.188.1–109.120.191.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">109.120.191.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet27</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">185.130.112.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">185.130.112.1–185.130.115.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">185.130.115.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet28</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">94.139.244.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">94.139.245.0–94.139.247.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">94.139.247.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet29</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.88.0/21</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.88.1–212.233.95.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.95.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet30</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.72.0/21</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.72.1–212.233.79.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.79.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet31</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.96.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.96.1–212.233.99.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.99.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet32</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.120.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.120.1–212.233.123.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.233.123.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet33</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.216.0/24</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.216.1–89.208.216.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">89.208.216.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet34</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.111.84.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.111.84.1–212.111.87.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">212.111.87.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet35</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">90.156.212.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">90.156.212.1–90.156.215.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">90.156.215.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet36</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">90.156.216.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">90.156.216.1–90.156.219.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">90.156.219.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet37</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">91.219.226.0/23</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">91.219.226.1–91.219.227.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">91.219.227.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet38</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">83.166.232.0/21</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">83.166.232.1–83.166.239.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">83.166.239.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet39</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">83.166.248.0/21</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">83.166.248.1–83.166.255.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">83.166.255.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet40</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">217.16.16.0/21</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">217.16.16.1–217.16.23.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">217.16.23.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet41</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">217.16.24.0/22</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">217.16.24.1–217.16.27.253</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">217.16.27.254</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ext-subnet42</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">90.156.150.0/23</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">90.156.150.1–90.156.150.254</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">90.156.151.254</p></td>
</tr>
</tbody>
</table>
<!-- prettier-ignore-end -->

## Shadow port {params[number=1.7;position=prefix;anchor=vnet-ips-and-inet-shadow-port]}

Технология _Shadow port_ позволяет запускать кластеры Kubernetes в приватных сетях. Обычно Kubernetes необходим доступ в интернет, чтобы получить всю необходимую информацию для конфигурации кластера из смежных сервисов. Shadow port позволяет подключиться к внутренним сервисам VK Cloud, не подключаясь к интернету.

Чтобы использовать технологию для создания кластера Kubernetes:

1. Обратитесь в [техническую поддержку](/ru/contacts), чтобы подключить Shadow port в свой проект. 
1. [Подключите](../../../../networks/vnet/instructions/net#vnet-net-add) опцию **Доступ к сервисам VK Cloud** для сети без доступа в интернет.
1. [Разметите](../../../../kubernetes/k8s/instructions/create-cluster#k8s-create-cluster) кластер Kubernetes в этой сети.
