# Квоты и лимиты {params[number=1;position=prefix;anchor=vnet-concepts-quotasandlimits]}


Квоты — это применяемые к проекту ограничения:

- на использование виртуальных вычислительных ресурсов платформы;
- на создание объектов в конкретных сервисах.

Технические лимиты — это ограничения, обусловленные особенностями архитектуры VK Cloud, которые невозможно превысить.

Подробнее о том, что такое квоты и лимиты в проекте и как их увеличить, — в разделе [Квоты и лимиты](/ru/tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) проекта.

<!-- Контейнеры Kubernetes -->


<!--Сети-->




<!--Cloud Backup-->


<!--S3-->




<!-- Контейнеры Kubernetes -->


<!--Сети-->


Лимиты в этом разделе обусловлены требованиями эксплуатации, они применяются для обеспечения стабильной работы сетей. Не рекомендуется запрашивать через менеджера квоты, превышающие соответствующие лимиты.

## Сети, подсети и IP-адреса {params[number=1.1;position=prefix;anchor=quotasandlimits-nets-subnets-ips]}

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
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Квота в CLI</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
<th class="tableblock halign-left valign-top"> Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество сетей в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Сети Sprut**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `network`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество подсетей в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Подсети Sprut**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `subnet`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество Floating IP-адресов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **IP-адреса Sprut**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `floatingip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество Anycast IP-адресов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `anycastip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 шт.</p></td>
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
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Квота в CLI</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
<th class="tableblock halign-left valign-top"> Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество сетей в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Сети Neutron**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `network`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество подсетей в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Подсети Neutron**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `subnet`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество Floating IP-адресов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **IP-адреса Neutron**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `floatingip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>

Даже если квота на общее количество подсетей в проекте была увеличена, не рекомендуется создавать более 20 подсетей в одной сети.



<!--Cloud Backup-->


<!--S3-->




<!-- Контейнеры Kubernetes -->


<!--Сети-->




## Другие параметры {params[number=1.2;position=prefix;anchor=quotasandlimits-nets-other]}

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
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Квота в CLI</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
<th class="tableblock halign-left valign-top"> Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество маршрутизаторов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Маршрутизаторы Sprut**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество продвинутых маршрутизаторов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Маршрутизаторы Sprut**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `dc_router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 3 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество групп безопасности в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Группы безопасности Sprut**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество правил безопасности в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Правила безопасности Sprut**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group_rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 120 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество портов в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Порты Sprut**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 30 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 75 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество портов с адресами во внешней сети в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Порты во внешней сети Sprut**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `external_port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 12 шт.</p></td>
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
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Квота в CLI</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
<th class="tableblock halign-left valign-top"> Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество маршрутизаторов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Маршрутизаторы Neutron**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество продвинутых маршрутизаторов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Маршрутизаторы Neutron**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `dc_router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 3 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество групп безопасности в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Группы безопасности Neutron**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество правил безопасности в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Правила безопасности Neutron**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group_rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 120 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество портов в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Порты Neutron**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 30 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 75 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество портов Neutron с адресами во внешней сети в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Порты во внешней сети Neutron**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `external_port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 6 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>

<!--Cloud Backup-->


<!--S3-->

