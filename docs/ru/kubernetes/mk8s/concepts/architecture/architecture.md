# Архитектура сервиса {params[number=1;position=prefix;anchor=mk8s-architecture]}

Сервис Managed Containers обеспечивает среду для работы с кластерами Kubernetes на платформе VK Cloud. Архитектура сервиса, опираясь на [OpenStack](https://www.openstack.org/), дает пользователям широкие возможности для работы, обеспечивает отказоустойчивость, масштабируемость и интеграцию с другими сервисами платформы.

<details>
<summary>Схема взаимодействия Managed Containers с другими компонентами VK Cloud</summary>


Managed Containers следит за корректной работой кластеров, в то время как:

- [Cloud Servers](../../../../computing/iaas#iaas) управляет ВМ на узлах кластера.
- [Cloud Networks](../../../../networks/vnet#vnet) управляет сетями кластера.

<img src="../../assets/k8s_arch.png" alt="Архитектура сервиса" class="pp-img--align-left pp-img-noBorder" width="50%" />
</details>

## Топологии кластера {params[number=1.1;position=prefix;anchor=mk8s-architecture-topology]}

Кластер Kubernetes в сервисе Managed Containers состоит из двух типов узлов (nodes) — master-узлов и worker-узлов:

- _Master-узлы_ хранят информацию о состоянии всего кластера и управляют распределением рабочей нагрузки по worker-узлам. Управление master-узлами пользователям не доступно, оно происходит на стороне платформы VK Cloud.

   Когда вы [создаете](../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) кластер Kubernetes, Managed Containers выбирает минимально подходящий [шаблон конфигурации](../../../../computing/iaas/concepts/vm/flavor#iaas-flavor) для его master-узлов. По умолчанию это ВМ с процессором Intel Cascade Lake, 2 CPU и 6 ГБ оперативной памяти. [Тип диска](../storage#mk8s-storage-supported-storage-types) master-узлов — High-IOPS SSD на 20 ГБ.

   На master-узлах по умолчанию включено [автоматическое масштабирование](../scale#mk8s-scale-types), поэтому при изменении нагрузки на кластер количество его вычислительных ресурсов будет изменяться автоматически.

- _Worker-узлы_ выполняют рабочую нагрузку ([workload](https://kubernetes.io/docs/concepts/workloads/)). Они могут быть организованы в группы worker-узлов. Для повышения отказоустойчивости разместите группы в разных [зонах доступности](../../../../start/concepts/architecture#architecture-az). Управление worker-узлами также происходит на стороне платформы VK Cloud, но при этом они имеют сетевую связанность с проектами пользователей. 

Отказоустойчивость кластера зависит от количества master-узлов и их распределения по зонам доступности. Возможные конфигурации:

- Кластер Kubernetes с одним master-узлом.

  Такой кластер не отказоустойчив: даже если worker-узлов несколько и они организованы в группы, при потере единственного master-узла кластер станет неработоспособен.

   <details>
   <summary>Схема взаимодействия узлов для кластера с одним master-узлом</summary>

   <img src="../../assets/cluster_types_1.png" alt="Кластер с одним master-узлом" class="pp-img--align-left pp-img-noBorder" width="80%" />
   
   </details>

- Стандартный кластер Kubernetes из 3 или 5 master-узлов.

  Такой кластер отказоустойчив на уровне зоны доступности: при стабильной работе зоны доступности и потере нескольких master-узлов он сохранит свою работоспособность, пока работает более половины master-узлов. Когда остается один master-узел, кластер перестает работать. 

  <details>
  <summary>Схема взаимодействия узлов для стандартного кластера</summary>
  
  <img src="../../assets/cluster_types_2.png" alt="Стандартный кластер" class="pp-img--align-left pp-img-noBorder" width="80%" />
  
  </details>

- Отказоустойчивый кластер Kubernetes из 3 или 5 master-узлов.

  Master-узлы отказоустойчивых кластеров распределяются по всем зонам доступности региона. Такой кластер максимально отказоустойчив: при отказе одной зоны доступности нагрузка будет распределена между master-узлами, которые расположены в других зонах доступности. Однако, как и в стандартных кластерах, отказоустойчивый кластер сохраняет работоспособность, пока работает более половины master-узлов, и перестает работать, когда остается один master-узел.

  <details>
  <summary>Схема взаимодействия узлов для отказоустойчивого кластера</summary>

  <img src="../../assets/cluster_types_3.png" alt="Отказоустойчивый кластер" class="pp-img--align-left pp-img-noBorder" width="80%" />
  
  </details>

Вне зависимости от выбранной топологии кластера master-узлы используют распределенное хранилище «ключ-значение» [etcd](https://etcd.io/) для хранения информации о состоянии кластера:

- Кластер с одним master-узлом имеет один экземпляр `etcd`.
- В кластерах с несколькими master-узлами есть несколько экземпляров `etcd`, работающих в кластерном режиме для отказоустойчивости.
- Под каждый экземпляр `etcd` выделен отдельный высокопроизводительный SSD-диск (High-IOPS). Это позволяет организовать максимально быстрое взаимодействие с API-эндпоинтом кластера при минимальных задержках.

При создании виртуальных машин для кластера Kubernetes сервис Managed Containers применяет политику `soft-anti-affinity`: платформа по возможности размещает ВМ одного кластера на разных физических серверах. Политика действует для master- и worker-узлов, в том числе для worker-узлов одной группы.

Политика не гарантирует такое размещение: при нехватке свободных ресурсов несколько ВМ кластера могут оказаться на одном физическом сервере.

Для отказоустойчивости на уровне worker-узлов рекомендуется создать несколько групп worker-узлов в разных зонах доступности и размещать реплики приложения на этих узлах так, чтобы реплики тоже были в разных зонах доступности.

## Типы развертывания worker-узлов {params[number=1.2;position=prefix;anchor=mk8s-architecture-deployment-types]}

В Managed Containers доступны два типа worker-узлов для развертывания:

- `Виртуальная машина` — узлы будут развернуты на ВМ. Этот тип развертывания предполагает гибкость и автоматическую масштабируемость и лучше всего подходит для приложений и сервисов, работающих постоянно.
- `Bare Metal` — узлы будут развернуты на арендованном сервере [Bare Metal](../../../../computing/bare-metal/concepts/about#bare-metal-about), без виртуализации и с доступом к полному вычислительному ресурсу физического сервера. При таком типе развертывания на производительность не влияет активность других виртуальных машин. Рекомендуется для ресурсоемких приложений.

  Группу узлов с типом развертывания `Bare Metal` можно добавить только в уже существующий кластер с [версией](../../concepts/versions/version-support#mk8s-version-support) не ниже 1.34.


## Окружение кластера {params[number=1.3;position=prefix;anchor=mk8s-architecture-cluster-environment]}

На master- и worker-узлах используется операционная система AlmaLinux (начиная с версии Kubernetes 1.31).

Кластер запускает контейнеры через Kubernetes [Container Runtime Interface](https://kubernetes.io/docs/concepts/architecture/cri/) (CRI) с помощью CRI-O.

Подробнее в разделе [Доступные версии Kubernetes и политика поддержки версий](../versions#mk8s-versions).

## Интеграция с Kubernetes API {params[number=1.4;position=prefix;anchor=mk8s-architecture-kubernetes-api-integration]}

Все взаимодействие с кластером происходит через [Kubernetes API](https://kubernetes.io/ru/docs/concepts/overview/kubernetes-api/).

API-эндпоинт кластеров Kubernetes размещен за [отдельным балансировщиком нагрузки](../network#mk8s-network), поэтому доступ к API кластера можно получить по одному и тому же IP-адресу вне зависимости от количества master-узлов.

## Интеграция с платформой VK Cloud {params[number=1.5;position=prefix;anchor=mk8s-architecture-platform-integration]}

Интеграция с платформой VK Cloud осуществляется через стандартные интерфейсы Kubernetes:

- [Container Storage Interface](https://kubernetes-csi.github.io/docs/) (CSI) — интеграция с сервисами хранения данных.

  Позволяет использовать в кластерах хранилище VK Cloud в виде постоянных томов ([persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)).
  Доступно использование Persistent Volume Claim (PVC).

  Интеграция достигается с помощью OpenStack Cinder API. Подробнее в разделе [Хранилище в кластере](../storage#mk8s-storage).

- [Container Network Interface](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/) (CNI) — интеграция с сетевыми подсистемами.

  В кластерах Kubernetes, которые вы создаете в сервисе Managed Containers, реализованы плагины, поддерживающие CNI: [Calico](https://projectcalico.docs.tigera.io/about/about-calico) и [Cilium](https://docs.cilium.io/en/stable/index.html). Они обеспечивают:

  - сетевую связность между контейнерами, [подами](../../reference/pods#mk8s-pods) и узлами кластера;
  - применение и соблюдение [сетевых политик](https://kubernetes.io/docs/concepts/services-networking/network-policies/) (Network Policies) Kubernetes.

  Calico и Cilium интегрируются с платформой VK Cloud с помощью SDN Sprut. Подробнее в разделе [Сеть в кластере](../network#mk8s-network).

## Встроенная поддержка Open Policy Agent {params[number=1.6;position=prefix;anchor=mk8s-architecture-opa-gatekeeper]}

В кластеры Kubernetes в сервисе Managed Containers встроен [Open Policy Agent Gatekeeper](../../reference/gatekeeper#mk8s-gatekeeper). Он позволяет применять [политики безопасности](../security-policies#mk8s-security-policies) для ресурсов Kubernetes. Также в таких кластерах действуют [политики безопасности по умолчанию](../security-policies#mk8s-security-policies-default).

## Возможности масштабирования кластера {params[number=1.7;position=prefix;anchor=mk8s-architecture-scaling-features]}

Кластеры Kubernetes в сервисе Managed Containers имеют встроенные [возможности масштабирования master-узлов и worker-узлов](../scale#mk8s-scale).

В том числе поддерживается автоматическое масштабирование узлов кластера, при котором количество узлов регулируется автоматически в зависимости от потребностей рабочей нагрузки:

- Для master-узлов оно включено по умолчанию и его нельзя выключить. 
- Для worker-узлов оно происходит с помощью [Cluster Autoscaler](../cluster-autoscaler#mk8s-cluster-autoscaler) и включается вручную при определении [настроек для каждой группы узлов](../../instructions/manage-node-group#mk8s-manage-node-group).
