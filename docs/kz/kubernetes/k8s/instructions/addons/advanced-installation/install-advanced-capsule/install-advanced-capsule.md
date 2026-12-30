# Capsule {params[number=1;position=prefix;anchor=k8s-install-advanced-capsule]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=k8s-install-advanced-capsule-prepare]}


1. Аддонды орнату үшін жеткілікті ресурстарыңыз бар екеніне көз жеткізу мақсатында оның [жүйелік талаптарымен](/kz/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) танысыңыз.

1. (Қосымша) worker-түйіндер топтарын [қолмен масштабтауды орындаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-vertical-worker-nodes) немесе [автоматты масштабтауды баптаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-horizontal-autoscaling-worker-nodes).

## Аддонды орнату {params[number=1.2;position=prefix;anchor=k8s-install-advanced-capsule-install]}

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
   1. Егер кластерде орнатылған аддондар бұрыннан бар болса, **Аддон қосу** батырмасын басыңыз.
   1. `capsule` аддонының карточкасындағы **Орнату** батырмасын басыңыз.
   1. Ашылмалы тізімнен аддонның қажетті нұсқасын таңдаңыз.
   1. **Аддонды орнату** батырмасын басыңыз.
   1. Қажет болса, мыналарды өңдеңіз:

      - таңдалған нұсқаны;
      - қолданба атауын;
      - аддон орнатылатын атаулар кеңістігінің атауын;
      - [аддонды баптау коды](#k8s-install-advanced-capsule-edit-code).

        <warn>

        

        Қате берілген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.

        

        </warn>

   1. **Аддонды орнату** батырмасын басыңыз.

      Кластерге аддонды орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Егер бұл әлі жасалмаса, [Terraform орнатып, ортаны баптаңыз](../../../../../../tools-for-using-services/terraform/quick-start).
   1. Кластерді сипаттайтын Terraform конфигурация файлдарыңызға мыналарды қосыңыз:

      - ресурс [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md);
      - деректер көзі [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md);
      - деректер көзі [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md).

      Қажет болса, сілтемелерде келтірілген ресурстар мен дереккөздерді пайдалану мысалдарын өз міндетіңізге және Terraform конфигурацияңызға бейімдеңіз. Мысалы, `vkcs_kubernetes_addon` ресурсын өзгерту арқылы аддонды баптау кодын өңдей аласыз.

      <warn>

      
      Қате берілген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.
      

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

1. (Опционалды түрде) [Аддонмен жұмыс істеу бойынша Capsule ресми құжаттамасымен танысыңыз](https://capsule.clastix.io/docs/general/tutorial).

</tabpanel>
<tabpanel>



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

   1. Кластерде аддондар орналастырылатын бөлінген worker-түйіндер тобы бар екеніне көз жеткізіңіз.

      Егер мұндай топ жоқ болса — [оны қосыңыз](../../../manage-node-group#k8s-manage-node-group-add-group).

   1. Егер бұл әлі жасалмаса, осы түйіндер тобы үшін [мына мәндерді орнатыңыз](../../../manage-node-group#k8s-manage-node-group-labels-taints):

      - **Белгіні (label)**: `addonNodes` кілті, `dedicated` мәні.
      - **Шектеуді (taint)**: `NoSchedule` әсері, `addonNodes` кілті, `dedicated` мәні.

   
   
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
   1. Егер кластерде орнатылған аддондар бұрыннан бар болса, **Аддон қосу** батырмасын басыңыз.
   1. `capsule` аддонының карточкасындағы **Орнату** батырмасын басыңыз.
   1. Ашылмалы тізімнен аддонның қажетті нұсқасын таңдаңыз.
   1. **Аддонды орнату** батырмасын басыңыз.
   1. Қажет болса, мыналарды өңдеңіз:

      - таңдалған нұсқаны;
      - қолданба атауын;
      - аддон орнатылатын атаулар кеңістігінің атауын;
      - [аддонды баптау коды](#k8s-install-advanced-capsule-edit-code).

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

      

      Қате берілген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.

      

      </warn>

   1. **Аддонды орнату** батырмасын басыңыз.

      Кластерге аддонды орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Егер бұл әлі жасалмаса, [Terraform орнатып, ортаны баптаңыз](../../../../../../tools-for-using-services/terraform/quick-start).
   1. Кластерді сипаттайтын Terraform конфигурация файлдарыңызға мыналарды қосыңыз:

      - ресурс [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md);
      - деректер көзі [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md);
      - деректер көзі [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md).

      Қажет болса, сілтемелерде келтірілген ресурстар мен дереккөздерді пайдалану мысалдарын өз міндетіңізге және Terraform конфигурацияңызға бейімдеңіз.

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

1. (Опционалды түрде) [Аддонмен жұмыс істеу бойынша Capsule ресми құжаттамасымен танысыңыз](https://capsule.clastix.io/docs/general/tutorial).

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
   1. Егер кластерде орнатылған аддондар бұрыннан бар болса, **Аддон қосу** батырмасын басыңыз.
   1. `capsule` аддонының карточкасындағы **Орнату** батырмасын басыңыз.
   1. Ашылмалы тізімнен аддонның қажетті нұсқасын таңдаңыз.
   1. **Аддонды орнату** батырмасын басыңыз.
   1. Қажет болса, мыналарды өңдеңіз:

      - таңдалған нұсқаны;
      - қолданба атауын;
      - аддон орнатылатын атаулар кеңістігінің атауын.

   1. **Аддонды орнату** батырмасын басыңыз.

      Кластерге аддонды орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Егер бұл әлі жасалмаса, [Terraform орнатып, ортаны баптаңыз](../../../../../../tools-for-using-services/terraform/quick-start).
   1. Кластерді сипаттайтын Terraform конфигурация файлдарыңызға мыналарды қосыңыз:

      - ресурс [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md);
      - деректер көзі [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md);
      - деректер көзі [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md).

      Қажет болса, сілтемелерде келтірілген ресурстар мен дереккөздерді пайдалану мысалдарын өз міндетіңізге және Terraform конфигурацияңызға бейімдеңіз.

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

1. (Опционалды түрде) [Аддонмен жұмыс істеу бойынша Capsule ресми құжаттамасымен танысыңыз](https://capsule.clastix.io/docs/general/tutorial).

</tabpanel>
</tabs>

## Орнату кезінде аддонды баптау кодын өңдеу {params[number=1.3;position=prefix;anchor=k8s-install-advanced-capsule-edit-code]}

Аддон кодын өңдеу стандартты орнатуға және бөлінген worker-түйіндерге орнатуға қолданылады.

Өрістер сипаттамасымен бірге аддонды баптаудың толық коды [GitHub](https://github.com/projectcapsule/capsule/blob/main/charts/capsule/values.yaml)-та қолжетімді.

<err>



`podAnnotations.timestamp` өрістерін немесе оларда берілген мәндерді өшірмеңіз. Бұл өрістер аддонды дұрыс орнату және оның жұмыс істеуі үшін қажет.

</err>

Кодты өңдегеннен кейін [аддонды орнатуды жалғастырыңыз](#k8s-install-advanced-capsule-install).