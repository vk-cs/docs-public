# Кластердегі желі {params[number=1;position=prefix;anchor=mk8s-network]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Кластер ішіндегі DNS-сервер {params[number=1.1;position=prefix;anchor=mk8s-network-dns-server]}

Кластер ішіндегі [CoreDNS](https://coredns.io/) сервері `kube-dns` орнына пайдаланылады. Бұл сервер кластер ішінде [сервистерді анықтауды](https://coredns.io/plugins/kubernetes/) қамтамасыз етеді және оларға DNS атаулары арқылы жүгінуге мүмкіндік береді.

Сондай-ақ CoreDNS метрикаларды Prometheus жүйесіне [экспорттайды](https://coredns.io/plugins/metrics/), бұл кластерді мониторингтеу құралдары арқылы оның жұмысын бақылауға мүмкіндік береді.

<warn>


CoreDNS-те домендік аймақтарды баптау қолдау таппайды. Конфигурацияны өзгерту қажет болса, [техникалық қолдау](/kz/contacts) қызметіне хабарласыңыз.

</warn>

## Желілік ішкі жүйелермен жұмыс (CNI) {params[number=1.2;position=prefix;anchor=mk8s-network-cni]}

Managed Containers сервисінде кластер ішіндегі желіні ұйымдастыру үшін екі желілік ішкі жүйе (CNI, Container Network Interface) қолдау табады:

- [Calico](https://projectcalico.docs.tigera.io/about/about-calico) стандартты желілік хаттамалар мен iptables көмегімен L3 деңгейінде желілік маршруттауды жүзеге асырады. Calico жақсы масштабталады және орташа және ірі кластерлер үшін оңтайлы түрде қолайлы.
- [Cilium](https://docs.cilium.io/en/stable/index.html) желілік саясаттар мен маршруттауды iptables-ті айналып өтіп, тікелей ОЖ ядросында жүзеге асыру үшін eBPF (Linux eXpress Data Path) пайдаланады. Cilium L3, L4 және L7 деңгейлерінде (мысалы, HTTP-тақырыптары бойынша) трафикті сүзуді қолдайды, сондай-ақ кеңейтілген мониторинг мүмкіндіктерін ұсынады (мысалы, кірістірілген Hubble құралы арқылы). Cilium жоғары жүктемелі және микросервистік архитектуралары бар өте үлкен кластерлер үшін оңтайлы түрде қолайлы.

Екі CNI де VK Cloud платформасымен меншікті әзірленген [SDN Sprut](../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut) бағдарламалық-анықталатын желісі арқылы өзара әрекеттеседі. SDN Sprut желісін жобаңызға қосу үшін [техникалық қолдау қызметіне](/kz/contacts) хабарласыңыз.

## Жүктеме теңгергіштерімен интеграция {params[number=1.3;position=prefix;anchor=mk8s-network-loadbalancer-integration]}

Kubernetes кластері VK Cloud платформасының жүктеме теңгергіштерімен интеграцияланады. Бұл Kubernetes-тің кәдімгі жүктеме теңгергіштеріне (`LoadBalancer`) де, Ingress-контроллерлерге (`IngressController`) де қатысты: екеуіне де жасау кезінде бөлінген VK Cloud TCP-теңгергіші байланыстырылатын болады. Бұл соның ішінде [аддон](../addons-and-settings/addons#mk8s-addons) түрінде орнатылатын Ingress-контроллерге де қатысты.

Қажет болған жағдайда HTTP жүктеме теңгергішін пайдалануға болады. Бұл туралы толығырақ [Ingress-контроллерге арналған мысалда](../../how-to-guides/ingress/ingress-http#mk8s-ingress-http) айтылған.

VK Cloud платформасының жүктеме теңгергіші [OpenStack Octavia](https://docs.openstack.org/octavia/latest/) негізінде құрылған, оның негізінде [HAProxy](http://www.haproxy.org/) жатыр және ол мыналарды қолдайды:

- HTTP және TCP қосылымдарын проксилеу және теңгерімдеу (соңғылары — соның ішінде proxy-протоколын қолдаумен);
- HTTP/1.1-ге қосымша HTTP/2 қосылымдарын проксилеу және теңгерімдеу;
- теңгергіште SSL қосылымдарын терминирлеу.

Істен шығуға төзімділік үшін теңгергіштің екі данасы қолдау табады, олардың біреуі active режимінде, ал екіншісі standby режимінде болады. Осы теңгергіштер арасындағы күйлерді синхрондау және трафикті ауыстыру [VRRP](https://www.rfc-editor.org/rfc/rfc5798) хаттамасы көмегімен жүзеге асырылады. Кластер мұндай істен шығуға төзімді конфигурацияны бір теңгергіш ретінде қабылдайды.

### Аймақтық жүктеме теңгергіштері {params[number=1.3.1;position=prefix;anchor=mk8s-network-regional-loadbalancer]}

<warn>


Аймақтық жүктеме теңгергіштері тек [SDN Sprut-та](../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut) жұмыс істейді.

</warn>

Аймақтық жүктеме теңгергіштері `LoadBalancer` түріндегі сервиске бірнеше [қолжетімділік аймағында](../../../../start/concepts/architecture#architecture-az) бір мезгілде қызмет көрсетеді. Трафикті қабылдау үшін олар [Anycast IP мекенжайын](../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-anycast-ip) пайдаланады: осылайша бір IP мекенжайы таңдалған әрбір аймақта қолжетімді болады. Трафик [BGP](https://www.rfc-editor.org/rfc/rfc4271) метрикалары негізінде ең жақын немесе ең аз жүктелген аймаққа бағытталады. Аймақтардың бірі қолжетімсіз болса, трафик автоматты түрде басқа аймақтарға қайта бағытталады, сондықтан қолданба қолжетімді болып қала береді.

Аймақтық теңгергіштің ресурстарын тарификациялау және басқару келесідей жүзеге асырылады.

- Anycast IP мекенжайы тарификацияланбайды, бірақ теңгергіштің әрбір данасы тарификацияланады. Мысалы, 2 аймақ көрсетілсе, жасалатын 2 теңгергіш тарификацияланады. Сондай-ақ жобаның `floatingip` [квотасынан](../../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-nets-subnets-ips) бір [Floating IP мекенжайы](../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip) пайдаланылады, ал Anycast IP мекенжайы `anycastip` квотасында ескеріледі.
- Anycast IP мекенжайы кластермен бірге жойылмайды. Оны қолмен жою керек, әйтпесе ол `anycastip` квотасын алып тұра береді.
- Аннотацияны өзгерту жаңа теңгергіш жасайды, ал бұрын жасалған теңгергіш сол күйінде қалады. Аймақтық теңгергіштен аннотацияны алып тастағанда оның ресурстары жойылмайды.

Аймақтық жүктеме теңгергішімен жұмыс туралы толығырақ [Жүктеме теңгергіштерін пайдалану](../../how-to-guides/load-balancer#mk8s-load-balancer) бөлімінде.

## Ingress-контроллер және пайдаланушының нақты IP-мекенжайын анықтау {params[number=1.4;position=prefix;anchor=mk8s-network-ingress-real-ip]}

Кейде Ingress-контроллерді пайдаланған кезде кластердегі подқа теңгергішке бастапқы сұрауды жіберген пайдаланушының нақты IP-мекенжайын көру қажет болады, ал теңгергіштің өзінің IP-мекенжайын емес. Бұл желілік қолданбалардың кейбір түрлері үшін маңызды болуы мүмкін.

Ingress-контроллер арқылы жұмыс істейтін под пайдаланушының нақты IP-мекенжайын көре алуы үшін келесі нұсқалардың бірін пайдаланыңыз:

- [Proxy-протоколын қолдайтын Ingress-контроллер](../../how-to-guides/ingress/ingress-tcp#mk8s-ingress-tcp).

  Егер HTTPS-трафикпен жұмыс істеу жоспарланса, SSL қосылымдарын осы Ingress-контроллерде терминирлеуді баптаңыз, себебі контроллер үшін жасалатын TCP-теңгергіш SSL қосылымдарын өздігінен терминирлей алмайды.

- [Қосымша баптаулары бар бөлек HTTP(S)-теңгергіш](../../how-to-guides/ingress/ingress-http#mk8s-ingress-http):

  - Егер HTTPS-трафикпен жұмыс істеу жоспарланса, SSL қосылымдарын осы теңгергіште терминирлеуді баптаңыз.
  - Ingress-контроллерде `ExternalTrafficPolicy: Local` саясатын белсендіріңіз.

  Бұл жағдайда Ingress-контроллерге тек HTTP-трафик келіп түседі, онда барлық тақырыптар, соның ішінде жіберушінің IP-мекенжайы (егер бар болса) көрінетін болады.

## Әдепкі желілік объектілер {params[number=1.5;position=prefix;anchor=mk8s-network-default-objects]}

Kubernetes кластерін жасау кезінде ол үшін бірнеше желілік объектілер жасалады.

### Kubernetes API үшін жүктеме теңгергіші {params[number=1.5.1;position=prefix;anchor=mk8s-network-api-loadbalancer]}

Әрбір кластер үшін барлық master-түйіндерге арналған Kubernetes API-іне кіріс сұрауларын өңдейтін бөлінген TCP жүктеме теңгергіші жасалады. Кластерге қосылу және оны басқару осы теңгергіш арқылы жүзеге асырылады.

### Қауіпсіздік топтарының ережелері {params[number=1.5.2;position=prefix;anchor=mk8s-network-sg-rules]}

Әрбір кластер үшін ережелердің екі тобы жасалады:

- `<ИМЯ_КЛАСТЕРА>-master`: master-түйіндермен байланысты қамтамасыз етеді.
- `<ИМЯ_КЛАСТЕРА>-minion`: worker-түйіндер топтары арасындағы байланысты қамтамасыз етеді.

<warn>


`<ИМЯ_КЛАСТЕРА>-master` және `<ИМЯ_КЛАСТЕРА>-minion` ережелер топтарын өзгерту кластердің жұмысқа жарамсыз болуына әкелуі мүмкін.

</warn>

Виртуалды машиналарда орналастырылған worker-түйіндер топтарына [пайдаланушылық қауіпсіздік топтарын](#mk8s-network-sg-node-groups) тағайындауға болады.

### Worker-түйіндер топтары үшін қауіпсіздік топтары {params[number=1.5.3;position=prefix;anchor=mk8s-network-sg-node-groups]}

Виртуалды машиналарда орналастырылған worker-түйіндер топтарының желісіндегі желілік қолжетімділік ережелерін икемді басқару үшін жобаңыздағы пайдаланушылық [қауіпсіздік топтарын](../../../../networks/vnet/instructions/secgroups#vnet-secgroups) [тағайындауға](../../instructions/manage-node-group#mk8s-manage-node-group-security-groups-assign) болады. Осылайша әрбір түйіндер тобы үшін өз қолжетімділік ережелерін беруге болады.

Әдепкі бойынша кез келген worker-түйіндер тобында, жаңасында да, бұрын жасалғанында да, барлық трафикке рұқсат беретін `<ИМЯ_КЛАСТЕРА>-minion` тобы пайдаланылады. Пайдаланушылық қауіпсіздік тобын тағайындаған кезде Managed Containers сервисі оны автоматты түрде қызметтік қауіпсіздік тобына ауыстырады. Қызметтік топ [сервистік жобада](../cluster-generations#mk8s-cluster-generations-service-projects) орналасқан, сондықтан оны жобаңыздағы топтар тізімінен қарап шығуға немесе өңдеуге болмайды.

Қызметтік топ тек master-түйіндердің қауіпсіздік тобынан келетін 10250 портына TCP хаттамасы бойынша IPv4 түріндегі кіріс трафикке ғана рұқсат береді. Осының арқасында master-түйіндер worker-түйіндердегі kubelet-ке жүгіне алады. Қауіпсіздік топтары «рұқсат етілмегеннің бәріне тыйым салынады» [қағидаты](../../../../networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-secgroups) бойынша жұмыс істейді, сондықтан ауыстырудан кейін тек қызметтік немесе пайдаланушылық топтар ашқан трафикке ғана рұқсат етіледі. `<ИМЯ_КЛАСТЕРА>-minion` тобы бұрын, керісінше, барлық трафикке рұқсат беретін, сондықтан пайдаланушылық топты тағайындағаннан кейін қолданбаңыздың трафигі бұғатталуы мүмкін. Пайдаланушылық топты тағайындамас бұрын оған қолданбаларыңызға қажетті [ұсынылатын қолжетімділік ережелерін](#mk8s-network-sg-recommended-rules) [қосыңыз](../../../../networks/vnet/instructions/secgroups#vnet-secgroups-add-rule).

Егер түйіндер тобынан соңғы пайдаланушылық қауіпсіздік тобын [ажыратсаңыз](../../instructions/manage-node-group#mk8s-manage-node-group-security-groups-unassign), қызметтік топ автоматты түрде `<ИМЯ_КЛАСТЕРА>-minion` тобына ауыстырылады.

### Қауіпсіздік топтары үшін ұсынылатын қолжетімділік ережелері {params[number=1.5.4;position=prefix;anchor=mk8s-network-sg-recommended-rules]}

Қызметтік топқа ауыстырылғаннан кейін түйіндер жұмысқа жарамды күйде қалуы үшін пайдаланушылық қауіпсіздік тобына төмендегі кестедегі ережелерді қосыңыз. Ережелер жиынтығы өзгеруі мүмкін.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 28.5714%;">
<col style="width: 42.8572%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Бағыт</th>
<th class="tableblock halign-left valign-top"> Протокол және порттар</th>
<th class="tableblock halign-left valign-top"> Көз немесе алушы</th>
<th class="tableblock halign-left valign-top"> Мақсаты</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кіріс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кез келген, барлық порттар</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кластердің подтар желісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Подтардың бір-бірімен әрекеттесуі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кіріс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кез келген, барлық порттар</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Осы қауіпсіздік тобының өзі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Топ түйіндерінің бір-бірімен әрекеттесуі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кіріс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> TCP, барлық порттар</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жүйелік подтар желісі (`172.31.250.0/22`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> master-түйіндердің жүйелік подтарынан келетін кіріс TCP-трафик</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кіріс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ICMP</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жүйелік подтар желісі (`172.31.250.0/22`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кіріс қосылымдар үшін пакеттің ең үлкен өлшемін анықтау (PMTUD)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кіріс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ICMP</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кластердің ішкі желісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кіріс қосылымдар үшін пакеттің ең үлкен өлшемін анықтау (PMTUD)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Шығыс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кез келген, барлық порттар</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кластердің подтар желісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Подтардың бір-бірімен әрекеттесуі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Шығыс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кез келген, барлық порттар</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жүйелік подтар желісі (`172.31.250.0/22`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жүйелік подтармен әрекеттесу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Шығыс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кез келген, барлық порттар</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кластердің ішкі желісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кластер түйіндеріне қолжетімділік</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Шығыс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> TCP, 5010</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кез келген мекенжай (`0.0.0.0/0`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Образдардың ішкі реестріне қолжетімділік</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кіріс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> TCP, UDP, 30000–32767</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жүктеме теңгергішінің ішкі желісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> NodePort сервистерінің жұмысы және жүктеме теңгергіштерінің қолжетімділігін тексеру (health checks). Ережелер тек NodePort сервистерін пайдалансаңыз ғана қажет</p></td>
</tr>
</tbody>
</table>

## Сондай-ақ қараңыз {params[number=1.6;position=prefix;anchor=mk8s-network-see-also]}

- [Managed Containers сервисіне шолу](../about#mk8s-about).
- [Managed Containers сервисінің архитектурасы](../architecture#mk8s-architecture).
- [Кластердегі сақтау орны](../storage#mk8s-storage).
