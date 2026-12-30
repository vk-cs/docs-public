# Платформаның архитектурасы {params[number=1;position=prefix;anchor=architecture]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Cloud — бұл «pay as you go» қағидаты бойынша есептеу ресурстарына (виртуалды машиналарға, дерекқорларға, сақтау жүйелеріне және басқа сервистерге) желілік қолжетімділікті ұсынатын бұлттық платформа: ақы тек тұтынылған ресурстар үшін алынады.

Сіз VK [деректер орталықтарында](#architecture-az) орналастырылған виртуалды ресурстарды жалға аласыз. Бұл өзіңіздің физикалық серверлеріңізді сатып алуға және оларға қызмет көрсетуге шығынданбауға мүмкіндік береді, сондай-ақ VK Cloud техникалық қолдауына қол жеткізуді қамтамасыз етеді.

## Орналастыру модельдері

VK Cloud келесі орналастыру модельдерін ұсынады:

- **Қоғамдық бұлт (Public Cloud)** — ортақ ресурстары бар (серверлер, сақтау жүйелері, желілер) көппайдаланушылық платформа түріндегі бұлтты орналастыру моделі. Пайдаланушылардың деректері виртуализация механизмі арқылы бір-бірінен оқшауланады, бірақ физикалық тұрғыдан бір серверлерде орналасуы мүмкін. VK Cloud инфрақұрылымды, соның ішінде деректер орталықтарына қызмет көрсетуді, жабдық сатып алуды, істен шығуға төзімділікті қамтамасыз етуді және желіні басқаруды жүзеге асырады. 

   Артықшылықтары: ауқымдалғыштық, нақты пайдалану бойынша төлем, жаңа технологияларға қол жеткізу.

- **Жеке бұлт (Private Cloud)** — ресурстар әр клиентке (әдетте, ұйымдарға) бөлек бөлінетін орналастыру моделі. Бір ұйымның қызметкерлері оның инфрақұрылымын бірлесіп пайдалана алады, бірақ әртүрлі ұйымдардың физикалық және виртуалды ресурстарды ортақ пайдалануы болмайды. Жеке бұлтта негізгі инфрақұрылымды дәл клиенттің өзі (ұйым) басқарады және оған қызмет көрсетеді.

   Артықшылықтары: толық оқшаулау және деректерді бақылау, жоғары қауіпсіздік. VK ұсынатын Private Cloud туралы толығырақ [Жеке инсталляциялар](/kz/on-premises) порталынан қараңыз.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Сипаттама</th>
<th class="tableblock halign-left valign-top"> Public Cloud</th>
<th class="tableblock halign-left valign-top"> Private Cloud</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Орналастыру</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Автоматты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Нақты қажеттіліктеріңізге сай қолмен баптау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Инфрақұрылымға қызмет көрсету</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> VK Cloud</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Сіз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Ресурстар</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Ауқымдалатын</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Шектеулі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Құны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Нақты пайдалану бойынша</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Абоненттік төлем</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Инвестициялар</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Ең аз</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жоғары</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Деректерге қол жеткізу</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Сізде және VK Cloud-та</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Тек сізде</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Қауіпсіздік</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Қамтамасыз етіледі](https://cloud.vk.kz/certificates/) VK Cloud</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Сертификатталған VK Cloud өнімдерінің негізінде қажетті қауіпсіздік деңгейін өзіңіз баптайсыз</p></td>
</tr>
</tbody>
</table>

## Бұлттық қызметтерді ұсыну модельдері {params[number=1.1;position=prefix;anchor=architecture-delivery-models]}

VK Cloud-та виртуализация, мониторинг, контейнерлер және деректерді сақтау сервистері орналастырылуы мүмкін. архитектура сервистердің төрт тобына негізделген:

- **Infrastructure as a Service (IaaS)**. IaaS-сервистері [OpenStack](https://www.openstack.org/software) және меншікті әзірлеме компоненттері негізінде құрылған. Ресурстарды динамикалық бөлуді, ауқымдауды және істен шығуға төзімділікті басқарады. PaaS-сервистерімен бір бұлттық деректер орталығында орналастырылған. IaaS базалық компоненттерді ұсынады: виртуалды серверлер, желі, деректерді сақтау жүйелері, бөлінген жабдыққа қол жеткізу.

   <details>
   <summary>IaaS-сервистер тізімі</summary>


  - [Cloud Servers](/kz/computing/iaas) — жария IP-адрестерді пайдалану мүмкіндігі бар виртуалды машиналарды және шектеусіз трафикпен 1 Гбит/с байланыс арнасын ұсынады (NVIDIA GPU бар виртуалды машиналар да қолжетімді). Ресурстарды виртуализациялау мен интеграциялау үшін жауап береді, KVM гипервизорын пайдаланады.
  - [VK Object Storage](/kz/storage/s3) — S3-пен үйлесімді объектілік сақтау жүйесін ұсынады. Сақтау жүйесіне түсетін жұмыс жүктемесі барлық сақтау түйіндері арасында бөлінеді. Бапталатын архитектурасы бар сақтау жүйесін орналастыруға болады.
  - [Cloud Networks](/kz/networks/vnet) — SDN (Software Defined Network) технологиясының көмегімен таңдалған [жоба](/kz/tools-for-using-services/account/concepts/projects) аясында желілік өзара әрекеттесуді қамтамасыз етеді. OpenStack Neutron және меншікті әзірленген Sprut БҚ негізінде жұмыс істейді. Құрамына келесі компоненттер кіреді:

    - [DNS](/kz/networks/dns) — VK Cloud платформасының сервистері үшін атауларды шешуді қамтамасыз ететін жария және жеке DNS-ті қолдайды.
    - [CDN](/kz/networks/cdn) — контентті серверлеріңізден пайдаланушыларға ең аз кідіріспен жеткізуді ұйымдастырады.
    - [Load Balancer](/kz/networks/balancing/concepts/about) — қолданбалардың істен шығуға төзімділігін және икемді ауқымдалуын қамтамасыз ете отырып, инфрақұрылымға түсетін жүктемені бөледі.
    - [AntiDDoS](/kz/security/firewall-and-protection-ddos#firewall-and-protection-ddos-antiddos) — DDoS-шабуылдарды бұғаттау үшін жобада орналастырылған VK Cloud ресурстарына келетін трафикті сүзгіден өткізеді.
    - [WAF](/kz/security/firewall-and-protection-ddos#firewall-and-protection-ddos-waf) (Web Application Firewall) — желілік шабуылдарды анықтау және бұғаттау үшін кіріс және шығыс трафикті сүзгілеу ережелерін баптайды.

  
   </details>

- **Platform as a Service (PaaS)**. Ашық бастапқы коды бар шешімдерді (Kubernetes) және технологиялық серіктестердің шешімдерін қамтиды. VK Cloud сервистері мен жекелеген мәндері үшін кірістірілген мониторинг қолдау табады. PaaS моделі IaaS үстінен құрылады. Ол жабдық пен операциялық жүйелерді қамтитын базалық инфрақұрылымды басқаруды талап етпейді және барлық күш-жігерді қолданбаларды әзірлеуге және басқаруға жұмылдыруға мүмкіндік береді.

  <details>
  <summary>PaaS-сервистер тізімі</summary>


  - [Managed Containers](/kz/kubernetes/mk8s) — сервистер мен қолданбаларды іске қосуға болатын Kubernetes кластерлерін құруға және басқаруға мүмкіндік береді.
  - [Cloud Databases](/kz/dbs/dbaas) — ауқымдалатын СУБД ұсынады: MySQL, PostgreSQL, ClickHouse, MongoDB, Redis, Tarantool, OpenSearch, Greenplum негізіндегі Arenadata DB.
  - [Managed Spark](/kz/ml/spark-to-k8s) — деректерді үлестірілген пакеттік және ағындық өңдеуді, Machine Learning-пен және аналитикамен жұмысты қамтамасыз етеді.
  - [Cloud ML Platform](/kz/ml/mlplatform) — ML-әзірлеудің толық цикліне арналған сервистерді қолдайды.
  - [Cloud Alerting](/kz/monitoring-services/alerting) —  VK Cloud сервистерінің негізгі метрикалары өзгергені туралы хабарландыруларды баптайды.
  - [Cloud Logging](/kz/monitoring-services/logging) — VK Cloud-тағы сервистер журналдарын агрегаттайды және талдайды.
  - [Cloud Monitoring](/kz/monitoring-services/monitoring) — PaaS-сервистеріне тән метрикалардың мониторингін қамтамасыз етеді, мысалы, K8s-контейнерлерінің подтары бойынша аналитика, PostgreSQL СУБД транзакцияларының статистикасы.
  - [Cloud Desktop](/kz/computing/cloud-desktops/concepts/about) — әлемнің кез келген нүктесінен қолжетімді басқарылатын виртуалды жұмыс орындары.
  - [Managed Kafka](/kz/data-platform/kafka/concepts/about) — АТ-жүйелердің әртүрлі модульдері арасында нақты уақыт режимінде деректер алмасуды қамтамасыз етеді.
  - [Managed Flink](/kz/data-platform/flink/concepts/about) — көздерден мақсатты жүйелерге деректерді ағындық өңдеу және беру.
  - [Managed Trino](/kz/data-platform/trino/concepts/about) — қашықтағы көздерден үлкен деректерді өңдеуге арналған SQL-қозғалтқышы.
  - [Marketplace](/kz/applications-and-services/marketplace) — виртуалды машиналар негізінде веб-әзірлеу және әкімшілендіру орталарын жылдам орналастыруға мүмкіндік береді. OpenVPN, VK Testers, Redash, Grafana, Milvus, Nexus, Joomla, WordPress және басқа да қолданбаларды қамтиды.

  
  </details>

- **Software as a Service (SaaS)**. Интернет арқылы жазылым бойынша қолжетімді дайын БҚ. Инфрақұрылымды немесе платформаны басқаруды талап етпейді. VK Cloud-тағы SaaS-сервисінің мысалы — [1С:Готовое рабочее место](/kz/applications-and-services/1cgrm). Сервис [1С сервистерін](/kz/applications-and-services/1cgrm/about#1cgrm-description) орналастыру үшін ресурстар мен БҚ ұсынады.

- **Common&Security-сервистері** пайдаланушылардың қауіпсіз жұмысын қамтамасыз етеді және VK Cloud ресурстарын пайдалану кезінде рөлдік модельді қолдайды.

  <details>
  <summary>Common&Security-сервистер тізімі</summary>


  - [Billing](/kz/intro/billing) — ресурстарды пайдалану есебін және шығындарды бақылауды жүргізеді, қаржылық есептерді қалыптастырады, сервистердің ақысын төлеу кезінде төлем жүйелерімен өзара әрекеттесуді қамтамасыз етеді.
  - [Cloud Audit](/kz/monitoring-services/event-log) — VK Cloud-тағы пайдаланушылар әрекеттерінің аудит журналын қалыптастырады.
  - IAM — Keystone-мен бірге пайдаланушылар мен сервистердің аутентификациясы мен авторизациясын басқарады.
  - Monitoring — бұлттық сервистер мен пайдаланушы қолданбаларының мониторингін қамтамасыз етеді.
  - Keystone — API арқылы клиенттің аутентификациясын, қызметтерді анықтауды және үлестірілген мультитенантты авторизацияны қамтамасыз етеді.

  
  </details>

VK Cloud компоненттері мен сервистерінің жалпы схемасы төменде көрсетілген.

<img src="assets/vkcloud_architecture.png" alt="VK Cloud архитектурасы" class="pp-img--align-left pp-img-noBorder" />

## VK Cloud сервистерін басқару тәсілдері

Бұлттық сервистер API көмегімен басқарылады. Пайдаланушылар API-мен бір немесе бірнеше [құрал](/kz/tools-for-using-services) арқылы өзара әрекеттеседі:

  - VK Cloud жеке кабинеті;
  - OpenStack CLI;
  - бөлек провайдері бар Terraform.

VK Cloud өз сервистері үшін [техникалық қолдау](/kz/start/support/support-info) ұсынады. Серіктестік шешімдерге (мысалы, AntiDDoS, WAF) қолдау серіктеспен бірлесіп көрсетіледі.

## Ақауға төзімділік {params[number=1.2;position=prefix;anchor=architecture-fault-tolerance]}

Физикалық ақауға төзімділік VK Cloud Ресейдегі Tier III сенімділік деңгейіндегі үш дата-орталықта орналастыру арқылы жүзеге асырылады. Қолжетімділік шарттары [Қызмет көрсету деңгейі туралы келісімде](../../legal/offer/service-level-agreement#start-legal-service-level-agreement) сипатталған.

Желілік ақауға төзімділік дата-орталықтарды 200 ГБ/с өткізу қабілеттілігі бар бағыттар арқылы байланыстырумен қамтамасыз етіледі. Әр сервердің магистральдық провайдерлермен байланысы еу тәуелсіз арна арқылы, еу маршрутизатор арқылы жүзеге асады.

Логикалық ақауға төзімділік қолжетімділік аймақтарын (availability zone) көмегімен жүзеге асырылады, олар [аймақтарға](../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) біріктіріледі.

<info>



VK Cloud қолжетімділік аймақтарының, қызметтердің және инфрақұрылымның статусын [Қызметтердің жұмыс статусы](https://status.msk.cloud.vk.ru) бетінде тексеруге болады.

</info>

### Қолжетімділік аймақтары {params[number=1.2.1;position=prefix;anchor=architecture-az]}

Әр қолжетімділік аймағында бір немесе бірнеше деректерді өңдеу орталығы (ДӨО) орналасқан, онда бұлтты инфрақұрылым нысандары физикалық түрде орналастырылған. VK Cloud жүйесінде қолжетімділік аймағы Tier III деңгейіндегі жеке ДӨО-ға сәйкес келеді. VK Cloud қолжетімділік аймақтарын ұсынады:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Аймақ</th>
<th class="tableblock halign-left valign-top"> Қолжетімділік аймағы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" rowspan="4"><p class="tableblock">Мәскеу</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`MS1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ME1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PA2`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">Қазақстан</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`QAZ`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`KTP`</p></td>
</tr>
</tbody>
</table>

Әр дата-орталық тәуелсіз электрмен жабдықтау және салқындату жүйелерімен жабдықталған.

Бір аймақтың қолжетімділік аймақтары жоғары өткізу қабілеттілігі бар және аймақтар арасындағы деректерді жылдам беру үшін кешігу деңгейі төмен резервтелген арнайы оптикалық-талшықты желі арқылы байланыстырылған.

## Қауіпсіздік

VK Cloud қауіпсіздігі VK Cloud сервистеріне тұрақты мониторинг жүргізу және сыртқы аудиттер өткізу арқылы қамтамасыз етіледі. VK Cloud [HackerOne](https://www.hackerone.com) қауіпсіздік аудиті бағдарламасына қатысады. VK Cloud ақпараттық жүйесі дербес деректермен жұмыс істеу үшін Ресей ФСТЭК-інің 21-бұйрығы талаптарына сәйкес [аттестатталған](https://cloud.vk.kz/certificates).

VK Cloud-тың барлық өңірлеріндегі қолжетімділік аймақтарының инфрақұрылымы РФ-ның «Дербес деректер туралы» №152-ФЗ заңына сәйкес [қорғалған](/kz/intro/it-security/compliance-152fz).

Толық ақпарат [Платформа қауіпсіздігі](/kz/intro/it-security) бөлімінде келтірілген.

## VK Cloud-қа миграция

VK Cloud [үшінші тарап БҚ](/kz/intro/migration) немесе [платформа құралдары](/kz/intro/migration/migrate-hstx-mr) арқылы миграцияны қолдайды. Виртуалды ресурстарды көшіру OSS-шешімдері (Open Source Solutions) негізінде сервистерді іске асырудың арқасында арзанырақ болады.