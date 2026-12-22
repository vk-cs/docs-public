# Ingress NGINX {params[number=1;position=prefix;anchor=k8s-install-advanced-ingress]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=k8s-install-advanced-ingress-prepare]}


1. Аддонды орнату үшін жеткілікті ресурстарыңыз бар екеніне көз жеткізу мақсатында оның [жүйелік талаптарымен](/kz/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) танысыңыз.

1. (Қосымша) worker-түйіндер топтарын [қолмен масштабтауды орындаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-vertical-worker-nodes) немесе [автоматты масштабтауды баптаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-horizontal-autoscaling-worker-nodes).

## Аддонды орнату {params[number=1.2;position=prefix;anchor=k8s-install-advanced-ingress-install]}

<warn>



Аддонды орнату кезінде ол үшін [стандартты жүктеме теңгергіші](../../../../../../networks/balancing/concepts/about#balancing-load-balancer-types) жасалады. Теңгергішті пайдалану [тарифтеледі](../../../../../../networks/vnet/tariffication#vnet-tariffication).

</warn>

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
   1. `ingress-nginx` аддонының карточкасындағы **Аддонды орнату** батырмасын басыңыз.
   1. Қажет болса, мыналарды өңдеңіз:

      - қолданба атауын;
      - аддон орнатылатын атаулар кеңістігінің атауын;
      - [аддонды баптау коды](#k8s-install-advanced-ingress-edit-code).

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

1. [Теңгергіштің IP мекенжайын алыңыз](#k8s-install-advanced-ingress-get-ip).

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
   1. `ingress-nginx` аддонының карточкасындағы **Аддонды орнату** батырмасын басыңыз.
   1. Қажет болса, мыналарды өңдеңіз:

      - қолданба атауын;
      - аддон орнатылатын атаулар кеңістігінің атауын;
      - [аддонды баптау коды](#k8s-install-advanced-ingress-edit-code).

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

      Бұл ерекшелікті мына өрістер үшін орнатыңыз:

      - `controller.tolerations`;
      - `defaultBackend.tolerations`.

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```yaml
      nodeSelector:
        addonNodes: dedicated
      ```

      Бұл селекторды мына өрістер үшін орнатыңыз:

      - `controller.nodeSelector`;
      - `defaultBackend.nodeSelector`.

      
      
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

   1. `vkcs_kubernetes_addon` ресурсін өзгерту арқылы аддонды баптау кодында қажетті ерекшеліктерді (tolerations) және түйін селекторларын (nodeSelector) орнатыңыз. Аддонды орнату кезінде осы селекторлар мен ерекшеліктері бар барлық Kubernetes ресурстары алдын ала дайындалған бөлінген түйіндер тобына орналастырылады.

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

      Бұл ерекшелікті мына өрістер үшін орнатыңыз:

         - `controller.tolerations`;
         - `defaultBackend.tolerations`.

      
      
      </tabpanel>
      <tabpanel>
      
      

       ```yaml
      nodeSelector:
         addonNodes: dedicated
      ```

      Бұл түйін селекторын мына өрістер үшін орнатыңыз:

         - `controller.nodeSelector`;
         - `defaultBackend.nodeSelector`.

      
      
      </tabpanel>
      </tabs>

      <warn>

      
      Қате берілген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.
      

      </warn>

   1. (Опционалды түрде) Егер жоғарыдағы сілтемелердегі мысалдарды қолдансаңыз, оларды өз міндетіңізге және Terraform конфигурацияңызға бейімдеңіз.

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

1. [Теңгергіштің IP мекенжайын алыңыз](#k8s-install-advanced-ingress-get-ip).

</tabpanel>
<tabpanel>



<info>



Жылдам орнату кезінде аддонды баптау коды өңделмейді. Floating IP мекенжайы бар жүктеме теңгергіші жасалады, ал Ingress-контроллер интернеттен қолжетімді болады.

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
   1. `ingress-nginx` аддонының карточкасындағы **Аддонды орнату** батырмасын басыңыз.
   1. Қажет болса, мыналарды өңдеңіз:

      - қолданба атауын;
      - аддон орнатылатын атаулар кеңістігінің атауын;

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

1. [Теңгергіштің IP мекенжайын алыңыз](#k8s-install-advanced-ingress-get-ip).

</tabpanel>
</tabs>

## Орнату кезінде аддонды баптау кодын өңдеу {params[number=1.3;position=prefix;anchor=k8s-install-advanced-ingress-edit-code]}

<info>


- Аддон кодын өңдеу стандартты орнатуға және бөлінген worker-түйіндерге орнатуға қолданылады.
- Өрістер сипаттамасымен бірге аддонды баптаудың толық коды [GitHub](https://github.com/kubernetes/ingress-nginx/blob/main/charts/ingress-nginx/values.yaml)-та қолжетімді.

</info>

### Ingress-контроллер үшін теңгергіш түрін өзгерту {params[number=1.3.1;position=prefix;anchor=k8s-install-advanced-ingress-change-balancer]}

Аддонды әдепкі параметрлермен орнатқанда Floating IP мекенжайы бар жүктеме теңгергіші жасалады, ал Ingress-контроллер интернеттен қолжетімді болады.

Ingress-контроллер интернеттен қолжетімді болмауы үшін ішкі жүктеме теңгергіші жасалатын аннотацияны көрсетіңіз:

```yaml
---
service:
  annotations:
    {
      "loadbalancer.openstack.org/proxy-protocol": "true",
      "service.beta.kubernetes.io/openstack-internal-load-balancer": "true",
    }
```

Кодты өңдегеннен кейін [аддонды орнатуды жалғастырыңыз](#k8s-install-advanced-ingress-install).

### Autoscaler модулі арқылы Ingress-контроллер түйінін жоюға тыйым салу {params[number=1.3.2;position=prefix;anchor=k8s-install-advanced-ingress-delete-prohibition]}

Autoscaler модулі кластерді автоматты түрде масштабтайды: жүктеме артқанда түйіндерді қосады, азайғанда — жояды. Модульге аддон поды жұмыс істеп тұрған түйінді жоюға тыйым салу үшін под аннотациясында жоюға тыйым көрсету керек:

```yaml
controller:
  podAnnotations:
    cluster-autoscaler.kubernetes.io/safe-to-evict: "false"
```

Кодты өңдегеннен кейін [аддонды орнатуды жалғастырыңыз](#k8s-install-advanced-ingress-install).

## Теңгергіштің IP мекенжайын алу {params[number=1.4;position=prefix;anchor=k8s-install-advanced-ingress-get-ip]}

<info>



Төменде `ingress-nginx` сервисінің атауы және `ingress-nginx` атаулар кеңістігі пайдаланылады. Егер аддонды қосу кезінде басқа параметрлер таңдалған болса, командаларды түзетіңіз.

</info>

<tabs>
<tablist>
<tab>Kubernetes Dashboard</tab>
<tab>kubectl</tab>
</tablist>
<tabpanel>



1. [Кластерге қосылыңыз](../../../../connect/k8s-dashboard#k8s-k8s-dashboard) Kubernetes Dashboard көмегімен.
1. Іздеу жолағының сол жағындағы ашылмалы тізімнен `ingress-nginx` атаулар кеңістігін таңдаңыз.
1. **Service → Services** мәзір бөліміне өтіңіз.
1. Қызметтер тізімінен `LoadBalancer` түріндегі `ingress-nginx-controller` сервисін табыңыз.

   **External Endpoints** бағанында теңгергішке тағайындалған Floating IP мекенжайы көрсетіледі.

</tabpanel>
<tabpanel>



1. `kubectl` көмегімен кластерге қосыла алатыныңызға [көз жеткізіңіз](../../../../connect/kubectl#k8s-kubectl-check-connection).

1. Команданы орындаңыз:

   ```console
   kubectl get svc ingress-nginx-controller -n ingress-nginx
   ```

   `EXTERNAL-IP` бағанында теңгергішке тағайындалған Floating IP мекенжайы көрсетіледі.

</tabpanel>
</tabs>