# Fluent Bit {params[number=1;position=prefix;anchor=mk8s-install-advanced-fluent-bit]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-install-advanced-fluent-bit-prep]}


1. Аддонды орнату үшін жеткілікті ресурстарыңыз бар екеніне көз жеткізу мақсатында оның [жүйелік талаптарымен](/kz/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) танысыңыз.

1. (Қосымша) worker-түйіндер топтарын [қолмен масштабтауды орындаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-vertical-worker-nodes) немесе [автоматты масштабтауды баптаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-horizontal-autoscaling-worker-nodes).

## Аддонды орнату {params[number=1.2;position=prefix;anchor=mk8s-install-advanced-fluent-bit-install]}

[Fluent Bit](../../../../concepts/addons-and-settings/addons#mk8s-addons-fluent-bit) аддоны үшін тек [стандартты орнату нұсқасы](../../../../concepts/addons-and-settings/addons#mk8s-addons-install-features) қолжетімді.

Аддон кластердің барлық тораптарына, соның ішінде master-тораптарға [DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/) контроллері түрінде орнатылады.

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
 1. `fluent-bit` аддонының карточкасындағы **Орнату** түймесін, содан кейін **Аддонды орнату** түймесін басыңыз.
 1. (Қосымша) Мыналарды өңдеңіз:

     - таңдалған нұсқаны;
     - қолданба атауын;
     - аддон орнатылатын атаулар кеңістігінің атауын.

 1. [Аддонды баптау кодын](#mk8s-install-advanced-fluent-bit-edit-code) өңдеңіз: `Output` секциясында логтарды таңдалған сервиске жеткізу параметрлерін көрсетіңіз. Басқа параметрлерді өз қалауыңыз бойынша қалдырыңыз.

     <warn>

     
     Қате берілген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.
     

     </warn>

 1. **Аддонды орнату** түймесін басыңыз.

    Аддонды кластерге орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

</tabpanel>
</tabs>

## Орнату кезінде аддонды баптау кодын өңдеу {params[number=1.3;position=prefix;anchor=mk8s-install-advanced-fluent-bit-edit-code]}

Өрістердің сипаттамасымен бірге аддонды баптаудың толық коды жеке кабинетте қолжетімді.

Баптау кодын өңдемей аддонды орнату мүмкін емес — логтарды жеткізу параметрлерін міндетті түрде көрсету керек:

1. Кодтың `Output` секциясында таңдалған сервиске жеткізу параметрлерін көрсетіңіз.

   <details>
   <summary>Логтарды Elasticsearch-ке жеткізуді баптау мысалы</summary>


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
   Elasticsearch параметрлері туралы толығырақ [ресми құжаттама бөлімінде](https://docs.fluentbit.io/manual/pipeline/outputs/elasticsearch) оқыңыз.

   
   </details>

   <details>
   <summary>Логтарды Loki-ге жеткізуді баптау мысалы</summary>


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

   Loki параметрлері туралы толығырақ [Fluent Bit ресми құжаттамасында](https://docs.fluentbit.io/manual/pipeline/outputs/loki) оқыңыз.

   
   </details>

1. (Қосымша) Баптау кодының басқа параметрлерін өңдеңіз. Конфигурация файлының параметрлері туралы толығырақ [Fluent Bit ресми құжаттамасында](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit/classic-mode/configuration-file) оқыңыз. Сондай-ақ [GitHub](https://github.com/fluent/helm-charts/blob/main/charts/fluent-bit/values.yaml) сайтында Fluent Bit баптау кодының мысалы қолжетімді.

   <warn>

   
   Аддонның дұрыс орнатылуы мен жұмыс істеуі үшін қажетті өрістерді немесе осы өрістерде көрсетілген мәндерді жоймаңыз.

   Аддонды баптау кодында осындай өрістерді табуға мүмкіндік беретін түсініктемелер бар.
   

   </warn>

1. Өңдеуді аяқтағаннан кейін [аддонды орнатуды жалғастырыңыз](#mk8s-install-advanced-fluent-bit-install).

Пайплайн туралы толығырақ [ресми құжаттамада](https://docs.fluentbit.io/manual/pipeline) оқуға болады.
