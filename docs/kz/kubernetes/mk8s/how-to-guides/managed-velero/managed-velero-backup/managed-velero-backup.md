# Қолмен резервтік көшіру {params[number=1;position=prefix;anchor=mk8s-velero-backup-managed]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Кластер деректерінің резервтік көшірмелерін қолмен жасау және оларды қалпына келтіру үшін [Velero](../../../concepts/addons-and-settings/addons#mk8s-addons-velero) аддонын пайдаланыңыз.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-velero-backup-managed-prepare]}


1. [Жасаңыз](/kz/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) Kubernetes кластерін өзекті нұсқада, егер бұл әлі жасалмаған болса.
1. `kubectl` көмегімен кластерге қосыла алатыныңызға [көз жеткізіңіз](../../../connect/kubectl#mk8s-kubectl).
1. Әлі жасалмаса, [OpenStack CLI орнатыңыз](../../../../../tools-for-using-services/cli/openstack-cli#tools-cli-openstack). Оның көмегімен бұлтта авторизациялана алатыныңызға көз жеткізіңіз.
1. Әлі орнатылмаса, [Velero аддонын орнатыңыз](../../../instructions/addons/advanced-installation/install-advanced-velero#mk8s-install-advanced-velero).

## 1. Қосымшаны жасаңыз {params[number=1.2;position=prefix;anchor=mk8s-velero-backup-managed-create-app]}





Резервтік көшірме жасаумен және одан қалпына келтірумен танысу үшін `coffee` демо-қосымшасын жасаңыз. Бұл қосымшаға тұрақты том (persistent volume) қосылады.

1. Манифест файлын worker-түйіндер тобыңыз орналасқан қолжетімділік аймағындағы [сақтау класын](../../../concepts/storage#mk8s-storage-storage-classes) көрсете отырып жасаңыз:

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
     storageClassName: "<САҚТАУ_КЛАСЫ>"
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

1. Манифестті кластерге қолданыңыз:

   ```console
   kubectl apply -f coffee.yaml
   ```

   Манифест қосымшаның жұмысына қажетті барлық Kubernetes ресурстарын `example-app` аттар кеңістігінде жасайды.

1. Тұрақты том үшін диск жасалғанына көз жеткізіңіз:

    1. Қосымша үшін жасалған тұрақты томды табыңыз:

       ```console
       kubectl get pv -n example-app
       ```

       Шығыста `CLAIM` бағанында `example-app/coffee-pvc` көрсетілген тұрақты томның идентификаторын табыңыз.
       Команда шығысының мысалы:

       ```text
       NAME                    ...   STATUS   CLAIM                    ...
       ...                     ...   ...      ...                      ...
       <ID_ПОСТОЯННОГО_ТОМА>   ...   Bound    example-app/coffee-pvc   ...
       ```

    1. Жасалған тұрақты том үшін диск идентификаторын алыңыз:

       ```console
       kubectl describe pv <ID_ПОСТОЯННОГО_ТОМА> -n example-app
       ```

       Команда шығысында диск идентификаторы `VolumeHandle` параметрінде болады.
       Шығыс мысалы:

       ```text
       ...
       Source:
           Type:          CSI (a Container Storage Interface (CSI) volume source)
           Driver:        cinder.csi.openstack.org
           FSType:        ...
           VolumeHandle:  <ID_ДИСКА>
           ...
       ```

    1. OpenStack CLI пайдаланып, осындай идентификаторы бар диск туралы толық ақпаратты алыңыз:

       ```console
       openstack volume show <ID_ДИСКА> --fit-width
       ```

1. Теңгергішке [Floating IP-мекенжайы](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip) тағайындалғанын күтіңіз.

   Теңгергіштің күйін мерзімді түрде тексеріп отырыңыз:

   ```console
   kubectl get svc -n example-app
   ```

   `EXTERNAL-IP` бағанында теңгергішке тағайындалған Floating IP-мекенжайы пайда болуы тиіс.

1. NGINX сұрауларға жауап беретініне көз жеткізіңіз:

   ```console
   curl <FLOATING_IP_АДРЕС_БАЛАНСИРОВЩИКА>
   ```

   Күтілетін нәтиже:

   ```text
   The coffee pod says Hello World to everyone! This file is located on the dynamically claimed Cinder ReadWriteOnce persistent volume.
   ```






## 2. Қосымшаның резервтік көшірмесін жасаңыз {params[number=1.3;position=prefix;anchor=mk8s-velero-backup-managed-create]}

1. `coffee-backup.yaml` манифестін жасаңыз:

   ```yaml
   apiVersion: velero.io/v1
   kind: Backup
   metadata:
     name: coffee-backup
     namespace: velero
   spec:
     includedNamespaces:
       - example-app
   ```

1. Манифестті кластерге қолданыңыз:

   ```console
   kubectl apply -f coffee-backup.yaml
   ```

   Бұл манифест қосымшаның жұмысына қажетті ресурстар орналасқан `example-app` аттар кеңістігінің толық қолмен жасалған резервтік көшірмесін жасайды. Жасалған резервтік көшірменің өмір сүру мерзімі әдепкі бойынша — 72 сағат. Бұл уақыт өткеннен кейін резервтік көшірме жойылады.

1. (Қалауыңыз бойынша) Резервтік көшірмелерді автоматты түрде жасау кестесін [баптаңыз](../../../how-to-guides/managed-velero/managed-backup-schedule#mk8s-backup-schedule-managed).

## 3. Қосымшаны резервтік көшірмеден қалпына келтіріңіз {params[number=1.4;position=prefix;anchor=mk8s-velero-backup-managed-restore]}

1. Қосымшаның істен шығуын имитациялаңыз. Ол үшін қосымшаның жұмысына қажетті ресурстар орналасқан `example-app` аттар кеңістігін жойыңыз:

   ```console
   kubectl delete ns example-app
   ```

1. `coffee-restore.yaml` манифестін жасаңыз:

   ```yaml
   apiVersion: velero.io/v1
   kind: Restore
   metadata:
     name: coffee-restore
     namespace: velero
   spec:
     backupName: coffee-backup
   ```

1. Манифестті кластерге қолданыңыз:

   ```console
   kubectl apply -f coffee-restore.yaml
   ```

   Бұл манифест бұрын жасалған резервтік көшірмеден ресурстарды қалпына келтіреді. Деректер резервтік көшіру орындалған сол кластерде қалпына келтіріледі. Деректерді жаңа кластерге қалпына келтіру қажет болса:

    1. Кластерді [жасаңыз](../../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2).
    1. Кластерге [Velero аддонын орнатыңыз](../../../instructions/addons/advanced-installation/install-advanced-velero#mk8s-install-advanced-velero).
    1. `coffee-restore.yaml` манифестін жасап, оны қолданыңыз.

1. Резервтік көшірмені қалпына келтіргеннен кейін қалған жүктеуіш теңдестіргішінің идентификаторы бар аннотацияны жойыңыз:

   ```console
   kubectl -n example-app annotate service coffee-svc loadbalancer.openstack.org/load-balancer-id-
   ```

   Осыдан кейін жаңа жүктеу теңдестіргіші жасалады.

1. Жүктеу теңдестіргішіне [Floating IP-мекенжайы](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip) тағайындалғанын күтіңіз.

   Теңдестіргіштің күйін мерзімді түрде тексеріп отырыңыз:

   ```console
   kubectl get svc -n example-app
   ```

   `EXTERNAL-IP` бағанында теңдестіргішке тағайындалған Floating IP-мекенжайы пайда болуы тиіс.

1. NGINX сұрауларға жауап беретініне көз жеткізіңіз:

   ```console
   curl <FLOATING_IP_ТЕҢДЕСТІРГІШ_МЕКЕНЖАЙЫ>
   ```

   Күтілетін нәтиже:

   ```text
   The coffee pod says Hello World to everyone! This file is located on the dynamically claimed Cinder ReadWriteOnce persistent volume.
   ```

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.5;position=prefix;anchor=mk8s-velero-backup-managed-delete]}









Жұмыс істеп тұрған кластер тарифтеледі және есептеу ресурстарын тұтынады. Velero аддоны көмегімен резервтік көшіруді тексеру үшін жасалған Kubernetes ресурстары енді қажет болмаса, оларды жойыңыз:

1. Жасалған `example-app` аттар кеңістігін және онымен байланысты ресурстарды, сондай-ақ жасалған резервтік көшірмені жойыңыз:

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

1. (Опционалды түрде) `velero` аттар кеңістігін жойыңыз. Ол үшін:

   1. Аддонның Custom Resource Definitions (CRD) ресурстарына қатысты жасалған инстанстарды [жойыңыз](../../../instructions/addons/manage-addons#mk8s-manage-addons-delete).
   1. Команданы орындаңыз:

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

1. Velero аддоны пайдаланған бакеттен резервтік көшірмелерді [жойыңыз](/kz/storage/s3/instructions/objects/manage-object#s3-instructions-manage-object-delete).

   Қажет болса, [бакеттің өзін де жойыңыз](/kz/storage/s3/instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete).


1. [Тоқтатыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) жасалған кластерді, оны кейінірек пайдалану үшін, немесе [жойыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) оны біржола.
