# Docker Registry {params[number=1;position=prefix;anchor=k8s-install-advanced-registry]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=k8s-install-advanced-registry-prepare]}


1. Аддонды орнату үшін жеткілікті ресурстарыңыз бар екеніне көз жеткізу мақсатында оның [жүйелік талаптарымен](/kz/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) танысыңыз.

1. (Қосымша) worker-түйіндер топтарын [қолмен масштабтауды орындаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-vertical-worker-nodes) немесе [автоматты масштабтауды баптаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-horizontal-autoscaling-worker-nodes).

1. Docker-образдарды сақтау үшін пайдаланылатын VK Object Storage бакетін [жасаңыз](../../../../../../storage/s3/instructions/buckets/create-bucket).

   Жасау кезінде мыналарды таңдаңыз:

   - **Сақтау класы:** `Hotbox`.
   - **Әдепкі ACL баптауы:** `private`.

   Бакет атауын жазып алыңыз.

1. Осы бакетке қол жеткізу үшін кілт қосыңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

   1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
   1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
   1. **Объектілік сақтау → Бакеттер** бөліміне өтіңіз.
   1. Жасалған бакеттің атауын басыңыз.
   1. **Кілттер** қойындысына өтіңіз.
   1. **Кілт қосу** батырмасын басыңыз.
   1. Кілтке кез келген атау беріңіз.
   1. Қалған баптауларды өзгеріссіз қалдырыңыз.
   1. **Жасау** батырмасын басыңыз.

   
   
   </tabpanel>
   </tabs>

   **Access Key ID** және **Secret Key** мәндерін жазып алыңыз.

1. Docker тізілімінде авторизациядан өту үшін логин\құпиясөздің шифрланған жұбын келесі пәрменді орындау арқылы жасаңыз:

   ```console
   docker run --entrypoint htpasswd registry:2.7.0 -Bbn <логин> <пароль>
   ```

   Пәрмен шығысын (`<логин>:<зашифрованный пароль>` форматында) жазып алыңыз.

1. [Floating IP-мекенжайын қосыңыз](../../../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-add) немесе бұрыннан бар байланыстырылмаған Floating IP-мекенжайын [табыңыз](../../../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-view).

   Осы IP-мекенжайын жазып алыңыз. Ол Docker тізіліміне қол жеткізу үшін пайдаланылады.

## Аддонды орнату {params[number=1.2;position=prefix;anchor=k8s-install-advanced-registry-install]}

<warn>



Аддонды орнату кезінде ол үшін [стандартты жүктеме теңгергіші](../../../../../../networks/balancing/concepts/about#balancing-load-balancer-types) жасалады. Теңгергішті пайдалану [тарифтеледі](../../../../../../networks/vnet/tariffication#vnet-tariffication).

</warn>

Аддон үшін [орнатудың бірнеше нұсқасы](../../../../concepts/addons-and-settings/addons#k8s-addons-install-features) қолжетімді:

- стандартты орнату;
- бөлінген worker-түйіндерге орнату.

<tabs>
<tablist>
<tab>Стандартты орнату</tab>
<tab>Бөлінген worker-түйіндерге орнату</tab>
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
   1. `docker-registry` аддонының карточкасындағы **Аддонды орнату** батырмасын басыңыз.
   1. Қажет болса, мыналарды өңдеңіз:

      - қосымша атауын;
      - аддон орнатылатын аттар кеңістігінің атауын.

   1. [аддонды баптау кодын](#k8s-install-advanced-registry-edit-code) өңдеңіз.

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

1. [Тізілімге қол жеткізу деректерін алыңыз](#k8s-install-advanced-registry-connect).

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
   1. `docker-registry` аддонының карточкасындағы **Аддонды орнату** батырмасын басыңыз.
   1. Қажет болса, мыналарды өңдеңіз:

      - қосымша атауын;
      - аддон орнатылатын аттар кеңістігінің атауын;

   1. [аддонды баптау кодын](#k8s-install-advanced-registry-edit-code) өңдеңіз.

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

1. [Тізілімге қол жеткізу деректерін алыңыз](#k8s-install-advanced-registry-connect).

</tabpanel>
</tabs>

## Орнату кезінде аддонды баптау кодын өңдеу {params[number=1.3;position=prefix;anchor=k8s-install-advanced-registry-edit-code]}

<info>



- Аддонды баптау кодын өңдеу кезінде [бұрын алынған](#k8s-install-advanced-registry-prepare) мәліметтерді пайдаланыңыз.
- Өрістер сипаттамасымен бірге аддонды баптау кодының толық нұсқасы [GitHub](https://github.com/twuni/docker-registry.helm/blob/main/values.yaml) сайтында қолжетімді.

</info>

Мыналарды орнатыңыз:

1. Docker тізілімінде авторизациядан өту үшін деректемелерді:

   ```yaml
   secrets:
     htpasswd: "<логин>:<зашифрованный пароль>"
   ```

1. Docker-образдарды сақтауға арналған бакетке қол жеткізу деректемелерін:

   ```yaml
   secrets:
     s3:
       secretRef: ""
       accessKey: "<значение Access Key ID>"
       secretKey: "<значение Secret Key>"
   ```

   ```yaml
   s3:
     bucket: <имя созданного бакета>
   ```

1. Сервиске қол жеткізу ұсынылатын теңгергіш үшін IP-мекенжайын:

   ```yaml
   service:
     name: registry
     type: LoadBalancer
     loadBalancerIP: <выбранный Floating IP-адрес>
   ```

Кодты өңдегеннен кейін [аддонды орнатуды жалғастырыңыз](#k8s-install-advanced-registry-install).

## Тізілімге қосылу {params[number=1.4;position=prefix;anchor=k8s-install-advanced-registry-connect]}

1. Аддонды орнату кезінде баптау кодында пайдаланылған деректерді жазып алыңыз:

   - Логин.
   - Құпиясөз.
   - Тізілімнің IP-мекенжайы. Docker тізілімінің URL мекенжайы келесі түрде болады: `<IP-адрес>:5000`.

1. [Docker тізіліміне қосылыңыз](../../../../connect/docker-registry#k8s-docker-registry).
