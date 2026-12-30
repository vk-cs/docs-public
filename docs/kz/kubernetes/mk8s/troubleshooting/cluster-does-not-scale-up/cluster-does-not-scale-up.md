# Автоматты масштабтау кезінде жаңа тораптар қосылмайды {params[number=1;position=prefix;anchor=mk8s-cluster-does-not-scale-up]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Автоматты масштабтау агенті (Cluster Autoscaler)](../../concepts/cluster-autoscaler#mk8s-cluster-autoscaler) жұмыс істеп тұрғанына қарамастан, жаңа тораптар қосылмайды, ал подтар `Pending` күйінде болады.

Мұндай мінез-құлықтың бірнеше себебі болуы мүмкін. Мәселе шешілгенше бір шешімнен келесісіне өтіп, қадамдарды ретімен орындаңыз.

<details>
<summary>Подтар үшін қажетті есептеу ресурстарына сұраулар берілмеген</summary>


1. `kubectl` көмегімен [кластерге қосылыңыз](../../connect/kubectl#mk8s-kubectl).
1. Мәселе байқалатын подтың манифестін келесі пәрменмен шығарыңыз:

   ```console
   kubectl describe pod <ИМЯ_ПОДА>
   ```
1. Егер под манифестінде `resources.requests` блогы болмаса, оны қосып, онда сұралатын есептеу ресурстарын көрсетіңіз. Мысал:

   ```yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: frontend
   spec:
     containers:
     - name: app
       image: images.my-company.example/app:v4
       resources:
         requests:
           memory: "64Mi"
           cpu: "250m"
         limits:
           memory: "128Mi"
           cpu: "500m"
     - name: log-aggregator
       image: images.my-company.example/log-aggregator:v6
       resources:
         requests:
           memory: "64Mi"
           cpu: "250m"
         limits:
           memory: "128Mi"
         cpu: "500m"
   ```

Ресурстар туралы толығырақ [Ресурстарды пайдалануды шектеу](../../reference/resource-limiting#mk8s-resource-limiting) бөлімінде және [Kubernetes ресми құжаттамасында](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/).
</details>

<details>
<summary>Тораптардың мақсатты тобы тораптардың ең көп санына жетіп қойған</summary>


1. Тораптар тобындағы тораптар санын қараңыз.

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   <tab>kubectl</tab>
   </tablist>
   <tabpanel>
   
   
   1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
   1. Қажетті кластер орналасқан жобаны таңдаңыз.
   1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
   1. Қажетті кластер мен ондағы тораптар тобын табыңыз.
   1. Қажетті тораптар тобы үшін ![](../../../../assets/more-icon.svg "inline") батырмасын басып, **Масштабтау баптаулары** тармағын таңдаңыз және **Автоматты масштабтауды қосу** опциясын қосыңыз.
   1. Пайда болған терезеде **Тораптардың ең көп саны** және **Тораптар саны** өрістерінің мәндерін салыстырыңыз. Егер олар бірдей болса, демек топта тораптардың ең көп санына жеткен.
   
   
   </tabpanel>
   <tabpanel>
   
   
   1. `kubectl` көмегімен [кластерге қосылыңыз](../../connect/kubectl#mk8s-kubectl).
   1. [автоматты масштабтау агентінің логтарында](../../how-to-guides/autoscaler-logs#mk8s-autoscaler-logs) `max size reached` бар ескертулердің бар-жоғын тексеріңіз. Егер бар болса, топта тораптардың ең көп санына жеткен.
   
   
   </tabpanel>
   </tabs>

1. [Тораптардың](../../instructions/scale#mk8s-instructions-scale-horizontal-autoscaling-worker-nodes) ең көп санын қажетті мәнге дейін ұлғайтыңыз.

Толығырақ [Worker-тораптар тобын басқару](../../instructions/manage-node-group#mk8s-manage-node-group) бөлімінде.
</details>

<details>
<summary>VK Cloud жобасында vCPU, RAM немесе виртуалды машиналарға арналған квоталар таусылған</summary>


1. vCPU, RAM және виртуалды машиналарға арналған квоталарды қараңыз.

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   <tab>kubectl</tab>
   </tablist>
   <tabpanel>
   
   

   1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).

   
   
   1. Жеке кабинет бетінің тақырыбындағы пайдаланушы атын басыңыз, ашылмалы тізімнен **Квоталарды басқару** тармағын таңдаңыз. Квоталар беті ашылады.
   
      Осы бетке **Жоба баптаулары** тармағын таңдап, **Квоталар** қойындысына өту арқылы да кіруге болады.
   
   1. Қажетті квотаның оң жағындағы ![Ақпарат](/kz/tools-for-using-services/account/instructions/project-settings/manage/assets/i-icon.svg "inline") белгішесін басыңыз. Квотаның қандай объектілермен және қандай сервистерде жұмсалып жатқаны туралы ақпарат көрсетіледі.
   
   
   

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. `kubectl` көмегімен [кластерге қосылыңыз](../../connect/kubectl#mk8s-kubectl).
   1. [автоматты масштабтау агентінің логтарында](../../how-to-guides/autoscaler-logs#mk8s-autoscaler-logs) `quota exceeded` бар ескертулердің бар-жоғын тексеріңіз. Егер бар болса, жобада тиісті ресурстарға арналған квоталар таусылған.

   
   
   </tabpanel>
   </tabs>

1. Егер квоталар таусылып, жобаға қосымша квоталар қажет болса, нұсқалардың бірін таңдаңыз:

   - Квоталарды босату үшін пайдаланылмайтын ресурстарды жойыңыз.
   - [Квоталарды ұлғайтыңыз](../../../../tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota).

Квоталар туралы толығырақ [Квоталар мен лимиттер](../../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) мақаласында.
</details>

<details>
<summary>Жоспарлағыш шектеулері: под үшін талаптар мен ережелер көрсетілген, оларға бірде-бір бар немесе ықтимал жаңа торап сәйкес келмейді</summary>


1. `kubectl` көмегімен [кластерге қосылыңыз](../../connect/kubectl#mk8s-kubectl).
1. [автоматты масштабтау агентінің логтарында](../../how-to-guides/autoscaler-logs#mk8s-autoscaler-logs) `predicate failed` бар ескертулердің бар-жоғын тексеріңіз. Егер бар болса, мәселе жоспарлау ережелерінде.
1. Мәселе байқалатын подтың манифестін келесі пәрменмен шығарыңыз:

   ```console
   kubectl describe pod <ИМЯ_ПОДА>
   ```

1. Манифест шығаруында жоспарлау ережелерін қараңыз. Олар тораптар селекторы (`nodeSelector`), тораптарды орналастыру ережелері (`affinity`) немесе ерекшеліктер (`tolerations`) арқылы берілуі мүмкін. Егер бар немесе ықтимал жаңа тораптар қолданыстағы жоспарлау ережелерінің ешқайсысына сәйкес келмесе, нұсқалардың бірін таңдаңыз:

   - [Под ережелерін](../../instructions/manage-node-group#mk8s-manage-node-group-labels-taints) көрсетілген ережелермен және талаптармен сәйкестендіріңіз.
   - [Көрсетілген талаптарға](../../instructions/manage-node-group#mk8s-manage-node-group) сәйкес келетін жаңа тораптар тобын қосыңыз.

Белгілер, шектеулер және ерекшеліктер туралы толығырақ [Белгілер мен шектеулер](../../reference/labels-and-taints#mk8s-labels-and-taints) бөлімінде.
</details>

<details>
<summary>Под басқа қолжетімділік аймағындағы тұрақты томға байланған, бұл қайшылық тудырады</summary>


1. `kubectl` көмегімен [кластерге қосылыңыз](../../connect/kubectl#mk8s-kubectl).
1. Қайшылық байқалатын подтың манифестін келесі пәрменмен шығарыңыз:

   ```console
   kubectl describe pod <ИМЯ_ПОДА>
   ```

1. Манифест шығаруында `volume node affinity conflict` деп басталатын ескертулерді іздеңіз. Мұндай ескертулер подтың басқа қолжетімділік аймағындағы томға байланғанын және бұл том қолжетімді торапта жоспарлана алмайтынын көрсетеді.

   Егер мұндай ескертулер болса:
   1. Кластеріңіздің сақтау класы (StorageClass) манифестіндегі `volumeBindingMode` мәнін `WaitForFirstConsumer` етіп өзгертіңіз. Осы параметрмен Kubernetes алдымен бірінші под жоспарланғанша күтеді, содан кейін томды нақты торапқа байлайды.
   1. Кластердің сақтау класы манифестіндегі өзгерістерді қолданыңыз:

      ```console
      kubectl apply -f <ИМЯ_ФАЙЛА_МАНИФЕСТА_КЛАССА_ХРАНЕНИЯ>
      ```

Томдар туралы толығырақ [Тұрақты томдар және PVC](../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs) бөлімінде.
</details>

<details>
<summary>Под қолжетімді тораптар топтарындағы кез келген виртуалды машина түрі ұсына алатыннан көбірек ресурстар сұрайды</summary>


1. `kubectl` көмегімен [кластерге қосылыңыз](../../connect/kubectl#mk8s-kubectl).
1. Мәселе байқалатын подтың манифестін келесі пәрменмен шығарыңыз:

   ```console
   kubectl describe pod <ИМЯ_ПОДА>
   ```

1. `resources.requests` блогында көрсетілген ресурстарды тиісті [тораптар топтарындағы](/kz/kubernetes/k8s/instructions/helpers/node-group-settings#mk8s-node-group-settings) виртуалды машиналардың сипаттамаларымен салыстырыңыз.

1. Егер ресурстар жеткіліксіз болса, ресурстар саны бойынша қолайлы [виртуалды машина үлгісі](../../concepts/flavors#mk8s-flavors-vm-flavor) бар жаңа тораптар тобын [жасаңыз](/kz/kubernetes/mk8s/instructions/manage-node-group#mk8s-manage-node-group-add-group).

Ресурстар туралы толығырақ [Ресурстарды пайдалануды шектеу](../../reference/resource-limiting#mk8s-resource-limiting) бөлімінде және [Kubernetes ресми құжаттамасында](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/).
</details>

Егер мәселе сақталса, [техникалық қолдау қызметіне](/kz/contacts) хабарласыңыз.
