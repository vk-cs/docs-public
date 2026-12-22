# GPU Operator {params[number=1;position=prefix;anchor=mk8s-install-advanced-gpu-operator]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-install-advanced-gpu-operator-prepare]}


1. Аддонды орнату үшін жеткілікті ресурстарыңыз бар екеніне көз жеткізу мақсатында оның [жүйелік талаптарымен](/kz/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) танысыңыз.

1. (Қосымша) worker-түйіндер топтарын [қолмен масштабтауды орындаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-vertical-worker-nodes) немесе [автоматты масштабтауды баптаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-horizontal-autoscaling-worker-nodes).

## Аддонды орнату {params[number=1.2;position=prefix;anchor=mk8s-install-advanced-gpu-operator-install]}

[GPU Operator](../../../../concepts/addons-and-settings/addons#mk8s-addons-gpu-operator) аддоны GPU бар worker-түйіндерде жұмыс істейді, сондықтан ол үшін тек [бөлінген түйіндерге орнату](../../../../concepts/addons-and-settings/addons#mk8s-addons-install-features) қолжетімді. Кластерге GPU бар worker-түйіндерді қоса алу үшін Cloud GPU сервисін [қосыңыз](https://cloud.vk.ru/cloud-gpu/).

1. Егер бұл әлі жасалмаса, аддонды орнату үшін бөлінген worker-түйіндер тобын дайындаңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

   1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
   1. Қажетті кластер орналасқан жобаны таңдаңыз.
   1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
   1. Тізімнен қажетті кластерді табыңыз.

   1. Кластерде аддондар орналастырылатын GPU бар бөлінген worker-түйіндер тобы бар екеніне көз жеткізіңіз.

      Егер мұндай топ жоқ болса — [оны қосыңыз](../../../manage-node-group#mk8s-manage-node-group-add-group).

   1. (Опционалды түрде) Егер GPU бар түйіндерде тек GPU ресурстарын талап ететін процестер ғана орындалуы тиіс болса, осы түйіндер тобы үшін [шектеуді (taint) орнатыңыз](../../../manage-node-group#mk8s-manage-node-group-labels-taints):

      - әсер `NoSchedule`;
      - кілт `nvidia.com`;
      - мән `gpu`.

   
   
   </tabpanel>
   </tabs>

1. Аддонды орнатыңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

   1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
   1. Қажетті кластер орналасқан жобаны таңдаңыз.
   1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
   1. Қажетті кластердің атауын басыңыз.
   1. **Аддондар** қойындысына өтіңіз.
   1. `gpu-operator` аддонының карточкасындағы **Орнату** батырмасын, содан кейін **Аддонды орнату** батырмасын басыңыз.
   1. Қажет болса, мыналарды өңдеңіз:

      - таңдалған нұсқаны;
      - қолданба атауын;
      - аддон орнатылатын атаулар кеңістігінің атауын;
      - [аддонды баптау коды](#mk8s-install-advanced-gpu-operator-edit-code).

        <warn>

        

        Қате берілген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.

        

        </warn>

   1. **Аддонды орнату** батырмасын басыңыз.

      Кластерге аддонды орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   </tabs>

1. (Опционалды түрде) [Аддонмен жұмыс істеу бойынша NVIDIA ресми құжаттамасымен танысыңыз](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html).

## Орнату кезінде аддонды баптау кодын өңдеу {params[number=1.3;position=prefix;anchor=mk8s-install-advanced-gpu-operator-edit-code]}

Өрістер сипаттамасымен бірге аддонды баптаудың толық коды [GitHub](https://github.com/NVIDIA/k8s-device-plugin?tab=readme-ov-file#nvidia-device-plugin-for-kubernetes)-та қолжетімді.

<err>



`"mcs.mail.ru/gpu-exists"` өрісін және оның `true` мәнін өшірмеңіз.

Бұл өріс nfd-worker плагинін тек GPU бар түйіндерге орнатуға жауап береді. Егер өріс пен мән өшірілсе, nfd-worker және онымен байланысты плагиндер кластердің барлық түйіндеріне орнатылады, бұл ресурстарды көбірек тұтынуға әкеледі.

</err>

Кодты өңдегеннен кейін [аддонды орнатуды жалғастырыңыз](#mk8s-install-advanced-gpu-operator-install).