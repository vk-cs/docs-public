# Аддоны {params[number=1;position=prefix;anchor=mk8s-addons]}



Для кластеров Kubernetes, которые вы создаете в сервисе Managed Containers, доступны различные аддоны (дополнительные сервисы). Их можно выбрать в любой комбинации и установить либо при создании кластера с помощью Terraform, либо [позднее](../../../instructions/addons/manage-addons#mk8s-manage-addons-install) в уже существующий кластер. Процесс установки автоматизирован и требует минимального вмешательства.
























## Особенности установки аддонов {params[number=1.1;position=prefix;anchor=mk8s-addons-install-features]}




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























## Доступные аддоны {params[number=1.2;position=prefix;anchor=mk8s-addons-available]}





<!--Доступные аддоны -->

Доступность конкретных аддонов зависит от [региона](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions), в котором планируется разместить кластер.






















### Argo CD {params[number=1.2.1;position=prefix;anchor=mk8s-addons-argo-cd]}






<!--Argo CD -->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



[Argo CD](https://argoproj.github.io/cd/) — это инструмент непрерывной доставки (continuous delivery, CD) для Kubernetes, который использует подход GitOps. Он автоматически развертывает и обновляет приложения в кластере, отслеживая их конфигурацию в Git-репозитории. Преимущества Argo CD:

- Ускоряются и упрощаются процессы GitOps: сокращается время на запуск, масштабирование и доставку изменений, а также снижается сложность их внедрения.
- Повышается надежность и управляемость кластеров: минимизируются ручные действия и ошибки при изменении конфигурации. Argo CD автоматически замечает такие расхождения и возвращает кластер к состоянию, описанному в его Git-репозитории.
- Действия в кластере становятся более прозрачными, и повышается его безопасность за счет контроля над всеми изменениями с возможностью отслеживания и аудита через Git.

Для корректной работы Argo CD требуется стабильный доступ к Git-репозиториям, в которых содержится конфигурация кластеров. Также аддон должен иметь права на создание приложений в кластере, настроенные в Kubernetes через [модель разграничения доступа](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) (Role Based Access Control, RBAC), иначе возможны ошибки синхронизации состояния кластера.

Подробнее о работе с аддоном в разделе [Использование Argo CD](../../../how-to-guides/argo-cd#mk8s-argo-cd).

</tabpanel>
<tabpanel>



- **CPU**: 512m;
- **RAM**: 1024Mi;
- **Стандартный балансировщик нагрузки**: одна штука (при настройке внешнего доступа к кластеру, например через [Ingress Controller](#mk8s-addons-ingress-controller-nginx)).

</tabpanel>
</tabs>





















### cert-manager {params[number=1.2.2;position=prefix;anchor=mk8s-addons-cert-manager]}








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



















### cert-operator {params[number=1.2.3;position=prefix;anchor=mk8s-addons-cert-operator]}









<!--cert-operator -->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



Аддон cert-operator от VK Cloud позволяет загружать образы из реестров контейнеров с самоподписанными сертификатами, самостоятельно обеспечивая доверие к реестру.

Аддон работает следующим образом:

1. Вы создаете в кластере объект `RegistryCertificate`, указав в нем адрес `host[:port]` и CA-сертификат реестра в формате PEM.
1. Аддон автоматически синхронизирует CA-сертификат на worker-узлах кластера с интервалом `reconcileInterval`. По умолчанию он составляет 30 секунд, но его можно [изменить](../../../instructions/addons/advanced-installation/install-advanced-cert-operator#mk8s-install-advanced-cert-operator-edit-code) в коде аддона. 
3. Результат применения по каждому узлу отображается в статусе объекта:

   - `Synced` — CA-сертификат применен.
   - `Failed` — CA-сертификат не применен, причина указана в сообщении.

Особенности работы аддона:

- Если для одного адреса реестра создано несколько объектов, применяется первый по алфавиту.
- Если адрес реестра в объекте некорректен, объект не применяется.
- Если сертификат в объекте некорректен, он не применяется. Если для этого реестра ранее был применен CA-сертификат, он остается без изменений.
- Если в объекте изменен CA-сертификат, аддон заменяет прежний сертификат на узлах новым.
- Если объект `RegistryCertificate` удален, аддон удаляет созданный им CA-сертификат с узлов, и реестр перестает быть доверенным.
- После удаления аддона CA-сертификаты, уже записанные на узлы, остаются, но синхронизация объектов `RegistryCertificate` прекращается. Чтобы возобновить синхронизацию, [установите](../../../instructions/addons/advanced-installation/install-advanced-cert-operator#mk8s-install-advanced-cert-operator) аддон повторно.

Аддон работает только с CA-сертификатами и их цепочками. Клиентские сертификаты, приватные ключи и взаимная аутентификация TLS (mutual TLS, mTLS) не используются.

</tabpanel>
<tabpanel>



Требования указаны для одного пода. Под запускается на каждом worker-узле кластера.

- **CPU**: 10m — 200m;
- **RAM**: 64Mi — 256Mi.

</tabpanel>
</tabs>


















### Container Storage Interface (CSI) для S3 {params[number=1.2.4;position=prefix;anchor=mk8s-addons-s3]}










<!--Container Storage Interface (CSI) для S3 -->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



[Container Storage Interface для S3 (S3-CSI)](https://github.com/yandex-cloud/k8s-csi-s3) — драйвер [Container Storage Interface](https://kubernetes-csi.github.io/docs/) для Kubernetes, который позволяет монтировать S3-совместимые объектные хранилища ([VK Object Storage](../../../../../storage/s3/concepts/about#s3-concepts-about), AWS S3, MinIO и другие) как [постоянные тома](../../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs) (Persistent Volumes, PV).

S3-CSI основан на высокопроизводительной файловой системе [GeeseFS](https://github.com/yandex-cloud/geesefs), которая работает на базе FUSE. Аддон имеет почти полную [POSIX-совместимость](https://github.com/yandex-cloud/geesefs#posix-compatibility-matrix) и поддерживает следующие действия с объектами:

- чтение и запись;
- блокировка;
- переименование и удаление.

S3-CSI работает на уровне [бакетов](../../../../../storage/s3/concepts/about#s3-concepts-about-bucket) объектного хранилища и может функционировать в двух режимах:

- Динамическое создание бакетов (dynamic provisioning). При создании PVC (Persistent Volume Claim) с указанным [классом хранения](../../storage#mk8s-storage-storage-classes) (Storage Class) аддон автоматически создает новый бакет в целевом S3-совместимом хранилище. После создания PVC этот бакет сразу готов к использованию как PV.
- Использование существующих бакетов (static provisioning). Вы можете использовать заранее созданный бакет в любом S3-совместимом хранилище. Для этого аддон создает PV с указанием имени существующего бакета, и затем PVC связывается с этим PV.

S3-CSI может создавать бакеты в любом S3-совместимом хранилище, которое вы укажете при [установке](../../../instructions/addons/advanced-installation/install-advanced-s3-csi#mk8s-install-advanced-s3-csi-install).

</tabpanel>
<tabpanel>



- **CPU**: 50m;
- **RAM**: 200Mi.

</tabpanel>
</tabs>

















### Docker Registry {params[number=1.2.5;position=prefix;anchor=mk8s-addons-docker-registry]}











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
















### DRA Driver for NVIDIA GPUs {params[number=1.2.6;position=prefix;anchor=mk8s-addons-dra]}












<!--DRA Driver for NVIDIA GPUs-->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



[Dynamic Resource Allocation (DRA)](https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/) — механизм Kubernetes для гибкого запроса, настройки и совместного использования между подами специализированных устройств, таких как графические процессоры (GPU). В отличие от стандартного механизма [Device Plugin](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/), который выделяет GPU как неделимый ресурс, DRA позволяет запрашивать только часть памяти или вычислительных ресурсов GPU для отдельной нагрузки.

Преимущества аддона DRA Driver for NVIDIA GPUs:

- Позволяет запускать несколько нагрузок на одной GPU-карте, ограничивая потребление памяти и вычислительных ресурсов для каждой из них.
- Увеличивает использование worker-узлов на GPU и снижает совокупную стоимость владения GPU-инфраструктурой.
- Снижает порог входа для команд, занимающихся машинным обучением и искусственным интеллектом, которым не требуется целая GPU-карта для таких задач, как инференс, RAG, обработка изображений.
- Обеспечивает поддерживаемый и стандартизированный подход к управлению совместным использованием графических процессоров в кластере вместо самостоятельной разработки через Helm-чарты, политики доступа и правила размещения нагрузок.

Состав аддона:

- [DRA Kubelet Plugin](https://pkg.go.dev/k8s.io/dynamic-resource-allocation/kubeletplugin) для подготовки и подключения GPU к подам на worker-узлах.
- [Node Feature Discovery](https://kubernetes-sigs.github.io/node-feature-discovery) для определения и регистрации функций, доступных на узлах кластера. Компонент содержит следующие службы:
  - NFD-Master отвечает за подключение к серверу API Kubernetes и обновление объектов узлов.
  - NFD-Worker подключается к службе NFD-Master для объявления аппаратных функций.
  - NFD Garbage-Collector гарантирует, что все объекты Node Feature Discovery имеют соответствующие узлы, и удаляет устаревшие объекты для несуществующих узлов.

<warn>


Аддон DRA Driver for NVIDIA GPUs подходит только для кластеров с worker-узлами на GPU. Для работы аддона необходим Kubernetes [версии 1.34](../../versions/version-support#mk8s-version-support) или выше.

</warn>

</tabpanel>
<tabpanel>



Требования отдельных компонентов аддона:

- DRA Kubelet Plugin (на каждом worker-узле c GPU):

  - **CPU**: 200m — 500m;
  - **RAM**: 64Mi — 512Mi;

- NFD-Master:

  - **CPU**: 100m — 500m;
  - **RAM**: 128Mi — 4Gi;

- NFD Garbage-Collector:

  - **CPU**: 10m — 500m;
  - **RAM**: 128Mi — 1Gi;

- NFD-Worker (на каждом worker-узле c GPU):

  - **CPU**: 205m — 2000m;
  - **RAM**: 192Mi — 2Gi.
  
Если аддон устанавливается на несколько worker-узлов, то NFD-Worker и DRA Kubelet Plugin будут установлены на каждый из этих узлов и потребуют указанное количество RAM на каждый узел. Остальные компоненты устанавливаются только на один узел.

</tabpanel>
</tabs>















### External Secrets Operator {params[number=1.2.7;position=prefix;anchor=mk8s-addons-eso]}













<!--External Secrets Operator -->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



[External Secrets Operator](https://external-secrets.io/v2.5.0/) позволяет безопасно управлять [секретами](https://kubernetes.io/docs/concepts/configuration/secret/) Kubernetes, которые хранятся вне кластера в облачных хранилищах (например, в [менеджере секретов VK Cloud](../../../../../security/secret-manager/concepts/about#sm-about), AWS Secrets Manager, Azure Key Vault и так далее).

Подробнее о том, как использовать аддон с менеджером секретов VK Cloud, в разделе [Использование External Secrets Operator](../../../how-to-guides/external-secrets-operator#mk8s-external-secrets-operator).

</tabpanel>
<tabpanel>



- **CPU**: 5m — 200m;
- **RAM**: 60Mi — 512 Mi.

</tabpanel>
</tabs>














### Fluent Bit {params[number=1.2.8;position=prefix;anchor=mk8s-addons-fluent-bit]}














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













### Fluent Bit для Cloud Logging (logaas-integration) {params[number=1.2.9;position=prefix;anchor=mk8s-addons-fluent-bit-logaas-managed]}
















<!--Fluent Bit для Cloud Logging (logaas-integration) для второго поколения-->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



Fluent Bit в комбинации со [специальными фильтрами](https://docs.fluentbit.io/manual/pipeline/filters/lua), написанными на языке Lua, позволяет организовать доставку логов из кластера Kubernetes в сервисе Managed Containers в сервис [Cloud Logging](../../../../../monitoring-services/logging#logging) для их дальнейшего анализа.

Источниками логов выступают [службы kubelet](https://kubernetes.io/docs/concepts/overview/components/#kubelet) и [поды](../../../reference/pods#mk8s-pods) (pods), расположенные на узлах кластера. Подробнее о том, как работает аддон, в разделе про его [установку](../../../instructions/addons/advanced-installation/install-advanced-logaas-integration-mk8s#mk8s-install-gen-2-advanced-logaas-integration).

</tabpanel>
<tabpanel>



У аддона нет собственных системных требований. Поды аддона используют [настройки лимитов](../settings#mk8s-settings-requests-and-limits) по умолчанию.

</tabpanel>
</tabs>











### GPU Operator {params[number=1.2.10;position=prefix;anchor=mk8s-addons-gpu-operator]}

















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










### HAMi {params[number=1.2.11;position=prefix;anchor=mk8s-addons-hami]}


















<!--HAMi -->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



[HAMi](https://project-hami.io/) (Heterogeneous AI Computing Virtualization Middleware) — набор инструментов для управления гетерогенными ИИ-ускорителями для Kubernetes. 

Аддон HAMi в Managed Containers дает возможность дробить ресурсы GPU (память, вычислительную мощность или виртуальные карты) между разными процессами, например, чтобы запускать больше ML-моделей на существующем оборудовании. Так одна физическая карта будет обслуживать несколько задач сразу, и для этого не нужно вносить изменения в код ваших приложений.

Преимущества аддона HAMi:

- Эффективно разделяет GPU между подами с возможностью выделить определенную часть ресурсов для каждого пода.
- Изолирует память и вычислительные ресурсы GPU на уровне отдельного пода.
- Повышает утилизацию worker-узлов на GPU и снижает совокупную стоимость владения GPU-инфраструктурой.
- Снижает порог входа для команд, занимающихся машинным обучением и искусственным интеллектом, которым не требуется целая GPU-карта для таких задач, как инференс, RAG, обработка изображений.

Подробнее об аддоне и его архитектуре в [официальной документации HAMi](https://project-hami.io/docs).

<warn>


Аддон HAMi подходит только для кластеров с [worker-узлами на GPU](../../flavors#mk8s-flavors-gpu). Для работы аддона необходим Kubernetes [версии 1.33](../../versions/version-support#mk8s-version-support) или выше.

</warn>

</tabpanel>
<tabpanel>



- **CPU**: 200m;
- **RAM**: 512Mi.

</tabpanel>
</tabs>









### Ingress Controller (NGINX) {params[number=1.2.12;position=prefix;anchor=mk8s-addons-ingress-controller-nginx]}



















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








### Istio {params[number=1.2.13;position=prefix;anchor=mk8s-addons-istio]}




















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







### Jaeger {params[number=1.2.14;position=prefix;anchor=mk8s-addons-jaeger]}





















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






### Kgateway {params[number=1.2.15;position=prefix;anchor=mk8s-addons-kgateway]}






















<!--Kgateway -->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



[Kgateway](https://kgateway.dev/) — инструмент для маршрутизации и управления трафиком в Kubernetes с использованием [Gateway API](https://gateway-api.sigs.k8s.io/). Его преимущества:

- Обеспечивает публикацию сервисов Kubernetes и проксирование запросов к внешним сервисам.
- Автоматически масштабируется под нагрузку.
- Сокращает время запуска приложений и сервисов.
- Позволяет централизованно задавать точки входа, TLS, маршруты и политики доступа.

Подробнее о работе с аддоном в разделе [Использование Kgateway](../../../how-to-guides/kgateway#mk8s-kgateway).

</tabpanel>
<tabpanel>



- **CPU**: 5m — 50m;
- **RAM**: 40Mi — 512Mi.

Если также создается ресурс Gateway, принимающий внешний трафик:

- **Стандартный балансировщик нагрузки**: одна штука;
- **Floating IP-адрес**: одна штука.

</tabpanel>
</tabs>





### Kube Prometheus Stack {params[number=1.2.16;position=prefix;anchor=mk8s-addons-kube-prometheus-stack]}
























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



### Velero {params[number=1.2.17;position=prefix;anchor=mk8s-addons-velero]}

























<!--Velero -->

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Системные требования</tab>
</tablist>
<tabpanel>



[Velero](https://velero.io/docs/main/) — инструмент с открытым исходным кодом для резервного копирования и аварийного восстановления кластеров Kubernetes.

С помощью аддона Velero вы можете легко настраивать и автоматизировать резервное копирование рабочих нагрузок, пространств имен и ресурсов Kubernetes, производить миграцию кластеров, а также выполнять восстановление после сбоев, ошибок конфигурации, некорректных релизов и инцидентов с данными. Резервные копии, которые создаются при работе с аддоном, хранятся в бакетах с классом хранения `Hotbox` в сервисе [VK Object Storage](../../../../../storage/s3/concepts/about#s3-concepts-about).

Аддон Velero не поддерживает резервное копирование [постоянных томов](../../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs) (Persistent Volumes, PV).

Подробнее о работе с аддоном в разделе [Использование Velero](../../../how-to-guides/managed-velero#mk8s-how-to-velero-managed).

</tabpanel>
<tabpanel>



- **CPU**: 20m — 1000m;
- **RAM**: 64Mi — 512Mi.

</tabpanel>
</tabs>

