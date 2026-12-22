# Просмотр логов агента автоматического масштабирования {params[number=1;position=prefix;anchor=mk8s-autoscaler-logs]}

[Агент автоматического масштабирования](../../concepts/cluster-autoscaler#mk8s-cluster-autoscaler) кластера Kubernetes (Cluster Autoscaler) отслеживает нагрузку на worker-узлы кластера, при необходимости уменьшая или увеличивая их количество. Вы можете просматривать логи [автоматического масштабирования](../../concepts/scale#mk8s-scale-autoscaling) для диагностики проблем.

Подробнее об агенте автоматического масштабирования и работе с ним в [официальной документации](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/FAQ.md) Cluster Autoscaler. 

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mk8s-autoscaler-logs-prepare]}




1. [Создайте](/ru/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) кластер актуальной версии, если это еще не сделано.
1. [Установите и настройте](../../connect/kubectl#mk8s-kubectl) `kubectl`, если это еще не сделано.
1. [Подключитесь](../../connect/kubectl#mk8s-kubectl-check-connection) к кластеру при помощи `kubectl`.

## 1. Определите имя пода агента автоматического масштабирования {params[number=1.2;position=prefix;anchor=mk8s-autoscaler-logs-review]}

Имя пода агента автоматического масштабирования, как правило, начинается с `cluster-autoscaler`. Чтобы определить его, воспользуйтесь одним из способов:

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>kubectl</tab>
</tablist>
<tabpanel>



[Просмотрите](../../instructions/manage-resources#mk8s-manage-resources-view-resources) список подов кластера в личном кабинете VK Cloud.

</tabpanel>
<tabpanel>



Просмотрите список подов в пространстве `kube-system` с помощью команды:

```console
kubectl get pods -n kube-system | grep cluster-autoscaler
```

</tabpanel>
</tabs>

## 2. Просмотрите логи пода агента автоматического масштабирования {params[number=1.3;position=prefix;anchor=mk8s-autoscaler-logs-autoscaling-agent]}

Выполните команду: 

```console
kubectl logs <ИМЯ_ПОДА> -n kube-system
```
   
Чтобы следить за логами в режиме реального времени, добавьте опцию `-f` перед именем пода:

```console
kubectl logs -f <ИМЯ_ПОДА> -n kube-system
```

## 3. Просмотрите события кластера {params[number=1.4;position=prefix;anchor=mk8s-autoscaler-logs-cluster-events]}

1. Получите информацию о событиях, происходящих в кластере:

   ```console
   kubectl get events -n kube-system
   ```

1. Отфильтруйте события по имени пода агента автоматического масштабирования (как правило, имя пода содержит `cluster-autoscaler`):

   ```console
   kubectl get events -n kube-system | grep cluster-autoscaler
   ```

Подробнее о работе с событиями в [официальной документации Kubernetes](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_events/).

## Удалите неиспользуемые ресурсы {params[number=1.5;position=prefix;anchor=mk8s-autoscaler-logs-delete]}


Работающий кластер тарифицируется и потребляет вычислительные ресурсы. Если вы создали кластер в тестовых целях и он вам больше не нужен:

- [остановите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) его, чтобы воспользоваться им позже;
- [удалите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) его навсегда.