# Резервное копирование по расписанию {params[number=1;position=prefix;anchor=mk8s-backup-schedule-managed]}

Используйте аддон [Velero](../../../concepts/addons-and-settings/addons#mk8s-addons-velero), чтобы настраивать резервное копирование кластеров по заданному расписанию в формате [cron](https://crontab.guru/every-1-minute) и восстанавливать кластер на основании этого расписания.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mk8s-backup-schedule-managed-prepare]}




1. [Создайте](/ru/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) кластер актуальной версии, если это еще не сделано.
1. [Убедитесь](../../../connect/kubectl#mk8s-kubectl), что вы можете подключиться к кластеру с помощью `kubectl`.
1. [Установите аддон Velero](../../../instructions/addons/advanced-installation/install-advanced-velero#mk8s-install-advanced-velero), если это еще не сделано.

## 1. Создайте приложение {params[number=1.2;position=prefix;anchor=mk8s-velero-backup-schedule-managed-create-app]}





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






## 2. Создайте расписание резервного копирования {params[number=1.3;position=prefix;anchor=mk8s-backup-schedule-managed-create-schedule]}

1. Создайте манифест `coffee-schedule.yaml`:

   ```bash
   apiVersion: velero.io/v1
   kind: Schedule
   metadata:
     name: coffee-schedule
     namespace: velero
   spec:
     schedule: "*/10 * * * *"
     template:
       includedNamespaces:
         - example-app
   ```

   Здесь:

   - `coffee-schedule` — название расписания, по которому вы сможете в дальнейшем найти его в списке расписаний резервного копирования. 
   - `velero` — пространство имен кластера, для которого вы настраиваете расписание.

      <details>
      <summary>Как в резервном копировании использовать несколько пространств имен</summary>

   
      Укажите необходимые пространства имен в блоке `includedNamespaces`. Пример:
      
      ```yaml
      includedNamespaces:
        - example-app
        - another-namespace
        - logging
      ```
   
      
      </details>

      <details>
      <summary>Как из резервного копирования исключить определенные пространства имен</summary>

   
      Добавьте блок `excludedNamespaces` и укажите в нем необходимые пространства имен. Пример:
   
      ```yaml
      excludedNamespaces:
       - example-app-test
      ```
   
      
      </details>
   
   - `schedule` — параметр, который задает время создания резервных копий в формате [cron](https://crontab.guru/every-1-minute), например `*/10 * * * *` — каждые 10 минут. Каждый символ отвечает за конкретное значение времени.
    
      <details>
      <summary>Как задать время создания резервных копий</summary>
  
      
      ```txt
      ┌───────────── минуты (0 - 59)
      │ ┌───────────── часы (0 - 23)
      │ │ ┌───────────── день месяца (1 - 31)
      │ │ │ ┌───────────── месяц (1 - 12)
      │ │ │ │ ┌───────────── день недели (0 - 6) — от воскресенья до субботы; 7 — тоже воскресенье в некоторых системах
      │ │ │ │ │                                   
      │ │ │ │ │
      │ │ │ │ │
      * * * * *
      ```
      
      </details> 

1. Примените манифест в кластере: 

   ```console
   kubectl apply -f coffee-schedule.yaml
   ```

В результате работы такого расписания резервные копии будут создаваться каждые 10 минут. Название каждой резервной копии будет в формате `<НАЗВАНИЕ_РАСПИСАНИЯ>-<TIMESTAMP>`, где `<TIMESTAMP>` — время ее создания. Пример названия: `daily-backup-20260805070000`.

Время жизни резервной копии по умолчанию — 72 часа. По истечении этого времени резервная копия будет удалена.

## 3. Просмотрите созданное расписание {params[number=1.4;position=prefix;anchor=mk8s-backup-schedule-managed-view-schedule]}

Проверьте параметры созданного расписания с помощью команды:

```bash
kubectl -n velero describe schedule coffee-schedule
```

Пример вывода команды:

```text
Name:         coffee-schedule
Namespace:    velero
Labels:       <none>
Annotations:  <none>
API Version:  velero.io/v1
Kind:         Schedule
Metadata:
  Creation Timestamp:  2026-08-03T09:25:46Z
  Generation:          2
  Resource Version:    19702
  UID:                 b77cc369-5430-48d0-831c-df057b5e0277
Spec:
  Schedule:          */10 * * * *
  Skip Immediately:  false
  Template:
    Included Namespaces:
      example-app
Status:
  Phase:  Enabled
Events:   <none>
```

## 4. Выполните восстановление данных из копии, созданной по расписанию {params[number=1.5;position=prefix;anchor=mk8s-backup-schedule-managed-perform-backup]}

1. Создайте манифест `coffee-schedule-restore.yaml`:

   ```yaml
   apiVersion: velero.io/v1
   kind: Restore
   metadata:
     name: coffee-schedule-restore
     namespace: velero
   spec:
     scheduleName: coffee-schedule
   ```

1. Примените манифест в кластере: 

   ```console
   kubectl apply -f coffee-schedule-restore.yaml
   ```

## Удалите неиспользуемые ресурсы {params[number=1.6;position=prefix;anchor=mk8s-backup-schedule-managed-delete]}









Работающий кластер тарифицируется и потребляет вычислительные ресурсы. Если ресурсы Kubernetes, созданные для проверки резервного копирования с помощью аддона Velero, вам больше не нужны, удалите их:

1. Удалите созданное пространство имен `example-app` и связанные с ним ресурсы, а также созданную резервную копию:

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

1. (Опционально) Удалите пространство имен `velero`. Для этого:

   1. [Удалите](../../../instructions/addons/manage-addons#k8s-manage-addons-delete) созданные экземпляры ресурсов, относящиеся к Custom Resource Definitions (CRD) аддона.
   1. Выполните команду:

      <tabs>
      <tablist>
      <tab>Linux/macOS</tab>
      <tab>Windows</tab>
      </tablist>
      <tabpanel>
      
      
      ```console
      kubectl delete ns velero
      ```
      
      
      </tabpanel>
      <tabpanel>
      
      
      ```console
      kubectl delete ns velero; `
      ```
      
      
      </tabpanel>
      </tabs>

1. [Удалите](/ru/storage/s3/instructions/objects/manage-object#s3-instructions-manage-object-delete) резервные копии из бакета, который использовался аддоном Velero.

   При необходимости также [удалите сам бакет](/ru/storage/s3/instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete).


1. [Остановите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) созданный кластер, чтобы воспользоваться им позже, или [удалите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) его навсегда.

