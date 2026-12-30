# Квоты и лимиты {params[number=1;position=prefix;anchor=backup-concepts-quotasandlimits]}


Квоты — это применяемые к проекту ограничения:

- на использование виртуальных вычислительных ресурсов платформы;
- на создание объектов в конкретных сервисах.

Технические лимиты — это ограничения, обусловленные особенностями архитектуры VK Cloud, которые невозможно превысить.

Подробнее о том, что такое квоты и лимиты в проекте и как их увеличить, — в разделе [Квоты и лимиты](/ru/tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) проекта.

<!-- Контейнеры Kubernetes -->


<!--Сети-->




<!--Cloud Backup-->


<!--S3-->


Ниже приведен список квот и лимитов для сервиса Cloud Backup.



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
<th class="tableblock halign-left valign-top"> Квота из CLI</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
<th class="tableblock halign-left valign-top"> Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество резервных копий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество снимков</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Размер одной резервной копии</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 320 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем образов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Лимит на размер резервной копии (320 ТБ) обусловлен лимитом на размер файла в сервисе VK Object Storage, этот сервис используется для хранения резервных копий. Этот лимит можно увеличить, обратившись к менеджеру по электронной почте [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).

<!--S3-->
