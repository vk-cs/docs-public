# Подключение дисков LL NVMe к worker-узлам {params[number=1;position=prefix;anchor=mk8s-llnvme-disks]}

[LL NVMe](../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types) (Low Latency NVMe) — [локальные диски с быстрым откликом](../../../../computing/iaas/concepts/data-storage/volume-sla#iaas-volume-sla-llnvme), которые доступны на платформе VK Cloud в высокопроизводительных конфигурациях по запросу через [техническую поддержку](/ru/contacts). Среди всех дисков на платформе VK Cloud они отличаются наименьшей задержкой: их гарантированное время отклика составляет не более 0,5 мс. В отличие от других дисков на платформе VK Cloud, диск LL NVMe является локальным, т.е. базируется на том же гипервизоре, что и ВМ, к которой он подключен.

 
## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mk8s-llnvme-disks-prepare]}

1. Обратитесь в [техническую поддержку](/ru/contacts), чтобы получить доступ к конфигурации для подключения диска LL NVMe к worker-узлам, которая включает в себя:
   
   - тип диска: `ef-nvme`;
   - [шаблон конфигурации ВМ](../../../../computing/iaas/concepts/vm/flavor#iaas-flavor) для группы узлов на основе этого типа диска.
   
    Дождитесь доступа к этой конфигурации, прежде чем переходить к следующим шагам.




1. [Создайте](/ru/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) кластер актуальной версии, если это еще не сделано.

1. В личном кабинете VK Cloud [добавьте](../../instructions/manage-node-group#mk8s-manage-node-group-add-group) группу узлов с ВМ на основе конфигурации для LL NVMe:

   - **Категория виртуальной машины**: `ВМ с локальными дисками`.
   - **Тип Node-узлов**: шаблон конфигурации ВМ для диска Low Latency NVMe (в названии такого шаблона будет `NVME`).
   - Другие настройки оставьте без изменений.

1. [Установите и настройте](../../connect/kubectl#mk8s-kubectl) `kubectl`, если это еще не сделано.
1. [Подключитесь](../../connect/kubectl#mk8s-kubectl-connect) к кластеру при помощи `kubectl`.

## 1. Добавьте класс хранения (StorageClass) для дисков LL NVMe {params[number=1.2;position=prefix;anchor=mk8s-llnvme-disks-nvme-storageclass]}

1. Создайте файл манифеста для `StorageClass`, например `csi-ef-nvme.yaml`, и добавьте в него следующее содержимое:

   ```yaml
   apiVersion: storage.k8s.io/v1
   kind: StorageClass
   metadata:
     name: csi-ef-nvme
   parameters:
     type: ef-nvme
     localToNode: "true"
   provisioner: cinder.csi.openstack.org
   allowVolumeExpansion: true
   reclaimPolicy: Delete
   volumeBindingMode: WaitForFirstConsumer
   ```
   Здесь:
   - `type: ef-nvme` описывает тип диска LL NVMe. 
   - `volumeBindingMode: WaitForFirstConsumer` позволяет отложить создание и привязку [постоянного тома](../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs) (persistent volume) до момента, когда будет создан под, использующий [Persistent Volume Claim](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#introduction). Это нужно, чтобы Kubernetes создал диск после того, как под будет запланирован на узел.

      Подробнее о настройках привязки томов в [официальной документации Kubernetes](https://kubernetes.io/docs/concepts/storage/storage-classes/#volume-binding-mode). 
   - `localToNode: "true"` обеспечивает размещение дисков на тех же гипервизорах, что и ВМ, к которым они будут привязаны.

1. Примените созданный манифест в кластере:

   ```console
   kubectl apply -f csi-ef-nvme.yaml
   ```

## 2. Создайте приложение {params[number=1.3;position=prefix;anchor=mk8s-llnvme-disks-nvme-app]}

Чтобы изучить процесс подключения дисков LL NVMe к worker-узлам, запустите тестовое приложение `coffee`.

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Добавьте](../../instructions/manage-node-group#mk8s-manage-node-group-labels-taints) метку `disktype: ef-nvme` для ранее созданной группы узлов, чтобы обеспечить размещение пода на узлах с дисками LL NVMe:

   - **Key**: `disktype`.
   - **Value**: `ef-nvme`.
   - Другие настройки оставьте без изменений.
   
   <warn>

   
   Последующее перемещение пода на другой узел может привести к миграции диска и временной деградации производительности. При настройке рабочих нагрузок старайтесь избегать перемещения подов с дисками LL NVMe между узлами, чтобы сохранить стабильную производительность.
   

   </warn>

1. Создайте файл манифеста:

   <details>
   <summary>coffee.yaml</summary>


   ```yaml
   apiVersion: v1
   kind: Namespace
   metadata:
     name: example-app
   ---
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: coffee-pvc
     namespace: example-app
   spec:
     accessModes:
       - ReadWriteOnce
     resources:
       requests:
         storage: 1Gi
     storageClassName: "csi-ef-nvme"
   ---
   apiVersion: apps/v1
   kind: StatefulSet
   metadata:
     name: coffee
     namespace: example-app
   spec:
     replicas: 1
     selector:
       matchLabels:
         app: coffee
     template:
       metadata:
         labels:
           app: coffee
       spec:
         nodeSelector:
           disktype: ef-nvme
         volumes:
           - name: coffee-volume
             persistentVolumeClaim:
               claimName: coffee-pvc
         initContainers:
           - name: write-html-for-nginx
             image: busybox
             volumeMounts:
               - name: coffee-volume
                 mountPath: /usr/share/nginx/html
             command: ["/bin/sh", "-c"]
             args:
               [
                 'echo "The coffee pod says Hello World to everyone! This file is located on NVMe volume." > /usr/share/nginx/html/index.html',
               ]
         containers:
           - name: coffee
             image: nginxdemos/nginx-hello
             volumeMounts:
               - name: coffee-volume
                 mountPath: /usr/share/nginx/html
             ports:
               - containerPort: 8080
   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: coffee-svc
     namespace: example-app
   spec:
     type: LoadBalancer
     ports:
       - port: 80
         targetPort: 8080
         protocol: TCP
         name: http
     selector:
       app: coffee
   ```
   
   
   </details>

1. Создайте необходимые ресурсы Kubernetes на основе манифеста:

   ```console
   kubectl apply -f coffee.yaml
   ```

   Все необходимые для работы приложения ресурсы Kubernetes будут помещены в отдельное пространство имен (namespace) `example-app`.

1. Убедитесь, что созданный диск связан с постоянным томом на основе манифеста для `StorageClass`:

   1. Найдите созданный для приложения постоянный том:

      ```console
      kubectl get pv -n example-app
      ```

   1. В выведенной таблице найдите идентификатор постоянного тома, для которого в столбце `CLAIM` указано `example-app/coffee-pvc`, а в столбце `STORAGECLASS` — `csi-ef-nvme`:

      ```text
      NAME                                       ...   STATUS   CLAIM                    STORAGECLASS   ...
      ...                                        ...   ...      ...                      ...            ...
      <ID_ПОСТОЯННОГО_ТОМА>           ...   Bound    example-app/coffee-pvc   csi-ef-nvme    ...
      ```

## Удалите неиспользуемые ресурсы {params[number=1.4;position=prefix;anchor=mk8s-llnvme-disks-delete]}

Работающий кластер тарифицируется и потребляет вычислительные ресурсы. Если ресурсы Kubernetes, созданные для проверки работы дисков LL NVMe, вам больше не нужны, удалите их:

1. Удалите созданное пространство имен `example-app` и связанные с ним ресурсы:

   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   
   ```console
   kubectl delete ns example-app
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   
   ```console
   kubectl delete ns example-app; `
   ```
   
   
   </tabpanel>
   </tabs>

1. [Удалите](../../concepts/storage#mk8s-storage-reclaim-policies) созданный постоянный том.


1. [Остановите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) созданный кластер, чтобы воспользоваться им позже, или [удалите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) его навсегда.