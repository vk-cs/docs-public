# Fluent Bit {params[number=1;position=prefix;anchor=k8s-install-advanced-fluent-bit]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=k8s-install-advanced-fluent-bit-prepare]}


1. Аддонды орнату үшін жеткілікті ресурстарыңыз бар екеніне көз жеткізу мақсатында оның [жүйелік талаптарымен](/kz/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) танысыңыз.

1. (Қосымша) worker-түйіндер топтарын [қолмен масштабтауды орындаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-vertical-worker-nodes) немесе [автоматты масштабтауды баптаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-horizontal-autoscaling-worker-nodes).

## Аддонды орнату {params[number=1.2;position=prefix;anchor=k8s-install-advanced-fluent-bit-install]}

Аддон үшін тек [стандартты орнату нұсқасы](../../../../concepts/addons-and-settings/addons#k8s-addons-install-features) қолжетімді.

Аддон master-түйіндерді қоса алғанда, кластердің барлық түйіндеріне [DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/) контроллері түрінде орнатылады.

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
   1. `fluent-bit` аддонының карточкасындағы **Орнату** батырмасын басыңыз.
   1. Ашылмалы тізімнен аддонның қажетті нұсқасын таңдаңыз.
   1. **Аддонды орнату** батырмасын басыңыз.
   1. (Опционалды түрде) Мыналарды өңдеңіз:

      - таңдалған нұсқаны;
      - қолданба атауын;
      - аддон орнатылатын атаулар кеңістігінің атауын.
   1. [Аддонды баптау кодын](#k8s-install-advanced-fluent-bit-edit-code) өңдеңіз: `Output` бөлімінде журналдарды таңдалған сервиске жеткізу параметрлерін орнатыңыз. Қалған параметрлерді өз қалауыңыз бойынша қалдырыңыз.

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

## Орнату кезінде аддонды баптау кодын өңдеу {params[number=1.3;position=prefix;anchor=k8s-install-advanced-fluent-bit-edit-code]}

Өрістер сипаттамасымен бірге аддонды баптаудың толық коды мына жерлерде қолжетімді:

- жеке кабинетте;
- егер Terraform қолданылса, [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) дереккөзіндегі `configuration_values` атрибутында.

Аддонды баптау кодын өңдемей орнату мүмкін емес — журналдарды жеткізу параметрлерін міндетті түрде орнату керек:

1. Кодтың `Output` бөлімінде таңдалған сервиске жеткізу параметрлерін орнатыңыз.

   <details>
   <summary>Elasticsearch-ке журналдарды жеткізуді баптау мысалы</summary>


   <!-- prettier-ignore -->
   ```yaml
   outputs: |
      [OUTPUT]
         Name es
         Match k8s.*
         Host XX.XX.XX.XX
         Logstash_Format On
         Logstash_Prefix k8s
         Logstash_Prefix_Key $kubernetes['pod_name']
         Retry_Limit False
         TLS off
         TLS.debug 4
         TLS.verify off
         Suppress_Type_Name on
         Trace_Error On
         Trace_Output Off
         Replace_Dots On

      [OUTPUT]
         Name es
         Match host.*
         Host XX.XX.XX.XX
         Logstash_Format On
         Logstash_Prefix host
         Logstash_Prefix_Key $_HOSTNAME
         Retry_Limit False
         TLS off
         TLS.debug 4
         TLS.verify off
         Suppress_Type_Name on
         Trace_Error On
         Trace_Output Off
         Replace_Dots On
   ```
   Elasticsearch параметрлері туралы толық ақпаратты [ресми құжаттаманың бөлімінен] оқыңыз(https://docs.fluentbit.io/manual/pipeline/outputs/elasticsearch).

   
   </details>

   <details>
   <summary>Loki-ге журналдарды жеткізуді баптау мысалы</summary>


   <!-- prettier-ignore -->
   ```yaml
   outputs: |
      [OUTPUT]
         Name loki
         host XX.XX.XX.XX
         match k8s.*
         labels source=kubernetes, pod=$kubernetes['pod_name'], namespace=$kubernetes['namespace_name']

      [OUTPUT]
         Name loki
         host XX.XX.XX.XX
         match host.*
         labels source=systemd, host=$_HOSTNAME, service=$_SYSTEMD_UNIT
   ```

   Loki параметрлері туралы толық ақпаратты [Fluent Bit ресми құжаттамасынан] оқыңыз(https://docs.fluentbit.io/manual/pipeline/outputs/loki).

   
   </details>

1. (Опционалды түрде) Баптау кодының басқа параметрлерін өңдеңіз. Конфигурация файлының параметрлері туралы толығырақ [Fluent Bit ресми құжаттамасынан](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit/classic-mode/configuration-file) оқыңыз. Сондай-ақ [GitHub](https://github.com/fluent/helm-charts/blob/main/charts/fluent-bit/values.yaml)-та Fluent Bit баптау кодының мысалы қолжетімді.

   <warn>

   

   Аддонды дұрыс орнату және оның жұмыс істеуі үшін қажет өрістерді немесе сол өрістерде берілген мәндерді өшірмеңіз.

   Аддонды баптау кодында мұндай өрістерді табуға мүмкіндік беретін түсіндірмелер бар.

   

   </warn>

1. По завершении редактирования кода [аддонды орнатуды жалғастырыңыз](#k8s-install-advanced-fluent-bit-install).

Пайплайн туралы толығырақ [ресми құжаттамадан](https://docs.fluentbit.io/manual/pipeline) оқуға болады.