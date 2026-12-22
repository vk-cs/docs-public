# Перенос рабочей нагрузки после миграции ресурсов {params[number=1;position=prefix;anchor=k8s-post-migration]}

Это руководство поможет вам завершить перенос своей рабочей нагрузки (workload) после того, как сотрудники VK Cloud завершат [работы по миграции](/ru/kubernetes/k8s/concepts/az-migration#k8s-az-migration) ресурсов кластера между [зонами доступности](/ru/start/concepts/architecture#architecture-az). Вы выполните следующие шаги:

1. Определите, зависит ли ваша рабочая нагрузка (workload) от старой зоны доступности, так как в таком случае метаданные вашей рабочей нагрузки продолжат ссылаться на нее.
1. Адаптируете рабочую нагрузку на уже смигрированных группах worker-узлов под новую зону доступности.
1. Перенесете [stateful-нагрузку](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) на новые [PVC](/ru/kubernetes/k8s/reference/pvs-and-pvcs#k8s-pvs-and-pvcs).
1. Если привязка к зоне доступности была установлена в helm-чартах или при настройке аддонов, обновите эти значения на новую зону доступности.



<warn>


Проводите миграцию на остановленной рабочей нагрузке, чтобы избежать потери данных. При необходимости останавливайте и запускайте нагрузку поэтапно в соответствии с шагами миграции.

</warn>











## Подготовительные шаги {params[number=1.1;position=prefix;anchor=k8s-post-migration-prepare]}

1. Перейдите в кластер Kubernetes, ресурсы которого были перенесены на другую зону доступности.



1. [Установите и настройте](../../../connect/kubectl#mk8s-kubectl) `kubectl`, если это еще не сделано.
1. [Подключитесь](../../../connect/kubectl#mk8s-kubectl-check-connection) к кластеру при помощи `kubectl`.
1. (Опционально) [Установите](https://github.com/stackitcloud/rename-pvc) утилиту для переименования PVC `rename-pvc`.










## 1. Определите зависимость рабочей нагрузки от зоны доступности {params[number=1.2;position=prefix;anchor=k8s-post-migration-check]}

Определите, повлияет ли миграция на рабочую нагрузку ([workload](https://kubernetes.io/docs/concepts/workloads/)) ваших кластеров. Для этого узнайте, указана ли зона доступности:





- в [правилах планирования](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/) пода:
   - в параметрах `nodeAffinity`, `topologySpreadConstraints` или `nodeSelector`;
     
   - в [метках](/ru/kubernetes/k8s/reference/labels-and-taints#k8s-labels-and-taints) `topology.kubernetes.io/zone`,`failure-domain.beta.kubernetes.io/zone` и `topology.cinder.csi.openstack.org/zone`.
  
- в [классе хранения](/ru/kubernetes/k8s/concepts/storage#k8s-storage-storage-classes) (`StorageClass`) для подов [StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/).
     
Если зона доступности не указана, миграция на другую зону доступности никак не повлияет на вашу рабочую нагрузку и дополнительных действий по переносу от вас не потребуется.









## 2. Обновите конфигурации смигрированных групп узлов {params[number=1.3;position=prefix;anchor=k8s-post-migration-update]}

1. Дождитесь окончания работ по миграции ресурсов со стороны VK Cloud.

   Узлы смигрированных групп worker-узлов (то есть тех, которые были созданы до миграции) будут иметь следующие [метки](/ru/kubernetes/k8s/reference/labels-and-taints#k8s-labels-and-taints), указывающие на старую зону доступности:

    - `topology.kubernetes.io/zone`,
    - `failure-domain.beta.kubernetes.io/zone`.

   Эти метки необходимо обновить, так как сам узел физически будет находиться уже в новой зоне доступности.

   Метку `topology.cinder.csi.openstack.org/zone` обновлять не нужно: в ней новая зона доступности будет установлена для узлов, созданных как до, так и после миграции.

1. Обновите зоны доступности в метках:

   <tabs>
   <tablist>
   <tab>Для отдельных узлов</tab>
   <tab>Для всех узлов</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
      kubectl label node ≠ \
          topology.kubernetes.io/zone=<НОВАЯ_ЗОНА_ДОСТУПНОСТИ> \
          failure-domain.beta.kubernetes.io/zone=<НОВАЯ_ЗОНА_ДОСТУПНОСТИ> \
          --overwrite
   ```

   Здесь `<НОВАЯ_ЗОНА_ДОСТУПНОСТИ>` — зона доступности после миграции.

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
      kubectl label nodes -l topology.kubernetes.io/zone=<СТАРАЯ_ЗОНА_ДОСТУПНОСТИ>,failure-domain.beta.kubernetes.io/zone=<СТАРАЯ_ЗОНА_ДОСТУПНОСТИ> \
          topology.kubernetes.io/zone=<НОВАЯ_ЗОНА_ДОСТУПНОСТИ> \
          failure-domain.beta.kubernetes.io/zone=<НОВАЯ_ЗОНА_ДОСТУПНОСТИ> \
          --overwrite
   ```

   Здесь:

   - `<СТАРАЯ_ЗОНА_ДОСТУПНОСТИ>` — зона доступности до миграции;
   - `<НОВАЯ_ЗОНА_ДОСТУПНОСТИ>` — зона доступности после миграции.

   Новая зона доступности для обеих меток должна быть одна и та же.

   
   
   </tabpanel>
   </tabs>

## 3. Перенесите stateful-нагрузку на новый PVC {params[number=1.4;position=prefix;anchor=k8s-post-migration-stateful]}

Так как работы по [миграции ресурсов](/ru/kubernetes/k8s/concepts/az-migration#k8s-az-migration) со стороны VK Cloud уже завершены, диски, на которых расположены PV, уже физически изменили свою зону. Теперь вам нужно актуализировать их метаданные в кластере. 

Чтобы перенести stateful-нагрузку на PVC в новой зоне доступности,

1. [Подготовьте PVC](#k8s-post-migration-pvc-check).
1. [Перенесите нагрузку одним из предложенных способов](#k8s-post-migration-pvc).

### 3.1. Подготовьте PVC к переносу {params[number=1.4.1;position=prefix;anchor=k8s-post-migration-pvc-check]}






Чтобы предотвратить случайное удаление данных с PVC при переносе нагрузки:

1. Поменяйте [политику освобождения](../../../concepts/storage#mk8s-storage-reclaim-policies) (reclaim policy) PV на `Retain`:

   ```console
   pv_name=$(kubectl get pvc <ИМЯ_PVC> -n <ПРОСТРАНСТВО_ИМЕН_PVC> -o jsonpath='{.spec.volumeName}') 
   kubectl patch pv "$pv_name" -n <ПРОСТРАНСТВО_ИМЕН_PVC> -p '{"spec": {"persistentVolumeReclaimPolicy": "Retain"}}'
   ```

   Здесь:

    - `<ИМЯ_PVC>` — имя PVC, который вы хотите перенести.
    - `<ПРОСТРАНСТВО_ИМЕН_PVC>` — пространство имен, в котором PVC расположен.

1. [Клонируйте](../../../../../computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage-clone-volume) диск, связанный с PVC.

1. (Опционально) Сохраните старый PVC до окончания работ по миграции, переименовав его в `<ИМЯ_PVC>-old`, чтобы иметь возможность вернуться к нему при необходимости.

   Когда будете создавать новый PVC, используйте `<ИМЯ_PVC>` — так он получит имя оригинального смигрированного.

   Вы можете переименовать PVC вручную или с помощью утилиты `rename-pvc`. Пример команды для `rename-pvc`:

   ```console
   rename-pvc -n <ПРОСТРАНСТВО_ИМЕН_PVC> <СТАРОЕ_ИМЯ_PVC> <НОВОЕ_ИМЯ_PVC>
   ```








### 3.2. Выберите способ переноса {params[number=1.4.2;position=prefix;anchor=k8s-post-migration-pvc]}

Доступны несколько способов переноса PVC:

- с помощью снимка диска (через личный кабинет VK Cloud или через плагин Cinder CSI);
- с помощью утилиты `pv-migrate`;
- с помощью ID диска.

<tabs>
<tablist>
<tab>Снимок диска (личный кабинет)</tab>
<tab>Снимок диска (плагин Cinder CSI)</tab>
<tab>pv-migrate</tab>
<tab>ID диска</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Создайте снимок диска](../../../../../computing/iaas/instructions/volumes/volumes-snapshots#iaas-volumes-snapshots-create), связанного с PVC.
1. [Создайте новый диск](../../../../../computing/iaas/instructions/volumes/volumes-create#iaas-volumes-create) на основе этого снимка, указав следующие параметры:
    - **Источник**: снимок диска, созданный на предыдущем шаге;
    - **Зона доступности**: зона доступности, куда выполняется миграция.
    - Остальные параметры укажите по своему усмотрению.
1. Дождитесь создания диска и запомните его ID.
1. [Создайте](../../../instructions/manage-resources#mk8s-manage-resources-create-resources) PV, ссылающийся на ID созданного из снимка диска, и PVC на его основе:

   <details>
   <summary>Пример манифеста PV</summary>

   ```yaml
   apiVersion: v1
   kind: PersistentVolume
   metadata:
     name: <ИМЯ_PV> 
   spec:
     accessModes:
     - ReadWriteOnce 
     capacity:
       storage: <ОБЪЕМ_ХРАНИЛИЩА>
     claimRef:
       kind: PersistentVolumeClaim
       namespace: <ПРОСТРАНСТВО_ИМЕН_PVC>
       name: <ИМЯ_PVC>
     csi:
       driver: cinder.csi.openstack.org
       volumeHandle: <ID_ДИСКА>
     nodeAffinity:
       required:
         nodeSelectorTerms:
         - matchExpressions:
           - key: topology.cinder.csi.openstack.org/zone
             operator: In
             values:
             - <ЗОНА_ДОСТУПНОСТИ_ДИСКА>
     persistentVolumeReclaimPolicy: Retain
     storageClassName: <ИМЯ_КЛАССА_ХРАНЕНИЯ>
     volumeMode: Filesystem
   ```

   Здесь:

    - `<ИМЯ_PV>` — имя PV, на основе которого будет создан PVC.
    - `<ОБЪЕМ_ХРАНИЛИЩА>` — объем хранилища, которое предоставляет этот PV. Он должен совпадать с объемом диска.
    - `<ПРОСТРАНСТВО_ИМЕН_PVC>` — пространство имен, в котором PVC будет расположен.
    - `<ИМЯ_PVC>` — имя PVC, который будет создан на основе этого PV.
    - `<ID_ДИСКА>` — ID диска, созданного из снимка.
    - `<ЗОНА_ДОСТУПНОСТИ_ДИСКА>` — зона доступности, которую вы выбрали при создании диска из снимка.
    - `persistentVolumeReclaimPolicy` — политика освобождения PV, определенная в его классе хранения.
    - `<ИМЯ_КЛАССА_ХРАНЕНИЯ>` — имя класса хранения (StorageClass) для PV.

   
   </details>

   <details>
   <summary>Пример манифеста PVC</summary>


   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: <ИМЯ_PVC> 
     namespace: <ПРОСТРАНСТВО_ИМЕН_PVC>
   spec:
     accessModes:
       - ReadWriteOnce
     resources:
       requests:
         storage: <ОБЪЕМ_ХРАНИЛИЩА> 
     storageClassName: <ИМЯ_КЛАССА_ХРАНЕНИЯ> 
   ```

   Значения параметров должны быть одинаковыми для обоих манифестов.

   
   </details>

1. Дождитесь, пока созданный PV будет в статусе `Bound`.


1. Переведите соответствующую рабочую нагрузку на новый PVC.

1. Запустите рабочую нагрузку и убедитесь, что после миграции она работает корректно.

</tabpanel>
<tabpanel>



1. [Установите](https://github.com/kubernetes-csi/external-snapshotter) утилиту `external-snapshotter` для создания снимков PV:

   ```console
   git clone https://github.com/kubernetes-csi/external-snapshotter.git
   cd external-snapshotter
   kubectl kustomize client/config/crd | kubectl create -f -
   kubectl -n kube-system kustomize deploy/kubernetes/snapshot-controller | kubectl create -f -
   ```
1. Убедитесь, что все поды `snapshot-controller` в пространстве `kube-system` находятся в статусе `Ready`, с помощью команды:

   ```console
   kubectl get pods -n kube-system | grep snapshot-controller
   ```

1. Проверьте, есть ли права `patch` для `csi-snapshotter-role`:

   ```console
   kubectl get clusterrole csi-snapshotter-role -o yaml
   ```

   Если да, они будут указаны в разделе `rules`:

   ```console
   - apiGroups: ["snapshot.storage.k8s.io"]
   resources: ["volumesnapshotcontents"]
   verbs: ["get", "list", "watch", "patch"]
   ```

   Если нет, добавьте их:

   <details>
   <summary>Пример манифеста</summary>

   ```yaml
   apiVersion: rbac.authorization.k8s.io/v1
   kind: ClusterRole
   metadata:
     name: csi-snapshotter-role
   spec: {}
   rules:
     ...
     - verbs:
         - create
         - get
         - list
         - watch
         - update
         - delete
         - patch 
       apiGroups:
         - snapshot.storage.k8s.io
       resources:
         - volumesnapshotcontents
      ...
   ```
   
   </details>

1. Создайте снимок диска:

    1. Создайте ресурс `VolumeSnapshotClass`:

       <details>
       <summary>Пример манифеста</summary>


       ```yaml
       apiVersion: snapshot.storage.k8s.io/v1
       kind: VolumeSnapshotClass
       metadata:
          name: <ИМЯ_КЛАССА_СНИМКА>
       driver: cinder.csi.openstack.org
       deletionPolicy: Retain 
       parameters:
          force-create: "false"
       ```
       
       </details>

    1. Создайте ресурс `VolumeSnapshot`:

       <details>
       <summary>Пример манифеста</summary>


       ```yaml
       apiVersion: snapshot.storage.k8s.io/v1
       kind: VolumeSnapshot
       metadata:
         name: <ИМЯ_СНИМКА_ДИСКА>
       spec:
         source:
           persistentVolumeClaimName: <ИМЯ_PVC> 
         volumeSnapshotClassName: <ИМЯ_КЛАССА_СНИМКА>
       ```
       
       </details>

    1. Убедитесь, что диск создан корректно, выполнив команду:

       ```console
       kubectl get volumesnapshot
       ``` 

       В выводе команды для диска должен быть указан параметр `readyToUse: true`.

1. Создайте новый PVC из снимка диска:

   <details>
   <summary>Пример манифеста</summary>


   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: <ИМЯ_PVC>
   spec:
     storageClassName: <ИМЯ_КЛАССА_ХРАНЕНИЯ>>
     dataSource:
       name: <ИМЯ_СНИМКА_ДИСКА>
       kind: VolumeSnapshot
       apiGroup: snapshot.storage.k8s.io
     accessModes:
       - ReadWriteOnce 
     resources:
       requests:
         storage: 1Gi 
   ```

   Здесь:

    - `<ИМЯ_PVC>` — имя PVC, который будет создан на основе снимка.
    - `<ИМЯ_КЛАССА_ХРАНЕНИЯ>` — имя класса хранения в зоне доступности, куда выполняется миграция.
    - `<ИМЯ_СНИМКА_ДИСКА>` — имя созданного снимка диска.

   
   </details>


1. Переведите соответствующую рабочую нагрузку на новый PVC.

1. Запустите рабочую нагрузку и убедитесь, что после миграции она работает корректно.

</tabpanel>
<tabpanel>



1. Убедитесь, что в обеих зонах доступности есть подходящие группы worker-узлов, или {../../../instructions/manage-node-group#mk8s-manage-node-group-add-group)[text=добавьте]} их. Это нужно, чтобы запустить на них поды утилиты `pv-migrate`, так как к одному из них будет привязан PVC из старой зоны, а к другому — из новой.
1. [Установите](https://github.com/utkuozdemir/pv-migrate/blob/main/docs/install.md) утилиту `pv-migrate`.
1. Создайте PVC, на который будет переноситься нагрузка, в новой зоне доступности:

   <details>
   <summary>Пример манифеста</summary>

   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: <ИМЯ_PVC>
   spec:
     accessModes:
       - ReadWriteOnce
     resources:
       requests:
         storage: <ОБЪЕМ_ХРАНИЛИЩА>
     storageClassName: <ИМЯ_КЛАССА_ХРАНЕНИЯ>
   ```
   Здесь:
   - `<ИМЯ_PVC>` — имя PVC, на который выполняется миграция.
   - `<ОБЪЕМ_ХРАНИЛИЩА>`  — объем хранилища PVC. Он должен быть не меньше размера переносимого PVC.
   - `<ИМЯ_КЛАССА_ХРАНЕНИЯ>` — имя класса хранения в зоне доступности, куда выполняется миграция.

   
   </details>

1. Запустите утилиту `pv-migrate`:
   ```console
   pv-migrate migrate -n <ПРОСТРАНСТВО_ИМЕН_МИГРИРУЕМОГО_PVC> -N <ПРОСТРАНСТВО_ИМЕН_ЦЕЛЕВОГО_PVC> <ИМЯ_МИГРИРУЕМОГО_PVC> <ИМЯ_ЦЕЛЕВОГО_PVC>
   ```
   
1. Дождитесь выполнения миграции.

   <details>
   <summary>Пример результата работы утилиты</summary>


   ```console
   Dec 10 13:59:08.537 INF 🚀 Starting migration
   Dec 10 13:59:08.886 INF 💭 Attempting migration source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 strategies=mnt2,svc,lbsvc
   Dec 10 13:59:08.887 INF 🚁 Attempt using strategy source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 attempt_id=bdcbb strategy=mnt2
   Dec 10 14:01:09.989 INF 🧹 Cleaning up source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 attempt_id=bdcbb strategy=mnt2
   Dec 10 14:01:10.766 INF ✨ Cleanup done source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 attempt_id=bdcbb strategy=mnt2
   Dec 10 14:01:10.767 WRN 🔶 Migration failed with this strategy, will try with the remaining strategies source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 attempt_id=bdcbb strategy=mnt2 error="failed to wait for job completion: failed to wait for pod: timed out waiting for the condition"
   Dec 10 14:01:10.769 INF 🚁 Attempt using strategy source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 attempt_id=dedab strategy=svc
   Dec 10 14:01:10.769 INF 🔑 Generating SSH key pair source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 attempt_id=dedab strategy=svc algorithm=ed25519
   Dec 10 14:01:29.504 INF 🧹 Cleaning up source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 attempt_id=dedab strategy=svc
   Dec 10 14:01:30.767 INF ✨ Cleanup done source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 attempt_id=dedab strategy=svc
   Dec 10 14:01:30.769 INF ✅ Migration succeeded source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 attempt_id=dedab strategy=svc 
   ```
   
   </details>


1. Переведите соответствующую рабочую нагрузку на новый PVC.

1. Запустите рабочую нагрузку и убедитесь, что после миграции она работает корректно.

</tabpanel>
<tabpanel>



Используемый диск уже переведен в новую зону доступности, но в его метаданных в Kubernetes указана старая зона. Чтобы это исправить, создайте новые PV и PVC, которые будут указывать на тот же диск в новой зоне и при этом иметь метаданные в новой зоне.

1. Убедитесь, что у PV указана [политика освобождения](../../../concepts/storage#mk8s-storage-reclaim-policies) (reclaim policy) `Retain`, иначе диск будет удален при удалении PV.

1. Узнайте ID диска, на котором создан PVC:

   ```console
   kubectl get pv <ИМЯ_PV> -o jsonpath='{.spec.csi.volumeHandle}'
   ```
   
   Здесь `<ИМЯ_PV>` — имя PV, связанного с PVC, который вы хотите перенести. ID диска будет указан в параметре `volumeHandle`.

1. Создайте новый PV, который будет ссылаться на этот же диск, но с классом хранения (StorageClass) целевой зоны доступности:

   <details>
   <summary>Пример манифеста PV</summary>


   ```yaml
   apiVersion: v1
   kind: PersistentVolume
   metadata:
     name: <ИМЯ_PV>
   spec:
     accessModes:
     - ReadWriteOnce 
     capacity:
       storage: <ОБЪЕМ_ХРАНИЛИЩА> 
     claimRef:
       kind: PersistentVolumeClaim
       namespace: <ПРОСТРАНСТВО_ИМЕН_PVC>
       name: <ИМЯ_PVC>
     csi:
       driver: cinder.csi.openstack.org
       volumeHandle: <ID_ДИСКА>
     nodeAffinity:
       required:
         nodeSelectorTerms:
         - matchExpressions:
           - key: topology.cinder.csi.openstack.org/zone
             operator: In
             values:
             - <ЗОНА_ДОСТУПНОСТИ>
     persistentVolumeReclaimPolicy: Retain 
     storageClassName: <ИМЯ_КЛАССА_ХРАНЕНИЯ>
     volumeMode: Filesystem
   ```
   
   Здесь: 

   - `<ИМЯ_PV>` — имя нового PV.
   - `<ОБЪЕМ_ХРАНИЛИЩА>` — объем хранилища, которое предоставляет этот PV. Он должен совпадать с объемом диска.
   - `<ПРОСТРАНСТВО_ИМЕН_PVC>` — пространство имен, в котором PVC будет расположен.
   - `<ИМЯ_PVC>` — имя PVC, который будет создан на основе этого PV.
   - `<ID_ДИСКА>` — ID диска.
   - `<ЗОНА_ДОСТУПНОСТИ>` — имя зоны доступности, куда выполняется миграция.
   - `<ИМЯ_КЛАССА_ХРАНЕНИЯ>` — имя класса хранения (StorageClass) в зоне доступности, куда выполняется миграция.

   
   </details>

1. Создайте PVC на основе манифеста нового PV:

   <details>
   <summary>Пример манифеста PVC</summary>


   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: <ИМЯ_PVC>
   spec:
     accessModes:
       - ReadWriteOnce 
     resources:
       requests:
         storage: <ОБЪЕМ_ХРАНИЛИЩА> 
   storageClassName: <ИМЯ_КЛАССА_ХРАНЕНИЯ> 
   ```
   
   </details>

1. Отключите мигрируемый PVC от пода перед тем, как подключать созданный, так как в Managed Containers запрещено подключение нескольких PVC к одному поду.  


1. Переведите соответствующую рабочую нагрузку на новый PVC.

1. Запустите рабочую нагрузку и убедитесь, что после миграции она работает корректно.

</tabpanel>
</tabs>

## 4. Обновите Helm-чарты и настройки аддонов {params[number=1.5;position=prefix;anchor=k8s-post-migration-helm-addons]}










1. Проверьте, была ли привязка к зонам доступности дополнительно установлена через Helm-чарты или при [редактировании кода аддона](../../../instructions/addons/manage-addons#mk8s-manage-addons-edit-code) в личном кабинете VK Cloud.
1. Если да, вручную укажите для них зону доступности, куда была выполнена миграция. Это нужно, чтобы при следующем обновлении манифестов результаты миграции не были перезаписаны.

   <tabs>
   <tablist>
   <tab>Helm-чарты</tab>
   <tab>Аддоны</tab>
   </tablist>
   <tabpanel>
   
   

   1. Укажите зону доступности, куда была выполнена миграция, в `values.yaml`:
  
      ```yaml
      topology:
        zone: <ЗОНА_ДОСТУПНОСТИ>
      ```

   1. Примените обновление. Подробнее в [официальной документации Helm](https://helm.sh/docs/).

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
   1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
   1. Нажмите на имя нужного кластера.
   1. Перейдите на вкладку **Аддоны**.
   1. Нажмите ![ ](/ru/assets/more-icon.svg "inline") для аддона, код которого нужно отредактировать, и выберите пункт **Редактировать**.
   1. Внесите необходимые изменения и нажмите кнопку **Изменить настройки**.

   
   
   </tabpanel>
   </tabs>




## 5. (Опционально) Синхронизируйте Terraform State {params[number=1.6;position=prefix;anchor=mk8s-pre-migration-tf]}











Если вы управляете ресурсами кластера через Terraform, после переноса кластера синхронизируйте Terraform State с фактической инфраструктурой:

1. Добавьте в ресурс кластера `vkcs_kubernetes_cluster` блок `lifecycle`:

   ```console
   lifecycle {
     prevent_destroy = true
   }
   ```

   Это предотвратит пересоздание или удаление кластера, если в файле конфигурации или Terraform State останутся несинхронизированные поля.

1. Привяжите кластер к ресурсу `vkcs_kubernetes_cluster`, используя данные из файла конфигурации Terraform:

   ```console
   terraform import vkcs_kubernetes_cluster.<ИМЯ_РЕСУРСА> <ID_КЛАСТЕРА>
   ```
   
1. Привяжите каждую группу узлов к ресурсу `vkcs_kubernetes_node_group`:

   ```console
   terraform import vkcs_kubernetes_node_group.<ИМЯ_РЕСУРСА> <ID_ГРУППЫ_УЗЛОВ>
   ```

1. Посмотрите, какие параметры появились у новых ресурсов, и добавьте их в файл конфигурации Terraform:

   ```console
   terraform state show <РЕСУРС>.<ИМЯ_РЕСУРСА>
   ```

1. Если в группе узлов включено автомасштабирование, значение параметра `node_count` из файла Terraform может расходиться с реально используемым количеством узлов. Добавьте блок `lifecycle` в ресурс группы узлов:

   ```console
   lifecycle {
     ignore_changes = [node_count]
   }
   ```   

   Так Terraform не будет отслеживать изменения параметра `node_count`, которое автоматически меняется при автомасштабировании.

1. Сгенерируйте файл изменений и убедитесь, что он не содержит указаний на пересоздание ресурсов:

   ```console
   terraform plan
   ```

   Если вывод команды показывает `No changes`, то файл конфигурации и Terraform State полностью синхронизированы. Если вывод все еще показывает изменения, продолжайте синхронизацию до тех пор, пока вывод команды не покажет `No changes`.

   <warn>

   
   Не применяйте изменения, если вывод команды `terraform plan` указывает на пересоздание ресурса (операции `replace`, `-/+`, `destroy and then create`), особенно по полям `availability_zone` и `availability_zones`.

   Запуск `terraform apply` уничтожит существующий кластер и запустит новый, вместо обновления конфигурации после переноса между зонами доступности.
   

   </warn>

   Если вывод команды предлагает операции пересоздания ресурса по полям `availability_zone` или `availability_zones`:

   1. Узнайте актуальное значение поля в конфигурации с помощью команды:

      ```console
      terraform state show <РЕСУРС>.<ИМЯ_РЕСУРСА>
      ```
   1. Обновите значение в файле конфигурации Terraform.

1. Удалите ранее добавленный блок `lifecycle` с параметром `prevent_destroy = true` из ресурса кластера.

Подробнее в разделе [Использование Terraform](../../../instructions/helpers/terraform-howto#k8s-terraform-howto-features) и [документации Terraform-провайдера](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_cluster.md#argument-reference).



## Удалите неиспользуемые ресурсы {params[number=1.7;position=prefix;anchor=k8s-post-migration-delete]}













Работающие ресурсы в кластере тарифицируются и потребляют вычислительные ресурсы. Если вы не планируете использовать PVC и снимки диска, оставшиеся после миграции, а также саму зону доступности, удалите их и связанные с ними ресурсы:

1. Удалите [старый PVC](../../../concepts/storage#mk8s-storage-reclaim-policies) и [снимки диска](../../../../../computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage-delete).

1. Удалите класс хранения (StorageClass) старой зоны доступности:

   ```console
   kubectl get sc -o name | grep <СТАРАЯ_ЗОНА_ДОСТУПНОСТИ> | xargs -I {} kubectl delete {}
   ```

   Здесь `<СТАРАЯ_ЗОНА_ДОСТУПНОСТИ>` — имя зоны доступности, из которой была проведена миграция, указанная в нижнем регистре.