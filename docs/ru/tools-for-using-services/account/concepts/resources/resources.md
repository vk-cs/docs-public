# Ресурсы {params[number=1;position=prefix;anchor=tools-account-concepts-resources]}

Ресурс — это объект, который создается и используется в сервисах VK Cloud. Например, для сервиса Cloud Servers это ВМ и диски, для сервиса VK Object Storage — бакеты, а для сервиса Managed Containers — кластеры Kubernetes.

Каждый ресурс относится к одному из сервисов и принадлежит [проекту](../projects#tools-account-concepts-projects), в котором создан. Количество ресурсов ограничено [квотами и лимитами](../quotasandlimits#tools-account-concepts-quotasandlimits). Квоты действуют в каждом проекте отдельно и не наследуются.

## Список ресурсов по сервисам {params[number=1.1;position=prefix;anchor=tools-account-concepts-resources-list]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Сервис</th>
<th class="tableblock halign-left valign-top"> Ресурсы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud Servers](../../../../computing/iaas/concepts/about#iaas-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Виртуальные машины (vCPU High Frequency и Standard), оперативная память (RAM), диски (High-IOPS SSD, SSD, Low Latency NVMe, HDD), снимки дисков (снапшоты), образы ОС, файловые хранилища (NFS), группы размещения</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud GPU](../../../../computing/gpu/concepts/about#gpu-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Виртуальные машины с графическими адаптерами (vGPU, GPU-инстансы), диски инстансов GPU, снимки дисков GPU</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Bare Metal](../../../../computing/bare-metal/concepts/about#bare-metal-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Выделенные физические серверы, порты подключения, локальные накопители</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud Networks](../../../../networks/vnet/concepts/about#vnet-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Сети, подсети, порты (виртуальные сетевые интерфейсы), виртуальные маршрутизаторы, плавающие IP-адреса (Floating IP), NAT-шлюзы, группы безопасности (Security Groups), статические маршруты, межсетевые экраны</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [DNS](../../../../networks/dns/concepts/about#dns-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Публичные DNS-зоны, приватные DNS-зоны, ресурсные DNS-записи</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud Direct Connect](../../../../networks/directconnect#directconnect)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Выделенные сетевые каналы, сетевые порты подключения</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [VPN](../../../../networks/vnet/concepts/vpn#vnet-vpn)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> VPN-шлюзы (IPsec VPN)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Load Balancing](../../../../networks/balancing/concepts/about#balancing-load-balancer)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Инстансы балансировщиков нагрузки, пулы балансировки, прослушиватели, проверки доступности (health checks), TLS-сертификаты</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [VK Object Storage](../../../../storage/s3/concepts/about#s3-concepts-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Бакеты, хранимый объем данных в зависимости от класса хранения, исходящий интернет-трафик</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Managed Containers](../../../../kubernetes/mk8s/concepts/about#mk8s-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кластеры Kubernetes, мастер-узлы (vCPU, RAM, мастер-диски), группы рабочих узлов, постоянные тома хранилища (PV, PVC на SSD и NVMe), сервисные балансировщики</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud Databases](../../../../dbs/dbaas/concepts/about#dbaas-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Инстансы и кластеры СУБД (PostgreSQL, MySQL, Redis, MongoDB, OpenSearch), вычислительные узлы (vCPU, RAM), постоянные диски баз данных, сервисные балансировщики кластера</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Arenadata DB as a Service](../../../../dbs/adb/concepts/about#adb-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Вычислительные узлы координаторов и сегментов (vCPU, RAM), дисковые хранилища сегментов, резервные копии</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud ML Platform](../../../../ml/mlplatform/concepts/about#mlplatform-about-mlpatform)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Инстансы JupyterHub, среды обучения и инференса моделей, вычислительные ресурсы с GPU и CPU, объекты, создаваемые при транскрипции и синтезе аудиопотока</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud Backup](../../../../storage/backups/concepts/about#backup-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Планы резервного копирования, лицензии агентов бэкапа, хранимый объем точек восстановления (репозиторий резервных копий)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [WAF и AntiDDoS](../../../../security/firewall-and-protection-ddos#security-firewall-and-protection-ddos)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Защищаемые домены, профили фильтрации трафика L7 (WAF), полоса очистки входящего трафика от DDoS, правила фильтрации, сертификаты безопасности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Лицензии для ВМ](../../../../computing/vm-licenses#vm-licenses) (Marketplace и ОС)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Лицензии операционных систем (Windows Server per Core), лицензии СУБД (MS SQL per Core, SAL), лицензии серверного ПО (MS RDS, 1С:Предприятие, Astra Linux)</p></td>
</tr>
</tbody>
</table>

## Потребление ресурсов {params[number=1.2;position=prefix;anchor=tools-account-concepts-resources-bil]}

У ресурса есть идентификатор (ID). По нему в [гранулярном отчете о потреблении](../../../../intro/billing/concepts/balance#billing-details) видно, к какому ресурсу относятся расходы.

Расходы на платные ресурсы списываются с [баланса](../../../../intro/billing/concepts/balance#billing-balance) проекта. Общий список платных ресурсов приведен в [прайс-листе](https://cloud.vk.ru/pricelist/).


## Доступ к ресурсам {params[number=1.3;position=prefix;anchor=tools-account-concepts-resources-access]}

Доступ к ресурсам проекта определяется [ролями и разрешениями](../../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions). Владелец проекта назначает пользователям роли. Роль — это набор разрешений на выполнение операций с ресурсами.

Программы также могут управлять ресурсами от имени [сервисных учетных записей](../../../../access/iam/concepts/service-accounts#iam-concepts-service-accounts). Сотрудники компании получают доступ к ресурсам под корпоративными учетными записями с помощью [федерации удостоверений](../../../../access/iam/concepts/idp-federation#iam-idp-federation).
