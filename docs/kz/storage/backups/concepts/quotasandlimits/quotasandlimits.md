# Квота мен лимиттер {params[number=1;position=prefix;anchor=backup-concepts-quotasandlimits]}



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


Төменде Cloud Backup сервисінің квота мен лимиттерінің тізімі келтірілген.



<!-- Контейнеры Kubernetes -->


<!--Сети-->




<!--Cloud Backup-->


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2858%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> CLI-дегі квота</th>
<th class="tableblock halign-left valign-top"> Базалық деңгей</th>
<th class="tableblock halign-left valign-top"> Жоғарылатылған деңгей</th>
<th class="tableblock halign-left valign-top"> Шек</th>
<th class="tableblock halign-left valign-top"> Қатаң</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Резервтік көшірмелер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Снимоктар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Бір резервтік көшірменің өлшемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 320 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Образдардың жалпы көлемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Резервтік көшірме өлшемінің шегі (320 ТБ) резервтік көшірмелерді сақтау үшін пайдаланылатын VK Object Storage сервисіндегі файл өлшемінің шегімен байланысты. Бұл шекті менеджерге электрондық пошта арқылы [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru) хабарласып арттыруға болады.

<!--S3-->
