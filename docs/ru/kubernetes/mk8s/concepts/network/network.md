# Сеть в кластере {params[number=1;position=prefix;anchor=mk8s-network]}

## Внутрикластерный DNS-сервер {params[number=1.1;position=prefix;anchor=mk8s-network-dns-server]}

Сервер [CoreDNS](https://coredns.io/) внутри кластера используется в качестве замены `kube-dns`. Этот сервер обеспечивает [обнаружение сервисов](https://coredns.io/plugins/kubernetes/) в кластере и дает возможность обращения к ним по DNS-именам.

Также CoreDNS [экспортирует метрики](https://coredns.io/plugins/metrics/) в Prometheus, что позволяет отслеживать его работу через инструменты мониторинга кластера.

<warn>


Настройка доменных зон в CoreDNS не поддерживается. Если нужно изменить конфигурацию, обратитесь в [техническую поддержку](/ru/contacts).

</warn>

## Работа с сетевыми подсистемами (CNI) {params[number=1.2;position=prefix;anchor=mk8s-network-cni]}

Для организации внутрикластерной сети в сервисе Managed Containers поддерживаются две сетевых подсистемы (CNI, Container Network Interface):

- [Calico](https://projectcalico.docs.tigera.io/about/about-calico) реализует сетевую маршрутизацию на уровне L3 с помощью стандартных сетевых протоколов и iptables. Calico хорошо масштабируется и оптимально подходит для средних и крупных кластеров.
- [Cilium](https://docs.cilium.io/en/stable/index.html) использует eBPF (Linux eXpress Data Path) для реализации сетевых политик и маршрутизации непосредственно в ядре ОС, минуя iptables. Cilium поддерживает фильтрацию трафика на уровнях L3, L4 и L7 (например, по HTTP-заголовкам), а также предоставляет расширенные возможности мониторинга (например, через встроенный инструмент Hubble). Cilium оптимально подходит для очень больших кластеров с высокой нагрузкой и микросервисных архитектур.

Обе CNI взаимодействует с платформой VK Cloud с помощью программно-определяемой сети собственной разработки [SDN Sprut](../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut). Чтобы подключить SDN Sprut к вашему проекту, обратитесь в [техническую поддержку](/ru/contacts).


## Интеграция с балансировщиками нагрузки {params[number=1.3;position=prefix;anchor=mk8s-network-loadbalancer-integration]}

Кластер Kubernetes интегрируется с балансировщиками нагрузки платформы VK Cloud. Это касается и обычных балансировщиков нагрузки Kubernetes (`LoadBalancer`), и Ingress-контроллеров (`IngressController`): и к одним, и другим при создании будет привязан выделенный TCP-балансировщик VK Cloud. Это касается в том числе и Ingress-контроллера, который устанавливается в виде [аддона](../addons-and-settings/addons#mk8s-addons).

При необходимости можно использовать HTTP-балансировщик нагрузки. Подробнее об этом рассказано в [примере для Ingress-контроллера](../../how-to-guides/ingress/ingress-http#mk8s-ingress-http).

Балансировщик нагрузки платформы VK Cloud построен на базе [OpenStack Octavia](https://docs.openstack.org/octavia/latest/), который в своей основе имеет [HAProxy](http://www.haproxy.org/) и поддерживает:

- проксирование и балансировку HTTP- и TCP-соединений (последние — в том числе с поддержкой proxy-протокола);
- проксирование и балансировку HTTP/2-соединений в дополнение к HTTP/1.1;
- терминирование SSL-соединений на балансировщике.

Для отказоустойчивости поддерживаются два экземпляра балансировщика, один из которых находится в режиме active, а другой — в режиме standby. Синхронизация состояний и переключение трафика между этими балансировщиками происходят с помощью протокола [VRRP](https://www.rfc-editor.org/rfc/rfc5798). Кластер воспринимает такую отказоустойчивую конфигурацию как один балансировщик.

### Региональные балансировщики нагрузки {params[number=1.3.1;position=prefix;anchor=mk8s-network-regional-loadbalancer]}

<warn>


Региональные балансировщики нагрузки работают только в [SDN Sprut](../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut).

</warn>

Региональные балансировщики нагрузки обслуживают сервис типа `LoadBalancer` сразу в нескольких [зонах доступности](../../../../start/concepts/architecture#architecture-az). Для приема трафика они используют [Anycast IP-адрес](../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-anycast-ip): так один и тот же IP-адрес доступен в каждой из выбранных зон. Трафик направляется в ближайшую или наименее загруженную зону на основе метрик [BGP](https://www.rfc-editor.org/rfc/rfc4271). Если одна из зон недоступна, трафик автоматически перенаправляется в другие зоны, поэтому приложение остается доступным.

Тарификация и управление ресурсами регионального балансировщика устроены следующим образом:

- Anycast IP-адрес не тарифицируется, но тарифицируется каждый экземпляр балансировщика. Например, если указаны 2 зоны, тарифицироваться будут 2 создаваемых балансировщика. Также будет использоваться один [Floating IP-адрес](../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip) из [квоты](../../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-nets-subnets-ips) `floatingip` проекта, а Anycast IP-адрес будет учитываться в квоте `anycastip`.
- Anycast IP-адрес не удаляется вместе с кластером. Его нужно удалить вручную, иначе он продолжит занимать квоту `anycastip`.
- Изменение аннотации создает новый балансировщик, при этом уже созданный также остается. При снятии аннотации у регионального балансировщика его ресурсы не удаляются.

Подробнее о работе с региональным балансировщиком нагрузки в разделе [Использование балансировщиков нагрузки](../../how-to-guides/load-balancer#mk8s-load-balancer).

## Ingress-контроллер и определение реального IP-адреса пользователя {params[number=1.4;position=prefix;anchor=mk8s-network-ingress-real-ip]}

Иногда при использовании Ingress-контроллера поду в кластере необходимо видеть реальный IP-адрес пользователя, который прислал исходный запрос на балансировщик, а не IP-адрес самого балансировщика. Это может быть важно для некоторых видов сетевых приложений.

Чтобы под, который работает через Ingress-контроллер, мог видеть реальный IP-адрес пользователя, используйте один из вариантов:

- [Ingress-контроллер с поддержкой proxy-протокола](../../how-to-guides/ingress/ingress-tcp#mk8s-ingress-tcp).

  Если планируется работать с HTTPS-трафиком, настройте терминирование SSL-соединений на этом Ingress-контроллере, т.к. TCP-балансировщик, который будет создан для контроллера, не может сам терминировать SSL-соединения.

- [Отдельный HTTP(S)-балансировщик с дополнительными настройками](../../how-to-guides/ingress/ingress-http#mk8s-ingress-http):

  - Если планируется работать с HTTPS-трафиком, настройте терминирование SSL-соединений на этом балансировщике.
  - Активируйте на Ingress-контроллере политику `ExternalTrafficPolicy: Local`.

  В этом случае на Ingress-контроллер будет поступать только HTTP-трафик, в котором будут видны все заголовки, в том числе IP-адрес отправителя (если он есть).

## Сетевые объекты по умолчанию {params[number=1.5;position=prefix;anchor=mk8s-network-default-objects]}

При создании кластера Kubernetes для него создается несколько сетевых объектов.

### Балансировщик нагрузки для Kubernetes API {params[number=1.5.1;position=prefix;anchor=mk8s-network-api-loadbalancer]}

Для каждого кластера создается выделенный TCP-балансировщик нагрузки, который обрабатывает входящие запросы к API Kubernetes для всех master-узлов. Через этот балансировщик происходит подключение к кластеру и управление им.

### Правила групп безопасности {params[number=1.5.2;position=prefix;anchor=mk8s-network-sg-rules]}

Для каждого кластера создаются две группы правил:

- `<ИМЯ_КЛАСТЕРА>-master`: обеспечивают возможность коммуникации с master-узлами.
- `<ИМЯ_КЛАСТЕРА>-minion`: обеспечивают возможность коммуникации между группами worker-узлов.

<warn>


Изменение групп правил `<ИМЯ_КЛАСТЕРА>-master` и `<ИМЯ_КЛАСТЕРА>-minion` может привести к неработоспособности кластера.

</warn>

Для групп worker-узлов с [типом развертывания](../architecture#mk8s-architecture-deployment-types) на виртуальных машинах можно назначить [пользовательские группы безопасности](#mk8s-network-sg-node-groups).

### Группы безопасности для групп worker-узлов {params[number=1.5.3;position=prefix;anchor=mk8s-network-sg-node-groups]}

Чтобы гибко управлять правилами сетевого доступа в сети групп worker-узлов с [типом развертывания](../architecture#mk8s-architecture-deployment-types) на виртуальных машинах, можно [назначить](../../instructions/manage-node-group#mk8s-manage-node-group-security-groups-assign) пользовательские [группы безопасности](../../../../networks/vnet/instructions/secgroups#vnet-secgroups) из вашего проекта. Так для каждой группы узлов можно задать свои правила доступа.

По умолчанию у любой группы worker-узлов, новой или созданной ранее, используется группа `<ИМЯ_КЛАСТЕРА>-minion`, которая разрешает весь трафик. При назначении пользовательской группы безопасности сервис Managed Containers автоматически заменяет ее на служебную группу безопасности. Служебная группа находится в [сервисном проекте](../cluster-generations#mk8s-cluster-generations-service-projects), и ее нельзя просмотреть или отредактировать из списка групп вашего проекта.

Служебная группа разрешает только входящий трафик типа IPv4 по протоколу TCP на порт 10250 из группы безопасности master-узлов. Благодаря этому master-узлы могут обращаться к kubelet на worker-узлах. Так как группы безопасности работают по [принципу](../../../../networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-secgroups) «все, что не разрешено, запрещено», после замены будет разрешен только трафик, который открыт служебной или пользовательскими группами. Так как ранее группа `<ИМЯ_КЛАСТЕРА>-minion`, наоборот, разрешала весь трафик, то после назначения пользовательской группы трафик вашего приложения может быть заблокирован. Перед назначением пользовательской группы [добавьте](../../../../networks/vnet/instructions/secgroups#vnet-secgroups-add-rule) в нее [рекомендуемые правила доступа](#mk8s-network-sg-recommended-rules), которые нужны вашим приложениям.

Если вы [отвяжете](../../instructions/manage-node-group#mk8s-manage-node-group-security-groups-unassign) от группы узлов последнюю пользовательскую группу безопасности, служебная группа автоматически заменится на группу `<ИМЯ_КЛАСТЕРА>-minion`.

### Рекомендуемые правила доступа для групп безопасности {params[number=1.5.4;position=prefix;anchor=mk8s-network-sg-recommended-rules]}

Чтобы узлы оставались работоспособными после замены служебной группы, добавьте в пользовательскую группу безопасности правила из таблицы ниже. Набор правил может меняться.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 28.5714%;">
<col style="width: 42.8572%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Направление</th>
<th class="tableblock halign-left valign-top"> Протокол и порты</th>
<th class="tableblock halign-left valign-top"> Источник или получатель</th>
<th class="tableblock halign-left valign-top"> Назначение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Входящий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Любой, все порты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Сеть подов кластера</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Взаимодействие подов между собой</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Входящий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Любой, все порты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Сама эта группа безопасности</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Взаимодействие узлов группы между собой</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Входящий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> TCP, все порты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Сеть системных подов (`172.31.250.0/22`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Входящий TCP-трафик от системных подов master-узлов</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Входящий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ICMP</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Сеть системных подов (`172.31.250.0/22`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Определение максимального размера пакета (PMTUD) для входящих соединений</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Входящий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ICMP</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Подсеть кластера</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Определение максимального размера пакета (PMTUD) для входящих соединений</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Исходящий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Любой, все порты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Сеть подов кластера</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Взаимодействие подов между собой</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Исходящий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Любой, все порты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Сеть системных подов (`172.31.250.0/22`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Взаимодействие с системными подами</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Исходящий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Любой, все порты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Подсеть кластера</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Доступ к узлам кластера</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Исходящий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> TCP, 5010</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Любой адрес (`0.0.0.0/0`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Доступ к внутреннему реестру образов</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Входящий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> TCP, UDP, 30000–32767</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Подсеть балансировщика нагрузки</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Работа сервисов NodePort и проверки доступности (health checks) балансировщиков нагрузки. Правила нужны, только если вы используете сервисы NodePort</p></td>
</tr>
</tbody>
</table>

## Смотрите также {params[number=1.6;position=prefix;anchor=mk8s-network-see-also]}

- [Обзор сервиса Managed Containers](../about#mk8s-about).
- [Архитектура сервиса Managed Containers](../architecture#mk8s-architecture).
- [Хранилище в кластере](../storage#mk8s-storage).