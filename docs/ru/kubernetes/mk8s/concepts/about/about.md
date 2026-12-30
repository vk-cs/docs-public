# О сервисе {params[number=1;position=prefix;anchor=mk8s-about]}

## Для каких задач подходит сервис {params[number=1.1;position=prefix;anchor=mk8s-about-purpose]}

Сервис Managed Containers позволяет создавать кластеры Kubernetes и запускать в них различные сервисы и приложения. Доступны все привычные инструменты для Kubernetes, например:

- Хранение и обработка serverless-функций в контейнерах: OpenFaaS, OpenWhisk, Kubeless.
- Service Mesh: Istio, Consul, Linkerd.
- Мониторинг, аналитика, логирование: Prometheus, Fluentd, Jaeger, OpenTracing.
- CI/CD: GitLab, CircleCI, Travis CI.
- IaC (инфраструктура как код): Terraform, Helm.
- Большие данные и Data Science: Spark.

  Для аналитиков больших данных могут быть полезны следующие возможности:

  - Автомасштабирование кластеров, которое позволяет выдерживать большие вычислительные нагрузки.
  - Создание событийных (event-triggered) обработчиков данных.
  - Интеграция кластеров Kubernetes и данных с другими [сервисами платформы VK Cloud для машинного обучения](../../../../ml).

<info>


Дистрибутив Kubernetes от VK Cloud получил сертификат [Certified Kubernetes — Hosted](https://www.cncf.io/certification/software-conformance/#logos) от CNCF ([Cloud Native Computing Foundation](https://www.cncf.io/)). Это означает, что дистрибутив проверили на надежность и соответствие стандартам, он отвечает всем функциональным требованиям сообщества и совместим со стандартным [Kubernetes API](https://kubernetes.io/ru/docs/concepts/overview/kubernetes-api/). VK Cloud — единственный в России облачный провайдер, получивший такую сертификацию.

</info>

## Возможности сервиса {params[number=1.2;position=prefix;anchor=mk8s-about-features]}

- Управление [кластером](../../instructions/manage-cluster#mk8s-manage-cluster) и [группами узлов](../../instructions/manage-node-group#mk8s-manage-node-group) с помощью личного кабинета VK Cloud и собственного Terraform-провайдера VK Cloud.

- Управление объектами и ресурсами Kubernetes после [подключения к кластеру](../../connect#mk8s-connect) с помощью `kubectl` или Headlamp.

- Автоматическое и ручное [масштабирование кластера](../../instructions/scale#mk8s-instructions-scale) (cluster autoscaling).

  При включенном автоматическом масштабировании приложения моментально получают дополнительные вычислительные мощности в момент пиковой нагрузки. При падении нагрузки количество ресурсов, доступное приложению, сокращается.
  
  Такой подход позволяет сэкономить до 60% вычислительных ресурсов.

- Создание распределенных инсталляций в рамках одного [региона](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) VK Cloud через создание [регионального кластера](../architecture#mk8s-architecture-topology): для обеспечения отказоустойчивости разные узлы одного и того же кластера могут располагаться в разных зонах доступности (разных центрах обработки данных). Также рекомендуется размещать реплики приложения на этих узлах так, чтобы реплики тоже были в разных зонах доступности.

- Интеграция с [системой хранения данных](../storage#mk8s-storage) и [сетевой подсистемой](../network#mk8s-network) платформы VK Cloud.

- Плавное обновление (rolling update) кластеров в один клик без простоя. Это применимо как для минорных, так и для мажорных версий Kubernetes.

- Обеспечение безопасности на всех этапах работы с кластером:

  - При сетевом взаимодействии в кластере все соединения шифруются, используются сертификаты.
  - Можно применять [сетевые политики](../network#mk8s-network-cni) Calico и Cilium. Подробнее о сетевых политиках в [официальной документации Kubernetes](https://kubernetes.io/docs/concepts/services-networking/network-policies/).
  - Можно применять [ограничительные политики](../architecture#mk8s-architecture-opa-gatekeeper) Gatekeeper. Подробнее в [официальной документации Gatekeeper](https://open-policy-agent.github.io/gatekeeper/website/docs/howto).
  - Доступна интеграция [ролевой модели безопасности Kubernetes](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) с ролями платформы VK Cloud. Подробнее читайте в разделе [Управление доступом](../iam-access#mk8s-concepts-iam).

-  [Резервное копирование](../../how-to-guides/managed-velero/managed-velero-backup#mk8s-velero-backup-managed) кластеров Kubernetes с помощью аддона Velero.

- Миграция других кластеров Kubernetes в Managed Containers с помощью Velero.

- Набор [подготовленных аддонов](../addons-and-settings/addons#mk8s-addons), которые можно выбрать при [создании кластера с помощью Terraform](../../instructions/create-cluster/create-terraform#mk8s-create-terraform) или [установить](../../instructions/addons/manage-addons#mk8s-manage-addons) в уже существующий кластер, сэкономив время на их развертывании вручную.
- Набор [подготовленных настроек](../addons-and-settings/settings#mk8s-settings), которые помогут повысить стабильность и безопасность работы кластера.

- Мониторинг состояния кластера с помощью Prometheus. Посмотреть данные мониторинга можно [несколькими способами](../../monitoring#mk8s-monitoring).

- [Прогнозирование потребления](../../monitoring#mk8s-monitoring-forecast-consumption) ресурсов кластера на основе данных мониторинга. Аддон мониторинга `kube-prometheus-stack` версии `68.3.3` предоставляет дополнительные возможности, преднастроенные в [Grafana](../../monitoring#mk8s-monitoring-connect-grafana):
  
  - дашборды с отображением текущих прогнозов потребления ресурсов на узлах кластера;
  - алерты для отправки оповещений, если через заданное время прогнозируется исчерпание определенных ресурсов.

## Что дальше {params[number=1.3;position=prefix;anchor=mk8s-about-next-steps]}

- [Познакомьтесь с архитектурой сервиса](../architecture#mk8s-architecture).
- [Познакомьтесь с устройством сети в кластере](../network#mk8s-network).
- [Познакомьтесь с устройством хранилища в кластере](../storage#mk8s-storage).