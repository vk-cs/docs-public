# NVIDIA GPU-ға арналған DRA Driver {params[number=1;position=prefix;anchor=mk8s-install-advanced-dra]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

<warn>


Аддонның жұмыс істеуі үшін [1.34 нұсқасы](../../../../concepts/versions/version-support#mk8s-version-support) немесе одан жоғары Kubernetes қажет.

</warn>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-install-advanced-dra-prep]}


1. Аддонды орнату үшін жеткілікті ресурстарыңыз бар екеніне көз жеткізу мақсатында оның [жүйелік талаптарымен](/kz/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) танысыңыз.

1. (Қосымша) worker-түйіндер топтарын [қолмен масштабтауды орындаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-vertical-worker-nodes) немесе [автоматты масштабтауды баптаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-horizontal-autoscaling-worker-nodes).

## Аддонды орнату {params[number=1.2;position=prefix;anchor=mk8s-install-advanced-dra-install]}

[DRA Driver for NVIDIA GPUs](../../../../concepts/addons-and-settings/addons#mk8s-addons-dra) аддоны [GPU бар worker-түйіндерде](../../../../concepts/flavors#mk8s-flavors-gpu) жұмыс істейді, сондықтан оған тек [бөлінген түйіндерге орнату](../../../../concepts/addons-and-settings/addons#mk8s-addons-install-features) қолжетімді. Кластерге GPU бар worker-түйіндерді қосу үшін алдымен Cloud GPU қызметін [қосыңыз](../../../../../../computing/gpu/connect#gpu-connect).

1. Аддонды орнатуға арналған бөлінген worker-түйіндер тобын дайындаңыз, егер бұл әлі жасалмаса:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

    1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app/).
    1. Қажетті кластер орналасқан жобаны таңдаңыз.
    1. **Кластеры Kubernetes → Кластеры Kubernetes** бөліміне өтіңіз.
    1. Тізімнен қажетті кластерді табыңыз.

    1. Кластерде аддондар орналастырылатын GPU бар бөлінген worker-түйіндер тобы бар екенін тексеріңіз.

       Мұндай топ болмаса — [оны қосыңыз](../../../manage-node-group#mk8s-manage-node-group-add-group).

    1. (Қалауыңыз бойынша) Егер GPU бар түйіндерде тек GPU ресурстарын қажет ететін процестер орындалуы тиіс болса, осы түйіндер тобы үшін шектеуді (taint) [орнатыңыз](../../../manage-node-group#mk8s-manage-node-group-labels-taints):

        - `NoSchedule` эффектісі;
        - `nvidia.com/gpu` кілті;
        - `gpu` мәні.

   
   
   </tabpanel>
   </tabs>

1. Аддонды орнатыңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

    1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app/).
    1. Қажетті кластер орналасқан жобаны таңдаңыз.
    1. **Кластеры Kubernetes → Кластеры Kubernetes** бөліміне өтіңіз.
    1. Қажетті кластердің атауын басыңыз.
    1. **Аддоны** қойындысына өтіңіз.
    1. `dra-driver-nvidia-gpu` аддонының карточкасындағы **Установить** түймесін басып, **Установить аддон** түймесін басыңыз.
    1. (Қалауыңыз бойынша) Өңдеріңіз:

        - таңдалған нұсқаны;
        - қолданбаның атауын;
        - аддон орнатылатын namespace атауын;
        - [аддонның баптау кодын](#mk8s-install-advanced-dra-edit-code).

          <warn>

          
          Дұрыс берілмеген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.
          

          </warn>

    1. **Установить аддон** түймесін басыңыз.

       Аддонның кластерге орнатылуы басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   </tabs>

1. (Қалауыңыз бойынша) [GPU-ға арналған DRA-драйверімен жұмыс істеу бойынша ресми құжаттамамен танысыңыз](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/).

## Орнату кезінде аддонның баптау кодын өңдеу {params[number=1.3;position=prefix;anchor=mk8s-install-advanced-dra-edit-code]}

Аддонның баптау кодының толық мәтіні өрістер сипаттамасымен бірге [GitHub](https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/blob/v0.5.0/deployments/helm/dra-driver-nvidia-gpu/values.yaml) сайтта қолжетімді. 

<err>


`"mcs.mail.ru/gpu-exists"` өрісін және оның `true` мәнін өшіріңіз.

Бұл өріс nfd-worker плагинінің тек GPU бар түйіндерге орнатылуына жауап береді. Егер өріс пен мән өшірілсе, nfd-worker кластердің барлық түйіндеріне орнатылады, бұл ресурстардың шығынын арттырады.

</err>

Баптау кодын өңдегеннен кейін аддонды орнатуды жалғастырыңыз.