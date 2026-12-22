# Cloud Logging (logaas-integration) үшін Fluent Bit {params[number=1;position=prefix;anchor=k8s-install-advanced-logaas-integration]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=k8s-install-advanced-logaas-integration-prepare]}


1. Аддонды орнату үшін жеткілікті ресурстарыңыз бар екеніне көз жеткізу мақсатында оның [жүйелік талаптарымен](/kz/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) танысыңыз.

1. (Қосымша) worker-түйіндер топтарын [қолмен масштабтауды орындаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-vertical-worker-nodes) немесе [автоматты масштабтауды баптаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-horizontal-autoscaling-worker-nodes).
1. Жобада [Cloud Logging](../../../../../../monitoring-services/logging#logging) сервисін қосыңыз, егер бұл әлі жасалмаған болса. Ол үшін [техникалық қолдау қызметіне хабарласыңыз](/kz/contacts).

## Дайындық қадамдары {params[number=1.2;position=prefix;anchor=k8s-install-advanced-logaas-integration-install]}

Аддон үшін [орнатудың бірнеше нұсқасы](../../../../concepts/addons-and-settings/addons#k8s-addons-install-features) қолжетімді:

- стандартты орнату;
- жылдам орнату.

Таңдалған орнату нұсқасына қарамастан, аддон кластердің барлық тораптарына, соның ішінде master-тораптарға [DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/) түрінде орнатылады.

<tabs>
<tablist>
<tab>Стандартты орнату</tab>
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
   1. Егер кластерде орнатылған аддондар бұрыннан бар болса, **Аддон қосу** түймесін басыңыз.
   1. `logaas-integration` аддонының карточкасындағы **Орнату** түймесін басыңыз.
   1. Ашылмалы тізімнен аддонның қажетті нұсқасын таңдаңыз.
   1. Қажет болса, мыналарды өңдеңіз:

      - таңдалған нұсқаны;
      - қолданба атауын;
      - аддон орнатылатын атаулар кеңістігінің атауын;
      - [аддонды баптау кодын](#k8s-install-advanced-logaas-integration-edit-code).

        <warn>

        

        Қате берілген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.

        

        </warn>

   1. **Аддонды орнату** түймесін басыңыз.

      Аддонды кластерге орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Егер бұл әлі жасалмаған болса, [Terraform орнатып, ортаны баптаңыз](../../../../../../tools-for-using-services/terraform/quick-start).
   1. Кластерді сипаттайтын Terraform конфигурациялық файлдарыңызға мыналарды қосыңыз:

      - [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md) ресурсын;
      - [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) деректер көзін;
      - [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md) деректер көзін.

      Қажет болса, сілтемелерде келтірілген ресурстар мен көздерді пайдалану мысалдарын өзіңіздің міндетіңізге және Terraform конфигурацияңызға бейімдеңіз. Мысалы, `vkcs_kubernetes_addon` ресурсын өзгерту арқылы аддонды баптау кодын өңдей аласыз.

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

1. (Опционалды түрде) аддонның жұмысқа қабілетті екеніне көз жеткізу үшін Cloud Logging сервисінде [логтарды қараңыз](../../../../../../monitoring-services/logging/instructions/view-logs#logging-view-logs).

</tabpanel>
<tabpanel>



<info>



Жылдам орнату кезінде аддонды баптау коды өңделмейді.

Егер бұл сізге сәйкес келмесе, **стандартты орнатуды** орындаңыз.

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
   1. Егер кластерде орнатылған аддондар бұрыннан бар болса, **Аддон қосу** түймесін басыңыз.
   1. `logaas-integration` аддонының карточкасындағы **Орнату** түймесін басыңыз.
   1. Ашылмалы тізімнен аддонның қажетті нұсқасын таңдаңыз.
   1. **Аддонды орнату** түймесін басыңыз.
   1. Қажет болса, мыналарды өңдеңіз:

      - таңдалған нұсқаны;
      - қолданба атауын;
      - аддон орнатылатын атаулар кеңістігінің атауын.

   1. **Аддонды орнату** түймесін басыңыз.

      Аддонды кластерге орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Егер бұл әлі жасалмаған болса, [Terraform орнатып, ортаны баптаңыз](../../../../../../tools-for-using-services/terraform/quick-start).
   1. Кластерді сипаттайтын Terraform конфигурациялық файлдарыңызға мыналарды қосыңыз:

      - [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md) ресурсын;
      - [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) деректер көзін;
      - [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md) деректер көзін.

      Қажет болса, сілтемелерде келтірілген ресурстар мен көздерді пайдалану мысалдарын өзіңіздің міндетіңізге және Terraform конфигурацияңызға бейімдеңіз.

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

1. (Опционалды түрде) аддонның жұмысқа қабілетті екеніне көз жеткізу үшін Cloud Logging сервисінде [логтарды қараңыз](../../../../../../monitoring-services/logging/instructions/view-logs#logging-view-logs).

</tabpanel>
</tabs>

## Орнату кезінде аддонды баптау кодын өңдеу {params[number=1.3;position=prefix;anchor=k8s-install-advanced-logaas-integration-edit-code]}

Аддон кодын өңдеу стандартты орнатуға қолданылады.

Өрістердің сипаттамасымен бірге аддонды баптаудың толық коды мына жерде қолжетімді:

- жеке кабинетте;
- егер Terraform пайдаланылса, [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) деректер көзіндегі `configuration_values` атрибутында.

Сондай-ақ [GitHub](https://github.com/fluent/helm-charts/blob/main/charts/fluent-bit/values.yaml) сайтында осы аддонның негізі болып табылатын Fluent Bit баптау коды қолжетімді.

<warn>



Аддонды дұрыс орнату және оның жұмыс істеуі үшін қажет өрістерді немесе осы өрістерде берілген мәндерді жоймаңыз.

Аддонды баптау кодында осындай өрістерді табуға мүмкіндік беретін түсіндірмелер бар.

</warn>

[pipeline](https://docs.fluentbit.io/manual/pipeline) пайплайны және [конфигурация файлының баптаулары](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit/classic-mode/configuration-file) туралы толығырақ Fluent Bit ресми құжаттамасынан оқыңыз.

### Әртүрлі критикалық деңгейлермен жұмыс істеу кезінде аддонның мінез-құлқын дәл баптау {params[number=1.3.1;position=prefix;anchor=k8s-install-advanced-logaas-integration-settings]}

Логтарды Cloud Logging сервисіне жіберер алдында аддон келесі әрекеттерді орындайды:

1. Логтардағы жекелеген жазбалардың критикалық деңгейін (severity level) анықтайды. Бұл Fluent Bit парсерлері ([parsers](https://docs.fluentbit.io/manual/pipeline/filters/parser)) арқылы жасалады.

   <details>
   <summary>Қолдау көрсетілетін деңгейлер кестесі</summary>


   Деңгейлер критикалылықтың өсу ретімен сұрыпталған.

   <!-- prettier-ignore -->
   | Деңгей | Сандық баламасы | Анықтамасы                      |
   | ------- | ------------------- | ------------------------------- |
   | `DEBUG` | 4                   | Жөндеу хабарламалары            |
   | `INFO`  | 3                   | Ақпараттық хабарламалар         |
   | `WARN`  | 2                   | Ескерту хабарламалары           |
   | `ERROR` | 1                   | Қате туралы хабарламалар        |
   | `FATAL` | 0                   | Критикалық қателер туралы хабарламалар |

   
   </details>

1. Логтарға қосымша метадеректерді қосады, бұл Managed Containers кластерлерінің логтарымен жұмысты жеңілдетеді (мысалы, Cloud Logging ішінде қажетті логтарды іздеуді). Ол үшін Lua тілінде [жазылған](https://docs.fluentbit.io/manual/pipeline/filters/lua) арнайы Fluent Bit сүзгілері (filters) қолданылады. Бұл метадеректер, соның ішінде, журналға жазылатын оқиғалардың критикалық деңгейін қамтиды.

   <details>
   <summary>Логтар көзін анықтауға арналған метадеректер туралы толығырақ</summary>


   Логтардағы әрбір жазба үшін Cloud Logging пайдаланған кезде логтар көзін анықтауға мүмкіндік беретін идентификаторлар беріледі:

   - Ресурстар тобының идентификаторы (`group-id`): кластер атауы.
   - Ресурс идентификаторы (`stream-id`) келесі пішімдердің бірінде:

     - [kubelet қызметі](https://kubernetes.io/docs/concepts/overview/components/#kubelet) үшін: `<кластер торабының атауы (node)>.<қызметтің толық атауы>`.

       **Мысал:**

       ```text
       my-cluster-node-0.kubelet.service
       ```

     - [под](../../../../reference/pods#k8s-pods) (pod) үшін: `<атаулар кеңістігінің атауы (namespace)>.<атауы>`.

       Алдымен атау келесі белгілерден (labels) ізделеді:

       - `app.kubernetes.io/instance` ([белгі туралы толығырақ](https://kubernetes.io/docs/reference/labels-annotations-taints/#app-kubernetes-io-instance));
       - `app.kubernetes.io/name` ([белгі туралы толығырақ](https://kubernetes.io/docs/reference/labels-annotations-taints/#app-kubernetes-io-name));
       - `app`;
       - `k8s-app`.

       Егер мұндай белгілер болмаса, подтың атауы пайдаланылады.

       **Мысал:**

       Айталық:

       - `kube-system` атаулар кеңістігінде `kube-controller-manager-my-cluster-master-0` атауы бар под бар.
       - Осы под үшін `k8s-app=kube-controller-manager` белгісі берілген.

       Онда ресурс идентификаторы мынадай болады:

       ```text
       kube-system.kube-controller-manager
       ```

   
   </details>

   <details>
   <summary>Логтар туралы қосымша ақпараты бар басқа метадеректер туралы толығырақ</summary>


   Логтардағы жазбаларға журналға жазылатын оқиға туралы қосымша ақпараты бар метадеректер өрістері қосылады, бұл Cloud Logging ішінде іздеуді лог метадеректері бойынша да орындауға мүмкіндік береді:

   - `node_name`: под немесе kubelet қызметі орналасқан кластер торабының атауы.
   - `severity`: журналға жазылатын оқиғаның критикалық деңгейі (severity level) мәтіндік түрде.
   - `severity_num`: журналға жазылатын оқиғаның критикалық деңгейі (severity level) сандық түрде.
   - JSON-хабарламасының барлық өрістері: егер логтар JSON пішімінде жазылса, `msg` өрісінен басқа JSON-хабарламасының барлық өрістері метадеректер түрінде қосылады.

   
   </details>

Критикалық деңгейлермен жұмыс істеу кезінде аддонның мінез-құлқын дәл баптауды келесілерді пайдаланып орындай аласыз:

<tabs>
<tablist>
<tab>Пайдаланушы сүзгілері</tab>
<tab>Пайдаланушы үлгілері</tab>
</tablist>
<tabpanel>



Cloud Logging ішіне тек берілген ең төменгі критикалық деңгейі бар логтар түсуі үшін, аддон кодында `customFilter` пайдаланушы сүзгілері үшін бір немесе бірнеше ережені беріңіз. Бұл ережелерді белгілі бір атаулар кеңістігі деңгейінде және атаулар кеңістігіндегі белгілі бір подтар деңгейінде баптауға болады:

<!-- prettier-ignore -->
```yaml
customFilter:
  - namespace: <атаулар кеңістігінің атауы>
    rules: # Атаулар кеңістігі үшін бір ереже
      - min_level: <ең төменгі критикалық деңгейдің әріптік белгіленуі>
  - namespace: <басқа атаулар кеңістігінің атауы>
    rules: # Атаулар кеңістігіндегі подтар үшін бірнеше ереже
      - podprefix: <под атауының префиксі>
        min_level: <ең төменгі критикалық деңгейдің әріптік белгіленуі>
      - podprefix: <басқа под атауының префиксі>
        min_level: <ең төменгі критикалық деңгейдің әріптік белгіленуі>
  - namespace: <басқа атаулар кеңістігінің атауы>
    rules: # Атаулар кеңістігіне арналған ереже мен подтарға арналған ережелердің комбинациясы
      - min_level: <ең төменгі критикалық деңгейдің әріптік белгіленуі>
      - podprefix: <под атауының префиксі>
        min_level: <ең төменгі критикалық деңгейдің әріптік белгіленуі>
      - podprefix: <под атауының префиксі>
        min_level: <ең төменгі критикалық деңгейдің әріптік белгіленуі>
```

Бір жұмыс жүктемесіне ([workload](https://kubernetes.io/docs/concepts/workloads/controllers/)) жататын бірнеше реплика-подтан логтар алуға болу үшін, подтар үшін дәл префикс бапталады.

<details>
<summary>Мысалдар</summary>


- Жалғыз ереже `kube-system` атаулар кеңістігі деңгейінде қолданылады.

   Cloud Logging ішіне осы атаулар кеңістігінен тек `WARN` немесе одан жоғары (`ERROR`, `FATAL`) критикалық деңгейі бар логтар түседі.

- Жалғыз ереже `default` атаулар кеңістігінде орналасқан және атаулары `test-pod` префиксінен басталатын подтар деңгейінде қолданылады.

   Cloud Logging ішіне осы подтардан тек `ERROR` немесе одан жоғары (`FATAL`) критикалық деңгейі бар логтар түседі. `default` атаулар кеңістігі деңгейінде логтарды сүзгілеу жүргізілмейді.

- Бірнеше ереже `my-namespace` атаулар кеңістігі деңгейінде және осы атаулар кеңістігінде орналасқан `example-pod` префиксі бар подтар деңгейінде қолданылады.

   Cloud Logging ішіне тек келесі логтар түседі:

   - `example-pod` префиксі бар подтарға жатпайтын және `ERROR` немесе одан жоғары (`FATAL`) критикалық деңгейі бар атаулар кеңістігіндегі логтар.
   - `example-pod` префиксі бар подтардан `WARN` немесе одан жоғары (`ERROR`, `FATAL`) критикалық деңгейі бар логтар.

<!-- prettier-ignore -->
```yaml
customFilter:
  - namespace: kube-system
    rules:
      - min_level: WARN
  - namespace: default
    rules:
      - podprefix: test-pod
        min_level: ERROR
  - namespace: my-namespace
    rules:
      - min_level: ERROR
      - podprefix: example-pod
        min_level: WARN
```
</details>

</tabpanel>
<tabpanel>



Стандартты аддон механизмдерін айналып өтіп, логтар үшін қажетті критикалық деңгейді орнату үшін, аддон кодында `customRegexp` пайдаланушы үлгілері үшін бір немесе бірнеше ережені беріңіз. Егер логтағы жазбаның бір бөлігі берілген Lua үлгісімен ([pattern](https://www.lua.org/manual/5.4/manual.html#6.4.1)) сәйкес келсе, онда осы жазбаға ережеде берілген критикалық деңгей тағайындалады. Егер сәйкестіктер болмаса, жазбаға Fluent Bit парсерлері арқылы анықталған критикалық деңгей тағайындалады. Бұл аддонда қолданылатын деңгейді автоматты түрде анықтау механизмі белгілі бір қолданбаның логтар деңгейін қате анықтайтын болса, пайдалы болуы мүмкін.

Бұл ережелер белгілі бір атаулар кеңістігі деңгейінде және атаулар кеңістігіндегі белгілі бір подтар деңгейінде әрекет етеді:

<!-- prettier-ignore -->
```yaml
customRegexp:
  - namespace: <атаулар кеңістігінің атауы>
    rules:
    - levels: # Атаулар кеңістігі үшін бір ереже: бірнеше деңгейді баптау
      - level: <қажетті критикалық деңгейдің әріптік белгіленуі>
        reg_exp: "<Lua үлгісі>"
      - level: <басқа қажетті критикалық деңгейдің әріптік белгіленуі>
        reg_exp: "<Lua үлгісі>"
  - namespace: <басқа атаулар кеңістігінің атауы>
    rules: # Атаулар кеңістігіндегі подтар үшін бірнеше ереже: бірнеше деңгейді баптау
    - podprefix: <под атауының префиксі> # Подтар үшін бірінші ереже
      levels:
      - level: <қажетті критикалық деңгейдің әріптік белгіленуі>
        reg_exp: "<Lua үлгісі>"
      - level: <басқа қажетті критикалық деңгейдің әріптік белгіленуі>
        reg_exp: "<Lua үлгісі>"
    - podprefix: <басқа под атауының префиксі> # Подтар үшін екінші ереже
      levels:
      - level: <қажетті критикалық деңгейдің әріптік белгіленуі>
        reg_exp: "<Lua үлгісі>"
  - namespace: <басқа атаулар кеңістігінің атауы>
    rules:
    - levels: # Атаулар кеңістігі үшін бірінші ереже: бірнеше деңгейді баптау
      - level: <қажетті критикалық деңгейдің әріптік белгіленуі>
        reg_exp: "<Lua үлгісі>"
      - level: <басқа қажетті критикалық деңгейдің әріптік белгіленуі>
        reg_exp: "<Lua үлгісі>"
    - podprefix: <под атауының префиксі> # Подтар үшін екінші ереже: бірнеше деңгейді баптау
      levels:
      - level: <қажетті критикалық деңгейдің әріптік белгіленуі>
        reg_exp: "<Lua үлгісі>"
      - level: <басқа қажетті критикалық деңгейдің әріптік белгіленуі>
        reg_exp: "<Lua үлгісі>"
```

Бір жұмыс жүктемесіне ([workload](https://kubernetes.io/docs/concepts/workloads/controllers/)) жататын бірнеше реплика-подтан логтар алуға болу үшін, подтар үшін дәл префикс бапталады.

<details>
<summary>Мысалдар</summary>


- Жалғыз ереже `kube-system` атаулар кеңістігі деңгейінде қолданылады.

   Егер осы атаулар кеңістігіндегі лог жазбасының бір бөлігі `[Ww]%d%d%d%d%s+` берілген үлгісімен сәйкес келсе, онда осы жазбаға `ERROR` критикалық деңгейі тағайындалады.

- Жалғыз ереже `default` атаулар кеңістігінде орналасқан және атаулары `test-pod` префиксінен басталатын подтар деңгейінде қолданылады.

   Егер осы подтардағы лог жазбасының бір бөлігі `this is a plain text message` берілген үлгісімен сәйкес келсе, онда осы жазбаға `WARN` критикалық деңгейі тағайындалады.

- Бірнеше ереже `my-namespace` атаулар кеңістігі деңгейінде және осы атаулар кеңістігінде орналасқан `example-pod` префиксі бар подтар деңгейінде қолданылады.

   Критикалық деңгейлер келесі ережелер бойынша тағайындалады:

   - Егер осы атаулар кеңістігіндегі лог жазбасының (`example-pod` префиксі бар подтарға жатпайтын) бір бөлігі `[Ww]%s+` берілген үлгісімен сәйкес келсе, онда осы жазбаға `ERROR` критикалық деңгейі тағайындалады.
   - Егер `example-pod` префиксі бар подтардағы лог жазбасының бір бөлігі `Debug trace` берілген үлгісімен сәйкес келсе, онда осы жазбаға `DEBUG` критикалық деңгейі тағайындалады.

Егер лог жазбасының ешбір бөлігі көрсетілген үлгілермен сәйкес келмесе, онда мұндай жазбаға Fluent Bit парсерлері арқылы анықталған критикалық деңгей тағайындалады.

<!-- prettier-ignore -->
```yaml
customRegexp:
  - namespace: kube-system
    rules:
    - levels:
      - level: ERROR
        reg_exp: "[Ww]%d%d%d%d%s+"
  - namespace: default
    rules:
    - podprefix: test-pod
      levels:
      - level: WARN
        reg_exp: "this is a plain text message"
  - namespace: my-namespace
    rules:
    - levels:
      - level: ERROR
        reg_exp: "[Ww]%s+"
    - podprefix: example-pod
      levels:
      - level: DEBUG
        reg_exp: "Debug trace"
```
</details>

</tabpanel>
</tabs>
