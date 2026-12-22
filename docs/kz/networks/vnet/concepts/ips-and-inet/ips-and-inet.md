# Желілік адрестеу және интернетке қол жеткізу {params[number=1;position=prefix;anchor=vnet-ips-and-inet]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Желілік адрестеу {params[number=1.1;position=prefix;anchor=vnet-ips-and-inet-network-addressing]}

Ішкі желіні жасау кезінде мыналар беріледі:

- ішкі желінің атауы;
- ішкі желінің мекенжайы;
- DHCP IP-адрестер пулы (тіпті ішкі желі үшін DHCP өшірілген болса да);
- (опционалды түрде) `<АДРЕС_ПОДСЕТИ> - <NEXT_HOP>` форматындағы статикалық маршруттар.

Бұл ретте келесі ережелер қолданылады:

1. Егер ішкі желі үшін DHCP қосылған болса, онда онда DHCP-адрестер пулының алғашқы екі мекенжайын алатын екі DHCP-сервер орналастырылады.

   Мысалы, егер `192.168.0.0/24` ішкі желісі үшін `192.168.0.11–192.168.0.254` DHCP-адрестер пулы берілсе, онда DHCP-серверлер `192.168.0.11` және `192.168.0.12` мекенжайлары бар порттарды пайдаланады.

1. Егер ішкі желіге жария мекенжайы бар маршрутизатор қосылған болса, онда маршрутизатордың `SNAT` портына DHCP IP-адрестер пулының қалған бөлігінен кездейсоқ мекенжай тағайындалады.

## Интернетке қол жеткізуді ұйымдастыру {params[number=1.2;position=prefix;anchor=vnet-ips-and-inet-internet-access]}

Ішкі желідегі объектілердің интернетке қол жеткізуі болуы үшін ішкі желіге [маршрутизаторды](../../../../networks/vnet/concepts/router#vnet-router) [сыртқы желіге](../../../../networks/vnet/concepts/net-types#vnet-net-types-external-net) қол жеткізумен қосу керек.

Сыртқы желіге қол жеткізетін маршрутизатор қажет болатын желілік объектілер:

- VPN-туннель.
- Интернетке қол жеткізетін жүктеме теңгергіші.
[виртуалды машина](../../../../computing/iaas/concepts/vm) үшін интернетке қол жеткізуді әртүрлі тәсілдермен қамтамасыз етуге болады:

- ВМ-ді сыртқы желіге қосу. Бұл ретте оған ішкі желі мен сыртқы IP-адрес автоматты түрде тағайындалады.
- ВМ-ді сыртқы желіге қол жеткізетін маршрутизаторға қосылған жеке ішкі желіге қосу және оған Floating IP-адрес тағайындау. Бұл ретте IP-адресті қолмен де, автоматты түрде де беруге болады.

   <warn>

   
   Пайдаланудан Ресейдің Цифрлық даму министрлігі тізімдерінде мобильді интернет жұмысына шектеулер кезінде қолжетімді деп көрсетілген сервистер мен сайттар пайдаланатын барлық мекенжай ауқымдары шығарылды. Бұл олардың рұқсатсыз және заңсыз пайдаланылуының алдын алу үшін жасалды.

   Мұндай мекенжайларды іріктеу, сканерлеу немесе перебор жасау әрекеттері автоматты түрде бұғатталады.
   

   </warn>

## Floating IP мекенжайы {params[number=1.3;position=prefix;anchor=vnet-ips-and-inet-floating-ip]}

Floating IP-адрес (DNAT, қалқымалы) — бұлттық ортадағы ресурстар арасында динамикалық түрде қайта тағайындауға болатын статикалық IP-адрес. Floating IP-адрес [SDN](../../../../networks/vnet/concepts/sdn#vnet-sdn) арқылы пайдаланылады, бұл желі әкімшісіне физикалық немесе виртуалды желі конфигурациясын өзгертпей-ақ IP-адрестерді құрылғылар арасында ауыстыруға мүмкіндік береді. Осылайша трафикті әртүрлі серверлер арасында серверлердің өз конфигурациясын өзгертпей ауыстыруға болады.

Floating IP-адрестерді пайдаланудың артықшылықтары:

- Істен шығуға төзімділікті қамтамасыз ету — егер негізгі сервер істен шықса, IP-адрес резервтік серверге жылдам қайта бағытталуы мүмкін, бұл бос тұрып қалуды азайтады.

- Жүктемені теңгеру — Floating IP-адрес бірнеше сервер арасында трафикті тарату үшін пайдаланылуы мүмкін, осылайша жүйенің өнімділігі мен сенімділігін арттырады.

- Желіні икемді қайта конфигурациялау — талаптары жиі өзгеретін орталарда Floating IP-адрестер IP-адрестеуді және онымен байланысты баптауларды өзгертпей, ресурстарды жедел қайта бөлуге мүмкіндік береді.

Floating IP-адрестер `ext-net` немесе `internet` [сыртқы желілеріне](../../../../networks/vnet/concepts/net-types#vnet-net-types-external-net) тиесілі. Floating IP-адресті инстанс портына [байланыстыру](../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-associate) үшін порт маршрутизаторға қосылған ішкі желіде болуы керек. Бұл маршрутизатор Floating IP-адрес тиесілі сол сыртқы желіге қосылған болуы керек. Егер маршрутизатордың сыртқы желіге қолжетімділігі болмаса, оның ішкі желілеріндегі объектілерге Floating IP-адресті байланыстыру мүмкін болмайды.

Бір жобадағы Floating IP-адрестер саны [квоталармен](../../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-nets-subnets-ips) шектелген.

Егер жобада Floating IP-адрес квота нөлден үлкен болса, онда виртуалды машиналарға байланыстырылмаған Floating IP-адрес ең көп саны — 1.

## Anycast IP мекенжайы {params[number=1.4;position=prefix;anchor=vnet-ips-and-inet-anycast-ip]}

<warn>


Anycast IP-адрес тек [SDN Sprut-та](../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut) жұмыс істейді.

</warn>

Anycast IP сервисі оңтайлы маршруттауы бар істен шығуға төзімді инфрақұрылымды жасауға мүмкіндік береді.

_Anycast_ — әртүрлі [қолжетімділік аймақтарындағы](../../../../start/concepts/architecture#architecture-az) бірнеше серверге бір IP-адрес тағайындалатын маршруттау әдісі. Бұл ретте Anycast IP-адрес арқылы трафик BGP метрикалары негізінде автоматты түрде ең жақын немесе ең аз жүктелген түйінге бағытталады.

Anycast IP-адрес келесі міндеттерді орындайды:

- Қосымшаның өнімділігін қамтамасыз ете отырып, серверлер арасында жүктемені таратады.
- Егер сервер немесе қолжетімділік аймағы қолжетімсіз болса, қосымшаның істен шығуға төзімділігін қамтамасыз ете отырып, трафикті басқа серверге немесе қолжетімділік аймағына қайта бағыттайды.

Floating және Anycast IP-адрестер арасындағы айырмашылықтар:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"></th>
<th class="tableblock halign-left valign-top">Floating IP мекенжайы</th>
<th class="tableblock halign-left valign-top">Anycast IP мекенжайы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Немен байланысады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Виртуалды машинаның, жүктеме теңгергішінің немесе басқа бұлттық ресурстың жеке IP-адресімен байланысты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Басқа жария IP-адрестермен байланысты</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Байланыстыру түрі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Біреуден біреуге</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Біреуден көпке</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Негізгі міндет</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жергілікті істен шығуға төзімділік: негізгі ресурсқа қатысты мәселелер туындаған жағдайда жүктемені резервтік ресурс данасына көшіруге мүмкіндік береді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Аймақтық істен шығуға төзімділік: қолжетімділік аймақтарының бірі істен шыққан жағдайда трафикті автоматты түрде қайта бөледі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Алдын ала тексеру</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ресурстың қолжетімділігі алдын ала тексерілмейді, сондықтан қайта бөлу уақыт алады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ресурстың қолжетімділігін алдын ала тексереді, трафик бірден оңтайлы маршрут бойынша бағытталады</p></td>
</tr>
</tbody>
</table>

Anycast IP-адрес келесі IP-адрестермен байланыстырылуы мүмкін:

- [сыртқы желілердегі](../../../../networks/vnet/concepts/net-types#vnet-net-types-external-net) виртуалды машиналардың жария IP-адрестері.
- Жүктеме теңгергіштерінің IP-адрестері. Жүктеме теңгергіші интернетке қол жеткізетін желіде орналасуы және [Floating IP-адресіне](#vnet-ips-and-inet-floating-ip) байланыстырылмаған болуы керек.
- Сыртқы желідегі жария IP-адресі бар [жетілдірілген маршрутизатордың](../../../../networks/vnet/concepts/router#vnet-router-advanced) интерфейсі (**SNAT** опциясы қосылған болуы керек).

Бір Anycast IP-адреске сегізге дейін IP-адрес байланыстыруға болады, барлық IP-адрестер тек бір типте болуы керек.

Бір жобадағы Anycast IP-адрестер саны [квоталармен](../../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-nets-other) шектелген.

Егер жобада Anycast IP-адрес квота нөлден үлкен болса, онда виртуалды машиналарға байланыстырылмаған Anycast IP-адрес ең көп саны — 1.

## internet сыртқы желісінің жария IP-адрестер пулы {params[number=1.5;position=prefix;anchor=vnet-ips-and-inet-internet-address-pool]}

SDN Sprut-тағы барлық жобалар `internet` сыртқы желісіне қосылған.

`internet` сыртқы желісінің барлық ішкі желілерінде:

- DHCP өшірілген;
- `5.61.237.120` және `5.61.237.127` DNS-серверлері пайдаланылады.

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
<th class="tableblock halign-left valign-top">Ішкі желі атауы</th>
<th class="tableblock halign-left valign-top">Ішкі желі мекенжайы</th>
<th class="tableblock halign-left valign-top">Пайдалануға қолжетімді IP-адрестер ауқымы</th>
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

## ext-net сыртқы желісінің жария IP-адрестер пулы {params[number=1.6;position=prefix;anchor=vnet-ips-and-inet-extnet-address-pool]}

SDN Neutron-дағы барлық жобалар `ext-net` сыртқы желісіне қосылған.

`ext-net` сыртқы желісінің барлық ішкі желілерінде:

- DHCP өшірілген;
- `5.61.237.120` және `5.61.237.127` DNS-серверлері пайдаланылады.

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
<th class="tableblock halign-left valign-top">Ішкі желі атауы</th>
<th class="tableblock halign-left valign-top">Ішкі желі мекенжайы</th>
<th class="tableblock halign-left valign-top">Пайдалануға қолжетімді IP-адрестер ауқымы</th>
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

_Shadow port_ технологиясы Kubernetes кластерлерін жеке желілерде іске қосуға мүмкіндік береді. Әдетте Kubernetes-ке іргелес сервистерден кластер конфигурациясы үшін қажетті барлық ақпаратты алу үшін интернетке қол жеткізу қажет. Shadow port интернетке қосылмай-ақ VK Cloud ішкі сервистеріне қосылуға мүмкіндік береді.

Технологияны Kubernetes кластерін жасау үшін пайдалану үшін:

1. Жобаңызға Shadow port қосу үшін [техникалық қолдау қызметіне](/kz/contacts) хабарласыңыз. 
1. Интернетке қол жеткізусіз желі үшін **VK Cloud сервистеріне қол жеткізу** опциясын [қосыңыз](../../../../networks/vnet/instructions/net#vnet-net-add).
1. Kubernetes кластерін осы желіде [орналастырыңыз](../../../../kubernetes/mk8s/instructions/create-cluster).
