# Квоталар және шектер {params[number=1;position=prefix;anchor=vnet-concepts-quotasandlimits]}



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




<!-- Контейнеры Kubernetes -->


<!--Сети-->


Осы бөлімдегі шектер пайдалану талаптарына байланысты, олар желілердің тұрақты жұмысын қамтамасыз ету үшін қолданылады. Сәйкес шектерден асатын квоталарды менеджер арқылы сұрау ұсынылмайды.

## Желілер, қосалқы желілер және IP-мекенжайлар {params[number=1.1;position=prefix;anchor=quotasandlimits-nets-subnets-ips]}

<tabs>
<tablist>
<tab>Sprut</tab>
<tab>Neutron</tab>
</tablist>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 18.1818%;">
<col style="width: 18.1818%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.091%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы желілер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut желілері**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `network`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы қосалқы желілер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut қосалқы желілері**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `subnet`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Floating IP-мекенжайлар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut IP-мекенжайлары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `floatingip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Anycast IP-мекенжайлар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `anycastip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 18.1818%;">
<col style="width: 18.1818%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.091%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы желілер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron желілері**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `network`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы қосалқы желілер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron қосалқы желілері**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `subnet`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Floating IP-мекенжайлар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron IP-мекенжайлары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `floatingip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>

Жобадағы қосалқы желілердің жалпы саны бойынша квота арттырылған болса да, бір желіде 20-дан астам қосалқы желі жасау ұсынылмайды.



<!--Cloud Backup-->


<!--S3-->




<!-- Контейнеры Kubernetes -->


<!--Сети-->




## Басқа параметрлер {params[number=1.2;position=prefix;anchor=quotasandlimits-nets-other]}

<tabs>
<tablist>
<tab>Sprut</tab>
<tab>Neutron</tab>
</tablist>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 18.1818%;">
<col style="width: 18.1818%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.091%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock"> Маршрутизаторлар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut маршрутизаторлары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жетілдірілген маршрутизаторлар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut маршрутизаторлары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `dc_router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 3 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы қауіпсіздік топтарының саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut қауіпсіздік топтары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы қауіпсіздік ережелерінің саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut қауіпсіздік ережелері**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group_rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 120 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы порттар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut порттары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 30 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 75 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы сыртқы желідегі мекенжайлары бар порттар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut сыртқы желідегі порттары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `external_port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 12 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 18.1818%;">
<col style="width: 18.1818%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.091%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock"> Маршрутизаторлар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron маршрутизаторлары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жетілдірілген маршрутизаторлар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron маршрутизаторлары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `dc_router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 3 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы қауіпсіздік топтарының саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron қауіпсіздік топтары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы қауіпсіздік ережелерінің саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron қауіпсіздік ережелері**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group_rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 120 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы порттар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron порттары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 30 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 75 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жобадағы Neutron сыртқы желідегі мекенжайлары бар порттар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron сыртқы желідегі порттары**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `external_port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 6 дана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>

<!--Cloud Backup-->


<!--S3-->
