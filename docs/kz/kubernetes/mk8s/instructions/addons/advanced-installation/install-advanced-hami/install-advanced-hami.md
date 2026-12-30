# HAMi {params[number=1;position=prefix;anchor=mk8s-install-advanced-hami]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

<warn>


Аддонның жұмыс істеуі үшін Kubernetes [1.33 нұсқасы](../../../../concepts/versions/version-support#mk8s-version-support) немесе одан жоғары нұсқасы қажет.

</warn>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-install-advanced-hami-prep]}


1. Аддонды орнату үшін жеткілікті ресурстарыңыз бар екеніне көз жеткізу мақсатында оның [жүйелік талаптарымен](/kz/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) танысыңыз.

1. (Қосымша) worker-түйіндер топтарын [қолмен масштабтауды орындаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-vertical-worker-nodes) немесе [автоматты масштабтауды баптаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-horizontal-autoscaling-worker-nodes).

## Аддонды орнату {params[number=1.2;position=prefix;anchor=mk8s-install-advanced-hami-install]}

[HAMi](../../../../concepts/addons-and-settings/addons#mk8s-addons-hami) аддоны [GPU бар worker-түйіндерде](../../../../concepts/flavors#mk8s-flavors-gpu) жұмыс істейді, сондықтан ол үшін тек [бөлінген түйіндерге орнату](../../../../concepts/addons-and-settings/addons#mk8s-addons-install-features) қолжетімді. Кластерге GPU бар worker-түйіндерді қосу үшін алдымен [Cloud GPU](../../../../../../computing/gpu/concepts/about#gpu-about) сервисін қосыңыз.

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

    1. (Опционалды түрде) Егер GPU бар түйіндерде тек GPU ресурстарын талап ететін процестер ғана орындалуы тиіс болса, осы түйіндер тобы үшін [шектеуді (taint) орнатыңыз](../../../manage-node-group#mk8s-manage-node-group-labels-taints), мыналарды көрсетіп:

        - әсер `NoSchedule`;
        - кілт `nvidia.com/gpu`;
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
    1. `hami` аддонының карточкасындағы **Орнату** батырмасын, содан кейін **Аддонды орнату** батырмасын басыңыз.
    1. (Опционалды түрде) Мыналарды өңдеңіз:

        - таңдалған нұсқаны;
        - қолданба атауын;
        - аддон орнатылатын атаулар кеңістігінің атауын;
        - [аддонды баптау коды](#mk8s-install-advanced-hami-edit-code).

          <warn>

          
          Қате берілген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.
          

          </warn>

    1. **Аддонды орнату** батырмасын басыңыз.

       Кластерге аддонды орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   </tabs>

1. (Опционалды түрде) [HAMi бойынша ресми құжаттамамен танысыңыз](https://project-hami.io/docs/).

## Орнату кезінде аддонды баптау кодын өңдеу {params[number=1.3;position=prefix;anchor=mk8s-install-advanced-hami-edit-code]}

Өрістер сипаттамасымен бірге аддонды баптаудың толық коды [GitHub](https://github.com/Project-HAMi/HAMi/blob/master/charts/hami/values.yaml)-та қолжетімді.

<err>


`"mcs.mail.ru/gpu-exists"` өрісін және оның `true` мәнін өшірмеңіз.

</err>

Кодты өңдегеннен кейін аддонды орнатуды жалғастырыңыз.
