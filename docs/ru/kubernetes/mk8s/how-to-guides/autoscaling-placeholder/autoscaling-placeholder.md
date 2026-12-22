# Резервирование узлов в группе {params[number=1;position=prefix;anchor=mk8s-autoscaling-placeholder]}


Когда в кластере заканчиваются ресурсы, [агент автоматического масштабирования (Cluster Autoscaler)](/ru/kubernetes/mk8s/concepts/cluster-autoscaler) создает новый узел и добавляет его в кластер. Это занимает 4–7 минут, в течение которых ваше приложение может быть перегружено трафиком.

Чтобы сократить время масштабирования, настройте предварительное выделение ресурсов (overprovisioning). Это позволит зарезервировать ресурсы на узлах в ожидании задач с высоким приоритетом.

<details>
<summary>Механизм предварительного выделения ресурсов</summary>


1. Создается объект [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) с низким приоритетом.
1. Автоматически запускаются резервные поды, используя ресурсы на узлах.
1. Когда появляются поды с высоким приоритетом, они вымещают с узлов поды с низким приоритетом.
1. Агент автоматического масштабирования запрашивает дополнительные узлы для обработки вытесненных подов с низким приоритетом.
</details>

Далее будет показано, как в конфигурацию кластера добавить настройку предварительного выделения ресурсов. В этом примере настройка будет описана в отдельном файле и применена с помощью `kubectl`. 

<info>


Если вы используете Helm, Kustomize или другие конфигурационные менеджеры, то последовательность действий и команды для применения настроек будут отличаться.

</info>

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mk8s-autoscaling-placeholder-prepare]}




1. [Создайте](/ru/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) кластер актуальной версии, если это еще не сделано.
1. [Установите и настройте](../../connect/kubectl#mk8s-kubectl) `kubectl`, если это еще не сделано.
1. [Подключитесь](../../connect/kubectl#mk8s-kubectl-check-connection) к кластеру при помощи `kubectl`.
1. Подготовьте данные о CPU и RAM масштабируемого узла:
   
   1. В терминале с сессией подключения к кластеру выполните команду:

      ```console
      kubectl get nodes -o wide
      ```
      
      В ответе вернется список узлов кластера. Сохраните имя worker-узла.

   1. Получите подробное описание worker-узла. Выполните команду:

      ```console
      kubectl describe node <ИМЯ_WORKER-УЗЛА>
      ```
      
      В ответе вернется подробное описание узла. В параметре `Allocatable` найдите значения `cpu` и `memory`. Сохраните эти значения. В этом примере используются значения `cpu: 940m` и `memory: 1454740Ki`.

## 1. Настройте добавление пустого пода в кластер {params[number=1.2;position=prefix;anchor=mk8s-autoscaling-placeholder-set]}

1. Создайте файл `placeholder.yaml` на вашем компьютере.
1. Добавьте в него содержимое и сохраните:

   ```yaml

   apiVersion: scheduling.k8s.io/v1
   kind: PriorityClass
   metadata:
     name: overprovisioning
   value: -10
   globalDefault: false
   description: "Priority class used by overprovisioning."

   ---
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: overprovisioning
     namespace: default
   spec:
     replicas: 1
     selector:
       matchLabels:
         run: overprovisioning
     template:
       metadata:
         labels:
           run: overprovisioning
       spec:
         priorityClassName: overprovisioning
         terminationGracePeriodSeconds: 0
         containers:
           - name: reserve-resources
             image: registry.k8s.io/pause:3.9
             resources:
               requests:
                 cpu: 940m
                 memory: 1454740Ki
               limits:
                 cpu: 940m
                 memory: 1454740Ki
   ```

   Здесь:

   - `PriorityClass`: определяет приоритет подов. `value: -10` назначает низкий приоритет добавляемому поду. Когда поды с более высоким приоритетом станут доступными, они будут размещаться на узлах, вытесняя поды с низким приоритетом.
   - `Deployment`: обеспечивает развертывание подов, которые создают резервные ресурсы.
   - `cpu`: в этом параметре для блоков `requests` и `limits` укажите одинаковые значения CPU для шаблона worker-узла, которые вы получили ранее. В этом примере `940m`.
   - `memory`: в этом параметре для блоков `requests` и `limits` укажите одинаковые значения RAM для шаблона worker-узла, которые вы получили ранее. В этом примере `1454740Ki`.

1. Откройте терминал и перейдите в директорию, где вы сохранили файл `placeholder.yaml`.  
1. Выполните команду:

   ```console
   kubectl apply -f placeholder.yaml
   ```

   Если команда будет выполнена успешно, в ответе вернется подтверждение создания `PriorityClass` и `Deployment`.  

## 2. Проверьте применение настроек {params[number=1.3;position=prefix;anchor=mk8s-autoscaling-placeholder-check]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes** → **Кластеры Kubernetes**.
1. Нажмите на название нужного кластера.
1. Перейдите на вкладку **Ресурсы кластера**.
1. Раскройте список **Поды** и убедитесь, что в списке добавлен под `overprovisioning` со статусом `Running`.

## Удалите неиспользуемые ресурсы {params[number=1.4;position=prefix;anchor=mk8s-autoscaling-placeholder-delete]}


Работающий кластер тарифицируется и потребляет вычислительные ресурсы. Если вы создали кластер в тестовых целях и он вам больше не нужен:

- [остановите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) его, чтобы воспользоваться им позже;
- [удалите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) его навсегда.