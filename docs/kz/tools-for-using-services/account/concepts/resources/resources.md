# {heading(Ресурстар)[id=tools-account-concepts-resources]}

{include(/kz/_includes/_translated_by_ai_kz.md)}

Ресурс — {var(cloud)} сервистерінде жасалатын және пайдаланылатын объект. Мысалы, Cloud Servers сервисі үшін бұл виртуалды машиналар мен дискілер, {var(s3)} сервисі үшін — бакеттер, ал Managed Containers сервисі үшін — Kubernetes кластерлері.

Әр ресурс сервистердің біріне жатады және ол жасалған {linkto(../projects#tools-account-concepts-projects)[text=жобаға]} тиесілі. Ресурстар саны {linkto(../quotasandlimits#tools-account-concepts-quotasandlimits)[text=квоталар мен шектермен]} шектеледі. Квоталар әр жобада бөлек әрекет етеді және мирас ретінде берілмейді.

## {heading(Сервистер бойынша ресурстар тізімі)[id=tools-account-concepts-resources-list]}

[cols="1,3", options="header"]
|===
| Сервис
| Ресурстар

| {linkto(../../../../computing/iaas/concepts/about#iaas-about)[text=Cloud Servers]}
| Виртуалды машиналар (vCPU High Frequency және Standard), жедел жады (RAM), дискілер (High-IOPS SSD, SSD, Low Latency NVMe, HDD), дискілердің снимоктары (снапшоттар), ОС образдары, файлдық сақтау орындары (NFS), серверлер топтары

| {linkto(../../../../computing/gpu/concepts/about#gpu-about)[text=Cloud GPU]}
| Графикалық адаптері бар виртуалды машиналар (vGPU, GPU инстанстары), GPU инстанстарының дискілері, GPU дискілерінің снимоктары

| {linkto(../../../../computing/bare-metal/concepts/about#bare-metal-about)[text=Bare Metal]}
| Арнайы физикалық серверлер, қосылу порттары, жергілікті жинақтауыштар

| {linkto(../../../../networks/vnet/concepts/about#vnet-about)[text=Cloud Networks]}
| Желілер, ішкі желілер, порттар (виртуалды желілік интерфейстер), виртуалды маршрутизаторлар, Floating IP-адрестер, NAT-шлюздер, қауіпсіздік топтары (Security Groups), статикалық маршруттар, брандмауэрлер

| {linkto(../../../../networks/dns/concepts/about#dns-about)[text=DNS]}
| Жария DNS-зоналар, жеке DNS-зоналар, ресурстық DNS-жазбалар

| {linkto(../../../../networks/directconnect#directconnect)[text=Cloud Direct Connect]}
| Бөлінген байланыс арналары, желілік қосылу порттары

| {linkto(../../../../networks/vnet/concepts/vpn#vnet-vpn)[text=VPN]}
| VPN-шлюздер (IPsec VPN)

| {linkto(../../../../networks/balancing/concepts/about#balancing-load-balancer)[text=Load Balancing]}
| Жүктеме теңгергіштерінің инстанстары, пулдар, listener-лер, health check-тер, TLS-сертификаттары

| {linkto(../../../../storage/s3/concepts/about#s3-concepts-about)[text={var(s3)}]}
| Бакеттер, сақталатын деректер көлемі сақтау класына байланысты, шығатын интернет-трафик

| {linkto(../../../../kubernetes/mk8s/concepts/about#mk8s-about)[text=Managed Containers]}
| Kubernetes кластерлері, master-түйіндер (vCPU, RAM, master-дискілер), worker-түйіндер топтары, тұрақты томдар (PV, PVC, SSD және NVMe), сервистік теңгергіштер

| {linkto(../../../../dbs/dbaas/concepts/about#dbaas-about)[text=Cloud Databases]}
| БД инстанстары мен кластерлері (PostgreSQL, MySQL, Redis, MongoDB, OpenSearch), есептеу түйіндері (vCPU, RAM), БД тұрақты дискілері, кластердің сервистік теңгергіштері

| {linkto(../../../../dbs/adb/concepts/about#adb-about)[text=Arenadata DB as a Service]}
| Координаторлар мен сегменттер есептеу түйіндері (vCPU, RAM), сегмент дискілік сақтаулар, резервтік көшірмелер

| {linkto(../../../../ml/mlplatform/concepts/about#mlplatform-about-mlpatform)[text=Cloud ML Platform]}
| JupyterHub инстанстары, модельдерді оқыту және инференс орталары, GPU және CPU бар есептеу ресурстары, аудиоағынды транскрипциялау және синтездеу кезінде жасалатын объектілер

| {linkto(../../../../storage/backups/concepts/about#backup-about)[text=Cloud Backup]}
| Резервтік көшірме жоспарлары, бэкап агенттері лицензиялары, қалпына келтіру нүктелерінің сақталатын көлемі (резервтік көшірме репозиторийі)

| {linkto(../../../../security/firewall-and-protection-ddos#security-firewall-and-protection-ddos)[text=WAF және AntiDDoS]}
| Қорғалатын домендер, L7 трафикті сүзгілеу профильдері (WAF), DDoS-тан кіріс трафикті тазарту өткізу жолағы, сүзгілеу ережелері, қауіпсіздік сертификаттары

| {linkto(../../../../computing/vm-licenses#vm-licenses)[text=ВМ үшін лицензиялар]} (Marketplace және ОС)
| Операциялық жүйелер лицензиялары (Windows Server per Core), СУБД лицензиялары (MS SQL per Core, SAL), серверлік БЖ лицензиялары (MS RDS, 1С:Предприятие, Astra Linux)
|===

## {heading(Ресурстарды тұтыну)[id=tools-account-concepts-resources-bil]}

Ресурстың идентификаторы (ID) бар. {linkto(../../../../intro/billing/concepts/balance#billing-details)[text=Ресурстарды тұтыну туралы есепте]} ресурстың қай шығынға жататынын көруге болады.

Ақылы ресурстар үшін шығындар жоба {linkto(../../../../intro/billing/concepts/balance#billing-balance)[text=балансынан]} алынады. Ақылы ресурстардың жалпы тізімі [баға тізімінде](https://cloud.vk.ru/pricelist/) көрсетілген.

## {heading(Ресурстарға қол жеткізу)[id=tools-account-concepts-resources-access]}

Жоба ресурстарына қол жеткізу {linkto(../../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions)[text=рөлдер мен рұқсаттармен]} анықталады. Жоба иесі пайдаланушыларға рөлдер тағайындайды. Рөл — ресурстармен операцияларды орындау рұқсаттарының жиынтығы.

Бағдарламалар да {linkto(../../../../access/iam/concepts/service-accounts#iam-concepts-service-accounts)[text=сервистік тіркелгілер]} атынан ресурстарды басқара алады. Компания қызметкерлері корпоративтік тіркелгілер атынан {linkto(../../../../access/iam/concepts/idp-federation#iam-idp-federation)[text=жеке куәліктер федерациясы]} арқылы ресурстарға қол жеткізеді.
