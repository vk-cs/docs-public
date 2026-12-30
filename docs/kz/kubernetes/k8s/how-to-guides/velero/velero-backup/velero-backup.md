# Қолмен резервтік көшіру {params[number=1;position=prefix;anchor=k8s-velero-backup]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Velero](https://velero.io/docs/main/) құралын кластер деректерінің резервтік көшірмелерін қолмен жасау және оларды қалпына келтіру үшін пайдаланыңыз.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=k8s-velero-backup-prepare]}


1. [Жасаңыз](/kz/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) Kubernetes кластерін өзекті нұсқада, егер бұл әлі жасалмаған болса.

   `ME1` қолжетімділік аймағында бір немесе бірнеше worker-түйіндер тобын орналастырыңыз. Кластердің қалған параметрлерін өз қалауыңыз бойынша таңдаңыз.

1. [Көз жеткізіңіз](../../../connect/kubectl#k8s-kubectl), `kubectl` көмегімен кластерге қосыла алатыныңызға.
1. [Орнатып, баптаңыз](../../../install-tools/velero#k8s-velero) Velero, егер бұл әлі жасалмаса.
1. [Орнатыңыз](/kz/tools-for-using-services/cli/openstack-cli#tools-cli-openstack) OpenStack CLI, егер бұл әлі жасалмаса. Оның көмегімен бұлтта авторизациялана алатыныңызға көз жеткізіңіз.

## 1. Қосымшаны жасаңыз {params[number=1.2;position=prefix;anchor=k8s-velero-backup-create-app]}

Резервтік көшірмені жасау және одан қалпына келтірумен танысу үшін `coffee` демо-қосымшасын жасаңыз. Бұл қосымшаға тұрақты том (persistent volume) қосылады.

1. Манифест файлын worker-түйіндер тобыңыз орналасқан қолжетімділік аймағындағы [сақтау класын](../../../concepts/storage#k8s-storage-storage-classes) көрсете отырып жасаңыз:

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

1. Манифест негізінде қажетті Kubernetes ресурстарын жасаңыз:

   ```console
   kubectl apply -f coffee.yaml
   ```

   Қосымшаның жұмысына қажетті барлық Kubernetes ресурстары `example-app` жеке аттар кеңістігіне (namespace) орналастырылады.

1. Тұрақты том үшін диск жасалғанына көз жеткізіңіз:

   1. Қосымша үшін жасалған тұрақты томды табыңыз:

      ```console
      kubectl get pv -n example-app
      ```

      Шығарылған кестеден `CLAIM` бағанында `example-app/coffee-pvc` көрсетілген тұрақты томның ID-сін табыңыз:

      ```text
      NAME                    ...   STATUS   CLAIM                    ...
      ...                     ...   ...      ...                      ...
      <ID_ПОСТОЯННОГО_ТОМА>   ...   Bound    example-app/coffee-pvc   ...
      ```

   1. Жасалған тұрақты том үшін диск ID-сін алыңыз:

      ```console
      kubectl describe pv <ID_ПОСТОЯННОГО_ТОМА> -n example-app
      ```

      Команда шығысында диск ID-сі `VolumeHandle` параметрінде болады:

      ```text
      ...
      Source:
          Type:              CSI (a Container Storage Interface (CSI) volume source)
          Driver:            cinder.csi.openstack.org
          FSType:            ...
          VolumeHandle:      <ID_ДИСКА>
          ...
      ```

   1. Осындай ID-і бар диск туралы толық ақпаратты OpenStack CLI пайдаланып алыңыз:

      ```console
      openstack volume show <ID_ДИСКА> --fit-width
      ```

1. Жүктеме теңгергішіне жария IP-мекенжай тағайындалғанша күтіңіз.

   Теңгергіштің күйін мерзімді түрде тексеріп отырыңыз:

   ```console
   kubectl get svc -n example-app
   ```

   `EXTERNAL-IP` бағанында теңгергішке тағайындалған жария IP-мекенжай пайда болуы керек.

1. NGINX сұрауларға жауап беретініне көз жеткізіңіз:

   ```console
   curl <ПУБЛИЧНЫЙ_IP_АДРЕС_БАЛАНСИРОВЩИКА>
   ```

   Келесі мәтін шығарылуы керек:

   ```text
   The coffee pod says Hello World to everyone! This file is located on the dynamically claimed Cinder ReadWriteOnce persistent volume.
   ```

## 2. Қосымшаның резервтік көшірмесін жасаңыз {params[number=1.3;position=prefix;anchor=k8s-velero-backup-create]}

1. Қосымшаның жұмысына қажетті ресурстар орналасқан `example-app` аттар кеңістігінің толық қолмен резервтік көшірмесін жасаңыз:

   ```console
   velero backup create coffee-backup --include-namespaces example-app
   ```

1. Резервтік көшірме туралы егжей-тегжейлі ақпаратты жүктеңіз:

   ```console
   velero backup describe coffee-backup
   ```

   <warn>

   

   Әдепкі бойынша резервтік көшірменің өмір сүру уақыты – 720 сағат. Осы уақыт өткеннен кейін резервтік көшірме жойылады.

   

   </warn>

1. (Опционалды) Резервтік көшіру операциясының логтарын қараңыз:

   ```console
   velero backup logs coffee-backup
   ```
1. (Опционалды) [Баптаңыз](../../../how-to-guides/velero/backup-schedule#k8s-backup-schedule) резервтік көшірмелерді автоматты түрде жасау кестесін.

## 3. Қосымшаны резервтік көшірмеден қалпына келтіріңіз {params[number=1.4;position=prefix;anchor=k8s-velero-backup-restore]}

1. Қосымшаның істен шығуын имитациялаңыз. Ол үшін қосымшаның жұмысына қажетті ресурстар орналасқан `example-app` аттар кеңістігін жойыңыз:

   ```console
   kubectl delete ns example-app
   ```

1. Бұрын жасалған резервтік көшірмеден қалпына келтіруді орындаңыз:

   ```console
   velero restore create --from-backup coffee-backup
   ```

   Команда деректерді резервтік көшіру орындалған сол кластерге қалпына келтіреді. Егер деректерді жаңа кластерге қалпына келтіру қажет болса:

   1. [Жасаңыз](../../../instructions/create-cluster/create-webui#k8s-create-webui) кластер.
   1. [Орнатыңыз Velero](../../../install-tools/velero#k8s-velero) кластерге.
   1. Жоғарыда келтірілген команданы орындаңыз.

1. Жүктеме теңгергішіне жария IP-мекенжай тағайындалғанша күтіңіз.

   Теңгергіштің күйін мерзімді түрде тексеріп отырыңыз:

   ```console
   kubectl get svc -n example-app
   ```

   `EXTERNAL-IP` бағанында теңгергішке тағайындалған жария IP-мекенжай пайда болуы керек.

1. NGINX сұрауларға жауап беретініне көз жеткізіңіз:

   ```console
   curl <ПУБЛИЧНЫЙ_IP_АДРЕС_БАЛАНСИРОВЩИКА>
   ```

   Келесі мәтін шығарылуы керек:

   ```text
   The coffee pod says Hello World to everyone! This file is located on the dynamically claimed Cinder ReadWriteOnce persistent volume.
   ```

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.5;position=prefix;anchor=k8s-velero-backup-delete]}

Жұмыс істеп тұрған кластер тарифтеледі және есептеу ресурстарын тұтынады. Егер Velero құралы мен оның көмегімен резервтік көшіруді тексеру үшін жасалған Kubernetes ресурстары енді қажет болмаса, оларды жойыңыз:

1. Жасалған `example-app` аттар кеңістігін және онымен байланысты ресурстарды, сондай-ақ жасалған резервтік көшірмені жойыңыз:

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

1. Velero-ны жойыңыз:

   ```console
   velero uninstall
   ```

1. [Жойыңыз](/kz/storage/s3/instructions/objects/manage-object#s3-instructions-manage-object-delete) Velero пайдаланған бакеттен резервтік көшірмелерді.

   Қажет болса, сондай-ақ [бакеттің өзін де жойыңыз](/kz/storage/s3/instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete).


1. [Тоқтатыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) жасалған кластерді, оны кейінірек пайдалану үшін, немесе [жойыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) оны біржола.

