# Архитектура VK Cloud {params[number=1;position=prefix;anchor=architecture]}

VK Cloud — облачная платформа, которая предоставляет сетевой доступ к вычислительным ресурсам (виртуальным машинам, базам данных, хранилищам и другим сервисам) по принципу «pay as you go»: плата взимается только за потребляемые ресурсы.

Вы арендуете виртуальные ресурсы, размещенные в [дата-центрах](#architecture-az) VK. Это позволяет не тратиться на покупку и обслуживание собственных физических серверов, а также дает вам доступ к технической поддержке VK Cloud.

## Модели развертывания {params[number=1.1;position=prefix;anchor=architecture-deployment-models]}

VK Cloud предлагает следующие модели развертывания:

- **Публичное облако (Public Cloud)** — модель развертывания облака в виде многопользовательской платформы с общими ресурсами (серверы, хранилища, сети). Данные пользователей изолированы друг от друга через механизм виртуализации, но физически могут находиться на одних и тех же серверах. VK Cloud управляет инфраструктурой, включая обслуживание дата-центров, закупку оборудования, обеспечение отказоустойчивости и сетевое управление.

   Преимущества: масштабируемость, оплата по факту использования, доступ к новым технологиям.

- **Частное облако (Private Cloud)** — модель развертывания, при которой ресурсы выделяются отдельно для каждого клиента (как правило, это организации). Сотрудники одной организации могут совместно использовать ее инфраструктуру, но совместное использование физических и виртуальных ресурсов разными организациями исключается. В частном облаке именно клиент (организация) контролирует и обслуживает базовую инфраструктуру.
Преимущества: полная изоляция и контроль данных, повышенная безопасность. Подробнее о Private Cloud от VK смотрите на портале [Частные инсталяции](/ru/on-premises).

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Характеристика</th>
<th class="tableblock halign-left valign-top"> Public Cloud</th>
<th class="tableblock halign-left valign-top"> Private Cloud</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Развертывание</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Автоматическое</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Ручная настройка под ваши конкретные нужды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Обслуживание инфраструктуры</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> VK Cloud</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Вы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Ресурсы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Масштабируемые</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Ограниченные</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Стоимость</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> По факту использования</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Абонентская плата</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Инвестиции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Минимальные</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Высокие</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Доступ к данным</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> У вас и у VK Cloud</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Только у вас</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Безопасность</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Обеспечивается](https://cloud.vk.ru/cloud-platform/certificates/)  VK Cloud</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Вы сами настраиваете необходимый уровень безопасности на базе сертифицированных продуктов VK Cloud</p></td>
</tr>
</tbody>
</table>

## Модели предоставления облачных услуг {params[number=1.2;position=prefix;anchor=architecture-delivery-models]}

В VK Cloud могут быть развернуты сервисы виртуализации, мониторинга, контейнеров, хранилищ данных. Архитектура базируется на четырех группах сервисов:

- **Infrastructure as a Service (IaaS)**. IaaS-сервисы построены на базе [OpenStack](https://www.openstack.org/software) и компонентов собственной разработки. Управляют динамическим выделением ресурсов, масштабированием, отказоустойчивостью. Размещены в одном облачном дата-центре с PaaS-сервисами. IaaS предоставляет базовые компоненты: виртуальные серверы, сеть, хранилища данных, доступ к выделенному оборудованию.

   <details>
   <summary>Список IaaS-сервисов</summary>


  - [Cloud Servers](../../../computing/iaas#iaas) — предоставляет виртуальные машины с возможностью использования публичных IP и каналом связи на 1 ГБит/с с безлимитным трафиком (также доступны виртуальные машины с NVIDIA GPU). Отвечает за виртуализацию и интеграцию ресурсов, использует гипервизор KVM.
  - [VK Object Storage](../../../storage/s3#s3-main) — предоставляет S3-совместимое объектное хранилище. Рабочая нагрузка на хранилище распределяется между всеми узлами хранения. Можно развернуть хранилище с настраиваемой архитектурой.
  - [Cloud Networks](../../../networks/vnet#vnet) — обеспечивает сетевое взаимодействие в рамках выбранного [проекта](../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects) с помощью технологии SDN (Software Defined Network). Функционирует на базе OpenStack Neutron и на базе ПО собственной разработки — Sprut. Включает в себя компоненты:

    - [DNS](../../../networks/dns#dns) — поддерживает публичный и приватный DNS, обеспечивающий разрешение имен для сервисов платформы VK Cloud.
    - [CDN](../../../networks/cdn#cdn) — организует передачу контента от ваших серверов к пользователям с минимальной задержкой.
    - [Load Balancer](../../../networks/balancing/concepts/about#balancing-load-balancer) — распределяет нагрузку на инфраструктуру, обеспечивая отказоустойчивость и гибкое масштабирование приложений.
    - [AntiDDoS](../../../security/firewall-and-protection-ddos#firewall-and-protection-ddos-antiddos) — фильтрует трафик, приходящий к развернутым в проекте ресурсам VK Cloud для блокирования DDoS-атак.
    - [WAF](../../../security/firewall-and-protection-ddos#firewall-and-protection-ddos-waf) (Web Application Firewall) — настраивает правила фильтрации входящего и исходящего трафика для обнаружения и блокирования сетевых атак.
    

  
   </details>

- **Platform as a Service (PaaS)**. Включают в себя решения с открытым исходным кодом (Kubernetes) и решения технологических партнеров. Поддерживается встроенный мониторинг сервисов и отдельных сущностей VK Cloud. Модель PaaS надстраивается над IaaS. Она не требует управления базовой инфраструктурой, включающей оборудование и операционные системы, и позволяет посвятить все усилия разработке и управлению приложениями.

  <details>
  <summary>Список PaaS-сервисов</summary>


  - [Managed Containers](../../../kubernetes#kubernetes) — позволяет создавать и управлять кластерами Kubernetes, в которых можно запускать сервисы и приложения.
  - [Cloud Databases](../../../dbs/dbaas#dbaas-dbaas) — предоставляет масштабируемые СУБД: MySQL, PostgreSQL, ClickHouse, MongoDB, Redis, Tarantool, OpenSearch, Arenadata DB на базе Greenplum.
  - [Managed Spark](../../../ml/spark-to-k8s#mlspark) — обладает распределенной пакетной и потоковой обработки данных, работы с Machine Learning и аналитикой.
  - [Cloud ML Platform](../../../ml/mlplatform#mlplatform) — поддерживает сервисы для полного цикла ML-разработки.
  - [Cloud Alerting](../../../monitoring-services/alerting#alerting) —  настраивает уведомления об изменении ключевых метрик сервисов VK Cloud.
  - [Cloud Logging](../../../monitoring-services/logging#logging) — агрегирует и анализирует логи сервисов в VK Cloud.
  - [Cloud Monitoring](../../../monitoring-services/monitoring#monitoring) — обеспечивает мониторинг метрик, специфичных для PaaS-сервисов, например, аналитика по подам K8s-контейнеров, статистика транзакций СУБД PostgreSQL.
  - [Cloud Desktop](../../../computing/cloud-desktops#cloud-desktops) — управляемые виртуальные рабочие места, доступные из любой точки мира.
  - [Managed Kafka](../../../data-platform/kafka#kafka) — обеспечивает обмен данными между разными модулями ИТ-систем в режиме реального времени.
  - [Managed Flink](../../../data-platform/flink#flink) — потоковая обработка и передача данных из источников в целевые системы.
  - [Managed Trino](../../../data-platform/trino#trino) — SQL-движок для обработки больших данных из удаленных источников.
  
  - [Marketplace](../../../applications-and-services/marketplace) — позволяет быстро разворачивать среды веб-разработки и администрирования на базе виртуальных машин. Включает такие приложения, как: OpenVPN, VK Testers, Redash, Grafana, Milvus, Nexus, Joomla, WordPress и другие.

  
  </details>

- **Software as a Service (SaaS)**. Готовое ПО, доступное по подписке через интернет. Не требует управления инфраструктурой или платформой. Примером SaaS-сервиса в VK Cloud является [1С:Готовое рабочее место](../../../applications-and-services/1cgrm#1cgrm). Сервис предоставляет ресурсы и ПО для развертывания [сервисов 1С](../../../applications-and-services/1cgrm/concepts/about#1cgrm-description).

- **Common&Security-сервисы** обеспечивают безопасную работу пользователей и поддерживают ролевую модель при использовании ресурсов VK Cloud.

  <details>
  <summary>Список Common&Security-сервисов</summary>


  - [Billing](../../../intro/billing#billing) — ведет учет использования ресурсов и контроль расходов, формирует финансовые отчеты, обеспечивает взаимодействие с платежными системами при оплате сервисов.
  - [Cloud Audit](../../../monitoring-services/event-log#event-log) — формирует журнал аудита действий пользователей в VK Cloud.
  - IAM — управляет аутентификацией и авторизацией пользователей и сервисов в совокупности с Keystone.
  - Monitoring — обеспечивает мониторинг облачных сервисов и пользовательских приложений.
  - Keystone — обеспечивает аутентификацию клиента по API, обнаружение служб и распределенную мультитенантную авторизацию.

  
  </details>

Общая схема компонентов и сервисов VK Cloud показана ниже.

<img src="assets/vkcloud_architecture.png" alt="Архитектура VK Cloud" class="pp-img--align-left pp-img-noBorder" />

## Стадии готовности сервиса {params[number=1.3;position=prefix;anchor=architecture-stages]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Версия</th>
<th class="tableblock halign-left valign-top"> Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Beta</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Предварительные версии услуг на стадии тестирования. Подходят для разработчиков, готовых использовать максимальный набор новых функций, стабильность работы которых на данном этапе не гарантируется: возможны сбои или некорректное функционирование.

Beta-версии сервисов не тарифицируются, их использование бесплатно. Если beta-версия сервиса в процессе работы использует какую-либо тарифицируемую услугу VK Cloud, то это оплачивается согласно [прайс-листу](https://cloud.vk.ru/pricelist).

Техническая поддержка для beta-версий ограничена: предоставление ответа и исправление даже критичных ошибок не гарантируется, не действует [Соглашения об уровне технической поддержки Услуг](../../legal/offer/service-level-agreement/sla-support#sla-support), а время ожидания ответа не регламентировано.

Документация по beta-версиям может быть неполной или отсутствовать</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> General Availability</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Стабильные версии услуг, доступные всем пользователям для приобретения и использования. Могут полноценно применяться для решения задач бизнеса клиентов.

Для этих услуг действуют условия тарификации, и техническая поддержка предоставляется в полном объеме с учетом [Соглашения об уровне технической поддержки Услуг](../../legal/offer/service-level-agreement/sla-support#sla-support), либо согласно [отдельному договору](../../legal/support-agreement#support-agreement) на использование услуг Платформы VK Cloud</p></td>
</tr>
</tbody>
</table>

## Способы управления сервисами VK Cloud {params[number=1.4;position=prefix;anchor=architecture-control-methods]}

Управление облачными сервисами выполняется с помощью API. Пользователи взаимодействуют с API через один или несколько [инструментов](../../../tools-for-using-services#tools-for-using-services):

  - личный кабинет VK Cloud;
  - OpenStack CLI;
  - Terraform с отдельным провайдером.

VK Cloud предоставляет [техническую поддержку](../../support#start-support) для своих сервисов. Партнерские решения (например, AntiDDoS, WAF) поддерживаются совместно с партнером.


## Отказоустойчивость {params[number=1.5;position=prefix;anchor=architecture-fault-tolerance]}

Физическая отказоустойчивость реализована размещением VK Cloud в трех дата-центрах уровня надежности Tier III в РФ. Условия доступности описаны в [Соглашении об уровне обслуживания](../../legal/offer/service-level-agreement#start-legal-service-level-agreement).

Сетевая отказоустойчивость обеспечивается связью дата-центров трассами с пропускной способностью 200 ГБ/с. Связь каждого сервера с магистральными провайдерами идет по двум независимым каналам, через два маршрутизатора.

Логическая отказоустойчивость реализована с помощью зон доступности (availability zone), которые объединяются в [регионы](../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions).

<info>



Статус зон доступности, сервисов и инфраструктуры VK Cloud можно проверить на странице [Статус работы сервисов](https://status.msk.cloud.vk.ru).

</info>

### Зоны доступности {params[number=1.5.1;position=prefix;anchor=architecture-az]}

В каждой зоне доступности находится один или несколько центров обработки данных (ЦОДов), где физически размещены объекты облачной инфраструктуры. В VK Cloud зона доступности соответствует отдельному ЦОД уровня Tier III. VK Cloud предоставляет зоны доступности:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Регион</th>
<th class="tableblock halign-left valign-top"> Зона доступности</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" rowspan="4"><p class="tableblock">Москва</p></td>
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
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">Казахстан</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`QAZ`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`KTP`</p></td>
</tr>
</tbody>
</table>

Каждый дата-центр оснащен независимыми системами электропитания и охлаждения.

Зоны доступности одного региона соединены с помощью резервированной выделенной оптоволоконной сети высокой пропускной способности и с низким уровнем задержек для высокой скорости передачи данных между зонами.

## Безопасность {params[number=1.6;position=prefix;anchor=architecture-security]}

Безопасность VK Cloud обеспечивается постоянным мониторингом сервисов VK Cloud, проведением внешних аудитов. Информационная система VK Cloud [аттестована](https://cloud.vk.ru/cloud-platform/certificates)  по требованиям 21 Приказа ФСТЭК России для работы с персональными данными.

Инфраструктура зон доступности всех регионов VK Cloud [защищена](../../../intro/it-security/compliance-152fz#it-security-compliance-152fz) в соответствии с ФЗ РФ «О персональных данных» №152-ФЗ.

Подробная информация приведена в разделе [Безопасность платформы](../../../intro/it-security#it-security).

## Миграция в VK Cloud {params[number=1.7;position=prefix;anchor=architecture-migration]}

VK Cloud поддерживает миграцию с использованием [стороннего ПО](../../../intro/migration#migration) или [средствами платформы](../../../intro/migration/migrate-hstx-mr#migration-migrate-hstx-mr). Перенос виртуальных ресурсов обходится дешевле за счет реализации сервисов на базе OSS-решений (Open Source Solutions).
