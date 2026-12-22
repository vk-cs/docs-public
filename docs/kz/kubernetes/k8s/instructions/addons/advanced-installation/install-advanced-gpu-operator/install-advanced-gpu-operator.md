# GPU Operator {params[number=1;position=prefix;anchor=k8s-install-advanced-gpu-operator]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>



## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=k8s-install-advanced-gpu-operator-prep]}


1. Аддонды орнату үшін жеткілікті ресурстарыңыз бар екеніне көз жеткізу мақсатында оның [жүйелік талаптарымен](/kz/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) танысыңыз.

1. (Қосымша) worker-түйіндер топтарын [қолмен масштабтауды орындаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-vertical-worker-nodes) немесе [автоматты масштабтауды баптаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-horizontal-autoscaling-worker-nodes).


## Аддонды орнату {params[number=1.2;position=prefix;anchor=k8s-install-advanced-gpu-operator-install]}

[GPU Operator](../../../../concepts/addons-and-settings/addons#k8s-addons-gpu-operator) аддоны GPU-мен жабдықталған worker-түйіндерде жұмыс істейді, сондықтан ол үшін тек [жеке түйіндерге орнату](../../../../concepts/addons-and-settings/addons#k8s-addons-install-features) қолжетімді. Кластерге GPU-мен жабдықталған worker-түйіндерді қосу мүмкіндігі болуы үшін [Cloud GPU қызметін қосыңыз](https://cloud.vk.ru/cloud-gpu/).

1. Аддонды орнатуға арналған жеке worker-түйіндер тобын дайындаңыз, егер бұл әлі жасалмаса:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

   1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
   
   1. Қажетті кластер орналасқан жобаны таңдаңыз.
   1. **Кластеры Kubernetes → Кластеры Kubernetes** бөліміне өтіңіз.
   1. Тізімнен қажетті кластерді табыңыз.

   1. Кластерде аддондар орналастырылатын GPU-мен жабдықталған жеке worker-түйіндер тобы бар екеніне көз жеткізіңіз.

      Мұндай топ болмаса — [топты қосыңыз](../../../manage-node-group#k8s-manage-node-group-add-group).

   1. (Қалауыңыз бойынша) Егер GPU-мен жабдықталған түйіндерде тек GPU ресурстарын қажет ететін процестер орындалуы керек болса, осы түйіндер тобына шектеу (taint) [орнатыңыз](../../../manage-node-group#k8s-manage-node-group-labels-taints):
   

      - `NoSchedule` әсері (effect);
      - `nvidia.com` кілті;
      - `gpu` мәні.

   
   
   </tabpanel>
   </tabs>
   

1. Аддонды орнатыңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   <tab>Terraform</tab>
   </tablist>
   <tabpanel>
   
   

   1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
   
   1. Қажетті кластер орналасқан жобаны таңдаңыз.
   1. **Кластеры Kubernetes → Кластеры Kubernetes** бөліміне өтіңіз.
   1. Қажетті кластердің атын басыңыз.
   1. **Аддоны** қойындысына өтіңіз.
   1. `gpu-operator` аддонының карточкасындағы **Установить** түймесін басып, **Установить аддон** түймесін басыңыз.
   1. (Қалауыңыз бойынша) Өзгертіңіз:

      - таңдалған нұсқаны;
      - қосымшаның атауын;
      - аддон орнатылатын атаулар кеңістігінің атауын;
      - [аддонды баптау кодын](#k8s-install-advanced-gpu-operator-edit-code).

        <warn>

        
        Дұрыс берілмеген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.
        

        </warn>
   

   1. **Установить аддон** түймесін басыңыз.

      Аддонның кластерге орнатылуы басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. [Terraform орнатыңыз және ортаны баптаңыз](../../../../../../tools-for-using-services/terraform/quick-start), егер бұл әлі жасалмаса.
   1. Кластерді сипаттайтын Terraform конфигурациялық файлдарыңызға қосыңыз:

      - [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md) ресурсы;
      - [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) деректер көзі;
      - [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md) деректер көзі.

      Қажет болса, сілтемелерде берілген ресурстар мен деректер көздерін қолдану мысалдарын өзіңіздің міндетіңізге және Terraform конфигурациясына бейімдеңіз.

   1. Конфигурациялық файлдар дұрыс екеніне және қажетті өзгерістер бар екеніне көз жеткізіңіз:

      ```console
      terraform validate && terraform plan
      ```

   1. Өзгерістерді қолданыңыз:

      ```console
      terraform apply
      ```

   
   
   </tabpanel>
   </tabs>
   

1. (Қалауыңыз бойынша) [Аддонмен жұмыс істеу бойынша NVIDIA ресми құжаттамасымен танысыңыз](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html).


## Орнату кезінде аддонды баптау кодын өңдеу {params[number=1.3;position=prefix;anchor=k8s-install-advanced-gpu-operator-edit-code]}

Аддонды баптау кодының толық мәтіні өрістер сипаттамасымен бірге [GitHub](https://github.com/NVIDIA/k8s-device-plugin?tab=readme-ov-file#nvidia-device-plugin-for-kubernetes) жазылуында қолжетімді.

<err>


`"mcs.mail.ru/gpu-exists"` өрісін және оның `true` мәнін өшірмеңіз.

Бұл өріс nfd-worker плагинінің тек GPU-мен жабдықталған түйіндерге орнатылуын анықтайды. Өрісті және мәнді өшірсеңіз, nfd-worker және онымен байланысты плагиндер кластердің барлық түйіндеріне орнатылады, бұл ресурстардың артық тұтынылуына әкеледі.

</err>

Кодты өңдегеннен кейін [аддонды орнатуды жалғастырыңыз](#k8s-install-advanced-gpu-operator-install).