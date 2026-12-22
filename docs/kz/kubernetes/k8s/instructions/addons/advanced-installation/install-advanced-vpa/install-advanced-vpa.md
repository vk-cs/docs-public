# Vertical Pod Autoscaler {params[number=1;position=prefix;anchor=k8s-install-advanced-vpa]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=k8s-install-advanced-vpa-prepare]}


1. Аддонды орнату үшін жеткілікті ресурстарыңыз бар екеніне көз жеткізу мақсатында оның [жүйелік талаптарымен](/kz/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) танысыңыз.

1. (Қосымша) worker-түйіндер топтарын [қолмен масштабтауды орындаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-vertical-worker-nodes) немесе [автоматты масштабтауды баптаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-horizontal-autoscaling-worker-nodes).

## Аддонды орнату {params[number=1.2;position=prefix;anchor=k8s-install-advanced-vpa-install]}

Аддон үшін [орнатудың бірнеше нұсқасы](../../../../concepts/addons-and-settings/addons#k8s-addons-install-features) қолжетімді.

<tabs>
<tablist>
<tab>Стандартты орнату</tab>
<tab>Бөлінген worker-түйіндерге орнату</tab>
<tab>Жылдам орнату</tab>
</tablist>
<tabpanel>



1. Аддонды орнатыңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   <tab>Terraform</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
    1. Қажетті кластер орналасқан жобаны таңдаңыз.
    1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
    1. Қажетті кластердің атауын басыңыз.
    1. **Аддондар** қойындысына өтіңіз.
    1. Егер кластерде бұрыннан орнатылған аддондар болса, **Аддон қосу** батырмасын басыңыз.
    1. `vpa` аддонының карточкасындағы **Орнату** батырмасын басыңыз.
    1. Ашылмалы тізімнен аддонның қажетті нұсқасын таңдаңыз.
    1. **Аддонды орнату** батырмасын басыңыз.
    1. Қажет болса, мыналарды өңдеңіз:

        - таңдалған нұсқаны;
        - қосымша атауын;
        - аддон орнатылатын аттар кеңістігінің атауын;
        - [аддонды баптау кодын](#k8s-install-advanced-vpa-edit-code).

          <warn>

          

          Дұрыс берілмеген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.

          

          </warn>

    1. **Аддонды орнату** батырмасын басыңыз.

       Кластерге аддонды орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. Егер әлі жасалмаса, [Terraform орнатып, ортаны баптаңыз](../../../../../../tools-for-using-services/terraform/quick-start).
    1. Кластерді сипаттайтын Terraform конфигурация файлдарыңызға мыналарды қосыңыз:

        - [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md) ресурсын;
        - [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) дереккөзін;
        - [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md) дереккөзін.

       Қажет болса, сілтемелер бойынша берілген ресурстар мен дереккөздерді пайдалану мысалдарын өз міндетіңізге және Terraform конфигурацияңызға бейімдеңіз. Мысалы, `vkcs_kubernetes_addon` ресурсын өзгерту арқылы аддонды баптау кодын өңдей аласыз.

       <warn>

       
       Дұрыс берілмеген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.
       

       </warn>

    1. Конфигурация файлдарының дұрыс екенін және қажетті өзгерістерді қамтитынын тексеріңіз:

       ```console
       terraform validate && terraform plan
       ```

    1. Өзгерістерді қолданыңыз:

       ```console
       terraform apply
       ```

   
   
   </tabpanel>
   </tabs>

1. (Опционалды) [Аддонмен жұмыс істеу бойынша VPA ресми құжаттамасымен танысыңыз](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler#readme).

</tabpanel>
<tabpanel>



1. Егер әлі жасалмаса, аддонды орнату үшін бөлінген worker-түйіндер тобын дайындаңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
    1. Қажетті кластер орналасқан жобаны таңдаңыз.
    1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
    1. Тізімнен қажетті кластерді табыңыз.

    1. Кластерде аддондар орналастырылатын бөлінген worker-түйіндер тобы бар екеніне көз жеткізіңіз.

       Егер мұндай топ жоқ болса — [оны қосыңыз](../../../manage-node-group#k8s-manage-node-group-add-group).

    1. Егер әлі жасалмаса, осы түйіндер тобы үшін [мыналарды орнатыңыз](../../../manage-node-group#k8s-manage-node-group-labels-taints):

        - **Белгі (label)**: `addonNodes` кілті, `dedicated` мәні.
        - **Шектеу (taint)**: `NoSchedule` әсері, `addonNodes` кілті, `dedicated` мәні.

   
   
   </tabpanel>
   </tabs>

1. Аддонды орнатыңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   <tab>Terraform</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
    1. Қажетті кластер орналасқан жобаны таңдаңыз.
    1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
    1. Қажетті кластердің атауын басыңыз.
    1. **Аддондар** қойындысына өтіңіз.
    1. Егер кластерде бұрыннан орнатылған аддондар болса, **Аддон қосу** батырмасын басыңыз.
    1. `vpa` аддонының карточкасындағы **Орнату** батырмасын басыңыз.
    1. Ашылмалы тізімнен аддонның қажетті нұсқасын таңдаңыз.
    1. **Аддонды орнату** батырмасын басыңыз.
    1. Қажет болса, мыналарды өңдеңіз:

        - таңдалған нұсқаны;
        - қосымша атауын;
        - аддон орнатылатын аттар кеңістігінің атауын;
        - [аддонды баптау кодын](#k8s-install-advanced-vpa-edit-code).

    1. Аддонды баптау кодында қажетті ерекшеліктерді (tolerations) және түйін селекторларын (nodeSelector) орнатыңыз:

       <tabs>
       <tablist>
       <tab>Ерекшеліктер</tab>
       <tab>Түйін селекторлары</tab>
       </tablist>
       <tabpanel>
       
       

       ```yaml
       tolerations:
         - key: "addonNodes"
           operator: "Equal"
           value: "dedicated"
           effect: "NoSchedule"
       ```

       Бұл ерекшелікті `tolerations` өрісі үшін орнатыңыз.

       
       
       </tabpanel>
       <tabpanel>
       
       

       ```yaml
       nodeSelector:
         addonNodes: dedicated
       ```

       Бұл селекторды `nodeSelector` өрісі үшін орнатыңыз.

       
       
       </tabpanel>
       </tabs>

       <warn>

       

       Дұрыс берілмеген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.

       

       </warn>

    1. **Аддонды орнату** батырмасын басыңыз.

       Кластерге аддонды орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. Егер әлі жасалмаса, [Terraform орнатып, ортаны баптаңыз](../../../../../../tools-for-using-services/terraform/quick-start).
    1. Кластерді сипаттайтын Terraform конфигурация файлдарыңызға мыналарды қосыңыз:

        - [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md) ресурсын;
        - [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) дереккөзін;
        - [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md) дереккөзін.

       Қажет болса, сілтемелер бойынша берілген ресурстар мен дереккөздерді пайдалану мысалдарын өз міндетіңізге және Terraform конфигурацияңызға бейімдеңіз.

    1. Конфигурация файлдарының дұрыс екенін және қажетті өзгерістерді қамтитынын тексеріңіз:

       ```console
       terraform validate && terraform plan
       ```

    1. Өзгерістерді қолданыңыз:

       ```console
       terraform apply
       ```

   
   
   </tabpanel>
   </tabs>

1. (Опционалды) [Аддонмен жұмыс істеу бойынша VPA ресми құжаттамасымен танысыңыз](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler#readme).

</tabpanel>
<tabpanel>



<info>



Жылдам орнату кезінде аддонды баптау коды өңделмейді.

Егер бұл сізге сәйкес келмесе, **стандартты орнатуды** немесе **бөлінген worker-түйіндерге орнатуды** орындаңыз.

</info>

1. Аддонды орнатыңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   <tab>Terraform</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
    1. Қажетті кластер орналасқан жобаны таңдаңыз.
    1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
    1. Қажетті кластердің атауын басыңыз.
    1. **Аддондар** қойындысына өтіңіз.
    1. Егер кластерде бұрыннан орнатылған аддондар болса, **Аддон қосу** батырмасын басыңыз.
    1. `vpa` аддонының карточкасындағы **Орнату** батырмасын басыңыз.
    1. Ашылмалы тізімнен аддонның қажетті нұсқасын таңдаңыз.
    1. **Аддонды орнату** батырмасын басыңыз.
    1. Қажет болса, мыналарды өңдеңіз:

        - таңдалған нұсқаны;
        - қосымша атауын;
        - аддон орнатылатын аттар кеңістігінің атауын.

    1. **Аддонды орнату** батырмасын басыңыз.

       Кластерге аддонды орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. Егер әлі жасалмаса, [Terraform орнатып, ортаны баптаңыз](../../../../../../tools-for-using-services/terraform/quick-start).
    1. Кластерді сипаттайтын Terraform конфигурация файлдарыңызға мыналарды қосыңыз:

        - [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md) ресурсын;
        - [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) дереккөзін;
        - [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md) дереккөзін.

       Қажет болса, сілтемелер бойынша берілген ресурстар мен дереккөздерді пайдалану мысалдарын өз міндетіңізге және Terraform конфигурацияңызға бейімдеңіз.

    1. Конфигурация файлдарының дұрыс екенін және қажетті өзгерістерді қамтитынын тексеріңіз:

       ```console
       terraform validate && terraform plan
       ```

    1. Өзгерістерді қолданыңыз:

       ```console
       terraform apply
       ```

   
   
   </tabpanel>
   </tabs>

1. (Опционалды) [Аддонмен жұмыс істеу бойынша VPA ресми құжаттамасымен танысыңыз](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler#readme).

</tabpanel>
</tabs>

## Орнату кезінде аддонды баптау кодын өңдеу {params[number=1.3;position=prefix;anchor=k8s-install-advanced-vpa-edit-code]}

Аддон кодын өңдеу стандартты орнату және бөлінген worker-түйіндерге орнату үшін қолданылады.

Өрістер сипаттамасымен бірге аддонды баптау кодының толық нұсқасы [GitHub](https://github.com/kubernetes/autoscaler/blob/master/vertical-pod-autoscaler/docs/flags.md) сайтында қолжетімді.

Кодты өңдегеннен кейін [аддонды орнатуды жалғастырыңыз](#k8s-install-advanced-vpa-install).
