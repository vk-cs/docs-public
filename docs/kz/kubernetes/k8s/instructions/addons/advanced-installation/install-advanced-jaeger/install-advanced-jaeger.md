# Jaeger {params[number=1;position=prefix;anchor=k8s-install-advanced-jaeger]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Аддон құрамында](../../../../concepts/addons-and-settings/addons#k8s-addons-jaeger) жұмысы үшін сақтау қоймасы қажет болатын [Jaeger коллекторы](https://www.jaegertracing.io/docs/latest/architecture/#collector) бар. Сақтау қоймасы үшін бэкенд ([storage backend](https://www.jaegertracing.io/docs/latest/deployment/#span-storage-backends)) ретінде VK Cloud ұсынған Jaeger аддонында бірнеше реплика түрінде орналастырылатын Elasticsearch пайдаланылады.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=k8s-install-advanced-jaeger-prepare]}

1. Аддонды орнату үшін жеткілікті ресурстарыңыз бар екеніне көз жеткізу мақсатында оның [жүйелік талаптарымен](/kz/kubernetes/k8s/concepts/addons-and-settings/addons#k8s-addons-available) танысыңыз.

   Jaeger аддонының жүйелік талаптары таңдалған Elasticsearch репликаларының санына және кластер ортасына байланысты. Репликалардың ең аз саны — екі, әдепкі бойынша — үш. Олардың санын стандартты орнату кезінде немесе бөлінген worker-түйіндерге орнату кезінде өзгертуге болады.

1. (Қосымша) worker-түйіндер топтарын [қолмен масштабтауды орындаңыз](/kz/kubernetes/k8s/instructions/scale#k8s-instructions-scale-vertical-worker-nodes) немесе [автоматты масштабтауды баптаңыз](/kz/kubernetes/k8s/instructions/scale#k8s-instructions-scale-horizontal-autoscaling-worker-nodes).

## Аддонды орнату {params[number=1.2;position=prefix;anchor=k8s-install-advanced-jaeger-install]}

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
   1. Егер кластерде орнатылған аддондар бар болса, **Аддон қосу** батырмасын басыңыз.
   1. `jaeger` аддонының картасындағы **Аддонды орнату** батырмасын басыңыз.
   1. Қажет болса, мыналарды өңдеңіз:

      - қолданба атауы;
      - аддон орнатылатын атаулар кеңістігінің атауы.

   1. Егер төмендегілер қажет болса, [аддонды баптау кодын](#k8s-install-advanced-jaeger-edit-code) өңдеңіз:

      - Elasticsearch репликаларының стандартты емес саны;
      - master-түйіндер мен worker-түйіндер әртүрлі қолжетімділік аймақтарында орналасса.

      <warn>

      

      Қате берілген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.

      

      </warn>

   1. **Аддонды орнату** батырмасын басыңыз.

      Кластерге аддонды орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Егер бұл әлі жасалмаса, [Terraform орнатып, ортаны баптаңыз](../../../../../../tools-for-using-services/terraform/quick-start).
   1. Кластерді сипаттайтын Terraform конфигурациялық файлдарыңызға мыналарды қосыңыз:

      - [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md) ресурсын;
      - [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) дереккөзін;
      - [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md) дереккөзін.

      Қажет болса, сілтемелерде келтірілген ресурстар мен дереккөздерді пайдалану мысалдарын өз міндетіңізге және Terraform конфигурацияңызға бейімдеңіз. Мысалы, `vkcs_kubernetes_addon` ресурсын өзгерту арқылы аддонды баптау кодын өңдей аласыз.

      <warn>

      
      Қате берілген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.
      

      </warn>

   1. Конфигурациялық файлдардың дұрыс екенін және қажетті өзгерістерді қамтитынын тексеріңіз:

      ```console
      terraform validate && terraform plan
      ```

   1. Өзгерістерді қолданыңыз:

      ```console
      terraform apply
      ```

   
   
   </tabpanel>
   </tabs>


1. (Қосымша) [Query UI интерфейсіне қосылыңыз](/kz/kubernetes/mk8s/connect/addons-ui#mk8s-addons-ui).
1. (Қосымша) [Танысыңыз](/kz/kubernetes/mk8s/how-to-guides/jaeger#mk8s-jaeger) с практикалық нұсқаулықпен по использованию Jaeger с микросервистік демо-қосымшамен [HotROD](https://github.com/jaegertracing/jaeger/tree/main/examples/hotrod). Нұсқаулықта мыналар көрсетілген:

    - OpenTelemetry-ді микросервистік қосымшаға интеграциялау, ол Jaeger-ге трассалау үшін қажетті сұрау деректерін жіберуі үшін.
    - Query UI көмегімен Jaeger жинаған деректерді визуализациялау және интерпретациялау.

</tabpanel>
<tabpanel>



1. Егер бұл әлі жасалмаса, аддонды орнатуға арналған бөлінген worker-түйіндер тобын дайындаңыз:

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

      Егер мұндай топ болмаса — [оны қосыңыз](../../../manage-node-group#k8s-manage-node-group-add-group).

   1. Егер бұл әлі жасалмаса, осы түйіндер тобы үшін [мыналарды орнатыңыз](../../../manage-node-group#k8s-manage-node-group-labels-taints):

      - **Белгі (label)**: кілт `addonNodes`, мәні `dedicated`.
      - **Шектеу (taint)**: әсері `NoSchedule`, кілт `addonNodes`, мәні `dedicated`.

   
   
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
   1. Егер кластерде орнатылған аддондар бар болса, **Аддон қосу** батырмасын басыңыз.
   1. `jaeger` аддонының картасындағы **Аддонды орнату** батырмасын басыңыз.
   1. Қажет болса, мыналарды өңдеңіз:

      - қолданба атауы;
      - аддон орнатылатын атаулар кеңістігінің атауы.

   1. Егер төмендегілер қажет болса, [аддонды баптау кодын](#k8s-install-advanced-jaeger-edit-code) өңдеңіз:

      - Elasticsearch репликаларының стандартты емес саны;
      - master-түйіндер мен worker-түйіндер әртүрлі қолжетімділік аймақтарында орналасса.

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

      - `elasticsearch.tolerations`;
      - `agent.tolerations`;
      - `collector.tolerations`;
      - `query.tolerations`.

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```yaml
      nodeSelector:
        addonNodes: dedicated
      ```

      Бұл селекторды мына өрістер үшін орнатыңыз:

      - `elasticsearch.nodeSelector`;
      - `agent.nodeSelector`;
      - `collector.nodeSelector`;
      - `query.nodeSelector`.

      
      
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
   1. Кластерді сипаттайтын Terraform конфигурациялық файлдарыңызға мыналарды қосыңыз:

      - [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md) ресурсын;
      - [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) дереккөзін;
      - [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md) дереккөзін.

      Қажет болса, сілтемелерде келтірілген ресурстар мен дереккөздерді пайдалану мысалдарын өз міндетіңізге және Terraform конфигурацияңызға бейімдеңіз. Мысалы, `vkcs_kubernetes_addon` ресурсын өзгерту арқылы аддонды баптау кодын өңдей аласыз.

      <warn>

      
      Қате берілген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.
      

      </warn>

   1. Конфигурациялық файлдардың дұрыс екенін және қажетті өзгерістерді қамтитынын тексеріңіз:

      ```console
      terraform validate && terraform plan
      ```

   1. Өзгерістерді қолданыңыз:

      ```console
      terraform apply
      ```

   
   
   </tabpanel>
   </tabs>


1. (Қосымша) [Query UI интерфейсіне қосылыңыз](/kz/kubernetes/mk8s/connect/addons-ui#mk8s-addons-ui).
1. (Қосымша) [Танысыңыз](/kz/kubernetes/mk8s/how-to-guides/jaeger#mk8s-jaeger) с практикалық нұсқаулықпен по использованию Jaeger с микросервистік демо-қосымшамен [HotROD](https://github.com/jaegertracing/jaeger/tree/main/examples/hotrod). Нұсқаулықта мыналар көрсетілген:

    - OpenTelemetry-ді микросервистік қосымшаға интеграциялау, ол Jaeger-ге трассалау үшін қажетті сұрау деректерін жіберуі үшін.
    - Query UI көмегімен Jaeger жинаған деректерді визуализациялау және интерпретациялау.

</tabpanel>
<tabpanel>



<info>



Аддонды бұл тәсілмен орнату үшін master-түйіндер мен worker-түйіндер бір қолжетімділік аймағында орналасуы қажет.

Жылдам орнату кезінде аддонды баптау коды өңделмейді. Сақтау қоймасы үшін бэкенд ретінде Elasticsearch-тің үш репликасы пайдаланылады.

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
   1. Егер кластерде орнатылған аддондар бар болса, **Аддон қосу** батырмасын басыңыз.
   1. `jaeger` аддонының картасындағы **Аддонды орнату** батырмасын басыңыз.
   1. Қажет болса, мыналарды өңдеңіз:

      - қолданба атауы;
      - аддон орнатылатын атаулар кеңістігінің атауы;

   1. **Аддонды орнату** батырмасын басыңыз.

      Кластерге аддонды орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Егер бұл әлі жасалмаса, [Terraform орнатып, ортаны баптаңыз](../../../../../../tools-for-using-services/terraform/quick-start).
   1. Кластерді сипаттайтын Terraform конфигурациялық файлдарыңызға мыналарды қосыңыз:

      - [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md) ресурсын;
      - [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) дереккөзін;
      - [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md) дереккөзін.

      Қажет болса, сілтемелерде келтірілген ресурстар мен дереккөздерді пайдалану мысалдарын өз міндетіңізге және Terraform конфигурацияңызға бейімдеңіз.

   1. Конфигурациялық файлдардың дұрыс екенін және қажетті өзгерістерді қамтитынын тексеріңіз:

      ```console
      terraform validate && terraform plan
      ```

   1. Өзгерістерді қолданыңыз:

      ```console
      terraform apply
      ```

   
   
   </tabpanel>
   </tabs>


1. (Қосымша) [Query UI интерфейсіне қосылыңыз](/kz/kubernetes/mk8s/connect/addons-ui#mk8s-addons-ui).
1. (Қосымша) [Танысыңыз](/kz/kubernetes/mk8s/how-to-guides/jaeger#mk8s-jaeger) с практикалық нұсқаулықпен по использованию Jaeger с микросервистік демо-қосымшамен [HotROD](https://github.com/jaegertracing/jaeger/tree/main/examples/hotrod). Нұсқаулықта мыналар көрсетілген:

    - OpenTelemetry-ді микросервистік қосымшаға интеграциялау, ол Jaeger-ге трассалау үшін қажетті сұрау деректерін жіберуі үшін.
    - Query UI көмегімен Jaeger жинаған деректерді визуализациялау және интерпретациялау.

</tabpanel>
</tabs>

## Орнату кезінде аддонды баптау кодын өңдеу {params[number=1.3;position=prefix;anchor=k8s-install-advanced-jaeger-edit-code]}

Аддон кодын өңдеу стандартты орнатуға және бөлінген worker-түйіндерге орнатуға қолданылады.

Өрістер сипаттамасымен бірге аддонды баптау кодының толық нұсқасы [GitHub](https://github.com/jaegertracing/helm-charts/blob/main/charts/jaeger/values.yaml) сайтында қолжетімді.

<err>



`podAnnotations.timestamp` өрістерін немесе оларда берілген мәндерді жоймаңыз. Бұл өрістер аддонды дұрыс орнату және жұмыс істеуі үшін қажет.

</err>

### Elasticsearch репликаларының санын өзгерту

Қажетті репликалар санын беру үшін аддонды баптау кодындағы өріс мәнін өзгертіңіз:

```yaml
elasticsearch:
  replicas: <КӨШІРМЕЛЕР_САНЫ>
```

<warn>



Кластердегі worker-түйіндер саны таңдалған репликалар санынан кем емес екеніне көз жеткізіңіз.

</warn>

### Elasticsearch сақтау қоймасының баптауларын өзгерту {params[number=1.3.1;position=prefix;anchor=k8s-install-advanced-jaeger-edit-elasticsearch]}

Elasticsearch репликалары кластердің worker-түйіндерінде орналастырылады және сақтау қоймасы ретінде [тұрақты томдарды](../../../../reference/pvs-and-pvcs#k8s-pvs-and-pvcs) пайдаланады. Әдепкі бойынша бұл тұрақты томдар кластердің worker-түйіндері орналасқан [қолжетімділік аймағында](../../../../../../start/concepts/architecture#architecture-az) орналастырылады. Егер кластердің worker-түйіндері мен тұрақты томдары әртүрлі қолжетімділік аймақтарында орналасса, онда осы түйіндердегі репликалар томдармен жұмыс істей алмайды.

Elasticsearch репликаларымен тұрақты томдардың жұмысын қамтамасыз ету үшін қолжетімділік аймағы worker-түйіндердің қолжетімділік аймағымен сәйкес келетін [сақтау класын](../../../../concepts/storage#k8s-storage-storage-classes) орнатыңыз:

```yaml
elasticsearch:
  volumeClaimTemplate:
    accessModes:
    - ReadWriteOnce
    storageClassName: "<САҚТАУ_КЛАСЫНЫҢ_АТАУЫ>"
```

Кодты өңдегеннен кейін [аддонды орнатуды жалғастырыңыз](#k8s-install-advanced-jaeger-install).
