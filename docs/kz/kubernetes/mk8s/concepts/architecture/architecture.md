# Қызмет архитектурасы {params[number=1;position=prefix;anchor=mk8s-architecture]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Managed Containers сервисі VK Cloud платформасында Kubernetes кластерлерімен жұмыс істеу ортасын қамтамасыз етеді. [OpenStack](https://www.openstack.org/) негізіндегі сервис архитектурасы пайдаланушыларға жұмыс істеу үшін кең мүмкіндіктер береді, істен шығуға төзімділікті, масштабталуды және платформаның басқа сервистерімен интеграцияны қамтамасыз етеді.

<details>
<summary>Managed Containers сервисінің VK Cloud басқа компоненттерімен өзара әрекеттесу сызбасы</summary>


Managed Containers кластерлердің дұрыс жұмысын бақылайды, ал:

- [Cloud Servers](../../../../computing/iaas#iaas) кластер түйіндеріндегі ВМ-дерді басқарады.
- [Cloud Networks](../../../../networks/vnet#vnet) кластер желілерін басқарады.

<img src="../../assets/k8s_arch.png" alt="Қызмет архитектурасы" class="pp-img--align-left pp-img-noBorder" width="50%" />
</details>

## Кластер топологиялары {params[number=1.1;position=prefix;anchor=mk8s-architecture-topology]}

Managed Containers сервисіндегі Kubernetes кластеры екі түрлі түйіндерден (nodes) тұрады — master-түйіндер және worker-түйіндер:

- _Master-түйіндер_ бүкіл кластердің күйі туралы ақпаратты сақтайды және жұмыс жүктемесін worker-түйіндер арасында бөлуді басқарады. Пайдаланушыларға master-түйіндерді басқару қолжетімді емес, ол VK Cloud платформасы жағында жүзеге асырылады.

  Kubernetes кластерін [құрған кезде](../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2), Managed Containers оның master-түйіндері үшін ең аз сәйкес келетін [конфигурация үлгісін](../../../../computing/iaas/concepts/vm/flavor#iaas-concepts-vm-flavor) таңдайды. Әдепкі бойынша бұл Intel Cascade Lake процессоры, 2 CPU және 6 ГБ жедел жады бар ВМ. Master-түйіндердің [диск түрі](../storage#mk8s-storage-supported-storage-types) — 20 ГБ көлеміндегі High-IOPS SSD.

  Master-түйіндерде [автоматты масштабтау](../scale#mk8s-scale-types) әдепкі бойынша қосылған, сондықтан кластерге түсетін жүктеме өзгерген кезде оның есептеу ресурстарының саны автоматты түрде өзгертіледі.

- _Worker-түйіндер_ жұмыс жүктемесін ([workload](https://kubernetes.io/docs/concepts/workloads/)) орындайды. Олар worker-түйіндер топтарына ұйымдастырылуы мүмкін. Істен шығуға төзімділікті арттыру үшін топтарды әртүрлі [қолжетімділік аймақтарында](../../../../start/concepts/architecture#architecture-az) орналастырыңыз. Worker-түйіндерді басқару да VK Cloud платформасы жағында жүзеге асырылады, бірақ олар пайдаланушылар жобаларымен желілік байланысқа ие.

Кластердің істен шығуға төзімділігі master-түйіндердің санына және олардың қолжетімділік аймақтары бойынша бөлінуіне байланысты. Мүмкін конфигурациялар:

- Бір master-түйіні бар Kubernetes кластеры.

  Мұндай кластер істен шығуға төзімді емес: worker-түйіндер бірнешеу болса және олар топтарға ұйымдастырылса да, жалғыз master-түйін жоғалған жағдайда кластер жұмысқа жарамсыз болады.

  <details>
  <summary>Бір master-түйіні бар кластер үшін түйіндердің өзара әрекеттесу сызбасы</summary>

  <img src="../../assets/cluster_types_1.png" alt="Бір master-түйіні бар кластер" class="pp-img--align-left pp-img-noBorder" width="80%" />
  
  </details>

- 3 немесе 5 master-түйіннен тұратын стандартты Kubernetes кластеры.

  Мұндай кластер қолжетімділік аймағы деңгейінде істен шығуға төзімді: қолжетімділік аймағы тұрақты жұмыс істеген және бірнеше master-түйін жоғалған жағдайда, master-түйіндердің жартысынан көбі жұмыс істеп тұрғанша кластер жұмысын сақтайды. Бір master-түйін қалған кезде кластер жұмысын тоқтатады.

  <details>
  <summary>Стандартты кластер үшін түйіндердің өзара әрекеттесу сызбасы</summary>
  
  <img src="../../assets/cluster_types_2.png" alt="Стандартты кластер" class="pp-img--align-left pp-img-noBorder" width="80%" />
  
  </details>

- 3 немесе 5 master-түйіннен тұратын істен шығуға төзімді Kubernetes кластеры.

  Істен шығуға төзімді кластерлердің master-түйіндері аймақтың барлық қолжетімділік аймақтары бойынша бөлінеді. Мұндай кластер барынша істен шығуға төзімді: бір қолжетімділік аймағы істен шыққан кезде жүктеме басқа қолжетімділік аймақтарында орналасқан master-түйіндер арасында бөлінеді. Алайда, стандартты кластерлердегідей, істен шығуға төзімді кластер master-түйіндердің жартысынан көбі жұмыс істеп тұрғанша жұмысқа қабілеттілігін сақтайды және бір master-түйін қалған кезде жұмысын тоқтатады.

  <details>
  <summary>Істен шығуға төзімді кластер үшін түйіндердің өзара әрекеттесу сызбасы</summary>

  <img src="../../assets/cluster_types_3.png" alt="Істен шығуға төзімді кластер" class="pp-img--align-left pp-img-noBorder" width="80%" />
  
  </details>

Таңдалған кластер топологиясына қарамастан, master-түйіндер кластер күйі туралы ақпаратты сақтау үшін [etcd](https://etcd.io/) таратылған «кілт-мән» сақтау қоймасын пайдаланады:

- Бір master-түйіні бар кластерде бір `etcd` данасы болады.
- Бірнеше master-түйіні бар кластерлерде істен шығуға төзімділік үшін кластерлік режимде жұмыс істейтін бірнеше `etcd` данасы бар.
- Әрбір `etcd` данасына бөлек жоғары өнімді SSD-диск (High-IOPS) бөлінген. Бұл минималды кідірістер кезінде кластердің API-эндпоинтімен барынша жылдам өзара әрекеттесуді ұйымдастыруға мүмкіндік береді.

Kubernetes кластері үшін виртуалды машиналарды құру кезінде Managed Containers сервисі `soft-anti-affinity` саясатын қолданады: платформа мүмкіндігінше бір кластердің ВМ-дерін әртүрлі физикалық серверлерде орналастырады. Саясат master- және worker-түйіндер үшін, соның ішінде бір топтағы worker-түйіндер үшін де әрекет етеді.

Саясат мұндай орналастыруға кепілдік бермейді: бос ресурстар жеткіліксіз болса, кластердің бірнеше ВМ-і бір физикалық серверде болуы мүмкін.

Worker-түйіндер деңгейіндегі істен шығуға төзімділік үшін әртүрлі қолжетімділік аймақтарында бірнеше worker-түйіндер топтарын құру және қосымша репликаларын осы түйіндерде репликалар да әртүрлі қолжетімділік аймақтарында болатындай орналастыру ұсынылады.

## Кластер ортасы {params[number=1.2;position=prefix;anchor=mk8s-architecture-cluster-environment]}

Master- және worker-түйіндерде AlmaLinux операциялық жүйесі пайдаланылады (Kubernetes 1.31 нұсқасынан бастап).

Кластер контейнерлерді Kubernetes [Container Runtime Interface](https://kubernetes.io/docs/concepts/architecture/cri/) (CRI) арқылы CRI-O көмегімен іске қосады.

Толығырақ [Kubernetes қолжетімді нұсқалары және нұсқаларды қолдау саясаты](../versions#mk8s-versions) бөлімінде.

## Kubernetes API-мен интеграция {params[number=1.3;position=prefix;anchor=mk8s-architecture-kubernetes-api-integration]}

Кластермен барлық өзара әрекеттесу [Kubernetes API](https://kubernetes.io/docs/concepts/overview/kubernetes-api/) арқылы жүзеге асырылады.

Managed Containers кластерлерінің API-эндпоинті [жеке жүктеме теңгергішінің](../network#mk8s-network) артында орналасқан, сондықтан кластер API-іне қолжетімділікті master-түйіндер санына қарамастан бір IP-мекенжай арқылы алуға болады.

## VK Cloud платформасымен интеграция {params[number=1.4;position=prefix;anchor=mk8s-architecture-platform-integration]}

VK Cloud платформасымен интеграция стандартты Kubernetes интерфейстері арқылы жүзеге асырылады:

- [Container Storage Interface](https://kubernetes-csi.github.io/docs/) (CSI) — деректерді сақтау сервистерімен интеграция.

  Кластерлерде VK Cloud сақтау қоймасын тұрақты томдар ([persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)) түрінде пайдалануға мүмкіндік береді.
  Persistent Volume Claim (PVC) пайдалану қолжетімді.

  Интеграция OpenStack Cinder API көмегімен жүзеге асырылады. Толығырақ [Кластердегі сақтау қоймасы](../storage#mk8s-storage) бөлімінде.

- [Container Network Interface](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/) (CNI) — желілік ішкі жүйелермен интеграция.

  Managed Containers сервисінде жасайтын Kubernetes кластерлерінде CNI қолдайтын плагиндер іске асырылған: [Calico](https://projectcalico.docs.tigera.io/about/about-calico) және [Cilium](https://docs.cilium.io/en/stable/index.html). Олар мыналарды қамтамасыз етеді:

  - контейнерлер, [подтар](../../reference/pods#mk8s-pods) және кластер түйіндері арасындағы желілік байланысты;
  - Kubernetes [желілік саясаттарын](https://kubernetes.io/docs/concepts/services-networking/network-policies/) (Network Policies) қолдану және сақтау.

  Calico және Cilium SDN Sprut көмегімен VK Cloud платформасымен интеграцияланады. Толығырақ [Кластердегі желі](../network#mk8s-network) бөлімінде.

## Open Policy Agent кірістірілген қолдауы {params[number=1.5;position=prefix;anchor=mk8s-architecture-opa-gatekeeper]}

Managed Containers кластерлеріне [Open Policy Agent Gatekeeper](../../reference/gatekeeper#mk8s-gatekeeper) кірістірілген. Ол Kubernetes ресурстары үшін [қауіпсіздік саясаттарын](../security-policies#mk8s-security-policies) қолдануға мүмкіндік береді. Сондай-ақ мұндай кластерлерде [әдепкі қауіпсіздік саясаттары](../security-policies#mk8s-security-policies-default) қолданылады.

## Кластерді масштабтау мүмкіндіктері {params[number=1.6;position=prefix;anchor=mk8s-architecture-scaling-features]}

Managed Containers кластеры [master-түйіндер мен worker-түйіндерді масштабтаудың кірістірілген мүмкіндіктеріне](../scale#mk8s-scale) ие.

Соның ішінде, жұмыс жүктемесінің қажеттіліктеріне байланысты түйіндер саны автоматты түрде реттелетін кластер түйіндерін автоматты масштабтау қолдау табады:

- Master-түйіндер үшін ол әдепкі бойынша қосылған және оны өшіру мүмкін емес.
- Worker-түйіндер үшін ол [Cluster Autoscaler](../cluster-autoscaler#mk8s-cluster-autoscaler) көмегімен жүзеге асырылады және [әрбір түйін тобы үшін параметрлерді](/kz/kubernetes/k8s/instructions/helpers/node-group-settings#mk8s-node-group-settings) анықтау кезінде қолмен қосылады.
