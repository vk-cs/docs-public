# Резервное копирование вручную {params[number=1;position=prefix;anchor=k8s-velero-backup]}


Используйте инструмент [Velero](https://velero.io/docs/main/), чтобы вручную создавать резервные копии данных кластера и восстанавливать их.








## Подготовительные шаги {params[number=1.1;position=prefix;anchor=k8s-velero-backup-prepare]}






1. [Создайте](/ru/kubernetes/k8s/instructions/create-cluster/create-webui#k8s-create-webui) кластер Kubernetes актуальной версии, если это еще не сделано.

   Разместите в зоне доступности `ME1` одну или несколько групп worker-узлов. Остальные параметры кластера выберите на свое усмотрение.
1. [Убедитесь](../../../connect/kubectl#k8s-kubectl), что вы можете подключиться к кластеру с помощью `kubectl`.
1. [Установите и настройте](../../../install-tools/velero#k8s-velero) Velero, если это еще не сделано.
1. [Установите](/ru/tools-for-using-services/cli/openstack-cli#tools-cli-openstack) OpenStack CLI, если это еще не сделано. Убедитесь, что вы можете авторизоваться в облаке с его помощью.
   








## 1. Создайте приложение {params[number=1.2;position=prefix;anchor=k8s-velero-backup-create-app]}





Чтобы познакомиться с созданием резервной копии и восстановлением из нее, создайте демоприложение `coffee`. К этому приложению будет подключен постоянный том (persistent volume).

1. Создайте файл манифеста с указанием [класса хранения](../../../concepts/storage#k8s-storage-storage-classes) в зоне доступности, где расположена ваша группа worker-узлов:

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
     storageClassName: "<КЛАСС_ХРАНЕНИЯ>"
   ---
   apiVersion: apps/v1
   kind: Deployment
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
                 'echo "The coffee pod says Hello World to everyone! This file is located on the dynamically claimed Cinder ReadWriteOnce persistent volume." > /usr/share/nginx/html/index.html',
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

1. Примените манифест в кластере:

   ```console
   kubectl apply -f coffee.yaml
   ```

   Манифест создаст все необходимые для работы приложения ресурсы Kubernetes в пространстве имен `example-app`.

1. Убедитесь, что создан диск для постоянного тома:

    1. Найдите созданный для приложения постоянный том:

       ```console
       kubectl get pv -n example-app
       ```

       В выводе найдите идентификатор постоянного тома, у которого в столбце `CLAIM` указано `example-app/coffee-pvc`.
       Пример вывода команды:

       ```text
       NAME                    ...   STATUS   CLAIM                    ...
       ...                     ...   ...      ...                      ...
       <ID_ПОСТОЯННОГО_ТОМА>   ...   Bound    example-app/coffee-pvc   ...
       ```

    1. Получите идентификатор диска для созданного постоянного тома:

       ```console
       kubectl describe pv <ID_ПОСТОЯННОГО_ТОМА> -n example-app
       ```

       В выводе команды будет содержаться идентификатор диска в параметре `VolumeHandle`.
       Пример вывода:

       ```text
       ...
       Source:
           Type:          CSI (a Container Storage Interface (CSI) volume source)
           Driver:        cinder.csi.openstack.org
           FSType:        ...
           VolumeHandle:  <ID_ДИСКА>
           ...
       ```

    1. Получите подробную информацию о диске с таким идентификатором, используя OpenStack CLI:

       ```console
       openstack volume show <ID_ДИСКА> --fit-width
       ```

1. Дождитесь, когда балансировщику будет назначен [Floating IP-адрес](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip).

   Периодически проверяйте статус балансировщика:

   ```console
   kubectl get svc -n example-app
   ```

   В столбце `EXTERNAL-IP` должен появиться Floating IP-адрес, назначенный балансировщику.

1. Убедитесь, что NGINX отвечает на запросы:

   ```console
   curl <FLOATING_IP_АДРЕС_БАЛАНСИРОВЩИКА>
   ```

   Ожидаемый вывод:

   ```text
   The coffee pod says Hello World to everyone! This file is located on the dynamically claimed Cinder ReadWriteOnce persistent volume.
   ```






## 2. Создайте резервную копию приложения {params[number=1.3;position=prefix;anchor=k8s-velero-backup-create]}






1. Создайте ручную резервную копию всего пространства имен `example-app`, в котором находятся нужные для работы приложения ресурсы:

   ```console
   velero backup create coffee-backup --include-namespaces example-app
   ```

1. Загрузите детальную информацию о резервной копии:

   ```console
   velero backup describe coffee-backup
   ```

   <warn>

   
   Время жизни резервной копии по умолчанию – 720 часов. По истечении этого времени резервная копия будет удалена.
   

   </warn>

1. (Опционально) Посмотрите логи операции резервного копирования:

   ```console
   velero backup logs coffee-backup
   ```

1. (Опционально) [Настройте](../../../how-to-guides/velero/backup-schedule#k8s-backup-schedule) расписание для автоматического создания резервных копий.
   





## 3. Восстановите приложение из резервной копии {params[number=1.4;position=prefix;anchor=k8s-velero-backup-restore]}







1. Имитируйте отказ приложения. Для этого удалите пространство имен `example-app`, в котором находятся ресурсы, необходимые для работы приложения:

   ```console
   kubectl delete ns example-app
   ```

1. Восстановите ресурсы из резервной копии, которая была создана ранее:

   ```console
   velero restore create --from-backup coffee-backup
   ```

   Данные будут восстановлены в том же кластере, в котором было выполнено резервное копирование. Если нужно восстановить данные в новый кластер:

    1. [Создайте](../../../instructions/create-cluster/create-webui#k8s-create-webui) кластер.
    1. [Установите Velero](../../../install-tools/velero#k8s-velero) в кластер.
    1. Выполните приведенную выше команду.
       

1. Дождитесь, когда балансировщику будет назначен [Floating IP-адрес](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip).

   Периодически проверяйте статус балансировщика:

   ```console
   kubectl get svc -n example-app
   ```

   В столбце `EXTERNAL-IP` должен появиться Floating IP-адрес, назначенный балансировщику.

1. Убедитесь, что NGINX отвечает на запросы:

   ```console
   curl <FLOATING_IP_АДРЕС_БАЛАНСИРОВЩИКА>
   ```

   Ожидаемый вывод:

   ```text
   The coffee pod says Hello World to everyone! This file is located on the dynamically claimed Cinder ReadWriteOnce persistent volume.
   ```




## Удалите неиспользуемые ресурсы {params[number=1.5;position=prefix;anchor=k8s-velero-backup-delete]}








Работающий кластер тарифицируется и потребляет вычислительные ресурсы.
Если инструмент Velero и ресурсы Kubernetes, созданные для проверки резервного копирования, вам больше не нужны, удалите их:

1. Удалите созданное пространство имен `example-app` и связанные с ним ресурсы, а также созданную резервную копию:

   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   kubectl delete ns example-app
   velero backup delete coffee-backup

   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   kubectl delete ns example-app; `
   velero backup delete coffee-backup
   ```

   
   
   </tabpanel>
   </tabs>

1. Удалите Velero:

   ```console
   velero uninstall
   ```

1. [Удалите](/ru/storage/s3/instructions/objects/manage-object#s3-instructions-manage-object-delete) резервные копии из бакета, который использовался Velero.

   При необходимости также [удалите сам бакет](/ru/storage/s3/instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete).
   


1. [Остановите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) созданный кластер, чтобы воспользоваться им позже, или [удалите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) его навсегда.


