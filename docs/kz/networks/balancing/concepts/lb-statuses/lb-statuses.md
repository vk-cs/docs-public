# Жүктеме теңгергіштерінің күйлері {params[number=1;position=prefix;anchor=balancing-lb-statuses]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Орналастыру күйлері {params[number=1.1;position=prefix;anchor=balancing-lb-statuses-provisioning]}

Орналастыру күйі (`provisioning_status`) — бұл теңгергіштің өмірлік циклінің қай кезеңінде тұрғанын көрсететін күй. Теңгергішті жасау, жаңарту немесе жоюдың күйін және сәттілігін көрсетеді.

Орналастырудың мүмкін күйлері:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Жеке кабинеттегі атауы</th>
<th class="tableblock halign-left valign-top">Техникалық атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Белсенді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTIVE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Теңгергіш сәтті жасалды және жұмысқа дайын, конфигурация қолданылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қате</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ERROR`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Теңгергішті жасау немесе оның баптауларын өзгерту кезінде қате орын алды. Оның нақты күйі белгісіз. [Техникалық қолдауға](/kz/contacts) жүгініңіз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жасалуда</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PENDING_CREATE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Теңгергіш жасалуда</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жаңарту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PENDING_UPDATE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Теңгергіш жаңартылуда</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жою</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PENDING_DELETE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Теңгергіш жойылуда</p></td>
</tr>
</tbody>
</table>

## Жұмыс күйінің статустары {params[number=1.2;position=prefix;anchor=balancing-lb-statuses-operating]}

Жұмыс күйінің статустары (`operating_status`) екі түрге бөлінеді:

- негізгі — жоғарғы деңгейде көрсетіледі, мысалы, жеке кабинетте;
- арнайы — тек пул және бэкендтер деңгейінде көрсетіледі, OpenStack CLI көмегімен көруге болады.

### Негізгі жұмыс күйі статустары {params[number=1.2.1;position=prefix;anchor=balancing-lb-statuses-operating-common]}

Теңгергіштің негізгі күйі жеке алынған бэкендке тән арнайы жұмыс күйі статустарының комбинациясына байланысты өзгеруі мүмкін. Бэкенд деп жүктеме теңгергішінің артында орналасқан, сұрауларды қабылдайтын бір немесе бірнеше сервер түсініледі.

Негізгі жұмыс күйінің мүмкін статустары:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ONLINE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Күй кемінде бір шарт орындалғанда беріледі:
- Теңгергіш қалыпты жұмыс істейді (теңгергіштің барлық жүйелік процестері дұрыс жұмыс істеп, қосылымдарды қабылдайды). Бұл шарт пулға бірде-бір бэкенд қосылмаған болса да тексеріледі.
- Пулдың барлық қатысушылары (бэкендтер, теңгерімдеу ережелері) жарамды күйде және қолжетімділік сынағына жауап береді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DEGRADED`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Күй кемінде бір шарт орындалғанда беріледі:
- Пулдың бір немесе бірнеше қатысушысы (бэкенд) `ERROR` күйінде (қолжетімділік сынағына жауап бермейді).
- Жоғары қолжетімділік `Active`-`Standby` кластері құрамындағы [Amphora](https://docs.openstack.org/octavia/latest/admin/amphora-image-build.html) кластерінің түйіндерінің бірі қолжетімділік сынағына жауап беруді тоқтатты, сервис `Active` режиміндегі түйінде сұрауларға қызмет көрсетуді жалғастырады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ERROR`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Күй кемінде бір шарт орындалғанда беріледі:
- Пулдың барлық қатысушылары (бэкендтер) қолжетімділік сынағына жауап бермейді.
- Пулдың барлық қатысушыларына салмақ коэффициенті 0 берілген (әкімші барлық бэкендтерде `DRAINING` белсендірді).
- Инфрақұрылымдық ақау орын алып, соның нәтижесінде Amphora кластерінің екі түйіні де қолжетімділік сынақтарына жауап бермейді.
- Пулдың барлық қатысушылары (бэкендтер) өшірілген (әкімші барлық бэкендтерді `OFFLINE` күйіне ауыстырды).
- HAProxy демоны конфигурацияны қолдана алмағандықтан инфрақұрылымдық ақау орын алды</p></td>
</tr>
</tbody>
</table>

### Арнайы жұмыс күйі статустары {params[number=1.2.2;position=prefix;anchor=balancing-lb-statuses-operating-special]}

Арнайы статустар теңгерімдеу пулының немесе оның қатысушыларының күйін көрсетеді. Пул немесе оның қатысушысы негізгі статустардың бірінің мәнін де қабылдай алады, бұл жағдайда мұндай статус жоғарғы деңгейде көрсетілетін негізгі статусты қалыптастыруға қатысады. Толығырақ — [статустар сәйкестік матрицасында](#balancing-lb-statuses-operating-matrix).

Арнайы жұмыс күйінің мүмкін статустары:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DRAINING`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әкімші пулдың бір немесе бірнеше қатысушысы жаңа қосылымдарды қабылдамайтынын анықтады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`OFFLINE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әкімші пулды немесе бэкендті белсенді емес күйге ауыстырды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NO_MONITOR`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пул үшін бэкендтердің күйін тексеру механизмі бапталмаған</p></td>
</tr>
</tbody>
</table>

### Жұмыс күйі статустарының сәйкестік матрицасы {params[number=1.2.3;position=prefix;anchor=balancing-lb-statuses-operating-matrix]}

Төменде екі бэкендтен тұратын теңгерімдеу пулы қатысушыларының жұмыс күйі статустарына байланысты теңгергіштің негізгі жұмыс күйі статустарының тәуелділігіне мысал келтірілген.

Бұл мысалда `ERROR` күйіндегі бэкенд HTTP-қолжетімділік сынағы қателікпен аяқталатын веб-қосымша деңгейіндегі істен шығуды көрсетеді. `ONLINE` күйіндегі бэкенд қолжетімділік сынағына жауап беретін, қалыпты жұмыс істейтін бэкендті білдіреді.

| Бэкенд-1 күйі        | Бэкенд-2 күйі        | Негізгі күй            |
| ------------------- | ------------------- | ---------------------- |
| `ONLINE`            | `ONLINE`            | `ONLINE`               |
| `ONLINE`            | `ERROR`             | `DEGRADED`             |
| `ERROR`             | `ERROR`             | `ERROR`                |
| `ONLINE`            | `DRAINING`          | `ONLINE`               |
| `DRAINING`          | `DRAINING`          | `ERROR`                |
| `ONLINE`            | `OFFLINE`           | `ONLINE`               |
| `OFFLINE`           | `OFFLINE`           | `ERROR`                |