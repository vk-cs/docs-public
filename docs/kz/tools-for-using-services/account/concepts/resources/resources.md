# Ресурстар {params[number=1;position=prefix;anchor=tools-account-concepts-resources]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Ресурс — VK Cloud сервистерінде жасалатын және пайдаланылатын объект. Мысалы, Cloud Servers сервисі үшін бұл виртуалды машиналар мен дискілер, VK Object Storage сервисі үшін — бакеттер, ал Managed Containers сервисі үшін — Kubernetes кластерлері.

Әр ресурс сервистердің біріне жатады және ол жасалған [жобаға](../projects#tools-account-concepts-projects) тиесілі. Ресурстар саны [квоталар мен шектермен](../quotasandlimits#tools-account-concepts-quotasandlimits) шектеледі. Квоталар әр жобада бөлек әрекет етеді және мирас ретінде берілмейді.

## Сервистер бойынша ресурстар тізімі {params[number=1.1;position=prefix;anchor=tools-account-concepts-resources-list]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Сервис</th>
<th class="tableblock halign-left valign-top"> Ресурстар</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud Servers](../../../../computing/iaas/concepts/about#iaas-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Виртуалды машиналар (vCPU High Frequency және Standard), жедел жады (RAM), дискілер (High-IOPS SSD, SSD, Low Latency NVMe, HDD), дискілердің снимоктары (снапшоттар), ОС образдары, файлдық сақтау орындары (NFS), серверлер топтары</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud GPU](../../../../computing/gpu/concepts/about#gpu-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Графикалық адаптері бар виртуалды машиналар (vGPU, GPU инстанстары), GPU инстанстарының дискілері, GPU дискілерінің снимоктары</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Bare Metal](../../../../computing/bare-metal/concepts/about#bare-metal-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Арнайы физикалық серверлер, қосылу порттары, жергілікті жинақтауыштар</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud Networks](../../../../networks/vnet/concepts/about#vnet-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Желілер, ішкі желілер, порттар (виртуалды желілік интерфейстер), виртуалды маршрутизаторлар, Floating IP-адрестер, NAT-шлюздер, қауіпсіздік топтары (Security Groups), статикалық маршруттар, брандмауэрлер</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [DNS](../../../../networks/dns/concepts/about#dns-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жария DNS-зоналар, жеке DNS-зоналар, ресурстық DNS-жазбалар</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud Direct Connect](../../../../networks/directconnect#directconnect)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Бөлінген байланыс арналары, желілік қосылу порттары</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [VPN](../../../../networks/vnet/concepts/vpn#vnet-vpn)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> VPN-шлюздер (IPsec VPN)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Load Balancing](../../../../networks/balancing/concepts/about#balancing-load-balancer)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жүктеме теңгергіштерінің инстанстары, пулдар, listener-лер, health check-тер, TLS-сертификаттары</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [VK Object Storage](../../../../storage/s3/concepts/about#s3-concepts-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Бакеттер, сақталатын деректер көлемі сақтау класына байланысты, шығатын интернет-трафик</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Managed Containers](../../../../kubernetes/mk8s/concepts/about#mk8s-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Kubernetes кластерлері, master-түйіндер (vCPU, RAM, master-дискілер), worker-түйіндер топтары, тұрақты томдар (PV, PVC, SSD және NVMe), сервистік теңгергіштер</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud Databases](../../../../dbs/dbaas/concepts/about#dbaas-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> БД инстанстары мен кластерлері (PostgreSQL, MySQL, Redis, MongoDB, OpenSearch), есептеу түйіндері (vCPU, RAM), БД тұрақты дискілері, кластердің сервистік теңгергіштері</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Arenadata DB as a Service](../../../../dbs/adb/concepts/about#adb-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Координаторлар мен сегменттер есептеу түйіндері (vCPU, RAM), сегмент дискілік сақтаулар, резервтік көшірмелер</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud ML Platform](../../../../ml/mlplatform/concepts/about#mlplatform-about-mlpatform)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> JupyterHub инстанстары, модельдерді оқыту және инференс орталары, GPU және CPU бар есептеу ресурстары, аудиоағынды транскрипциялау және синтездеу кезінде жасалатын объектілер</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud Backup](../../../../storage/backups/concepts/about#backup-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Резервтік көшірме жоспарлары, бэкап агенттері лицензиялары, қалпына келтіру нүктелерінің сақталатын көлемі (резервтік көшірме репозиторийі)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [WAF және AntiDDoS](../../../../security/firewall-and-protection-ddos#security-firewall-and-protection-ddos)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Қорғалатын домендер, L7 трафикті сүзгілеу профильдері (WAF), DDoS-тан кіріс трафикті тазарту өткізу жолағы, сүзгілеу ережелері, қауіпсіздік сертификаттары</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [ВМ үшін лицензиялар](../../../../computing/vm-licenses#vm-licenses) (Marketplace және ОС)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Операциялық жүйелер лицензиялары (Windows Server per Core), СУБД лицензиялары (MS SQL per Core, SAL), серверлік БЖ лицензиялары (MS RDS, 1С:Предприятие, Astra Linux)</p></td>
</tr>
</tbody>
</table>

## Ресурстарды тұтыну {params[number=1.2;position=prefix;anchor=tools-account-concepts-resources-bil]}

Ресурстың идентификаторы (ID) бар. [Ресурстарды тұтыну туралы есепте](../../../../intro/billing/concepts/balance#billing-details) ресурстың қай шығынға жататынын көруге болады.

Ақылы ресурстар үшін шығындар жоба [балансынан](../../../../intro/billing/concepts/balance#billing-balance) алынады. Ақылы ресурстардың жалпы тізімі [баға тізімінде](https://cloud.vk.ru/pricelist/) көрсетілген.

## Ресурстарға қол жеткізу {params[number=1.3;position=prefix;anchor=tools-account-concepts-resources-access]}

Жоба ресурстарына қол жеткізу [рөлдер мен рұқсаттармен](../../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions) анықталады. Жоба иесі пайдаланушыларға рөлдер тағайындайды. Рөл — ресурстармен операцияларды орындау рұқсаттарының жиынтығы.

Бағдарламалар да [сервистік тіркелгілер](../../../../access/iam/concepts/service-accounts#iam-concepts-service-accounts) атынан ресурстарды басқара алады. Компания қызметкерлері корпоративтік тіркелгілер атынан [жеке куәліктер федерациясы](../../../../access/iam/concepts/idp-federation#iam-idp-federation) арқылы ресурстарға қол жеткізеді.
