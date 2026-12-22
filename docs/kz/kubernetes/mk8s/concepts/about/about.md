# Сервис туралы {params[number=1;position=prefix;anchor=mk8s-about]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Сервис қандай міндеттерге жарамды {params[number=1.1;position=prefix;anchor=mk8s-about-purpose]}

Managed Containers сервисі Kubernetes кластерлерін құруға және олардың ішінде әртүрлі сервистер мен қолданбаларды іске қосуға мүмкіндік береді. Kubernetes үшін барлық үйреншікті құралдар қолжетімді, мысалы:

- Контейнерлерде serverless-функцияларды сақтау және өңдеу: OpenFaaS, OpenWhisk, Kubeless.
- Service Mesh: Istio, Consul, Linkerd.
- Мониторинг, аналитика, логтау: Prometheus, Fluentd, Jaeger, OpenTracing.
- CI/CD: GitLab, CircleCI, Travis CI.
- IaC (инфрақұрылым код ретінде): Terraform, Helm.
- Үлкен деректер және Data Science: Spark.

  Үлкен деректер аналитиктері үшін келесі мүмкіндіктер пайдалы болуы мүмкін:

  - Үлкен есептеу жүктемелеріне төтеп беруге мүмкіндік беретін кластерлерді автоматты масштабтау.
  - Оқиғалық (event-triggered) деректер өңдегіштерін құру.
  - Kubernetes кластерлері мен деректерді [машиналық оқытуға арналған VK Cloud платформасының сервистерімен](../../../../ml) интеграциялау.

<info>


VK Cloud ұсынған Kubernetes дистрибутиві CNCF ([Cloud Native Computing Foundation](https://www.cncf.io/)) ұйымынан [Certified Kubernetes — Hosted](https://www.cncf.io/certification/software-conformance/#logos) сертификатын алды. Бұл дистрибутивтің сенімділігі мен стандарттарға сәйкестігі тексерілгенін, оның қауымдастықтың барлық функционалдық талаптарына жауап беретінін және стандартты [Kubernetes API](https://kubernetes.io/docs/concepts/overview/kubernetes-api/) жүйесімен үйлесімді екенін білдіреді. VK Cloud — Ресейдегі осындай сертификаттаудан өткен жалғыз бұлттық провайдер.

</info>

## Сервис мүмкіндіктері {params[number=1.2;position=prefix;anchor=mk8s-about-features]}

- [кластерді](../../instructions/manage-cluster#mk8s-manage-cluster) және [түйіндер топтарын](../../instructions/manage-node-group#mk8s-manage-node-group) VK Cloud жеке кабинеті мен VK Cloud жеке Terraform-провайдері көмегімен басқару.

- [кластерге қосылғаннан](../../connect#mk8s-connect) кейін `kubectl` немесе Headlamp көмегімен Kubernetes объектілері мен ресурстарын басқару.

- Кластерді автоматты және қолмен [масштабтау](../../instructions/scale#mk8s-instructions-scale) (cluster autoscaling).

  Автоматты масштабтау қосылған кезде қолданбалар ең жоғары жүктеме сәтінде қосымша есептеу қуатын бірден алады. Жүктеме төмендеген кезде қолданбаға қолжетімді ресурстар саны азаяды.

  Мұндай тәсіл есептеу ресурстарының 60%-на дейін үнемдеуге мүмкіндік береді.

- Бір VK Cloud [аймағы](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) шегінде [аймақтық кластерді](../architecture#mk8s-architecture-topology) құру арқылы үлестірілген инсталляцияларды жасау: істен шығуға төзімділікті қамтамасыз ету үшін бір кластердің әртүрлі түйіндері әртүрлі қолжетімділік аймақтарында (әртүрлі деректерді өңдеу орталықтарында) орналасуы мүмкін. Сондай-ақ қолданба репликаларын осы түйіндерде репликалар да әртүрлі қолжетімділік аймақтарында болатындай етіп орналастыру ұсынылады.

- VK Cloud платформасының [деректерді сақтау жүйесімен](../storage#mk8s-storage) және [желілік ішкі жүйесімен](../network#mk8s-network) интеграция.

- Кластерлерді тоқтаусыз бір рет басу арқылы бірқалыпты жаңарту (rolling update). Бұл Kubernetes-тің минорлық және мажорлық нұсқалары үшін де қолданылады.

- Кластермен жұмыс істеудің барлық кезеңдерінде қауіпсіздікті қамтамасыз ету:

  - Кластердегі желілік өзара әрекеттесу кезінде барлық қосылымдар шифрланады, сертификаттар пайдаланылады.
  - Calico және Cilium [желілік саясаттарын](../network#mk8s-network-cni) қолдануға болады. Желілік саясаттар туралы толығырақ [Kubernetes ресми құжаттамасында](https://kubernetes.io/docs/concepts/services-networking/network-policies/).
  - Gatekeeper [шектеу саясаттарын](../architecture#mk8s-architecture-opa-gatekeeper) қолдануға болады.
  - Толығырақ [Gatekeeper ресми құжаттамасында](https://open-policy-agent.github.io/gatekeeper/website/docs/howto) берілген Gatekeeper [шектеу саясаттарын](../architecture#mk8s-architecture-opa-gatekeeper) қолдануға болады.
  - Kubernetes [қауіпсіздіктің рөлдік моделін](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) VK Cloud платформасының рөлдерімен интеграциялау қолжетімді. Толығырақ [Қолжетімділікті басқару](../access-management#mk8s-access-management) бөлімінде оқыңыз.

- Velero көмегімен Managed Containers кластерлерін [резервтік көшіру](/kz/kubernetes/k8s/how-to-guides/velero/velero-backup#k8s-velero-backup).

- Velero көмегімен басқа Kubernetes кластерлерін Managed Containers ортасына көшіру.

- [Дайындалған аддондар жиынтығы](../addons-and-settings/addons#mk8s-addons), оларды [Terraform көмегімен кластер құру кезінде](../../instructions/create-cluster/create-terraform#mk8s-create-terraform) таңдауға немесе қолданыстағы кластерге [орнатуға](../../instructions/addons/manage-addons#mk8s-manage-addons) болады, бұл оларды қолмен орналастыру уақытын үнемдейді.
- Кластер жұмысының тұрақтылығы мен қауіпсіздігін арттыруға көмектесетін [дайындалған баптаулар жиынтығы](../addons-and-settings/settings#mk8s-settings).

- Prometheus көмегімен кластер күйін мониторингтеу. Мониторинг деректерін [бірнеше тәсілмен](../../monitoring#mk8s-monitoring) көруге болады.

- Мониторинг деректері негізінде кластер ресурстарын [тұтынуды болжау](../../monitoring#mk8s-monitoring-forecast-consumption). `kube-prometheus-stack` мониторинг аддонының `68.3.3` нұсқасы [Grafana](../../monitoring#mk8s-monitoring-connect-grafana) ішінде алдын ала бапталған қосымша мүмкіндіктерді ұсынады:

  - кластер түйіндеріндегі ресурстарды тұтынудың ағымдағы болжамдарын көрсететін дашбордтар;
  - белгілі бір уақыттан кейін нақты ресурстардың таусылуы болжанса, хабарламалар жіберуге арналған алерттер.

## Әрі қарай не істеу керек {params[number=1.3;position=prefix;anchor=mk8s-about-next-steps]}

- [Сервис архитектурасымен танысыңыз](../architecture#mk8s-architecture).
- [Кластердегі желі құрылғысымен танысыңыз](../network#mk8s-network).
- [Кластердегі сақтау орны құрылғысымен танысыңыз](../storage#mk8s-storage).
