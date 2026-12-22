# Ресурстарды миграцияға дейін тасымалдау {params[number=1;position=prefix;anchor=k8s-pre-migration]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Бұл нұсқаулық VK Cloud қызметкерлері жүргізетін кластер ресурстарын [қолжетімділік аймақтары](/kz/start/concepts/architecture#architecture-az) арасында [миграциялауға](/kz/kubernetes/k8s/concepts/az-migration-magnum#k8s-az-migration) алдын ала дайындалуға көмектеседі. Сіз келесі қадамдарды орындайсыз:

1. Сіздің жұмыс жүктемесіңіз (workload) ағымдағы қолжетімділік аймағына тәуелді екенін анықтаңыз.
1. Миграция жүргізілетін қолжетімділік аймағында жаңа worker-түйіндер тобын құрып, өз жұмыс жүктемеңізді сол жерге тасымалдаңыз.
1. [Stateful-жүктемені](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) жаңа [PVC](/kz/kubernetes/k8s/reference/pvs-and-pvcs#k8s-pvs-and-pvcs)-лерге тасымалдаңыз.
1. VK Cloud тарапынан ресурстарды миграциялау жұмыстарының аяқталуын күтіңіз.
1. Қолжетімділік аймағына байланыстыру helm-чарттарда немесе аддондарды баптау кезінде орнатылған болса, бұл мәндерді жаңа қолжетімділік аймағына жаңартыңыз.



<warn>


Деректердің жоғалуын болдырмау үшін тасымалдауды тоқтатылған жұмыс жүктемесінде жүргізіңіз. Қажет болса, жүктемені тасымалдау қадамдарына сәйкес кезең-кезеңімен тоқтатып, іске қосып отырыңыз.

</warn>











## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=k8s-pre-migration-prepare]}

1. Жаңа қолжетімділік аймағына қай Kubernetes кластерін тасымалдау қажет екенін анықтаңыз.



1. LINK_NOT_DEFINED(../../../connect/kubectl), егер бұл әлі жасалмаса.
1. `kubectl` көмегімен кластерге LINK_NOT_DEFINED(../../../connect/kubectl).
1. (Опционалды түрде) PVC атауын өзгерту үшін [rename-pvc](https://github.com/stackitcloud/rename-pvc) утилитасын орнатыңыз.










## 1. Жұмыс жүктемесінің қолжетімділік аймағына тәуелділігін анықтаңыз {params[number=1.2;position=prefix;anchor=k8s-pre-migration-check]}

Миграция кластерлеріңіздің жұмыс жүктемесіне ([workload](https://kubernetes.io/docs/concepts/workloads/)) әсер ететінін анықтаңыз. Ол үшін қолжетімділік аймағы көрсетілген-көрсетілмегенін біліңіз:





- под [жоспарлау ережелерінде](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/):
   - `nodeAffinity`, `topologySpreadConstraints` немесе `nodeSelector` параметрлерінде;
     
Егер қолжетімділік аймағы көрсетілмесе, басқа қолжетімділік аймағына тасымалдау сіздің жұмыс жүктемеңізге ешқандай әсер етпейді және сізден тасымалдау бойынша қосымша әрекеттер талап етілмейді.









## 2. Жұмыс жүктемесін жаңа түйіндер топтарына тасымалдаңыз {params[number=1.3;position=prefix;anchor=k8s-workload-migration-new-node-groups]}

1. [Қосыңыз](/kz/kubernetes/k8s/instructions/manage-node-group#k8s-manage-node-group-add-group) worker-түйіндер тобын және оған миграция жүргізілетін қолжетімділік аймағын көрсетіңіз.
1. Жұмыс жүктемеңізді осы түйіндер тобына біртіндеп тасымалдаңыз. Толығырақ [Kubernetes ресми құжаттамасында](https://kubernetes.io/docs/concepts/workloads/).
1. Ескі қолжетімділік аймағы бар түйіндер тобын [жойыңыз](/kz/kubernetes/k8s/instructions/manage-node-group#k8s-manage-node-group-delete-node-group) немесе кейін қайта пайдалану үшін ондағы түйіндер санын [азайтыңыз](/kz/kubernetes/k8s/instructions/scale#k8s-instructions-scale-horizontal-worker-nodes) нөлге дейін.

## 3. Stateful-жүктемені жаңа PVC-ге тасымалдаңыз {params[number=1.4;position=prefix;anchor=k8s-pre-migration-stateful]}

Кластер ресурстары әлі тасымалданбағандықтан, stateful-жүктеме пайдаланатын PVC физикалық және өз метадеректері бойынша ескі қолжетімділік аймағында орналасқан.

Stateful-жүктемені жаңа қолжетімділік аймағындағы PVC-ге тасымалдау үшін:

1. [PVC дайындаңыз](#k8s-pre-migration-pvc-check).
1. [Жүктемені ұсынылған тәсілдердің бірімен тасымалдаңыз](#k8s-pre-migration-pvc).

### 3.1. PVC тасымалдауға дайындаңыз {params[number=1.4.1;position=prefix;anchor=k8s-pre-migration-pvc-check]}






Жүктемені тасымалдау кезінде PVC-дегі деректердің кездейсоқ жойылуын болдырмау үшін:

1. PV-дің LINK_NOT_DEFINED(../../../concepts/storage) (reclaim policy) `Retain` мәніне өзгертіңіз:

   ```console
   pv_name=$(kubectl get pvc <PVC_АТЫ> -n <PVC_АТАУЛАР_КЕҢІСТІГІ> -o jsonpath='{.spec.volumeName}') 
   kubectl patch pv "$pv_name" -n <PVC_АТАУЛАР_КЕҢІСТІГІ> -p '{"spec": {"persistentVolumeReclaimPolicy": "Retain"}}'
   ```

   Мұнда:

    - `<PVC_АТЫ>` — тасымалдағыңыз келетін PVC атауы.
    - `<PVC_АТАУЛАР_КЕҢІСТІГІ>` — PVC орналасқан атаулар кеңістігі.

1. PVC-мен байланысты дискіні LINK_NOT_DEFINED(../../../../../computing/iaas/instructions/volumes/volumes-manage).

1. (Опционалды түрде) Қажет болған жағдайда қайта оралу мүмкіндігі болуы үшін, ескі PVC-ді `<PVC_АТЫ>-old` деп қайта атап, тасымалдау жұмыстары аяқталғанша сақтап қалыңыз.

   Жаңа PVC жасағанда `<PVC_АТЫ>` атауын пайдаланыңыз — осылайша ол тасымалданған түпнұсқаның атауын алады.

   PVC атауын қолмен немесе `rename-pvc` утилитасының көмегімен өзгерте аласыз. `rename-pvc` үшін команда мысалы:

   ```console
   rename-pvc -n <PVC_АТАУЛАР_КЕҢІСТІГІ> <PVC_ЕСКІ_АТЫ> <PVC_ЖАҢА_АТЫ>
   ```








### 3.2. Тасымалдау тәсілін таңдаңыз {params[number=1.4.2;position=prefix;anchor=k8s-pre-migration-pvc]}

PVC тасымалдаудың бірнеше тәсілі бар:

- дискінің снимок көмегімен (VK Cloud жеке кабинеті арқылы немесе Cinder CSI плагині арқылы);
- `pv-migrate` утилитасы көмегімен.

<tabs>
<tablist>
<tab>Диск снимогі (жеке кабинет)</tab>
<tab>Диск снимогі (Cinder CSI плагині)</tab>
<tab>pv-migrate</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. PVC-мен байланысты дискінің [снимогін жасаңыз](../../../../../computing/iaas/instructions/volumes/volumes-snapshots#iaas-volumes-snapshots-create).
1. Осы снимок негізінде мына параметрлерді көрсетіп, [жаңа диск жасаңыз](../../../../../computing/iaas/instructions/volumes/volumes-create#iaas-volumes-create):
    - **Көз**: алдыңғы қадамда жасалған диск снимогі;
    - **Қолжетімділік аймағы**: тасымалдау орындалатын қолжетімділік аймағы.
    - Қалған параметрлерді өз қалауыңыз бойынша көрсетіңіз.
1. Диск жасалғанша күтіп, оның ID-сын есте сақтаңыз.
1. Снимоктан жасалған дискінің ID-сына сілтейтін PV және осы негіздегі PVC LINK_NOT_DEFINED(../../../instructions/manage-resources):

   <details>
   <summary>PV манифесінің мысалы</summary>

   ```yaml
   apiVersion: v1
   kind: PersistentVolume
   metadata:
     name: <PV_АТЫ> 
   spec:
     accessModes:
     - ReadWriteOnce 
     capacity:
       storage: <ЖИНАҚТАУШЫ_КӨЛЕМІ>
     claimRef:
       kind: PersistentVolumeClaim
       namespace: <PVC_АТАУЛАР_КЕҢІСТІГІ>
       name: <PVC_АТЫ>
     csi:
       driver: cinder.csi.openstack.org
       volumeHandle: <ДИСК_ID>
     nodeAffinity:
       required:
         nodeSelectorTerms:
         - matchExpressions:
           - key: topology.cinder.csi.openstack.org/zone
             operator: In
             values:
             - <ДИСКТІҢ_ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ>
     persistentVolumeReclaimPolicy: Retain
     storageClassName: <САҚТАУ_КЛАСЫНЫҢ_АТЫ>
     volumeMode: Filesystem
   ```

   Мұнда:

    - `<PV_АТЫ>` — осы негізде PVC жасалатын PV атауы.
    - `<ЖИНАҚТАУШЫ_КӨЛЕМІ>` — осы PV ұсынатын жинақтауыш көлемі. Ол диск көлемімен сәйкес келуі тиіс.
    - `<PVC_АТАУЛАР_КЕҢІСТІГІ>` — PVC орналасатын атаулар кеңістігі.
    - `<PVC_АТЫ>` — осы PV негізінде жасалатын PVC атауы.
    - `<ДИСК_ID>` — снимоктан жасалған дискінің ID-сы.
    - `<ДИСКТІҢ_ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ>` — дискіні снимоктан жасаған кезде таңдаған қолжетімділік аймағы.
    - `persistentVolumeReclaimPolicy` — оның сақтау класында анықталған PV босату саясаты.
    - `<САҚТАУ_КЛАСЫНЫҢ_АТЫ>` — PV үшін сақтау класының (StorageClass) атауы.

   
   </details>

   <details>
   <summary>PVC манифесінің мысалы</summary>


   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: <PVC_АТЫ> 
     namespace: <PVC_АТАУЛАР_КЕҢІСТІГІ>
   spec:
     accessModes:
       - ReadWriteOnce
     resources:
       requests:
         storage: <ЖИНАҚТАУШЫ_КӨЛЕМІ> 
     storageClassName: <САҚТАУ_КЛАСЫНЫҢ_АТЫ> 
   ```

   Параметр мәндері екі манифест үшін де бірдей болуы тиіс.

   
   </details>

1. Жасалған PV `Bound` күйіне өткенше күтіңіз.


1. Тиісті жұмыс жүктемесін жаңа PVC-ге тасымалдаңыз.

1. Жұмыс жүктемесін іске қосыңыз және тасымалдаудан кейін оның дұрыс жұмыс істейтініне көз жеткізіңіз.

</tabpanel>
<tabpanel>



1. PV снимоктарын жасау үшін `external-snapshotter` утилитасын [орнатыңыз](https://github.com/kubernetes-csi/external-snapshotter):

   ```console
   git clone https://github.com/kubernetes-csi/external-snapshotter.git
   cd external-snapshotter
   kubectl kustomize client/config/crd | kubectl create -f -
   kubectl -n kube-system kustomize deploy/kubernetes/snapshot-controller | kubectl create -f -
   ```
1. `kube-system` атаулар кеңістігіндегі барлық `snapshot-controller` подтарының `Ready` күйінде екеніне мына команда көмегімен көз жеткізіңіз:

   ```console
   kubectl get pods -n kube-system | grep snapshot-controller
   ```

1. `csi-snapshotter-role` үшін `patch` құқығы бар-жоғын тексеріңіз:

   ```console
   kubectl get clusterrole csi-snapshotter-role -o yaml
   ```

   Егер бар болса, олар `rules` бөлімінде көрсетіледі:

   ```console
   - apiGroups: ["snapshot.storage.k8s.io"]
   resources: ["volumesnapshotcontents"]
   verbs: ["get", "list", "watch", "patch"]
   ```

   Егер жоқ болса, оларды қосыңыз:

   <details>
   <summary>Манифест мысалы</summary>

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

1. Диск снимогін жасаңыз:

    1. `VolumeSnapshotClass` ресурсын жасаңыз:

       <details>
       <summary>Манифест мысалы</summary>


       ```yaml
       apiVersion: snapshot.storage.k8s.io/v1
       kind: VolumeSnapshotClass
       metadata:
          name: <СНИМОК_КЛАСЫНЫҢ_АТЫ>
       driver: cinder.csi.openstack.org
       deletionPolicy: Retain 
       parameters:
          force-create: "false"
       ```
       
       </details>

    1. `VolumeSnapshot` ресурсын жасаңыз:

       <details>
       <summary>Манифест мысалы</summary>


       ```yaml
       apiVersion: snapshot.storage.k8s.io/v1
       kind: VolumeSnapshot
       metadata:
         name: <ДИСК_СНИМОГЫНЫҢ_АТЫ>
       spec:
         source:
           persistentVolumeClaimName: <PVC_АТЫ> 
         volumeSnapshotClassName: <СНИМОК_КЛАСЫНЫҢ_АТЫ>
       ```
       
       </details>

    1. Мына команданы орындап, дискінің дұрыс жасалғанына көз жеткізіңіз:

       ```console
       kubectl get volumesnapshot
       ``` 

       Команда шығысында диск үшін `readyToUse: true` параметрі көрсетілуі тиіс.

1. Диск снимогінен жаңа PVC жасаңыз:

   <details>
   <summary>Манифест мысалы</summary>


   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: <PVC_АТЫ>
   spec:
     storageClassName: <САҚТАУ_КЛАСЫНЫҢ_АТЫ>>
     dataSource:
       name: <ДИСК_СНИМОГЫНЫҢ_АТЫ>
       kind: VolumeSnapshot
       apiGroup: snapshot.storage.k8s.io
     accessModes:
       - ReadWriteOnce 
     resources:
       requests:
         storage: 1Gi 
   ```

   Мұнда:

    - `<PVC_АТЫ>` — снимок негізінде жасалатын PVC атауы.
    - `<САҚТАУ_КЛАСЫНЫҢ_АТЫ>` — тасымалдау орындалатын қолжетімділік аймағындағы сақтау класының атауы.
    - `<ДИСК_СНИМОГЫНЫҢ_АТЫ>` — жасалған диск снимогінің атауы.

   
   </details>


1. Тиісті жұмыс жүктемесін жаңа PVC-ге тасымалдаңыз.

1. Жұмыс жүктемесін іске қосыңыз және тасымалдаудан кейін оның дұрыс жұмыс істейтініне көз жеткізіңіз.

</tabpanel>
<tabpanel>



1. Екі қолжетімділік аймағында да сәйкес worker-түйіндер топтары бар-жоғын тексеріңіз немесе оларды LINK_NOT_DEFINED(../../../instructions/manage-node-group). Бұл `pv-migrate` утилитасының подтарын іске қосу үшін қажет, себебі олардың біріне ескі аймақтан PVC, ал екіншісіне — жаңа аймақтан PVC байланыстырылады.
1. `pv-migrate` утилитасын [орнатыңыз](https://github.com/utkuozdemir/pv-migrate/blob/main/docs/install.md).
1. Жаңа қолжетімділік аймағында жүктеме тасымалданатын PVC жасаңыз:

   <details>
   <summary>Манифест мысалы</summary>

   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: <PVC_АТЫ>
   spec:
     accessModes:
       - ReadWriteOnce
     resources:
       requests:
         storage: <ЖИНАҚТАУШЫ_КӨЛЕМІ>
     storageClassName: <САҚТАУ_КЛАСЫНЫҢ_АТЫ>
   ```
   Мұнда:
   - `<PVC_АТЫ>` — тасымалдау орындалатын PVC атауы.
   - `<ЖИНАҚТАУШЫ_КӨЛЕМІ>` — PVC жинақтауышының көлемі. Ол тасымалданатын PVC өлшемінен кем болмауы тиіс.
   - `<САҚТАУ_КЛАСЫНЫҢ_АТЫ>` — тасымалдау орындалатын қолжетімділік аймағындағы сақтау класының атауы.

   
   </details>

1. `pv-migrate` утилитасын іске қосыңыз:
   ```console
   pv-migrate migrate -n <ТАСЫМАЛДАНАТЫН_PVC_АТАУЛАР_КЕҢІСТІГІ> -N <МАҚСАТТЫ_PVC_АТАУЛАР_КЕҢІСТІГІ> <ТАСЫМАЛДАНАТЫН_PVC_АТЫ> <МАҚСАТТЫ_PVC_АТЫ>
   ```
   
1. Тасымалдаудың аяқталуын күтіңіз.

   <details>
   <summary>Утилита жұмысының нәтиже мысалы</summary>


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


1. Тиісті жұмыс жүктемесін жаңа PVC-ге тасымалдаңыз.

1. Жұмыс жүктемесін іске қосыңыз және тасымалдаудан кейін оның дұрыс жұмыс істейтініне көз жеткізіңіз.

</tabpanel>
</tabs>

## 4. Ресурстарды миграциялауды аяқтаңыз {params[number=1.5;position=prefix;anchor=k8s-pre-migration-finish]}

1. VK Cloud тарапынан ресурстарды [миграциялау жұмыстарының](/kz/kubernetes/k8s/concepts/az-migration-magnum#k8s-az-migration) аяқталуын күтіңіз.
1. Жұмыс жүктемесін іске қосыңыз және миграциядан кейін оның дұрыс жұмыс істейтініне көз жеткізіңіз.

## 5. Helm-чарттарды және аддондардың баптауларын жаңартыңыз {params[number=1.6;position=prefix;anchor=k8s-pre-migration-helm-addons]}










1. VK Cloud жеке кабинетінде қолжетімділік аймағына байланыстыру Helm-чарттар арқылы немесе LINK_NOT_DEFINED(../../../instructions/addons/manage-addons) кезінде қосымша орнатылған-орнатылмағанын тексеріңіз. 
1. Егер орнатылған болса, олар үшін тасымалдау орындалған қолжетімділік аймағын қолмен көрсетіңіз. Бұл манифестерді келесі жаңартқанда тасымалдау нәтижелерінің үстінен жазылып кетпеуі үшін қажет.

   <tabs>
   <tablist>
   <tab>Helm-чарттар</tab>
   <tab>Аддондар</tab>
   </tablist>
   <tabpanel>
   
   

   1. Тасымалдау орындалған қолжетімділік аймағын `values.yaml` файлында көрсетіңіз:
  
      ```yaml
      topology:
        zone: <ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ>
      ```

   1. Жаңартуды қолданыңыз. Толығырақ [Helm ресми құжаттамасында](https://helm.sh/docs/). 

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
   1. Қажетті кластер орналасқан жобаны таңдаңыз.
   1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
   1. Қажетті кластердің атауын басыңыз.
   1. **Аддондар** қойындысына өтіңіз.
   1. Коды өзгертілетін аддон үшін ![ ](/kz/assets/more-icon.svg "inline") басып, **Өңдеу** тармағын таңдаңыз.
   1. Қажетті өзгерістерді енгізіп, **Баптауларды өзгерту** түймесін басыңыз.

   
   
   </tabpanel>
   </tabs>




## 6. (Міндетті емес) Terraform State синхрондаңыз {params[number=1.7;position=prefix;anchor=mk8s-pre-migration-tf]}











Егер сіз кластер ресурстарын Terraform арқылы басқарсаңыз, кластерді тасымалдағаннан кейін Terraform State-ті нақты инфрақұрылыммен синхрондаңыз:

1. Кластер ресурсына (`vkcs_kubernetes_cluster`) `lifecycle` блогын қосыңыз:

   ```console
   lifecycle {
     prevent_destroy = true
   }
   ```

   Бұл конфигурация файлында немесе Terraform State-те синхрондалмаған өрістер қалса, кластердің қайта жасалуын немесе жойылуын болдырмайды.

1. Terraform конфигурация файлындағы деректерді пайдаланып, кластерді `vkcs_kubernetes_cluster` ресурсына байланыстырыңыз:

   ```console
   terraform import vkcs_kubernetes_cluster.<РЕСУРС_АТЫ> <КЛАСТЕР_ID>
   ```
   
1. Әр түйіндер тобын `vkcs_kubernetes_node_group` ресурсына байланыстырыңыз:

   ```console
   terraform import vkcs_kubernetes_node_group.<РЕСУРС_АТЫ> <ТҮЙІН_ТОБЫНЫҢ_ID>
   ```

1. Жаңа ресурстарда қандай параметрлер пайда болғанын қараңыз және оларды Terraform конфигурация файлына қосыңыз:

   ```console
   terraform state show <РЕСУРС>.<РЕСУРС_АТЫ>
   ```

1. Түйіндер тобында автомасштабтау қосылған болса, Terraform файлындағы `node_count` параметрінің мәні нақты пайдаланылатын түйіндер санынан өзгеше болуы мүмкін. Түйіндер тобы ресурсына `lifecycle` блогын қосыңыз:

   ```console
   lifecycle {
     ignore_changes = [node_count]
   }
   ```   

   Осылайша Terraform автомасштабтау кезінде автоматты түрде өзгеретін `node_count` параметрінің өзгерістерін қадағаламайды.

1. Өзгерістер файлын жасап, оның ресурстарды қайта жасауға нұсқау бермейтініне көз жеткізіңіз:

   ```console
   terraform plan
   ```

   Егер команда шығысында `No changes` көрсетілсе, конфигурация файлы мен Terraform State толығымен синхрондалған. Егер шығыста әлі де өзгерістер көрсетілсе, команда шығысы `No changes` көрсеткенше синхрондауды жалғастырыңыз.

   <warn>

   
   Егер `terraform plan` командасының шығысы ресурсты қайта жасауды көрсетсе (`replace`, `-/+`, `destroy and then create` операциялары), әсіресе `availability_zone` және `availability_zones` өрістері бойынша, өзгерістерді қолданбаңыз.

   `terraform apply` іске қосылуы қолжетімділік аймақтары арасында тасымалдаудан кейін конфигурацияны жаңартудың орнына қолданыстағы кластерді жойып, жаңасын іске қосады.
   

   </warn>

   Егер команда шығысы `availability_zone` немесе `availability_zones` өрістері бойынша ресурсты қайта жасау операцияларын ұсынса:

   1. Конфигурациядағы өрістің өзекті мәнін мына команда көмегімен біліңіз:

      ```console
      terraform state show <РЕСУРС>.<РЕСУРС_АТЫ>
      ```
   1. Terraform конфигурация файлындағы мәнді жаңартыңыз.

1. Кластер ресурсынан бұрын қосылған `prevent_destroy = true` параметрі бар `lifecycle` блогын жойыңыз.

Толығырақ [Terraform пайдалану](../../../instructions/helpers/terraform-howto#k8s-terraform-howto-features) бөлімінде және [Terraform провайдерінің құжаттамасында](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_cluster.md#argument-reference).



## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.8;position=prefix;anchor=k8s-pre-migration-delete]}













Кластердегі жұмыс істеп тұрған ресурстар тарифтеледі және есептеу ресурстарын тұтынады. Тасымалдаудан кейін қалған PVC мен диск снимоктарын, сондай-ақ қолжетімділік аймағының өзін пайдалануды жоспарламасаңыз, оларды және олармен байланысты ресурстарды жойыңыз:

1. LINK_NOT_DEFINED(../../../concepts/storage) және LINK_NOT_DEFINED(../../../../../computing/iaas/instructions/volumes/volumes-manage) жойыңыз.

1. Ескі қолжетімділік аймағының сақтау класын (StorageClass) жойыңыз:

   ```console
   kubectl get sc -o name | grep <ЕСКІ_ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ> | xargs -I {} kubectl delete {}
   ```

   Мұнда `<ЕСКІ_ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ>` — тасымалдау орындалған қолжетімділік аймағының кіші регистрмен көрсетілген атауы.