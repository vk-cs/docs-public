# Аддоны {params[number=1;position=prefix;anchor=k8s-addons]}



Для кластеров Kubernetes, которые вы создаете в сервисе Managed Containers, доступны различные аддоны (дополнительные сервисы). Их можно выбрать в любой комбинации и установить либо при создании кластера с помощью Terraform, либо [позднее](../../../instructions/addons/manage-addons#mk8s-manage-addons-install) в уже существующий кластер. Процесс установки автоматизирован и требует минимального вмешательства.
























## Особенности установки аддонов {params[number=1.1;position=prefix;anchor=k8s-addons-install-features]}




<!--Особенности установки аддонов -->

- Аддоны устанавливаются на worker-узлы кластера и потребляют их вычислительные ресурсы.

  Ниже приведены системные требования аддонов, исходящие из стандартных значений [requests и limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#requests-and-limits) для ресурсов Kubernetes в коде настройки аддона. При использовании нестандартных значений системные требования аддонов изменятся.

  <info>

  
  Некоторые аддоны могут устанавливаться на все узлы кластера (включая master-узлы). Подробнее в разделе [Установка и настройка аддонов](../../../instructions/addons/advanced-installation#mk8s-advanced-installation).
  

  </info>

- Аддоны могут быть установлены на выделенную группу worker-узлов или на выбранные планировщиком Kubernetes worker-узлы. Использование первого подхода позволяет исключить влияние аддонов на работу production-сервисов, развернутых в кластере.

  Вычислительных ресурсов выделенной группы worker-узлов должно быть достаточно для всех аддонов, даже если каждый аддон потребляет максимум ресурсов, указанных в системных требованиях. Рекомендуется настроить автоматическое масштабирование для такой группы узлов.

- Установка аддонов возможна в трех вариантах:

    - **Стандартная установка** на выбранные планировщиком Kubernetes worker-узлы с изменением кода настройки аддона.
    - **Установка на выделенные worker-узлы** с изменением кода настройки аддона.
    - **Быстрая установка** на выбранные планировщиком Kubernetes worker-узлы без изменения кода настройки аддона (с настройками по умолчанию).

  Не все аддоны поддерживают все три варианта установки.

  Процесс установки описан в разделе [Установка и настройка аддонов](../../../instructions/addons/advanced-installation#mk8s-advanced-installation).























## Доступные аддоны {params[number=1.2;position=prefix;anchor=k8s-addons-available]}





<!--Доступные аддоны -->

Доступность конкретных аддонов зависит от [региона](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions), в котором планируется разместить кластер.






















### Capsule {params[number=1.2.1;position=prefix;anchor=k8s-addons-capsule]}







<!--Capsule -->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



Кластеры Kubernetes позволяют организовать логическое разделение ресурсов на уровне отдельных пространств имен (namespaces). Однако этого может быть недостаточно, чтобы организовать разделение и изоляцию ресурсов в сложных сценариях. Например, нужно предоставить разным командам разработчиков разные наборы ресурсов. Для этого можно создать отдельные кластеры для каждой команды, но если таких кластеров много, ими сложно управлять.

[Capsule](https://capsule.clastix.io/docs) позволяет изолировать наборы ресурсов в рамках одного кластера с помощью тенантов (tenants). Тенант представляет собой пространства имен в сочетании с ограничениями на создание и потребление ресурсов Kubernetes, назначенные определенной группе пользователей. Движок политик Capsule (policy engine) не только следит за соблюдением политик по использованию ресурсов в рамках тенанта, но и обеспечивает изоляцию одного тенанта от другого. Так можно организовать работу нескольких команд в одном мультитенантном кластере (multi-tenant cluster) без необходимости администрировать дополнительные кластеры.

</tabpanel>
<tabpanel>



- **CPU**: 200m;
- **RAM**: 128Mi.

</tabpanel>
</tabs>




















### cert-manager {params[number=1.2.2;position=prefix;anchor=k8s-addons-cert-manager]}








<!--cert-manager -->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



С помощью инструмента [cert-manager](https://cert-manager.io/) можно управлять сертификатами в кластерах Kubernetes:

- Выпускать сертификаты, в том числе самоподписанные (self-signed). Для этого `cert-manager` отправляет запросы к источникам, выступающим в роли центра сертификации (certificate authority, CA).

  Примеры источников:

    - провайдеры решений по кибербезопасности, такие как [Venafi](https://www.venafi.com/);
    - провайдеры сертификатов, такие как [Let’s Encrypt](https://letsencrypt.org/);
    - хранилища секретов, такие как [HashiCorp Vault](https://www.vaultproject.io/);
    - локальные контейнеры, содержащие внутри себя публичную часть сертификата и приватный ключ.

- Автоматически перевыпускать сертификаты с истекающим сроком действия.

Выпущенный с помощью `cert-manager` сертификат будет доступен другим ресурсам Kubernetes. Например, его можно использовать для Ingress.

</tabpanel>
<tabpanel>



Требования отдельных компонентов аддона:

- cert-manager:

    - **CPU**: 10m;
    - **RAM**: 32Mi.

- [cert-manager-cainjector](https://cert-manager.io/docs/concepts/ca-injector/):

    - **CPU**: 10m;
    - **RAM**: 32Mi.

- [cert-manager-webhook](https://cert-manager.io/docs/concepts/webhook/):
    - **CPU**: 10m;
    - **RAM**: 32Mi.

</tabpanel>
</tabs>



















### Docker Registry {params[number=1.2.3;position=prefix;anchor=k8s-addons-docker-registry]}











<!--Docker Registry -->

<warn>


При установке аддона для него будет создан [стандартный балансировщик нагрузки](../../../../../networks/balancing/concepts/about#balancing-load-balancer-types).

Использование балансировщика [тарифицируется](../../../../../networks/vnet/tariffication#vnet-tariffication).

</warn>

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



[Реестр Docker](https://docs.docker.com/registry/) предназначен для размещения и хранения образов Docker. Работает в отказоустойчивой конфигурации (high availability, HA). Образы из реестра можно использовать при развертывании сервисов в кластере.

Подробнее в разделе [Подключение к реестру Docker](../../../connect/docker-registry#mk8s-docker-registry).

</tabpanel>
<tabpanel>



- **CPU**: 100m.
- **RAM**: 128Mi — 512 Mi.
- **Объем объектного хранилища S3**: зависит от размера и количества образов, которые планируется размещать в реестре.
- **Стандартный балансировщик нагрузки**: одна штука.
- **Floating IP-адрес**: одна штука.

</tabpanel>
</tabs>
















### Fluent Bit {params[number=1.2.4;position=prefix;anchor=k8s-addons-fluent-bit]}














<!--Fluent Bit -->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



[Fluent Bit](https://docs.fluentbit.io/manual) позволяет настраивать сбор логов в кластерах Managed Containers, чтобы затем анализировать их в сервисе [Cloud Logging](../../../../../monitoring-services/logging#logging), например, с помощью плагинов Elasticsearch или Loki. Основное преимущество аддона — возможность более гибкой настройки под нужды пользователя.

Источниками логов выступают [службы kubelet](https://kubernetes.io/docs/concepts/overview/components/#kubelet) и [поды](../../../reference/pods#mk8s-pods) (pods), расположенные на узлах кластера.

</tabpanel>
<tabpanel>



У аддона нет собственных системных требований. Поды аддона используют [настройки лимитов](../settings#mk8s-settings-requests-and-limits) по умолчанию.

</tabpanel>
</tabs>













### Fluent Bit для Cloud Logging (logaas-integration) {params[number=1.2.5;position=prefix;anchor=k8s-addons-fluent-bit-logaas-magnum]}















<!--Fluent Bit для Cloud Logging (logaas-integration) для первого поколения-->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



Fluent Bit в комбинации со [специальными фильтрами](https://docs.fluentbit.io/manual/pipeline/filters/lua), написанными на языке Lua, позволяет организовать доставку логов из кластера Kubernetes в сервисе Managed Containers в сервис [Cloud Logging](../../../../../monitoring-services/logging#logging) для их дальнейшего анализа.

Источниками логов выступают [службы kubelet](https://kubernetes.io/docs/concepts/overview/components/#kubelet) и [поды](../../../reference/pods#k8s-pods) (pods), расположенные на узлах кластера. Подробнее о том, как работает аддон, в разделе про его [установку](../../../instructions/addons/advanced-installation/install-advanced-logaas-integration-magnum#k8s-install-advanced-logaas-integration).

</tabpanel>
<tabpanel>



У аддона нет собственных системных требований. Поды аддона используют [настройки лимитов](../settings#k8s-settings-requests-and-limits) по умолчанию.

</tabpanel>
</tabs>












### GPU Operator {params[number=1.2.6;position=prefix;anchor=k8s-addons-gpu-operator]}

















<!--GPU Operator -->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



GPU Operator позволяет управлять [GPU на узлах кластера](../../flavors#mk8s-flavors-gpu) для выполнения машинного обучения или обработки больших данных.

Доступны следующие варианты использования GPU в кластере:

- Один под использует один или несколько GPU.
- Аддон распределяет один GPU между несколькими подами по стратегии [MIG](../../flavors#mk8s-flavors-gpu-sharing).
- Аддон распределяет один GPU между несколькими подами по стратегии [MPS](../../flavors#mk8s-flavors-gpu-sharing).

Состав аддона:

- [NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/overview.html) для управления GPU.
- Служебные валидаторы для проверки CUDA (Compute Unified Device Architecture) после изменения конфигурации.
- Средства самостоятельной диагностики оператора.
- [NVIDIA device plugin](https://github.com/NVIDIA/k8s-device-plugin?tab=readme-ov-file#nvidia-device-plugin-for-kubernetes) для автоматизации привязки и выделения ресурсов GPU.
- [Node Feature Discovery](https://kubernetes-sigs.github.io/node-feature-discovery) для определения и регистрации функций, доступных на узлах кластера. Компонент содержит следующие службы:

    - NFD-Master отвечает за подключение к серверу API Kubernetes и обновление объектов узлов.
    - NFD-Worker подключается к службе NFD-Master для объявления аппаратных функций.
    - NFD Garbage-Collector гарантирует, что все объекты Node Feature Discovery имеют соответствующие узлы, и удаляет устаревшие объекты для несуществующих узлов.

</tabpanel>
<tabpanel>



Требования отдельных компонентов аддона:

- NVIDIA GPU Operator:
    - **CPU**: 200m — 500m;
    - **RAM**: 64Mi — 512Mi;
- NFD-Master:
    - **CPU**: 100m — 500m;
    - **RAM**: 128Mi — 4Gi;
- NFD Garbage-Collector:
    - **CPU**: 10m — 500m;
    - **RAM**: 128Mi — 1Gi;
- NFD-Worker (на каждом worker-узле с GPU):
    - **CPU**: 205m — 2000m;
    - **RAM**: 192Mi — 2Gi.

Если аддон устанавливается на несколько worker-узлов, то NFD-Worker будет установлен на каждый из этих узлов и потребует указанное количество RAM на каждый узел. Остальные компоненты устанавливаются только на один узел.

</tabpanel>
</tabs>










### Ingress Controller (NGINX) {params[number=1.2.7;position=prefix;anchor=k8s-addons-ingress-controller-nginx]}



















<!--Ingress Controller (NGINX) -->

<warn>


При установке аддона для него будет создан [стандартный балансировщик нагрузки](../../../../../networks/balancing/concepts/about#balancing-load-balancer-types).

Использование балансировщика [тарифицируется](../../../../../networks/vnet/tariffication#vnet-tariffication).

</warn>

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



[Ingress-контроллер](https://kubernetes.io/docs/concepts/services-networking/ingress/) на базе [NGINX](https://docs.nginx.com/nginx-ingress-controller/intro/overview/) работает в качестве обратного прокси (reverse proxy) и позволяет организовать единую точку входа для сервисов в кластере, которые работают по HTTP или HTTPS.

При наличии контроллера достаточно создать [ресурс Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/), чтобы такие сервисы стали доступны извне кластера Kubernetes.

Ingress-контроллер тесно интегрируется с платформой VK Cloud. Подробнее в разделе [Сеть в кластере](../../network#mk8s-network).

</tabpanel>
<tabpanel>



- **CPU**: 210m — 610m.
- **RAM**: 238Mi — 660Mi.
- **Стандартный балансировщик нагрузки**: одна штука.
- **Floating IP-адрес**: одна штука (при установке с [настройками по умолчанию](../../../instructions/addons/advanced-installation/install-advanced-ingress#mk8s-install-advanced-ingress)).

</tabpanel>
</tabs>








### Istio {params[number=1.2.8;position=prefix;anchor=k8s-addons-istio]}




















<!--Istio -->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



[Istio](https://istio.io/latest/) позволяет централизованно наблюдать за сетевым взаимодействием между сервисами и управлять им без изменения кода приложений. Istio реализует подход сервисной сетки ([service mesh](https://istio.io/latest/about/service-mesh/#what-is-a-service-mesh)): трафик между сервисами проходит через управляемый слой прокси. В аддоне поддерживается как классическая модель с [sidecar-прокси](https://istio.io/latest/docs/reference/config/networking/sidecar/) на уровне подов, так и режим [Ambient Mesh](https://istio.io/latest/docs/ambient/) без sidecar-контейнеров (прокси на уровне узлов). С помощью Istio можно:

- задавать политики безопасности и управления трафиком между сервисами;
- использовать TLS для коммуникации между сервисами;
- расширить мониторинг межсервисного трафика (сбор метрик, логирование, распределенная трассировка);
- настраивать сложную маршрутизацию и балансировку трафика между сервисами;
- настраивать повторы запросов, тайм-ауты и другие механизмы контроля отказоустойчивости;
- использовать Canary Deployment и Blue-Green Deployment для постепенного развертывания.

</tabpanel>
<tabpanel>



- **CPU**: 900m;
- **RAM**: 2Gi.

</tabpanel>
</tabs>







### Jaeger {params[number=1.2.9;position=prefix;anchor=k8s-addons-jaeger]}





















<!--Jaeger -->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



В распределенных системах, основанных на микросервисах, постоянно идет обмен запросами (requests). Платформа [Jaeger](https://www.jaegertracing.io) создана для распределенной трассировки запросов. Jaeger отслеживает путь потока запросов через микросервисы и позволяет:

- собирать информацию о взаимосвязях компонентов системы с точки зрения потока запросов;
- обнаруживать проблемы с запросами или узкие места в архитектуре системы, связанные с обработкой потока запросов.

Такой инструмент необходим, потому что факторы, связанные с запросами, могут значительно влиять на поведение и производительность этих систем в целом. Недостаточно обеспечить наблюдение только за отдельными микросервисами.

Jaeger выполняет трассировку запросов на основе данных, которые получает от микросервисов. Поэтому в микросервисы [необходимо интегрировать](https://www.jaegertracing.io/docs/latest/architecture/#tracing-sdks) инструментальный стек [OpenTelemetry](https://opentelemetry.io) для отправки данных о запросах. Познакомиться с интеграцией OpenTelemetry в микросервисное приложение можно на примере [HotROD](https://github.com/jaegertracing/jaeger/tree/main/examples/hotrod) в разделе [Использование Jaeger](../../../how-to-guides/jaeger#mk8s-jaeger).

</tabpanel>
<tabpanel>



Требования аддона:

- Количество worker-узлов должно быть не менее выбранного количества реплик Elasticsearch.

  Elasticsearch используется в качестве бэкенда для хранилища. Каждая реплика Elasticsearch будет размещена на отдельном worker-узле для обеспечения отказоустойчивости.

  Подробнее про выбор количества реплик читайте в [разделе про установку Jaeger](../../../instructions/addons/advanced-installation/install-advanced-jaeger#mk8s-install-advanced-jaeger).

- Worker-узлы должны использовать конфигурацию вычислительных ресурсов:

    - `STD3-4-4` или лучше (для тестового окружения);
    - `STD3-6-6` или лучше (для production-окружения).

Требования отдельных компонентов аддона:

- [Elasticsearch](https://www.jaegertracing.io/docs/latest/deployment/#elasticsearch):

    - **CPU**: 100m — 1000m;
    - **RAM**: 512M.

- [Agent](https://www.jaegertracing.io/docs/latest/architecture/#agent):

    - **CPU**: 250m — 500m;
    - **RAM**: 128M — 512M.

- [Collector](https://www.jaegertracing.io/docs/latest/architecture/#collector):

    - **CPU**: 500m — 1000m;
    - **RAM**: 512M — 1024M.

- [Query](https://www.jaegertracing.io/docs/latest/architecture/#query):

    - **CPU**: 250m — 500m;
    - **RAM**: 128M — 512M.

<info>


Для обеспечения стабильной работы Jaeger рекомендуется установить его на выделенную группу worker-узлов, которая удовлетворяет перечисленным выше требованиям.

</info>

</tabpanel>
</tabs>






### Kiali {params[number=1.2.10;position=prefix;anchor=k8s-addons-kiali]}























<!--Kiali -->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



[Kiali](https://kiali.io/) — веб-интерфейс для работы с [Istio](#mk8s-addons-istio). Он позволяет управлять сервисной сеткой (service mesh), отслеживать ее состояние и визуализировать ее.

</tabpanel>
<tabpanel>



- **CPU**: 10m — 500m;
- **RAM**: 64Mi — 1Gi.

</tabpanel>
</tabs>




### Kube Prometheus Stack {params[number=1.2.11;position=prefix;anchor=k8s-addons-kube-prometheus-stack]}
























<!--Kube Prometheus Stack -->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



Kube Prometheus Stack — система мониторинга состояния кластера и развернутых в нем сервисов, реализованная на базе [Prometheus](https://prometheus.io/) и инструмента визуализации [Grafana](https://grafana.com/). Подробнее в разделе [Подключение к Grafana для просмотра метрик кластера](../../../monitoring#mk8s-monitoring-connect-grafana).

В аддон версии `68.3.3` встроено [прогнозирование потребления ресурсов кластера](../../../monitoring#mk8s-monitoring-forecast-consumption).

</tabpanel>
<tabpanel>



- **CPU**: 850m — 2500m.
- **RAM**: 968Mi — 3804Mi.
- **HDD**: 2GB.
- **SSD**: 10GB.

</tabpanel>
</tabs>



### Vertical Pod Autoscaler (VPA) {params[number=1.2.12;position=prefix;anchor=k8s-addons-vpa]}


























<!--Vertical Pod Autoscaler (VPA) -->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



[Vertical Pod Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler#readme) (VPA) — инструмент для автоматической настройки ресурсов (CPU и RAM) для контейнеров Kubernetes. Задачи VPA:

1. Проанализировать нагрузку и данные использования ресурсов.
1. Предоставить рекомендации и, если настроено, автоматически применить их к [запросам ресурсов](../../../reference/resource-limiting#mk8s-resource-limiting) новых и уже запущенных подов.

VPA состоит из трех компонентов:

- Recommender: анализирует текущее и прошлое потребление ресурсов и на основе этого рекомендует, как изменить запросы ресурсов пода для наибольшей эффективности. Recommender — единственный компонент, который включен по умолчанию при работе с VPA.

- Updater: получает рекомендации, обновляет объекты VPA и следит за тем, чтобы рекомендованные ресурсы были доступны для новых и уже существующих подов. В зависимости от режима работы компонент Updater отправляет запрос компоненту Admission Controller на создание или обновление существующего пода. Режимы работы компонента Updater:

    - `Off` — выключен, работает только компонент Recommender. Рекомендации создаются, но не применяются ни к новым, ни к уже существующим подам.
    - `Recreate` — работает в полном объеме. В режиме `Recreate` компонент Updater удаляет под, если запрашиваемые ресурсы этого пода не соответствуют тем, которые для него вычислил Recommender. После этого он отправляет компоненту Admission Controller запрос на повторное создание этого пода с рекомендованными значениями. Новые поды создаются сразу с рекомендованными значениями. Подробнее о работе в режиме `Recreate` в разделе [Использование Vertical Pod Autoscaler](../../../how-to-guides/vertical-pod-autoscaler#k8s-vertical-pod-autoscaler).
    - `Initial` — работает только для новых подов. Компонент Admission Controller обновляет запросы ресурсов согласно рекомендациям VPA только у новых подов, но не инициирует удаление, повторное создание или обновление ресурсов уже существующих подов.

- Admission Controller: работает на этапе создания или обновления подов в зависимости от режима работы компонента Updater. Компонент Admission Controller применяет рекомендации VPA к новым подам при их создании, а также к уже запущенным подам, игнорируя значения, заданные вручную.

</tabpanel>
<tabpanel>



- **CPU**: 50m;
- **RAM**: 500Mi.

</tabpanel>
</tabs>
