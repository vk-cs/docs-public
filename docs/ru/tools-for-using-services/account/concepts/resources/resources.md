# {heading(Ресурсы)[id=tools-account-concepts-resources]}

Ресурс — это объект, который создается и используется в сервисах {var(cloud)}. Например, для сервиса Cloud Servers это ВМ и диски{ifdef(public)}, для сервиса {var(s3)} — бакеты{/ifdef}{ifndef(private-cert)}, а для сервиса Managed Containers — кластеры Kubernetes{/ifndef}.

Каждый ресурс относится к одному из сервисов и принадлежит {linkto(../projects#tools-account-concepts-projects)[text=проекту]}, в котором создан. Количество ресурсов ограничено {linkto(../quotasandlimits#tools-account-concepts-quotasandlimits)[text=квотами и лимитами]}. Квоты действуют в каждом проекте отдельно и не наследуются.

## {heading(Список ресурсов по сервисам)[id=tools-account-concepts-resources-list]}

[cols="1,3", options="header"]
|===
| Сервис
| Ресурсы

| {linkto(../../../../computing/iaas/concepts/about#iaas-about)[text=Cloud Servers]}
| Виртуальные машины (vCPU High Frequency и Standard), оперативная память (RAM), диски (High-IOPS SSD, SSD, Low Latency NVMe, HDD), снимки дисков (снапшоты), образы ОС, файловые хранилища (NFS), группы размещения

{ifndef(private-cert)}
| {linkto(../../../../computing/gpu/concepts/about#gpu-about)[text=Cloud GPU]}
| Виртуальные машины с графическими адаптерами (vGPU, GPU-инстансы), диски инстансов GPU, снимки дисков GPU
{/ifndef}

{ifdef(public)}
| {linkto(../../../../computing/bare-metal/concepts/about#bare-metal-about)[text=Bare Metal]}
| Выделенные физические серверы, порты подключения, локальные накопители
{/ifdef}

| {linkto(../../../../networks/vnet/concepts/about#vnet-about)[text=Cloud Networks]}
| Сети, подсети, порты (виртуальные сетевые интерфейсы), виртуальные маршрутизаторы, плавающие IP-адреса (Floating IP), NAT-шлюзы, группы безопасности (Security Groups), статические маршруты, межсетевые экраны

{ifdef(public)}
| {linkto(../../../../networks/dns/concepts/about#dns-about)[text=DNS]}
| Публичные DNS-зоны, приватные DNS-зоны, ресурсные DNS-записи

| {linkto(../../../../networks/directconnect#directconnect)[text=Cloud Direct Connect]}
| Выделенные сетевые каналы, сетевые порты подключения

| {linkto(../../../../networks/vnet/concepts/vpn#vnet-vpn)[text=VPN]}
| VPN-шлюзы (IPsec VPN)
{/ifdef}

| {linkto(../../../../networks/balancing/concepts/about#balancing-load-balancer)[text=Load Balancing]}
| Инстансы балансировщиков нагрузки, пулы балансировки, прослушиватели, проверки доступности (health checks), TLS-сертификаты

{ifdef(public)}
| {linkto(../../../../storage/s3/concepts/about#s3-concepts-about)[text={var(s3)}]}
| Бакеты, хранимый объем данных в зависимости от класса хранения, исходящий интернет-трафик

| {linkto(../../../../kubernetes/mk8s/concepts/about#mk8s-about)[text=Managed Containers]}
| Кластеры Kubernetes, мастер-узлы (vCPU, RAM, мастер-диски), группы рабочих узлов, постоянные тома хранилища (PV, PVC на SSD и NVMe), сервисные балансировщики
{/ifdef}

{ifdef(private,private-pg,private-pdf,private-pg-pdf)}
| {linkto(../../../../kubernetes/k8s#k8s-k8s)[text=Managed Containers]}
| Кластеры Kubernetes, мастер-узлы, группы worker-узлов, постоянные тома хранилища (PV, PVC), сервисные балансировщики
{/ifdef}

{ifndef(private-cert)}
| {linkto(../../../../dbs/dbaas/concepts/about#dbaas-about)[text=Cloud Databases]}
| Инстансы и кластеры СУБД (PostgreSQL, MySQL, Redis, MongoDB, OpenSearch), вычислительные узлы (vCPU, RAM), постоянные диски баз данных, сервисные балансировщики кластера
{/ifndef}

{ifdef(public)}
| {linkto(../../../../dbs/adb/concepts/about#adb-about)[text=Arenadata DB as a Service]}
| Вычислительные узлы координаторов и сегментов (vCPU, RAM), дисковые хранилища сегментов, резервные копии

| {linkto(../../../../ml/mlplatform/concepts/about#mlplatform-about-mlpatform)[text=Cloud ML Platform]}
| Инстансы JupyterHub, среды обучения и инференса моделей, вычислительные ресурсы с GPU и CPU, объекты, создаваемые при транскрипции и синтезе аудиопотока
{/ifdef}

| {linkto(../../../../storage/backups/concepts/about#backup-about)[text=Cloud Backup]}
| Планы резервного копирования, лицензии агентов бэкапа, хранимый объем точек восстановления (репозиторий резервных копий)

{ifdef(public)}
| {linkto(../../../../security/firewall-and-protection-ddos#security-firewall-and-protection-ddos)[text=WAF и AntiDDoS]}
| Защищаемые домены, профили фильтрации трафика L7 (WAF), полоса очистки входящего трафика от DDoS, правила фильтрации, сертификаты безопасности

| {linkto(../../../../computing/vm-licenses#vm-licenses)[text=Лицензии для ВМ]} (Marketplace и ОС)
| Лицензии операционных систем (Windows Server per Core), лицензии СУБД (MS SQL per Core, SAL), лицензии серверного ПО (MS RDS, 1С:Предприятие, Astra Linux)
{/ifdef}
|===

## {heading(Потребление ресурсов)[id=tools-account-concepts-resources-bil]}

{ifdef(public)}
У ресурса есть идентификатор (ID). По нему в {linkto(../../../../intro/billing/concepts/balance#billing-details)[text=гранулярном отчете о потреблении]} видно, к какому ресурсу относятся расходы.

Расходы на платные ресурсы списываются с {linkto(../../../../intro/billing/concepts/balance#billing-balance)[text=баланса]} проекта. Общий список платных ресурсов приведен в [прайс-листе](https://cloud.vk.ru/pricelist/).
{/ifdef}

{ifndef(public)}
Расходы на платные ресурсы списываются с {linkto(../balance#account-balance)[text=баланса]} проекта.
{/ifndef}

{ifdef(public)}
## {heading(Доступ к ресурсам)[id=tools-account-concepts-resources-access]}

Доступ к ресурсам проекта определяется {linkto(../../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions)[text=ролями и разрешениями]}. Владелец проекта назначает пользователям роли. Роль — это набор разрешений на выполнение операций с ресурсами.

Программы также могут управлять ресурсами от имени {linkto(../../../../access/iam/concepts/service-accounts#iam-concepts-service-accounts)[text=сервисных учетных записей]}. Сотрудники компании получают доступ к ресурсам под корпоративными учетными записями с помощью {linkto(../../../../access/iam/concepts/idp-federation#iam-idp-federation)[text=федерации удостоверений]}.
{/ifdef}
