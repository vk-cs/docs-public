# Кесте бойынша резервтік көшірмелеу {params[number=1;position=prefix;anchor=mk8s-backup-schedule-managed]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Кластерлердің резервтік көшірмелерін [cron](https://crontab.guru/every-1-minute) форматындағы берілген кесте бойынша конфигурациялау және осы кесте негізінде кластерді қалпына келтіру үшін [Velero](../../../concepts/addons-and-settings/addons#mk8s-addons-velero) аддонын пайдаланыңыз.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-backup-schedule-managed-prepare]}


1. [Жасаңыз](/kz/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) Kubernetes кластерін өзекті нұсқада, егер бұл әлі жасалмаған болса.
1. [`kubectl` көмегімен кластерге қосыла алатыныңызды көріңіз](../../../connect/kubectl#mk8s-kubectl).
1. [Velero аддонын орнатыңыз](../../../instructions/addons/advanced-installation/install-advanced-velero#mk8s-install-advanced-velero), егер бұл әлі жасалмаса.

## 1. Қосымшаны жасаңыз {params[number=1.2;position=prefix;anchor=mk8s-velero-backup-schedule-managed-create-app]}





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






## 2. Резервтік көшірмелеу кестесін жасаңыз {params[number=1.3;position=prefix;anchor=mk8s-backup-schedule-managed-create-schedule]}

1. `coffee-schedule.yaml` манифестін жасаңыз:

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

   Мұнда:

   - `coffee-schedule` — кестенің атауы, оны кейін резервтік көшірмелеу кестелерінің тізімінен таба аласыз. 
   - `velero` — кестені конфигурациялайтын кластердің атаулар кеңістігі.

      <details>
      <summary>Резервтік көшірмелеуде бірнеше атаулар кеңістігін қалай пайдалануға болады</summary>


      Қажетті атаулар кеңістіктерін `includedNamespaces` блогында көрсетіңіз. Мысал:

      ```yaml
      includedNamespaces:
        - example-app
        - another-namespace
        - logging
      ```

      
      </details>

      <details>
      <summary>Резервтік көшірмелеуден белгілі бір атаулар кеңістіктерін қалай алып тастауға болады</summary>


      `excludedNamespaces` блогын қосып, оған қажетті атаулар кеңістіктерін көрсетіңіз. Мысал:

      ```yaml
      excludedNamespaces:
       - example-app-test
      ```

      
      </details>

   - `schedule` — резервтік көшірмелерді жасау уақытын [cron](https://crontab.guru/every-1-minute) форматында орнататын параметр, мысалы `*/10 * * * *` — әр 10 минут сайын. Әр таңба нақты бір уақыт мәніне жауап береді.

      <details>
      <summary>Резервтік көшірмелерді жасау уақытын қалай орнатуға болады</summary>
  

      ```txt
      ┌───────────── минуттар (0 - 59)
      │ ┌───────────── сағаттар (0 - 23)
      │ │ ┌───────────── ай күні (1 - 31)
      │ │ │ ┌───────────── ай (1 - 12)
      │ │ │ │ ┌───────────── апта күні (0 - 6) — жексенбіден сәбиге дейін; 7 — кейбір жүйелерде де жексенбі
      │ │ │ │ │                                   
      │ │ │ │ │
      │ │ │ │ │
      * * * * *
      ```
      
      </details> 

1. Манифестті кластерде қолданыңыз: 

   ```console
   kubectl apply -f coffee-schedule.yaml
   ```

Мұндай кесте жұмысының нәтижесінде резервтік көшірмелер әр 10 минут сайын жасалады. Әр резервтік көшірменің атауы `<КЕСТЕНІҢ_АТАУЫ>-<TIMESTAMP>` форматында болады, мұнда `<TIMESTAMP>` — оның жасалу уақыты. Атау мысалы: `daily-backup-20260805070000`.

Резервтік көшірменің әдепкі өмір сүру уақыты — 72 сағат. Осы уақыт өткеннен кейін резервтік көшірме жойылады.

## 3. Кесте бойынша жасалған көшірмеден деректерді қалпына келтіріңіз {params[number=1.4;position=prefix;anchor=mk8s-backup-schedule-managed-perform-backup]}

1. `coffee-schedule-restore.yaml` манифестін жасаңыз:

   ```yaml
   apiVersion: velero.io/v1
   kind: Restore
   metadata:
     name: coffee-schedule-restore
     namespace: velero
   spec:
     scheduleName: coffee-schedule
   ```

1. Манифестті кластерде қолданыңыз: 

   ```console
   kubectl apply -f coffee-schedule-restore.yaml
   ```

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.5;position=prefix;anchor=mk8s-backup-schedule-managed-delete]}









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


