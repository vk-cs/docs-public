# Көпаймақты сақтау кластарын пайдалану {params[number=1;position=prefix;anchor=mk8s-multiaz-storage-class]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Kubernetes подты жоспарлау кезінде оған сол подтың өзімен бірдей қолжетімділік аймағында орналасқан [тұрақты томды (PV)](../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs) [динамикалық түрде дайындауы](../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs-prepare) үшін алдын ала бапталған көпаймақты [сақтау кластарын](../../concepts/storage#mk8s-storage-storage-classes) пайдаланыңыз. Kubernetes-та подты мұндай жоспарлау үшін [Topology Spread Constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/) механизмі жауап береді. Ол жұмыс жүктемесін ([workload](https://kubernetes.io/docs/concepts/workloads/)) әртүрлі [қолжетімділік аймақтары](../../../../start/concepts/architecture#architecture-az) арасында бөлу есебінен кластердің істен шығуға төзімділігін арттыруға және жоғары қолжетімділігін (high availability) қамтамасыз етуге көмектеседі.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-multiaz-storage-class-prepare]}

1. Егер әлі жасалмаған болса, [актуалды нұсқадағы](../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) кластерді [жасаңыз](../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2).
1. Егер әлі жасалмаған болса, `kubectl` құралын [орнатып, баптаңыз](../../connect/kubectl#mk8s-kubectl).
1. `kubectl` көмегімен кластерге [қосылыңыз](../../connect/kubectl#mk8s-kubectl-check-connection).

## 1. PV үшін көпзоналық сақтау класын (StorageClass) қосыңыз {params[number=1.2;position=prefix;anchor=maz-storageclass]}

1. `StorageClass` үшін манифест файлын жасаңыз, мысалы `csi-ceph-ssd.yaml`, және оған мына мазмұнды қосыңыз:

   ```yaml
   apiVersion: storage.k8s.io/v1
   kind: StorageClass
   metadata:
     name: csi-ceph-ssd
   parameters:
     type: ceph-ssd
   provisioner: cinder.csi.openstack.org
   reclaimPolicy: Delete
   volumeBindingMode: WaitForFirstConsumer
   allowVolumeExpansion: true
   ```
   Мұнда: 
   - `type: ceph-ssd` PV үшін [диск түрін](../../concepts/storage#mk8s-storage-storage-classes) сипаттайды. 
   - `volumeBindingMode: WaitForFirstConsumer` PV жасау мен байланыстыруды сәйкес PVC пайдаланатын алғашқы под жасалған сәтке дейін кейінге қалдырады. Осылайша бұл под алдымен узелге жоспарланады, және тек сонан кейін ғана Kubernetes оған узелмен бірдей қолжетімділік зонасында PV жасайды. Бұл под пен PV әр түрлі қолжетімділік зоналарында қалған жағдайды болдырмауға мүмкіндік береді.

      Алғашқы іске қосудан кейін бұл подты басқа қолжетімділік зонасына көшіруге тырыссаңыз, ұқсас мәтіні бар қате аласыз:

      ```console
      3 node(s) had volume node affinity conflict
       ```

      Томдарды байланыстыру параметрлері туралы толығырақ [Kubernetes ресми құжаттамасында](https://kubernetes.io/docs/concepts/storage/storage-classes/#volume-binding-mode) оқи аласыз.

1. Жасалған манифестті кластерде қолданыңыз:

   ```console
   kubectl apply -f csi-ceph-ssd.yaml
   ```

## 2. Қолданба жасаңыз {params[number=1.3;position=prefix;anchor=mk8s-multiaz-storage-class-app]}

1. `test-statefulset` аттар кеңістігі үшін `StatefulSet` түріндегі жұмыс жүктемесі контроллерінің манифест файлын жасаңыз:

   <details>
   <summary>test-statefulset.yaml</summary>

   ```yaml
   apiVersion: v1
   kind: Namespace
   metadata:
     name: test-statefulset
   ---
   apiVersion: apps/v1
   kind: StatefulSet
   metadata:
     name: zone-spread
     namespace: test-statefulset
   spec:
     replicas: 3
     serviceName: zone-spread-svc
     selector:
       matchLabels:
         app: zone-spread
     template:
       metadata:
         labels:
           app: zone-spread
       spec:
         topologySpreadConstraints:
           - maxSkew: 1
             topologyKey: topology.kubernetes.io/zone
             whenUnsatisfiable: DoNotSchedule
             labelSelector:
               matchLabels:
                 app: zone-spread
         containers:
           - name: busybox
             image: busybox
             command: ["/bin/sh", "-c"]
             args: ["sleep 3600"]
             volumeMounts:
               - name: data
                 mountPath: /data
     volumeClaimTemplates:
       - metadata:
           name: data
         spec:
           accessModes:
             - ReadWriteOnce
           resources:
             requests:
               storage: 1Gi
           storageClassName: csi-ceph-ssd
   ```
   
   </details>

   Мұнда:

   - `replicas: 3` — подтар репликаларының саны.
   - `maxSkew: 1` — узелдер арасындағы подтар санының рұқсат етілген максималды айырмашылығы. Бұл мысалда ол 1-ден аспауы тиіс.

1. Манифест негізінде Kubernetes ресурсын жасаңыз:

   ```console
   kubectl apply -f test-statefulset.yaml
   ```

1. Жасалған подтар туралы ақпаратты мына командамен көріңіз:

   ```console
   kubectl get pods -n test-statefulset -o wide
   ```

   Шығару мысалы:

   ```console
   NAME            READY   STATUS    RESTARTS   AGE     IP               NODE                            NOMINATED NODE   READINESS GATES
   zone-spread-0   1/1     Running   0          2m42s   10.100.173.129   test-multiaz-node-group-ud1-0   <none>           <none>
   zone-spread-1   1/1     Running   0          2m30s   10.100.100.128   test-multiaz-node-group-ud2-2   <none>           <none>
   zone-spread-2   1/1     Running   0          2m18s   10.100.204.193   test-multiaz-node-group-ud1-1   <none>           <none>
   ```

   Бұл 2 қолжетімділік зонасында 3 под жасалғанын білдіреді: 

   - `zone-spread-0` — `UD1` зонасындағы `test-multiaz-node-group-ud1-0` узелінде;
   - `zone-spread-1` — `UD2` зонасындағы `test-multiaz-node-group-ud2-2` узелінде;
   - `zone-spread-2` — `UD1` зонасындағы `test-multiaz-node-group-ud1-1` узелінде.

1. `StorageClass` манифесті негізінде әр под үшін оның қолжетімділік зонасында PV жасалғанын тексеріңіз: 

   1. Подтар үшін жасалған PV-ді табыңыз:

      ```console
      kubectl get pv -o wide
      ```

   1. Шығарылған кестеде жасалған `csi-ceph-ssd` сақтау класы негізінде жасалған әр PVC үшін `NODE` бағанының мәндерін табыңыз. Шығару мысалы: 

      ```text
      NAME                                       ...   STATUS    STORAGECLASS   ...   NODE
      ...                                        ...   ...       ...                      
      pvc-58fd0c60-e825-42a9-a187-b9f092bb077d         Bound     csi-ceph-ssd   ...   test-multiaz-node-group-ud1-0
      pvc-eb0ee40d-6580-4902-a832-ea192e32f910   ...   Bound     csi-ceph-ssd   ...   test-multiaz-node-group-ud2-2
      pvc-f32f486e-75e9-4ba5-b553-ffbbad180b91   ...   Bound     csi-ceph-ssd   ...   test-multiaz-node-group-ud1-1
      ```

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.4;position=prefix;anchor=mk8s-multiaz-storage-class-delete-resources]}

Жұмыс істеп тұрған кластер тарификацияланады және есептеу ресурстарын тұтынады. Егер көпаймақты сақтау кластарының жұмысын тексеру үшін жасалған Kubernetes ресурстары енді қажет болмаса, оларды жойыңыз:

1. Жасалған `test-statefulset` аттар кеңістігін және онымен байланысты ресурстарды жойыңыз:

   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   
   ```console
   kubectl delete ns test-statefulset
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   
   ```console
   kubectl delete ns test-statefulset; `
   ```
   
   
   </tabpanel>
   </tabs>

1. Жасалған PV-лерді [жойыңыз](../../concepts/storage#mk8s-storage-reclaim-policies).


1. [Тоқтатыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) жасалған кластерді, оны кейінірек пайдалану үшін, немесе [жойыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) оны біржола.
