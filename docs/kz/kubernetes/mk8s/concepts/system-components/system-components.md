# Кластерлердің жүйелік компоненттері {params[number=1;position=prefix;anchor=mk8s-system-components]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Жүйелік компоненттер — Kubernetes кластерінің жұмысын қамтамасыз ететін қызметтік қолданбалары. Олар Managed Containers сервисі басқаратын [кластердің оқшауланған бөлігінде](../cluster-generations#mk8s-cluster-generations) орналасқан. Сізде жүйелік компоненттердің параметрлерінің бір бөлігіне қолжетімділік бар және оларды жеке кабинетте өз бетінше [басқара](../../instructions/manage-system-components#mk8s-manage-system-components) аласыз. Баптауға болатын компоненттер мен параметрлердің тізімі кеңейтіледі.

Жүйелік компоненттер кластердің басқарылатын бөлігінде орналасқандықтан, олардың конфигурациясын тікелей `kubectl` арқылы өзгерту мүмкін емес. Параметрлердің бір бөлігін жеке кабинет арқылы өзгертуге болады. Әр жүйелік компонент үшін қандай параметрлерді қауіпсіз өзгертуге болатыны алдын ала анықталған. Қалған баптауларды өзгерту мүмкін емес. Бұл ретте кластер басқарылатын режимнен шықпайды, ал control plane VK Cloud басқаруында қалады.

Пайдаланушылық баптауларды қолданар алдында VK Cloud жаңа конфигурацияны тексереді. Егер баптауларды қолдану мүмкін болмаса немесе қолданғаннан кейін компонент жұмысын тоқтатса, соңғы жұмыс конфигурациясы автоматты түрде қалпына келтіріледі.

Баптаулар қолданылғаннан кейін жүйелік компонент келесі күйлердің біріне өтеді, оларды жеке кабинетте [қарауға](../../instructions/manage-system-components#mk8s-manage-system-components-view) болады:


- `Ожидает` — баптаулар қабылданды. Сәтті қолданылғаннан кейін компонент `Работает` күйіне өтеді.
- `Работает` — жүйелік компонент дұрыс бапталған және кластерде жұмыс істеп тұр.
- `Ошибка` — баптауларды қолдану мүмкін болмады немесе қолданылған баптаулар компоненттің жұмысқа қабілетсіздігіне әкелді. Сіз себебі көрсетілген қате туралы хабарлама аласыз. Managed Containers жүйелік компоненттің соңғы жұмыс конфигурациясын бірнеше минут ішінде автоматты түрде қайтарады.

<warn>


Жүйелік компоненттерді басқару [1.33 нұсқасындағы](../versions/version-support#mk8s-version-support) және одан жоғары кластерлер үшін қолжетімді. Қолданыстағы кластерлер үшін бұл функционалдылық кластер нұсқасын [жаңартқаннан](../../instructions/update#mk8s-update) кейін ғана пайда болады.

</warn>

## Қолжетімді жүйелік компоненттер {params[number=1.1;position=prefix;anchor=mk8s-system-components-available]}

### Cluster Autoscaler {params[number=1.1.1;position=prefix;anchor=mk8s-system-components-cluster-autoscaler]}

<tabs>
<tablist>
<tab>Сипаттама</tab>
<tab>Параметрлер</tab>
</tablist>
<tabpanel>



[Cluster Autoscaler](../cluster-autoscaler#mk8s-cluster-autoscaler) кластер түйіндеріне түсетін жүктемені қадағалайды және подтарға ресурс жетіспегенде топтарға түйіндерді автоматты түрде қосады, ал керісінше, енді қажет емес түйіндерді жояды.

Cluster Autoscaler Managed Containers сервисінде жасайтын барлық Kubernetes кластерлерінде алдын ала орнатылған, бірақ әдепкі бойынша қосылмаған. Worker-түйіндерін автоматты масштабтауды әр worker-түйіндері тобы үшін [оның баптауларын анықтау](../../instructions/manage-node-group#mk8s-manage-node-group) кезінде қолмен қосу керек.

Cluster Autoscaler-дің әр параметрінің мәнін өз жұмыс жүктемелеріңіздің ерекшелігіне қарай таңдаңыз. Әдепкі параметр мәндері кластердің әртүрлі нұсқалары үшін әр түрлі болуы мүмкін. Кластеріңіз үшін әдепкі бойынша қолданылатын ағымдағы мәндер жеке кабинетте параметр жолында көрсетіледі.

</tabpanel>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 18.1818%;">
<col style="width: 27.2727%;">
<col style="width: 54.5455%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">UI-дағы топ</th>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Нені анықтайды</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><div class="content"><div class="paragraph">
<p>**Сканирование и создание нод**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scan-interval`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Cluster Autoscaler кластердің күйін қаншалықты жиі тексереді</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--max-node-provision-time`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Cluster Autoscaler кластерде жаңа түйіннің пайда болуы мен тіркелуін күтетін ең ұзақ уақыт</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><div class="content"><div class="paragraph">
<p>**Когда удалять ноды**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-utilization-threshold`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Түйінді жоюға болатын жүктеме шегі. Осы шектен төмен жүктелген түйінді жоюға болады. Жүктеме подтардың сұраулары (`requests`) бойынша есептеледі: CPU мен жад мәндерінің үлкені алынады. Шек неғұрлым жоғары болса, жою соғұрлым агрессивті болады</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-unneeded-time`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Түйін жойылғанға дейін қанша уақыт бос тұруы керек</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="3"><div class="content"><div class="paragraph">
<p>**Задержки перед удалением**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-delay-after-add`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Жаңа түйін қосылғаннан кейін бұрынғы түйіндерді жоюды бастамас бұрын қанша күту керек</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-delay-after-delete`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Бір түйін жойылғаннан кейін келесісін жоюды бастамас бұрын қанша күту керек</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-delay-after-failure`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Түйінді жоюға жасалған сәтсіз әрекеттен кейін әрекетті қайталамас бұрын немесе басқа түйінді жоюға тырыспас бұрын қанша күту керек</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><div class="content"><div class="paragraph">
<p>**Как удалять ноды**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--max-scale-down-parallelism`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Бір мезгілде қанша түйінді жоюға болады, бос түйіндерді және подтардан босатуды қажет ететін түйіндерді қоса алғанда</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--max-graceful-termination-sec`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Түйінді босату кезінде подтардың дұрыс аяқталуын қанша секунд күту керек</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="4"><div class="content"><div class="paragraph">
<p>**Недоступные ноды**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-unready-enabled`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`NotReady` күйіндегі түйіндерді жоюға рұқсат етілген бе</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-unready-time`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`NotReady` күйіндегі түйін жойылғанға дейін қанша уақыт қажетсіз болып қалуы керек. Подтарын шығынсыз және шектеулерді бұзбай кластердің басқа түйіндеріне көшіруге болатын түйін қажетсіз болып саналады</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--max-total-unready-percentage`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`NotReady` күйіндегі түйіндердің ең жоғары пайызы, одан асқан кезде Cluster Autoscaler өз жұмысын тоқтатады</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--ok-total-unready-count`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Пайызға қарамастан `NotReady` күйіндегі түйіндердің рұқсат етілген саны</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="4"><div class="content"><div class="paragraph">
<p>**Стратегия и балансировка**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--expander`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Жоғары масштабтау үшін қандай түйіндер тобы таңдалады:

- `least-waste` — масштабтаудан кейін ең аз пайдаланылмайтын ресурс қалатын түйіндер тобы. Кластерде әртүрлі класты түйіндер болса, мысалы, CPU немесе жады көлемі үлкен түйіндер, және оларды белгілі бір ресурстардың көп мөлшері қажет подтар болған кезде ғана қосу керек болса, жарамды.
- `most-pods` — масштабтау кезінде ең көп подты орналастыруға болатын түйіндер тобы.
- `random` — кездейсоқ түйіндер тобы</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--balance-similar-node-groups`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Ұқсас түйіндер топтарын өзара теңестіру керек пе. Түйіндер топтары бірнеше қолжетімділік аймағында орналасқанда өзекті</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--skip-nodes-with-local-storage`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Жою кезінде жергілікті қойманы пайдаланатын подтары бар түйіндерді өткізіп жіберу керек пе. Параметр қосулы болса, мұндай түйіндер жойылмайды</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--skip-nodes-with-system-pods`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Жою кезінде `kube-system` аттар кеңістігінің жүйелік подтары бар түйіндерді өткізіп жіберу керек пе. Параметр қосулы болса, мұндай түйіндер жойылмайды</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="5"><div class="content"><div class="paragraph">
<p>**Прочее**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--max-drain-parallelism`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Подтары бар қанша түйінді бір мезгілде босатуға болады</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--new-pod-scale-up-delay`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Под пайда болғаннан кейін қанша уақыттан соң оны жоғары масштабтау кезінде ескеру керек</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-up-from-zero`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Түйіндер тобын нөл түйіннен масштабтауға бола ма. Мамандандырылған түйіндер топтары үшін, мысалы, GPU бар топтар үшін және ресурстарды үнемдеу үшін пайдалы. Ол үшін түйіндер тобында дұрыс белгілер (labels), шектеулер (taints) және шаблондар (templates) болуы керек</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--daemonset-eviction-for-empty-nodes`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Бос түйіндерді жоюдан бұрын `DaemonSet` подтары олардан дұрыс ығыстырылады ма</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--daemonset-eviction-for-occupied-nodes`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`DaemonSet` подтарын бос емес түйіндерден ығыстыруға бола ма</p>
</div></div></td>
</tr>
</tbody>
</table>

Cluster Autoscaler параметрлері туралы толығырақ [ресми құжаттамада](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/FAQ.md#what-are-the-parameters-to-ca).

</tabpanel>
</tabs>
