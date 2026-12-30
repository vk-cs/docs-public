# LL NVMe дискілерін worker-түйіндерге қосу {params[number=1;position=prefix;anchor=mk8s-llnvme-disks]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[LL NVMe](../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types) (Low Latency NVMe) — [техникалық қолдау](/kz/contacts) арқылы сұрау бойынша жоғары өнімді конфигурацияларда VK Cloud платформасында қолжетімді [жылдам жауап беретін жергілікті дискілер](../../../../computing/iaas/concepts/data-storage/volume-sla#iaas-volume-sla-llnvme). VK Cloud платформасындағы барлық дискілердің ішінде олардың кідірісі ең аз: кепілдендірілген жауап беру уақыты 0,5 мс-тан аспайды. VK Cloud платформасындағы басқа дискілерден айырмашылығы, LL NVMe дискісі жергілікті болып табылады, яғни ол өзі қосылған ВМ орналасқан гипервизордың өзінде орналасады.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-llnvme-disks-prepare]}

1. Worker-түйіндерге LL NVMe дискісін қосуға арналған конфигурацияға қол жеткізу үшін [техникалық қолдауға](/kz/contacts) хабарласыңыз. Бұл конфигурация мыналарды қамтиды:

   - диск түрі: `ef-nvme`;
   - осы диск түріне негізделген түйіндер тобына арналған [ВМ конфигурация қалыптауы](../../../../computing/iaas/concepts/vm/flavor#iaas-concepts-vm-flavor).

    Келесі қадамдарға өтпес бұрын осы конфигурацияға қолжеткізуді күтіңіз.


1. [Жасаңыз](/kz/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) Kubernetes кластерін өзекті нұсқада, егер бұл әлі жасалмаған болса.

1. VK Cloud жеке кабинетінде LL NVMe үшін конфигурацияға негізделген ВМ-мен түйіндер тобын [қосыңыз](../../instructions/manage-node-group#mk8s-manage-node-group-add-group):

   - **Виртуалды машиналар санаты**: `ВМ с локальными дисками`.
   - **Node-түйіндерінің түрі**: Low Latency NVMe дискісіне арналған ВМ конфигурация қалыбы (`NVME` осындай қалып атауында болады).
   - Қалған баптауларды өзгертпей қалдырыңыз.

1. [`kubectl` орнатып, баптаңыз](../../connect/kubectl#mk8s-kubectl), егер бұл әлі жасалмаса.
1. [Кластерге](../../connect/kubectl#mk8s-kubectl-connect) `kubectl` көмегімен қосылыңыз.

## 1. LL NVMe дискілері үшін сақтау класын (StorageClass) қосыңыз {params[number=1.2;position=prefix;anchor=mk8s-llnvme-disks-nvme-storageclass]}

1. `StorageClass` үшін, мысалы, `csi-ef-nvme.yaml` манифест файлын жасаңыз және оған келесі мазмұнды қосыңыз:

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
   Мұнда:
   - `type: ef-nvme` LL NVMe диск түрін сипаттайды. 
   - `volumeBindingMode: WaitForFirstConsumer` [Persistent Volume Claim](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#introduction) пайдаланатын под жасалғанға дейін [тұрақты томды](../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs) (persistent volume) құру мен байланыстыруды кейінге қалдыруға мүмкіндік береді. Бұл Kubernetes дискіні под түйінге жоспарланғаннан кейін жасауы үшін қажет.

      Томдарды байланыстыру баптаулары туралы толығырақ [Kubernetes ресми құжаттамасында](https://kubernetes.io/docs/concepts/storage/storage-classes/#volume-binding-mode). 
   - `localToNode: "true"` дискілердің өздері байланыстырылатын ВМ-мен бір гипервизорларда орналасуын қамтамасыз етеді.

1. Кластерде жасалған манифесті қолданыңыз:

   ```console
   kubectl apply -f csi-ef-nvme.yaml
   ```

## 2. Қолданба жасаңыз {params[number=1.3;position=prefix;anchor=mk8s-llnvme-disks-nvme-app]}

LL NVMe дискілерін worker-түйіндерге қосу процесін зерттеу үшін `coffee` тестілік қолданбасын іске қосыңыз.

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Подтың LL NVMe дискілері бар түйіндерге орналасуын қамтамасыз ету үшін бұрын жасалған түйіндер тобына `disktype: ef-nvme` меткасын [қосыңыз](../../instructions/manage-node-group#mk8s-manage-node-group-labels-taints):

   - **Key**: `disktype`.
   - **Value**: `ef-nvme`.
   - Қалған баптауларды өзгертпей қалдырыңыз.

   <warn>

   
   Подты кейін басқа түйінге көшіру дискінің миграциясына және өнімділіктің уақытша төмендеуіне әкелуі мүмкін. Жұмыс жүктемелерін баптаған кезде тұрақты өнімділікті сақтау үшін LL NVMe дискілері бар подтарды түйіндер арасында көшіруден аулақ болуға тырысыңыз.
   

   </warn>

1. Манифест файлын жасаңыз:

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

1. Манифест негізінде қажетті Kubernetes ресурстарын жасаңыз:

   ```console
   kubectl apply -f coffee.yaml
   ```

   Қолданбаның жұмысына қажетті барлық Kubernetes ресурстары `example-app` жеке namespace кеңістігіне орналастырылады.

1. Жасалған диск `StorageClass` манифесті негізінде тұрақты томмен байланыстырылғанына көз жеткізіңіз:

   1. Қолданба үшін жасалған тұрақты томды табыңыз:

      ```console
      kubectl get pv -n example-app
      ```

   1. Шығарылған кестеде `CLAIM` бағанында `example-app/coffee-pvc`, ал `STORAGECLASS` бағанында `csi-ef-nvme` көрсетілген тұрақты том идентификаторын табыңыз:

      ```text
      NAME                                       ...   STATUS   CLAIM                    STORAGECLASS   ...
      ...                                        ...   ...      ...                      ...            ...
      <тұрақты том идентификаторы>               ...   Bound    example-app/coffee-pvc   csi-ef-nvme    ...
      ```

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.4;position=prefix;anchor=mk8s-llnvme-disks-delete]}

Жұмыс істеп тұрған кластер тарификацияланады және есептеу ресурстарын тұтынады. Егер LL NVMe дискілерінің жұмысын тексеру үшін жасалған Kubernetes ресурстары сізге енді қажет болмаса, оларды жойыңыз:

1. Жасалған `example-app` namespace кеңістігін және онымен байланысты ресурстарды жойыңыз:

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

1. [Жасаған](../../concepts/storage#mk8s-storage-reclaim-policies) тұрақты томды жойыңыз.


1. [Тоқтатыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) жасалған кластерді, оны кейінірек пайдалану үшін, немесе [жойыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) оны біржола.

