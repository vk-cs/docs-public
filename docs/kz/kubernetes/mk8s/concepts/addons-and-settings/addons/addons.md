# Аддондар {params[number=1;position=prefix;anchor=mk8s-addons]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>



<!--Аддондар-->

Managed Containers кластерлері үшін әртүрлі аддондар (қосымша сервистер) қолжетімді. Оларды кез келген комбинацияда таңдап, не [Terraform көмегімен кластерді құру кезінде](/kz/kubernetes/mk8s/instructions/create-cluster/create-terraform#mk8s-create-terraform), не бұрыннан бар кластерге [кейінірек](/kz/kubernetes/mk8s/instructions/addons/manage-addons#mk8s-manage-addons-install) орнатуға болады. Орнату процесі автоматтандырылған және пайдаланушының ең аз араласуын талап етеді.


























<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


## Аддондарды орнату ерекшеліктері {params[number=1.1;position=prefix;anchor=mk8s-addons-install-features]}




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


## Қолжетімді аддондар {params[number=1.2;position=prefix;anchor=mk8s-addons-available]}





<!--Қолжетімді аддондар-->

Белгілі бір аддондардың қолжетімділігі кластерді орналастыру жоспарланатын [өңірге](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) байланысты.
























<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### Argo CD {params[number=1.2.1;position=prefix;anchor=mk8s-addons-argo-cd]}






<!--Argo CD-->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



[Argo CD](https://argoproj.github.io/cd/) — GitOps тәсілін пайдаланатын Kubernetes үшін үздіксіз жеткізу (continuous delivery, CD) құралы. Ол Git-репозиторийдегі конфигурацияны бақылау арқылы кластердегі қолданбаларды автоматты түрде орналастырады және жаңартады. Argo CD артықшылықтары:

- GitOps процестері жылдамдатылады және жеңілдетіледі: іске қосу, масштабтау және өзгерістерді жеткізу уақыты қысқарады, сондай-ақ оларды енгізу күрделілігі азаяды.
- Кластерлердің сенімділігі мен басқарылуы артады: конфигурацияны өзгерту кезінде қолмен орындалатын әрекеттер мен қателер азаяды. Argo CD мұндай айырмашылықтарды автоматты түрде анықтап, кластерді оның Git-репозиторийінде сипатталған күйге қайтарады.
- Кластердегі әрекеттер анағұрлым ашық болады және Git арқылы барлық өзгерістерді бақылау, қадағалау және аудит жүргізу мүмкіндігі есебінен оның қауіпсіздігі артады.

Argo CD дұрыс жұмыс істеуі үшін кластер конфигурациясы сақталған Git-репозиторийлерге тұрақты қолжетімділік қажет. Сондай-ақ аддонның кластерде қолданбаларды жасау құқықтары болуы керек, олар Kubernetes ішінде [қолжетімділікті шектеу моделі](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) (Role Based Access Control, RBAC) арқылы бапталады, әйтпесе кластер күйін синхрондау кезінде қателер туындауы мүмкін.

Аддонмен жұмыс істеу туралы толығырақ [Argo CD пайдалану](../../../how-to-guides/argo-cd#mk8s-argo-cd) бөлімінде.

</tabpanel>
<tabpanel>



- **CPU**: 512m;
- **RAM**: 1024Mi;
- **Стандартты жүктеме теңгергіші**: бір дана (кластерге сыртқы қолжетімділікті баптау кезінде, мысалы [Ingress Controller](#mk8s-addons-ingress-controller-nginx) арқылы).

</tabpanel>
</tabs>























<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### cert-manager {params[number=1.2.2;position=prefix;anchor=mk8s-addons-cert-manager]}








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


### cert-operator {params[number=1.2.3;position=prefix;anchor=mk8s-addons-cert-operator]}









<!--cert-operator-->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



VK Cloud cert-operator аддоны өздігінен қол қойылған сертификаттары бар контейнер тізілімдерінен образдарды жүктеуге мүмкіндік береді және тізілімге сенімді өзі қамтамасыз етеді.

Аддон мына түрде жұмыс істейді:

1. Сіз кластерде `RegistryCertificate` объектін жасайсыз және онда `host[:port]` мекенжайын және PEM пішіміндегі тізілімнің CA-сертификатын көрсетесіз.
1. Аддон кластердің worker-түйіндеріндегі CA-сертификатты `reconcileInterval` аралығымен автоматты түрде синхрондайды. Әдепкіде ол 30 секундты құрайды, бірақ аддон кодында оны [өзгертуге](../../../instructions/addons/advanced-installation/install-advanced-cert-operator#mk8s-install-advanced-cert-operator-edit-code) болады.
1. Әр түйін бойынша қолдану нәтижесі объект мәртебесінде көрсетіледі:

   - `Synced` — CA-сертификат қолданылды.
   - `Failed` — CA-сертификат қолданылмады, себебі хабарламада көрсетілген.

Аддонның жұмыс ерекшеліктері:

- Тізілімнің бір мекенжайы үшін бірнеше объект жасалса, әліпби бойынша бірінші объект қолданылады.
- Объектідегі тізілім мекенжайы қате болса, объект қолданылмайды.
- Объектідегі сертификат қате болса, ол қолданылмайды. Егер осы тізілім үшін бұрын CA-сертификат қолданылған болса, ол өзгеріссіз қалады.
- Объектідегі CA-сертификат өзгертілсе, аддон түйіндердегі бұрынғы сертификатты жаңасымен ауыстырады.
- `RegistryCertificate` объектісі жойылса, аддон өзі жасаған CA-сертификатты түйіндерден жояды, ал тізілім сенімді болудан қалады.
- Аддон жойылғаннан кейін түйіндерге бұрыннан жазылған CA-сертификаттар қалады, бірақ `RegistryCertificate` объектілерін синхрондау тоқтайды. Синхрондауды жалғастыру үшін аддонды қайта [орнатыңыз](../../../instructions/addons/advanced-installation/install-advanced-cert-operator#mk8s-install-advanced-cert-operator).

Аддон тек CA-сертификаттармен және олардың тізбектерімен жұмыс істейді. Клиенттік сертификаттар, жабық кілттер және өзара TLS аутентификациясы (mutual TLS, mTLS) пайдаланылмайды.

</tabpanel>
<tabpanel>



Талаптар бір под үшін көрсетілген. Под кластердің әр worker-түйінінде іске қосылады.

- **CPU**: 10m — 200m;
- **RAM**: 64Mi — 256Mi.

</tabpanel>
</tabs>




















<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### Container Storage Interface (CSI) S3 үшін {params[number=1.2.4;position=prefix;anchor=mk8s-addons-s3]}










<!--Container Storage Interface (CSI) S3 үшін-->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



[Container Storage Interface (CSI) S3 үшін](https://github.com/yandex-cloud/k8s-csi-s3) — S3 үйлесімді объектілік сақтау жүйелерін ([VK Object Storage](/kz/storage/s3/concepts/about#s3-concepts-about), AWS S3, MinIO және басқаларын) [тұрақты томдар](/kz/kubernetes/mk8s/reference/pvs-and-pvcs#mk8s-pvs-and-pvcs) (Persistent Volumes, PV) ретінде ілуге мүмкіндік беретін Kubernetes-ке арналған Container Storage Interface драйвері.

S3-CSI FUSE негізінде жұмыс істейтін жоғары өнімділікті [GeeseFS](https://github.com/yandex-cloud/geesefs) файлолық жүйесіне негізделген. Аддон [POSIX үйлесімділігіне](https://github.com/yandex-cloud/geesefs#posix-compatibility-matrix) дерлік толық сәйкес келеді және объектілермен келесі әрекеттерді қолдайды:

- оқу және жазу;
- бұғаттау;
- қайта атау және жою.

S3-CSI объектілік сақтау жүйесінің [бакеттері](/kz/storage/s3/concepts/about#s3-concepts-about-bucket) деңгейінде жұмыс істейді және екі режимде қызмет ете алады:

- Бакеттерді динамикалық жасау (dynamic provisioning). Көрсетілген [сақтау класы](/kz/kubernetes/mk8s/concepts/storage#mk8s-storage-storage-classes) (Storage Class) бар PVC (Persistent Volume Claim) жасалғанда, аддон мақсатты S3 үйлесімді сақтау жүйесінде жаңа бакетті автоматты түрде жасайды. PVC жасалғаннан кейін бұл бакет PV ретінде пайдалануға дайын болады.
- Бар бакеттерді пайдалану (static provisioning). Сіз кез келген S3 үйлесімді сақтау жүйесінде алдын ала жасалған бакетті пайдалана аласыз. Ол үшін адлон бар бакеттің атын көрсетіп PV жасайды, содан кейін PVC осы PV-мен байланыстырылады.

S3-CSI сіз [орнатқанда](/kz/kubernetes/mk8s/instructions/addons/advanced-installation/install-advanced-s3-csi#mk8s-install-advanced-s3-csi-install) көрсеткен кез келген S3 үйлесімді сақтау жүйесінде бакеттер жасай алады.

</tabpanel>
<tabpanel>



- **CPU**: 50m;
- **RAM**: 200Mi.

</tabpanel>
</tabs>



















<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### Docker Registry {params[number=1.2.5;position=prefix;anchor=mk8s-addons-docker-registry]}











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


### DRA Driver for NVIDIA GPUs {params[number=1.2.6;position=prefix;anchor=mk8s-addons-dra]}












<!--DRA Driver for NVIDIA GPUs-->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



[Dynamic Resource Allocation (DRA)](https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/) — подтар арасында графикалық процессорлар (GPU) сияқты арнайы құрылғыларды икемді сұрау, баптау және бөлісу үшін Kubernetes механизмі. GPU-ны бөлінбейтін ресурс ретінде бөлетін стандартты [Device Plugin](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/) механизмінен айырмашылығы, DRA жеке жүктеме үшін GPU жадының немесе есептеу ресурстарының тек бір бөлігін сұрауға мүмкіндік береді.

DRA Driver for NVIDIA GPUs аддонының артықшылықтары:

- Бір GPU картасында бірнеше жүктемені іске қосуға мүмкіндік береді, олардың әрқайсысы үшін жад пен есептеу ресурстарын тұтынуды шектей отырып.
- GPU бар worker-тораптарды пайдалануды арттырады және GPU инфрақұрылымын иеленудің жиынтық құнын төмендетеді.
- Инференс, RAG, кескіндерді өңдеу сияқты тапсырмалар үшін бүтін GPU картасы қажет етпейтін машиналық оқыту және жасанды интеллект командалары үшін кіру шегін төмендетеді.
- Кластерде GPU-ны бірлесіп пайдалануды басқарудың Helm-чарттар, қолжетімділік саясаттары және жүктемені орналастыру ережелері арқылы дербес әзірлеудің орнына қолдау көрсетілетін және стандартталған тәсілін қамтамасыз етеді.

Аддон құрамы:

- worker-тораптарда GPU-ны подтарға дайындау және қосу үшін [DRA Kubelet Plugin](https://pkg.go.dev/k8s.io/dynamic-resource-allocation/kubeletplugin).
- Кластер тораптарында қолжетімді функцияларды анықтау және тіркеу үшін [Node Feature Discovery](https://kubernetes-sigs.github.io/node-feature-discovery). Компонент келесі қызметтерден тұрады:
  - NFD-Master Kubernetes API серверіне қосылу және торап объектілерін жаңарту үшін жауап береді.
  - NFD-Worker аппараттық функцияларды хабарлау үшін NFD-Master қызметіне қосылады.
  - NFD Garbage-Collector Node Feature Discovery объектілерінің барлығының сәйкес тораптары бар екеніне кепілдік береді және жоқ тораптар үшін ескірген объектілерді жояды.

<warn>


DRA Driver for NVIDIA GPUs аддоны тек GPU бар worker-тораптары бар кластерлер үшін жарамды. Аддонның жұмыс істеуі үшін [1.34 нұсқасынан](../../versions/version-support#mk8s-version-support) жоғары Kubernetes қажет.

</warn>

</tabpanel>
<tabpanel>



Аддон компоненттерінің жеке талаптары:

- DRA Kubelet Plugin (GPU бар әрбір worker-торапта):

  - **CPU**: 200m — 500m;
  - **RAM**: 64Mi — 512Mi;

- NFD-Master:

  - **CPU**: 100m — 500m;
  - **RAM**: 128Mi — 4Gi;

- NFD Garbage-Collector:

  - **CPU**: 10m — 500m;
  - **RAM**: 128Mi — 1Gi;

- NFD-Worker (GPU бар әрбір worker-торапта):

  - **CPU**: 205m — 2000m;
  - **RAM**: 192Mi — 2Gi.
  
Аддон бірнеше worker-тораптарға орнатылса, NFD-Worker және DRA Kubelet Plugin осы тораптардың әрқайсысына орнатылады және әр торап үшін көрсетілген RAM мөлшерін талап етеді. Қалған компоненттер тек бір торапқа орнатылады.

</tabpanel>
</tabs>

















<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### External Secrets Operator {params[number=1.2.7;position=prefix;anchor=mk8s-addons-eso]}













<!--External Secrets Operator-->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



[External Secrets Operator](https://external-secrets.io/latest/) бұлтты қоймаларда кластерден тыс сақталатын Kubernetes [құпияларын](https://kubernetes.io/docs/concepts/configuration/secret) қауіпсіз басқаруға мүмкіндік береді (мысалы, [VK Cloud құпия менеджері](/kz/security/secret-manager/concepts/about#sm-about "change-lang"), AWS Secrets Manager, Azure Key Vault және т.б.

Қосымша бөлімде VK Cloud құпия менеджерімен қалай пайдалану керектігі туралы толығырақ [Пайдалану External Secrets Operator](../../../how-to-guides/external-secrets-operator#mk8s-external-secrets-operator).

</tabpanel>
<tabpanel>



- **CPU**: 5m — 200m;
- **RAM**: 60Mi — 512 Mi.

</tabpanel>
</tabs>
















<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### Fluent Bit {params[number=1.2.8;position=prefix;anchor=mk8s-addons-fluent-bit]}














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


### Cloud Logging үшін Fluent Bit (logaas-integration) {params[number=1.2.9;position=prefix;anchor=mk8s-addons-fluent-bit-logaas-managed]}
















<!--Cloud Logging үшін Fluent Bit (logaas-integration) екінші буын үшін-->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



Lua тілінде жазылған [арнайы сүзгілермен](https://docs.fluentbit.io/manual/pipeline/filters/lua) бірге Fluent Bit Managed Containers кластерінен логтарды [Cloud Logging](../../../../../monitoring-services/logging#logging) сервисіне жеткізуді ұйымдастыруға мүмкіндік береді, бұл осы логтарды әрі қарай талдау үшін қажет.

Логтардың көздері ретінде кластер тораптарында орналасқан [kubelet қызметтері](https://kubernetes.io/docs/concepts/overview/components/#kubelet) мен [подтар](../../../reference/pods#mk8s-pods) (pods) қолданылады. Аддонның қалай жұмыс істейтіні туралы толығырақ оның [орнату](/kz/kubernetes/mk8s/instructions/addons/advanced-installation/install-advanced-logaas-integration-mk8s#mk8s-install-advanced-logaas-integration-gen-2) бөлімінен оқыңыз.

</tabpanel>
<tabpanel>



Аддонның өз жүйелік талаптары жоқ. Аддон подтары әдепкі [лимит баптауларын](../settings#mk8s-settings-requests-and-limits) пайдаланады.

</tabpanel>
</tabs>













<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### GPU Operator {params[number=1.2.10;position=prefix;anchor=mk8s-addons-gpu-operator]}

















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


### HAMi {params[number=1.2.11;position=prefix;anchor=mk8s-addons-hami]}


















<!--HAMi -->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



[HAMi](https://project-hami.io/) (Heterogeneous AI Computing Virtualization Middleware) — Kubernetes үшін гетерогенді ЖИ-үдеткіштерін басқаруға арналған құралдар жинағы.

Managed Containers қызметіндегі HAMi аддоны GPU ресурстарын (жады, есептеу қуаты немесе виртуалды карталар) әртүрлі процестер арасында бөлуге мүмкіндік береді, мысалы, бар жабдықта көбірек ML-модельдерін іске қосу үшін. Осылайша, бір физикалық карта бірден бірнеше тапсырманы орындайды, әрі бұл үшін қолданбаларыңыздың кодына өзгеріс енгізу қажет емес.

HAMi аддонының артықшылықтары:

- GPU-ді подтар арасында тиімді бөледі, әрбір под үшін ресурстардың нақты бөлігін бөлу мүмкіндігімен.
- GPU жады мен есептеу ресурстарын жеке под деңгейінде оқшаулайды.
- GPU бар worker-түйіндердің утилизациясын арттырады және GPU инфрақұрылымын иеленудің жиынтық құнын төмендетеді.
- Инференс, RAG, кескінді өңдеу сияқты тапсырмалар үшін толық GPU картасы қажет емес машиналық оқыту және жасанды интеллект командалары үшін кіру шегін төмендетеді.

Аддон және оның архитектурасы туралы толығырақ [HAMi ресми құжаттамасында](https://project-hami.io/docs).

<warn>


HAMi аддоны тек [GPU бар worker-түйіндері](../../flavors#mk8s-flavors-gpu) бар кластерлерге жарайды. Аддонның жұмыс істеуі үшін Kubernetes [1.33 нұсқасы](../../versions/version-support#mk8s-version-support) немесе одан жоғары нұсқасы қажет.

</warn>

</tabpanel>
<tabpanel>



- **CPU**: 200m;
- **RAM**: 512Mi.

</tabpanel>
</tabs>











<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### Ingress Controller (NGINX) {params[number=1.2.12;position=prefix;anchor=mk8s-addons-ingress-controller-nginx]}



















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


### Istio {params[number=1.2.13;position=prefix;anchor=mk8s-addons-istio]}




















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


### Jaeger {params[number=1.2.14;position=prefix;anchor=mk8s-addons-jaeger]}





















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


### Kgateway {params[number=1.2.15;position=prefix;anchor=mk8s-addons-kgateway]}






















<!--Kgateway-->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



[Kgateway](https://kgateway.dev/) — [Gateway API](https://gateway-api.sigs.k8s.io/) пайдалану арқылы Kubernetes ішінде трафикті бағыттауға және басқаруға арналған құрал. Оның артықшылықтары:

- Kubernetes сервистерін жариялауды және сыртқы сервистерге сұрауларды проксилеуді қамтамасыз етеді.
- Жүктемеге қарай автоматты түрде масштабталады.
- Қолданбалар мен сервистерді іске қосу уақытын қысқартады.
- Кіру нүктелерін, TLS, маршруттарды және қол жеткізу саясаттарын орталықтандырылған түрде орнатуға мүмкіндік береді.

Аддонмен жұмыс істеу туралы толығырақ [Kgateway пайдалану](../../../how-to-guides/kgateway#mk8s-kgateway) бөлімінде.

</tabpanel>
<tabpanel>



- **CPU**: 5m — 50m;
- **RAM**: 40Mi — 512Mi.

Егер сыртқы трафикті қабылдайтын Gateway ресурсы да құрылса:

- **Стандартты жүктеме теңгергіші**: бір дана;
- **Floating IP мекенжайы**: бір дана.

</tabpanel>
</tabs>







<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


### Kube Prometheus Stack {params[number=1.2.16;position=prefix;anchor=mk8s-addons-kube-prometheus-stack]}
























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


### Velero {params[number=1.2.17;position=prefix;anchor=mk8s-addons-velero]}

























<!--Velero -->

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Жүйелік талаптар</tab>
</tablist>
<tabpanel>



[Velero](https://velero.io/docs/main/) — Kubernetes кластерлерін резервтік көшіру және апаттан қалпына келтіруге арналған ашық бастапқы кодты құрал.

Velero аддонының көмегімен жұмыс жүктемелерін, атаулар кеңістіктерін және Kubernetes ресурстарын резервтік көшіруді оңай баптауға және автоматтандыруға, кластерлерді көшіруге, сондай-ақ ақаулардан, баптау қателерінен, дұрыс емес релиздерден және деректер оқиғаларынан кейін қалпына келтіруге болады. Аддонмен жұмыс кезінде жасалатын резервтік көшірмелер [VK Object Storage](../../../../../storage/s3/concepts/about#s3-concepts-about) сервисіндегі `Hotbox` сақтау класы бар бакеттерде сақталады.

Velero аддоны [тұрақты томдарды](../../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs) (Persistent Volumes, PV) резервтік көшіруге қолдау көрсетпейді.

Аддонмен жұмыс туралы толығырақ [Қолмен резервтік көшіру](/kz/kubernetes/k8s/how-to-guides/velero/velero-backup#k8s-velero-backup) бөлімінде.

</tabpanel>
<tabpanel>



- **CPU**: 20m — 1000m;
- **RAM**: 64Mi — 512Mi.

</tabpanel>
</tabs>




<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

