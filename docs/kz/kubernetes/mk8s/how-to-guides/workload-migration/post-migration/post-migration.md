# Ресурстарды көшіргеннен кейін жұмыс жүктемесін тасымалдау {params[number=1;position=prefix;anchor=mk8s-post-migration]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Бұл нұсқаулық VK Cloud қызметкерлері кластер ресурстарын [қолжетімділік аймақтары](../../../../../start/concepts/architecture#architecture-az) арасында [көшіру жұмыстарын](../../../concepts/az-migration-magnum#mk8s-az-migration) аяқтағаннан кейін жұмыс жүктемесіңізді (workload) тасымалдауды аяқтауға көмектеседі. Сіз мынадай қадамдарды орындайсыз:

1. Жұмыс жүктемеңіз (workload) ескі қолжетімділік аймағына тәуелді екенін анықтаңыз, себебі бұл жағдайда жұмыс жүктемеңіздің метадеректері оған сілтеме жасауын жалғастырады.
1. Көшірілгеннен кейінгі worker-тораптар топтарындағы жұмыс жүктемесін жаңа қолжетімділік аймағына бейімдейсіз.
1. [Stateful-жүктемені](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) жаңа [PVC](../../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs)-ге тасымалдайсыз.
1. Қолжетімділік аймағына байланыстыру helm-чарттарда немесе аддонды баптау кезінде орнатылған болса, бұл мәндерді жаңа қолжетімділік аймағына жаңартыңыз.



<warn>


Деректердің жоғалуын болдырмау үшін тасымалдауды тоқтатылған жұмыс жүктемесінде жүргізіңіз. Қажет болса, жүктемені тасымалдау қадамдарына сәйкес кезең-кезеңімен тоқтатып, іске қосып отырыңыз.

</warn>











## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-post-migration-prepare]}

1. Ресурстары басқа қолжетімділік аймағына тасымалданған Kubernetes кластеріне өтіңіз.



1. LINK_NOT_DEFINED(../../../connect/kubectl), егер бұл әлі жасалмаса.
1. `kubectl` көмегімен кластерге LINK_NOT_DEFINED(../../../connect/kubectl).
1. (Опционалды түрде) PVC атауын өзгерту үшін [rename-pvc](https://github.com/stackitcloud/rename-pvc) утилитасын орнатыңыз.










## 1. Жұмыс жүктемесінің қолжетімділік аймағына тәуелділігін анықтаңыз {params[number=1.2;position=prefix;anchor=mk8s-post-migration-check]}

Көшіру кластерлеріңіздің жұмыс жүктемесіне ([workload](https://kubernetes.io/docs/concepts/workloads/)) әсер ететінін анықтаңыз. Ол үшін қолжетімділік аймағы көрсетілген-көрсетілмегенін біліңіз:





- под [жоспарлау ережелерінде](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/):
   - `nodeAffinity`, `topologySpreadConstraints` немесе `nodeSelector` параметрлерінде;
     
Егер қолжетімділік аймағы көрсетілмесе, басқа қолжетімділік аймағына тасымалдау сіздің жұмыс жүктемеңізге ешқандай әсер етпейді және сізден тасымалдау бойынша қосымша әрекеттер талап етілмейді.









## 2. Көшірілген тораптар топтарының конфигурацияларын жаңартыңыз {params[number=1.3;position=prefix;anchor=mk8s-post-migration-update]}

1. VK Cloud тарапынан ресурстарды көшіру жұмыстарының аяқталуын күтіңіз.

   Көшірілген worker-тораптар топтарындағы (яғни көшіруге дейін жасалған) тораптарда ескі қолжетімділік аймағын көрсететін мынадай [белгілер](../../../reference/labels-and-taints#mk8s-labels-and-taints) болады:

    - `topology.kubernetes.io/zone`,
    - `failure-domain.beta.kubernetes.io/zone`.

   Бұл белгілерді жаңарту қажет, себебі тораптың өзі физикалық түрде жаңа қолжетімділік аймағында орналасады.

   `topology.cinder.csi.openstack.org/zone` белгісін жаңартудың қажеті жоқ: онда жаңа қолжетімділік аймағы көшіруге дейін де, кейін де жасалған тораптар үшін орнатылады.

1. Белгілердегі қолжетімділік аймақтарын жаңартыңыз:

   <tabs>
   <tablist>
   <tab>Жеке тораптар үшін</tab>
   <tab>Барлық тораптар үшін</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
      kubectl label node ≠ \
          topology.kubernetes.io/zone=<ЖАҢА_ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ> \
          failure-domain.beta.kubernetes.io/zone=<ЖАҢА_ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ> \
          --overwrite
   ```

   Мұнда `<ЖАҢА_ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ>` — көшіруден кейінгі қолжетімділік аймағы.

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
      kubectl label nodes -l topology.kubernetes.io/zone=<ЕСКІ_ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ>,failure-domain.beta.kubernetes.io/zone=<ЕСКІ_ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ> \
          topology.kubernetes.io/zone=<ЖАҢА_ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ> \
          failure-domain.beta.kubernetes.io/zone=<ЖАҢА_ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ> \
          --overwrite
   ```

   Мұнда:

   - `<ЕСКІ_ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ>` — көшіруге дейінгі қолжетімділік аймағы;
   - `<ЖАҢА_ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ>` — көшіруден кейінгі қолжетімділік аймағы.

   Екі белгі үшін де жаңа қолжетімділік аймағы бірдей болуы керек.

   
   
   </tabpanel>
   </tabs>

## 3. Stateful-жүктемені жаңа PVC-ге тасымалдаңыз {params[number=1.4;position=prefix;anchor=mk8s-post-migration-stateful]}

VK Cloud тарапынан [ресурстарды көшіру](../../../concepts/az-migration-magnum#mk8s-az-migration) жұмыстары аяқталғандықтан, PV орналасқан дискілер өз қолжетімділік аймағын физикалық түрде өзгерткен. Енді сізге олардың метадеректерін кластерде жаңарту қажет.

Stateful-жүктемені жаңа қолжетімділік аймағындағы PVC-ге тасымалдау үшін

1. [PVC-ді дайындаңыз](#mk8s-post-migration-pvc-check).
1. [Жүктемені ұсынылған тәсілдердің бірімен тасымалдаңыз](#mk8s-post-migration-pvc).

### 3.1. PVC-ді тасымалдауға дайындаңыз {params[number=1.4.1;position=prefix;anchor=mk8s-post-migration-pvc-check]}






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








### 3.2. Тасымалдау тәсілін таңдаңыз {params[number=1.4.2;position=prefix;anchor=mk8s-post-migration-pvc]}

PVC-ді тасымалдаудың бірнеше тәсілі бар:

- дискінің суретін (снапшотын) көмегімен (VK Cloud жеке кабинеті арқылы немесе Cinder CSI плагині арқылы);
- `pv-migrate` утилитасының көмегімен;
- дискінің ID-сының көмегімен.

<tabs>
<tablist>
<tab>Диск снимогі (жеке кабинет)</tab>
<tab>Диск снимогі (Cinder CSI плагині)</tab>
<tab>pv-migrate</tab>
<tab>Диск ID-сы</tab>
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
<tabpanel>



Пайдаланылатын диск жаңа қолжетімділік аймағына физикалық түрде ауыстырылған, бірақ оның Kubernetes-тегі метадеректерінде ескі аймақ көрсетілген. Мұны түзету үшін сол диск жаңа аймақта болатынын және метадеректері жаңа аймаққа сәйкес келетінін қамтамасыз ететін жаңа PV және PVC жасаңыз.

1. PV-де [босату саясатының](../../../concepts/storage#mk8s-storage-reclaim-policies) (reclaim policy) `Retain` екеніне көз жеткізіңіз, әйтпесе PV жойылғанда диск те жойылады.

1. PVC жасалған дискінің ID-сын біліңіз:

   ```console
   kubectl get pv <PV_АТЫ> -o jsonpath='{.spec.csi.volumeHandle}'
   ```
   
   Мұнда `<PV_АТЫ>` — тасымалдағыңыз келетін PVC-мен байланысты PV атауы. Диск ID-сы `volumeHandle` параметрінде көрсетіледі.

1. Дәл осы дискіге сілтейтін, бірақ мақсатты қолжетімділік аймағының сақтау класы (StorageClass) көрсетілген жаңа PV жасаңыз:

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
             - <ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ>
     persistentVolumeReclaimPolicy: Retain 
     storageClassName: <САҚТАУ_КЛАСЫНЫҢ_АТЫ>
     volumeMode: Filesystem
   ```
   
   Мұнда: 

   - `<PV_АТЫ>` — жаңа PV атауы.
   - `<ЖИНАҚТАУШЫ_КӨЛЕМІ>` — осы PV ұсынатын жинақтауыш көлемі. Ол диск көлемімен сәйкес келуі тиіс.
   - `<PVC_АТАУЛАР_КЕҢІСТІГІ>` — PVC орналасатын атаулар кеңістігі.
   - `<PVC_АТЫ>` — осы PV негізінде жасалатын PVC атауы.
   - `<ДИСК_ID>` — диск ID-сы.
   - `<ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ>` — тасымалдау орындалатын қолжетімділік аймағының атауы.
   - `<САҚТАУ_КЛАСЫНЫҢ_АТЫ>` — тасымалдау орындалатын қолжетімділік аймағындағы сақтау класының (StorageClass) атауы.

   
   </details>

1. Жаңа PV манифесі негізінде PVC жасаңыз:

   <details>
   <summary>PVC манифесінің мысалы</summary>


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
   
   </details>

1. Жасалғанды қосымдас бұрын тасымалданатын PVC-ді подтан ажыратыңыз, себебі Managed Containers-те бір подқа бірнеше PVC қосуға тыйым салынған.  


1. Тиісті жұмыс жүктемесін жаңа PVC-ге тасымалдаңыз.

1. Жұмыс жүктемесін іске қосыңыз және тасымалдаудан кейін оның дұрыс жұмыс істейтініне көз жеткізіңіз.

</tabpanel>
</tabs>

## 4. Helm-чарттарды және аддон баптауларын жаңартыңыз {params[number=1.5;position=prefix;anchor=mk8s-post-migration-helm-addons]}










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




## 5. (Қалауыңыз бойынша) Terraform State-ті синхрондаңыз {params[number=1.6;position=prefix;anchor=mk8s-post-migration-tf]}












Егер сіз кластер ресурстарын Terraform арқылы басқарсаңыз, кластерді тасымалдағаннан кейін Terraform State-ті нақты инфрақұрылыммен синхрондаңыз:

1. Кластер ресурсына (`vkcs_kubernetes_cluster_v2`) `lifecycle` блогын қосыңыз:

   ```console
   lifecycle {
     prevent_destroy = true
   }
   ```

   Бұл конфигурация файлында немесе Terraform State-те синхрондалмаған өрістер қалса, кластердің қайта жасалуын немесе жойылуын болдырмайды.

1. Terraform конфигурация файлындағы деректерді пайдаланып, кластерді `vkcs_kubernetes_cluster_v2` ресурсына байланыстырыңыз:

   ```console
   terraform import vkcs_kubernetes_cluster_v2.<РЕСУРС_АТЫ> <КЛАСТЕР_ID>
   ```

1. Әр түйіндер тобын `vkcs_kubernetes_node_group_v2` ресурсына байланыстырыңыз:

   ```console
   terraform import vkcs_kubernetes_node_group_v2.<РЕСУРС_АТЫ> <ТҮЙІН_ТОБЫНЫҢ_ID>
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

Толығырақ [Terraform пайдалану](../../../instructions/helpers/terraform-howto#mk8s-terraform-howto-features) бөлімінде және [Terraform провайдерінің құжаттамасында](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_cluster.md#argument-reference).


## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.7;position=prefix;anchor=mk8s-post-migration-delete]}













Кластердегі жұмыс істеп тұрған ресурстар тарифтеледі және есептеу ресурстарын тұтынады. Тасымалдаудан кейін қалған PVC мен диск снимоктарын, сондай-ақ қолжетімділік аймағының өзін пайдалануды жоспарламасаңыз, оларды және олармен байланысты ресурстарды жойыңыз:

1. LINK_NOT_DEFINED(../../../concepts/storage) және LINK_NOT_DEFINED(../../../../../computing/iaas/instructions/volumes/volumes-manage) жойыңыз.

1. Ескі қолжетімділік аймағының сақтау класын (StorageClass) жойыңыз:

   ```console
   kubectl get sc -o name | grep <ЕСКІ_ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ> | xargs -I {} kubectl delete {}
   ```

   Мұнда `<ЕСКІ_ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ>` — тасымалдау орындалған қолжетімділік аймағының кіші регистрмен көрсетілген атауы.