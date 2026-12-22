# Аддондар {params[number=1;position=prefix;anchor=k8s-addons]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>



<!--Аддондар-->

Managed Containers кластерлері үшін әртүрлі аддондар (қосымша сервистер) қолжетімді. Оларды кез келген комбинацияда таңдап, не [Terraform көмегімен кластерді құру кезінде](/kz/kubernetes/mk8s/instructions/create-cluster/create-terraform#mk8s-create-terraform), не бұрыннан бар кластерге [кейінірек](/kz/kubernetes/mk8s/instructions/addons/manage-addons#mk8s-manage-addons-install) орнатуға болады. Орнату процесі автоматтандырылған және пайдаланушының ең аз араласуын талап етеді.


























<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


## Аддондарды орнату ерекшеліктері {params[number=1.1;position=prefix;anchor=k8s-addons-install-features]}




<!--Аддондарды орнату ерекшеліктері-->

- Аддондар кластердің worker-тораптарына орнатылады және олардың есептеу ресурстарын тұтынады.

  Төменде аддонды баптау кодындағы Kubernetes ресурстары үшін стандартты [requests және limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#requests-and-limits) мәндеріне негізделген аддондардың жүйелік талаптары келтірілген. Стандартты емес мәндер пайдаланылған кезде аддондардың жүйелік талаптары өзгереді.

  <info>

  

  Кейбір аддондар кластердің барлық тораптарына (соның ішінде master-тораптарға) орнатылуы мүмкін. Толығырақ [Аддондарды орнату және баптау](../../../instructions/addons/advanced-installation#mk8s-advanced-installation) бөлімінен оқыңыз.

  

  </info>

- Аддондар арнайы бөлінген worker-тораптар тобына немесе Kubernetes жоспарлаушысы таңдаған worker-тораптарға орнатылуы мүмкін. Бірінші тәсілді пайдалану кластерде жайылған production-сервистердің жұмысына аддондардың әсерін болдырмауға мүмкіндік береді.

  Бөлінген worker-тораптар тобының есептеу ресурстары барлық аддондарға жеткілікті болуы тиіс, тіпті әрбір аддон жүйелік талаптарда көрсетілген ресурстардың максимумын тұтынса да. Осындай тораптар тобы үшін автоматты масштабтауды баптау ұсынылады.

- Аддондарды орнату үш нұсқада мүмкін:

  - Аддонды баптау кодын өзгерте отырып, Kubernetes жоспарлаушысы таңдаған worker-тораптарға **стандартты орнату**.
  - Аддонды баптау кодын өзгерте отырып, **бөлінген worker-тораптарға орнату**.
  - Аддонды баптау кодын өзгертпей, Kubernetes жоспарлаушысы таңдаған worker-тораптарға **жылдам орнату** (әдепкі баптаулармен).

  Барлық аддондар орнатудың осы үш нұсқасының бәрін қолдамайды.

  Орнату процесі [Аддондарды орнату және баптау](../../../instructions/addons/advanced-installation#mk8s-advanced-installation) бөлімінде сипатталған.

























<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


## Қолжетімді аддондар {params[number=1.2;position=prefix;anchor=k8s-addons-available]}





<!--Қолжетімді аддондар-->

Белгілі бір аддондардың қолжетімділігі кластерді орналастыру жоспарланатын [өңірге](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) байланысты.
























<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### Capsule {params[number=1.2.1;position=prefix;anchor=k8s-addons-capsule]}







<!--Capsule-->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



Kubernetes кластерлері Kubernetes ресурстарын жеке атаулар кеңістіктері (namespaces) деңгейінде логикалық бөлуге мүмкіндік береді. Алайда бұл күрделі сценарийлерде ресурстарды бөлу мен оқшаулауды ұйымдастыру үшін жеткіліксіз болуы мүмкін. Мысалы, әзірлеушілердің әртүрлі командаларына әртүрлі ресурстар жиынтықтарын беру қажет. Бұл үшін әр команда үшін бөлек кластерлер жасауға болады, бірақ мұндай кластерлер көп болса, оларды басқару қиынға соғады.

[Capsule](https://capsule.clastix.io/docs) бір кластер шеңберінде ресурстар жиынтықтарын тенанттар (tenants) көмегімен оқшаулауға мүмкіндік береді. Тенант — белгілі бір пайдаланушылар тобына тағайындалған, ресурстарды жасау мен тұтынуға қойылатын шектеулермен біріктірілген атаулар кеңістіктері. Capsule саясат қозғалтқышы (policy engine) тенант шеңберінде ресурстарды пайдалану саясаттарының сақталуын қадағалап қана қоймай, бір тенантты екіншісінен оқшаулауды да қамтамасыз етеді. Осылайша бірнеше команданың бір multi-tenant cluster ішінде жұмысын қосымша кластерлерді әкімшілендіру қажеттілігінсіз ұйымдастыруға болады.

</tabpanel>
<tabpanel>



- **CPU**: 200m;
- **RAM**: 128Mi.

</tabpanel>
</tabs>






















<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### cert-manager {params[number=1.2.2;position=prefix;anchor=k8s-addons-cert-manager]}








<!--cert-manager-->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



[cert-manager](https://cert-manager.io/) құралының көмегімен Kubernetes кластерлеріндегі сертификаттарды басқаруға болады:

- Сертификаттарды, соның ішінде өздігінен қол қойылған (self-signed) сертификаттарды шығару. Ол үшін `cert-manager` сертификаттау орталығы (certificate authority, CA) рөлін атқаратын көздерге сұраулар жібереді.

  Көздердің мысалдары:

  - [Venafi](https://www.venafi.com/) сияқты киберқауіпсіздік шешімдерінің провайдерлері;
  - [Let’s Encrypt](https://letsencrypt.org/) сияқты сертификат провайдерлері;
  - [HashiCorp Vault](https://www.vaultproject.io/) сияқты секреттер қоймалары;
  - ішінде сертификаттың жария бөлігі мен жабық кілті бар жергілікті контейнерлер.

- Әрекет ету мерзімі аяқталып жатқан сертификаттарды автоматты түрде қайта шығару.

`cert-manager` көмегімен шығарылған сертификат басқа Kubernetes ресурстарына қолжетімді болады. Мысалы, оны Ingress үшін пайдалануға болады.

</tabpanel>
<tabpanel>



Аддонның жекелеген компоненттеріне қойылатын талаптар:

- cert-manager:

  - **CPU**: 10m;
  - **RAM**: 32Mi.

- [cert-manager-cainjector](https://cert-manager.io/docs/concepts/ca-injector/):

  - **CPU**: 10m;
  - **RAM**: 32Mi.

- [cert-manager-webhook](https://cert-manager.io/docs/concepts/webhook/):
  - **CPU**: 10m;
  - **RAM**: 32Mi.

</tabpanel>
</tabs>





















<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### Docker Registry {params[number=1.2.3;position=prefix;anchor=k8s-addons-docker-registry]}











<!--Docker Registry-->

<warn>



Аддонды орнату кезінде ол үшін [стандартты жүктеме теңгергіші](../../../../../networks/balancing/concepts/about#balancing-load-balancer-types) жасалады. Теңгергішті пайдалану [тарифтеледі](../../../../../networks/vnet/tariffication#vnet-tariffication).

</warn>

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



[Docker тізілімі](https://docs.docker.com/registry/) Docker образдарын орналастыруға және сақтауға арналған. Істен шығуға төзімді конфигурацияда (high availability, HA) жұмыс істейді. Тізілімдегі образдарды кластерде сервистерді жайып орналастыру кезінде пайдалануға болады.

Толығырақ [Docker реестріне қосылу](../../../connect/docker-registry#mk8s-docker-registry) бөлімінен қараңыз.

</tabpanel>
<tabpanel>



- **CPU**: 100m.
- **RAM**: 128Mi — 512 Mi.
- **S3 объектілік қоймасының көлемі**: тізілімде орналастыру жоспарланатын образдардың өлшемі мен санына байланысты.
- **Стандартты жүктеме теңгергіші**: бір дана.
- **Floating IP-адрес**: бір дана.

</tabpanel>
</tabs>


















<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### Fluent Bit {params[number=1.2.4;position=prefix;anchor=k8s-addons-fluent-bit]}














<!--Fluent Bit-->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



[Fluent Bit](https://docs.fluentbit.io/manual) Managed Containers кластерлерінде логтарды жинауды баптауға мүмкіндік береді, содан кейін оларды [Cloud Logging](../../../../../monitoring-services/logging#logging) сервисінде, мысалы, Elasticsearch немесе Loki плагиндерінің көмегімен талдауға болады. Бұл аддонның негізгі артықшылығы — пайдаланушы қажеттіліктеріне барынша икемді баптау мүмкіндігі.

Логтардың көздері ретінде кластер тораптарында орналасқан [kubelet қызметтері](https://kubernetes.io/docs/concepts/overview/components/#kubelet) мен [подтар](../../../reference/pods#mk8s-pods) (pods) қолданылады.

</tabpanel>
<tabpanel>



Аддонның өз жүйелік талаптары жоқ. Аддон подтары әдепкі [лимит баптауларын](../settings#mk8s-settings-requests-and-limits) пайдаланады.

</tabpanel>
</tabs>















<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### Cloud Logging үшін Fluent Bit (logaas-integration) {params[number=1.2.5;position=prefix;anchor=k8s-addons-fluent-bit-logaas-magnum]}















<!--Cloud Logging үшін Fluent Bit (logaas-integration) бірінші буын үшін-->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



Lua тілінде жазылған [арнайы сүзгілермен](https://docs.fluentbit.io/manual/pipeline/filters/lua) бірге Fluent Bit Managed Containers кластерінен логтарды [Cloud Logging](../../../../../monitoring-services/logging#logging) сервисіне жеткізуді ұйымдастыруға мүмкіндік береді, бұл осы логтарды әрі қарай талдау үшін қажет.

Логтардың көздері ретінде кластер тораптарында орналасқан [kubelet қызметтері](https://kubernetes.io/docs/concepts/overview/components/#kubelet) мен [подтар](../../../reference/pods#k8s-pods) (pods) қолданылады. Аддонның қалай жұмыс істейтіні туралы толығырақ оның [орнату](/kz/kubernetes/k8s/instructions/addons/advanced-installation/install-advanced-logaas-integration-magnum#k8s-install-advanced-logaas-integration) бөлімінен оқыңыз.

</tabpanel>
<tabpanel>



Аддонның өз жүйелік талаптары жоқ. Аддон подтары әдепкі [лимит баптауларын](../settings#k8s-settings-requests-and-limits) пайдаланады.

</tabpanel>
</tabs>














<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### GPU Operator {params[number=1.2.6;position=prefix;anchor=k8s-addons-gpu-operator]}

















<!--GPU Operator-->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



GPU Operator [кластер тораптарындағы GPU-ді](../../flavors#mk8s-flavors-gpu) машиналық оқыту немесе үлкен деректерді өңдеу міндеттерін орындау үшін басқаруға мүмкіндік береді.

Кластерде GPU пайдаланудың келесі нұсқалары қолжетімді:

- Бір под бір немесе бірнеше GPU пайдаланады.
- Аддон бір GPU-ді бірнеше под арасында [MIG](../../flavors#mk8s-flavors-gpu-sharing) стратегиясы бойынша бөледі.
- Аддон бір GPU-ді бірнеше под арасында [MPS](../../flavors#mk8s-flavors-gpu-sharing) стратегиясы бойынша бөледі.

Аддон құрамы:

- GPU-ді басқаруға арналған NVIDIA GPU Operator.
- Конфигурация өзгергеннен кейін CUDA (Compute Unified Device Architecture) тексеруге арналған қызметтік валидаторлар.
- Оператордың өзін-өзі диагностикалау құралдары.
- GPU ресурстарын байланыстыру мен бөлуді автоматтандыруға арналған NVIDIA device plugin.
- Кластер тораптарында қолжетімді функцияларды анықтау және тіркеу үшін Node Feature Discovery. Компонент келесі қызметтерді қамтиды:

  - NFD-Master Kubernetes API серверіне қосылуға және торап объектілерін жаңартуға жауап береді.
  - NFD-Worker аппараттық функцияларды жариялау үшін NFD-Master қызметіне қосылады.
  - NFD Garbage-Collector барлық Node Feature Discovery объектілерінің сәйкес тораптары болуын қамтамасыз етеді және жоқ тораптар үшін ескірген объектілерді жояды.

Аддон және оның компоненттері туралы толығырақ: [NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/overview.html), [NVIDIA device plugin](https://github.com/NVIDIA/k8s-device-plugin?tab=readme-ov-file#nvidia-device-plugin-for-kubernetes), [Node Feature Discovery](https://kubernetes-sigs.github.io/node-feature-discovery).

</tabpanel>
<tabpanel>



Аддонның жекелеген компоненттеріне қойылатын талаптар:

- NVIDIA GPU Operator:
  - **CPU**: 200 — 500m;
  - **RAM**: 64 — 512Mi;
- NFD-Master:
  - **CPU**: 100 — 500m;
  - **RAM**: 128Mi — 4Gi;
- NFD Garbage-Collector:
  - **CPU**: 10 — 500m;
  - **RAM**: 128Mi — 1Gi;
- NFD-Worker (әрбір GPU торабына):
  - **CPU**: 205 — 2000m;
  - **RAM**: 192Mi — 2Gi.

Егер аддон бірнеше worker-торапқа орнатылса, онда NFD-Worker осы тораптардың әрқайсысына орнатылады және әр торап үшін көрсетілген RAM көлемін талап етеді. Қалған компоненттер тек бір торапқа ғана орнатылады.

</tabpanel>
</tabs>












<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### Ingress Controller (NGINX) {params[number=1.2.7;position=prefix;anchor=k8s-addons-ingress-controller-nginx]}



















<!--Ingress Controller (NGINX)-->

<warn>



Аддонды орнату кезінде ол үшін [стандартты жүктеме теңгергіші](../../../../../networks/balancing/concepts/about#balancing-load-balancer-types) жасалады. Теңгергішті пайдалану [тарифтеледі](../../../../../networks/vnet/tariffication#vnet-tariffication).

</warn>

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



[NGINX](https://docs.nginx.com/nginx-ingress-controller/intro/overview/) негізіндегі [Ingress-контроллер](https://kubernetes.io/docs/concepts/services-networking/ingress/) кері прокси (reverse proxy) ретінде жұмыс істейді және HTTP немесе HTTPS бойынша жұмыс істейтін кластер сервистері үшін бірыңғай кіру нүктесін ұйымдастыруға мүмкіндік береді.

Контроллер бар болған жағдайда, мұндай сервистер Kubernetes кластерінен тыс жерден қолжетімді болуы үшін [Ingress ресурсын](https://kubernetes.io/docs/concepts/services-networking/ingress/) жасау жеткілікті.

Ingress-контроллер VK Cloud платформасымен тығыз интеграцияланады. Толығырақ [Кластердегі желі](../../network#mk8s-network) бөлімінен қараңыз.

</tabpanel>
<tabpanel>



- **CPU**: 210m — 610m.
- **RAM**: 238Mi — 660Mi.
- **Стандартты жүктеме теңгергіші**: бір дана.
- **Floating IP-адрес**: бір дана ([әдепкі баптаулармен](../../../instructions/addons/advanced-installation/install-advanced-ingress#mk8s-install-advanced-ingress) орнатылғанда).

</tabpanel>
</tabs>










<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### Istio {params[number=1.2.8;position=prefix;anchor=k8s-addons-istio]}




















<!--Istio-->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>




[Istio](https://istio.io/latest/) қызметтер арасындағы желілік байланысты орталықтан бақылауға және Қолданба кодын өзгертпестен басқаруға мүмкіндік береді. Istio сервистік тор тәсілін жүзеге асырады ([Service mesh](https://istio.io/latest/about/service-mesh/#what-is-a-service-mesh)): қызметтер арасындағы трафик басқарылатын прокси қабаты арқылы өтеді. Қосымшада [sidecar-прокси](https://istio.io/latest/docs/reference/config/networking/sidecar/) бар классикалық модель ретінде қолдау көрсетіледі подов деңгейінде және [Ambient Mesh](https://istio.io/latest/docs/ambient/) режимі Sidecar контейнерлері жоқ (түйін деңгейіндегі прокси). Istio көмегімен сіз:

- қызметтер арасындағы қауіпсіздік және трафикті басқару саясатын орнатыңыз;
- қызметтер арасындағы байланыс үшін TLS пайдаланыңыз;
- сервисаралық трафик мониторингін кеңейту (метрикаларды жинау, логирлеу, үлестірілген трассалау);
- күрделі маршруттауды және қызметтер арасындағы трафикті теңестіруді теңшеңіз;
  -сұраныстардың қайталануын, тайм-ауттарды және басқа да ақауларға төзімділікті бақылау тетіктерін теңшеу;
  -біртіндеп орналастыру үшін Canary Deployment және Blue-Green Deployment пайдаланыңыз.

</tabpanel>
<tabpanel>



- **CPU**: 900m;
- **RAM**: 2Gi.

</tabpanel>
</tabs>









<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### Jaeger {params[number=1.2.9;position=prefix;anchor=k8s-addons-jaeger]}





















<!--Jaeger-->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



Микросервистерге негізделген үлестірілген жүйелерде сұраулар (requests) алмасуы үздіксіз жүреді. [Jaeger](https://www.jaegertracing.io) платформасы сұрауларды үлестірілген трассировкадан өткізу үшін жасалған. Jaeger сұраулар ағынының микросервистер арқылы жүретін жолын қадағалайды және мыналарға мүмкіндік береді:

- жүйе компоненттерінің өзара байланыстары туралы сұраулар ағыны тұрғысынан ақпарат жинауға;
- сұраулармен байланысты мәселелерді немесе жүйе архитектурасындағы сұраулар ағынын өңдеуге қатысты тар орындарды анықтауға.

Мұндай құрал қажет, өйткені сұраулармен байланысты факторлар бұл жүйелердің тұтас мінез-құлқы мен өнімділігіне елеулі әсер етуі мүмкін. Жекелеген микросервистерді ғана бақылаумен шектелу жеткіліксіз.

Jaeger микросервистерден алатын деректер негізінде сұрауларды трассалауды орындайды. Сондықтан микросервистерге сұраулар туралы деректерді жіберу үшін [OpenTelemetry](https://opentelemetry.io) құралдар стегін [интеграциялау қажет](https://www.jaegertracing.io/docs/latest/architecture/#tracing-sdks). OpenTelemetry-ді микросервистік қосымшаға интеграциялаумен HotROD мысалында [Jaeger пайдалану](../../../how-to-guides/jaeger#mk8s-jaeger) бөлімінде танысуға болады.

</tabpanel>
<tabpanel>



Аддонға қойылатын талаптар:

- Worker-тораптар саны таңдалған Elasticsearch репликаларының санынан кем болмауы тиіс.

  Elasticsearch сақтау қоймасының бэкенді ретінде пайдаланылады. Істен шығуға төзімділікті қамтамасыз ету үшін Elasticsearch-тің әрбір репликасы бөлек worker-торапқа орналастырылады.

  Репликалар санын таңдау туралы толығырақ [Jaeger орнату бөлімі](../../../instructions/addons/advanced-installation/install-advanced-jaeger#mk8s-install-advanced-jaeger) нен оқыңыз.

- Worker-тораптар келесі есептеу ресурстары конфигурациясын пайдалануы тиіс:

  - `STD3-4-4` немесе жақсырақ (сынақ ортасы үшін);
  - `STD3-6-6` немесе жақсырақ (production-орта үшін).

Аддонның жекелеген компоненттеріне қойылатын талаптар:

- [Elasticsearch](https://www.jaegertracing.io/docs/latest/deployment/#elasticsearch):

  - **CPU**: 100m — 1000m;
  - **RAM**: 512Mi.

- [Agent](https://www.jaegertracing.io/docs/latest/architecture/#agent):

  - **CPU**: 250m — 500m;
  - **RAM**: 128Mi — 512Mi.

- [Collector](https://www.jaegertracing.io/docs/latest/architecture/#collector):

  - **CPU**: 500m — 1000m;
  - **RAM**: 512Mi — 1024Mi.

- [Query](https://www.jaegertracing.io/docs/latest/architecture/#query):

  - **CPU**: 250m — 500m;
  - **RAM**: 128Mi — 512Mi.

<info>



Jaeger-дің тұрақты жұмысын қамтамасыз ету үшін оны жоғарыда аталған талаптарға сай келетін бөлінген worker-тораптар тобына орнату ұсынылады.

</info>

</tabpanel>
</tabs>








<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### Kiali {params[number=1.2.10;position=prefix;anchor=k8s-addons-kiali]}























<!--Kiali-->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



[Kiali](https://kiali.io/) — [Istio](#mk8s-addons-istio)-мен жұмыс істеуге арналған веб-интерфейс. Ол service mesh-ті басқаруға, оның күйін бақылауға және оны визуализациялауға мүмкіндік береді.

</tabpanel>
<tabpanel>



- **CPU**: 10m — 500m;
- **RAM**: 64Mi — 1Gi.

</tabpanel>
</tabs>






<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### Kube Prometheus Stack {params[number=1.2.11;position=prefix;anchor=k8s-addons-kube-prometheus-stack]}
























<!--Kube Prometheus Stack-->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



Kube Prometheus Stack — [Prometheus](https://prometheus.io/) және [Grafana](https://grafana.com/) визуализациялау құралы негізінде іске асырылған кластер күйін және оның ішінде жайылған сервистерді мониторингтеу жүйесі. Толығырақ [Кластер метрикаларын көру үшін Grafana-ға қосылу](../../../monitoring#mk8s-monitoring-connect-grafana) бөлімінен қараңыз.

Аддонның `68.3.3` нұсқасында [кластер ресурстарын тұтынуды болжау](../../../monitoring#mk8s-monitoring-forecast-consumption) кірістірілген.

</tabpanel>
<tabpanel>



- **CPU**: 850m — 2500m;
- **RAM**: 968Mi — 3804Mi;
- **HDD**: 2GB;
- **SSD**: 10GB.

</tabpanel>
</tabs>





<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### Vertical Pod Autoscaler (VPA) {params[number=1.2.12;position=prefix;anchor=k8s-addons-vpa]}


























<!--Vertical Pod Autoscaler (VPA)-->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



[Vertical Pod Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler#readme) (VPA) — Kubernetes контейнерлері үшін ресурстарды (CPU және RAM) автоматты түрде баптауға арналған құрал. VPA міндеттері:

1. Жүктемені және ресурстарды пайдалану деректерін талдау.
1. Жаңа және бұрыннан іске қосылған подтардың [ресурс сұрауларына](../../../reference/resource-limiting#mk8s-resource-limiting) арналған ұсынымдарды ұсыну және, егер бапталған болса, оларды автоматты түрде қолдану.

VPA үш компоненттен тұрады:

- Recommender: ағымдағы және өткен ресурстар тұтынылуын талдайды және осының негізінде подтың ресурс сұрауларын ең жоғары тиімділікке қалай өзгерту керектігін ұсынады. Recommender — VPA-мен жұмыс істегенде әдепкі бойынша қосылатын жалғыз компонент.

- Updater: ұсынымдарды алады, VPA объектілерін жаңартады және ұсынылған ресурстардың жаңа және бұрыннан бар подтар үшін қолжетімді болуын қадағалайды. Жұмыс режиміне байланысты Updater компоненті Admission Controller компонентіне бар подты жасауға немесе жаңартуға сұрау жібереді. Updater компонентінің жұмыс режимдері:

  - `Off` — өшірілген, тек Recommender компоненті жұмыс істейді. Ұсынымдар жасалады, бірақ жаңа да, бұрыннан бар да подтарға қолданылмайды.
  - `Recreate` — толық көлемде жұмыс істейді. `Recreate` режимінде Updater компоненті, егер осы под сұрайтын ресурстар Recommender есептеген мәндерге сәйкес келмесе, подты жояды. Содан кейін ол Admission Controller компонентіне ұсынылған мәндермен осы подты қайта жасауға сұрау жібереді. Жаңа подтар бірден ұсынылған мәндермен жасалады. `Recreate` режиміндегі жұмыс туралы толығырақ [Vertical Pod Autoscaler пайдалану](/kz/kubernetes/k8s/how-to-guides/vertical-pod-autoscaler#k8s-vertical-pod-autoscaler) бөлімінен қараңыз.
  - `Initial` — тек жаңа подтар үшін жұмыс істейді. Admission Controller компоненті VPA ұсынымдарына сәйкес ресурс сұрауларын тек жаңа подтарда жаңартады, бірақ бұрыннан бар подтардың жойылуын, қайта жасалуын немесе ресурстарының жаңартылуын бастамайды.

- Admission Controller: Updater компонентінің жұмыс режиміне байланысты подтарды жасау немесе жаңарту кезеңінде жұмыс істейді. Admission Controller компоненті VPA ұсынымдарын жаңа подтар жасалған кезде, сондай-ақ бұрыннан іске қосылған подтарға қолданады, қолдан орнатылған мәндерді елемейді.

</tabpanel>
<tabpanel>



- **CPU**: 50m;
- **RAM**: 500Mi.

</tabpanel>
</tabs>



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

