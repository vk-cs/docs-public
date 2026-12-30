# Квоталар мен лимиттер {params[number=1;position=prefix;anchor=balancing-concepts-quotasandlimits]}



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


Төменде Load Balancing сервисіндегі балансировщиктерге арналған квоталар мен лимиттер келтірілген.



<!-- Контейнеры Kubernetes -->


<!--Сети-->



## Теңгергіштер {params[number=1.1;position=prefix;anchor=quotasandlimits-nets-balancers]}

<tabs>
<tablist>
<tab>Octavia</tab>
</tablist>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> ЖК-дағы квота</th>
<th class="tableblock halign-left valign-top"> CLI-дегі квота</th>
<th class="tableblock halign-left valign-top"> Базалық деңгей</th>
<th class="tableblock halign-left valign-top"> Жоғарылатылған деңгей</th>
<th class="tableblock halign-left valign-top"> Шек</th>
<th class="tableblock halign-left valign-top"> Қатаң</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жүктеме теңгергіштерінің саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Octavia теңгергіштері**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `load_balancers`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Бір теңгергішке арналған теңгерімдеу ережелерінің саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ЖК арқылы — 10 дана, CLI арқылы — 30 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>

Бір теңгергішке арналған теңгерімдеу ережелерінің санының шегінен (10 дана) менеджермен келіспей-ақ асуға болады. Ол үшін ережелерді OpenStack CLI көмегімен жасаңыз. Тұрақты жұмыс үшін бір теңгергішке 30-дан астам ереже пайдалану ұсынылмайды.

Жеке кабинетте көрсетілетін **Neutron теңгергіштері** квотасы пайдаланылмайды.


<!--Cloud Backup-->


<!--S3-->
