# Квоты и лимиты {params[number=1;position=prefix;anchor=balancing-concepts-quotasandlimits]}


Квоты — это применяемые к проекту ограничения:

- на использование виртуальных вычислительных ресурсов платформы;
- на создание объектов в конкретных сервисах.

Технические лимиты — это ограничения, обусловленные особенностями архитектуры VK Cloud, которые невозможно превысить.

Подробнее о том, что такое квоты и лимиты в проекте и как их увеличить, — в разделе [Квоты и лимиты](/ru/tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) проекта.

<!-- Контейнеры Kubernetes -->


<!--Сети-->




<!--Cloud Backup-->


<!--S3-->


Ниже приведены квоты и лимиты для балансироващиков в сервисе Load Balancing.



<!-- Контейнеры Kubernetes -->


<!--Сети-->



## Балансировщики {params[number=1.1;position=prefix;anchor=quotasandlimits-nets-balancers]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество балансировщиков нагрузки</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Балансировщики Octavia**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `load_balancers`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество правил балансировки на один балансировщик</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 шт. через ЛК, 30 шт. через CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>

Вы можете превысить лимит на количество правил балансировки на один балансировщик (10 шт.) без согласования с менеджером. Для этого создайте правила при помощи OpenStack CLI. Для стабильной работы не рекомендуется использовать более 30 правил на один балансировщик.

Квота **Балансировщики Neutron**, которая отображается в личном кабинете, не используется.


<!--Cloud Backup-->


<!--S3-->


