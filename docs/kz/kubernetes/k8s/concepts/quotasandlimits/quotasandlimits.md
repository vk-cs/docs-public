# Квоталар және лимиттер {params[number=1;position=prefix;anchor=k8s-concepts-quotasandlimits]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


Квоталар — жобаға қолданылатын шектеулер:

- платформаның виртуалды есептеу ресурстарын пайдалану бойынша;
- нақты сервистерде нысандар жасау бойынша.

Техникалық шектер — VK Cloud архитектурасының ерекшеліктеріне байланысты асуға болмайтын шектеулер.

Жобадағы квоталар мен шектердің не екені және оларды қалай арттыруға болатыны туралы толығырақ — жобаның [Квоталар және шектер](/kz/tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) бөлімінде.

<!-- Контейнеры Kubernetes -->


<!--Сети-->




<!--Cloud Backup-->


<!--S3-->


Төменде бір жоба үшін контейнерлер ресурстарының квоталары мен лимиттерінің тізімі келтірілген.



<!-- Контейнеры Kubernetes -->


## Бір жобаға арналған контейнер ресурстары {params[number=1.1;position=prefix;anchor=quotasandlimits-k8s-one-project]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 28.5714%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2858%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> ЖК-дағы квота</th>
<th class="tableblock halign-left valign-top"> Базалық деңгей</th>
<th class="tableblock halign-left valign-top"> Жоғарылатылған деңгей</th>
<th class="tableblock halign-left valign-top"> Шек</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Kubernetes кластерлерінің саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes кластерлері**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Түйіндердің](../../../../kubernetes/k8s/concepts/architecture#k8s-architecture-topology) саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes түйіндер**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Worker-түйіндер топтарының саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes түйін топтары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Барлық түйіндердің vCPU саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes vCPU**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 40 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Барлық түйіндердің жедел жадының жалпы көлемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes RAM**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Барлық түйіндердің дискілер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes дискілер**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Барлық түйіндердің дискілер көлемінің жалпы саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes дискілер өлшемі**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
</tr>
</tbody>
</table>

## Квотасыз шектер {params[number=1.2;position=prefix;anchor=include-quotasandlimits-k8s-no-quotas-limits]}

Жоғарыда көрсетілген квоталардан басқа, Managed Containers сервисін пайдалану белгілі бір техникалық шектермен де шектеледі.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 60%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Шек</th>
<th class="tableblock halign-left valign-top">Қатаң</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Kubernetes кластерінің және түйіндер тобының атау ұзындығы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24 таңба</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Топтағы түйіндер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластердегі master-түйіндер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1, 3 немесе 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бір [қолжетімділік аймағындағы](../../../../start/concepts/architecture#architecture-az) түйіндер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">200 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластердегі түйін топтарының саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластердегі [подтар](../../../../kubernetes/k8s/reference/pods#k8s-pods) саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50000 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Түйіндегі подтар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">110 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластердегі сервистер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластердегі аттар кеңістіктерінің саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластердегі нысандар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100000 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[etcd](https://etcd.io/) дерекқорының көлемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">6 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бір түрдегі ресурстардың көлемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">800 МБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Қатаң емес шектерден менеджермен келіспей-ақ асуға болады. Бұл және басқа параметрлер бойынша ұсынымдар [Kubernetes ресми құжаттамасында](https://kubernetes.io/docs/setup/best-practices/cluster-large/) келтірілген. Топтағы түйіндер санының шегі Kubernetes талаптарымен байланысты емес, бұл шектеуді VK Cloud деңгейінде енгізеді.

<!--Сети-->




<!--Cloud Backup-->


<!--S3-->
