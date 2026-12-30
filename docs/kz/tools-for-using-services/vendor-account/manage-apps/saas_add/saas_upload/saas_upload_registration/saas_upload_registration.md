# Брокерді тіркеу {params[number=1;position=prefix;anchor=saas_upload_registration]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Брокерді тіркеу үшін [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына хат жіберіңіз. Хатта көрсетіңіз:

* Компания туралы ақпарат:

   * Компанияның атауы.
   * Байланыс жауапты адамы.
   * Телефон.

* Сервистің инстанстарын жасау кезінде қателік туралы хабарламалар келетін пайдаланушының Email мекенжайы.
* [1 кестеде](#tab_registration) келтірілген брокер параметрлері.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_registration" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 1 — Дүкенде тіркеуге арналған брокер параметрлері</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 18.1818%;">
<col style="width: 45.4545%;">
<col style="width: 18.1818%;">
<col style="width: 18.1819%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Форматы</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Брокердің атауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">url</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Дүкеннен сұраулар жіберілетін URL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Брокердің сипаттамасы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">osb_version</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
VK OSB хаттамасының нұсқасы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">username</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Брокермен сервисаралық өзара іс-қимыл үшін дүкеннің атауы.

`.env` файлындағы орта айнымалысының мәніне сәйкес келуі тиіс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">password</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Брокермен сервисаралық өзара іс-қимыл үшін дүкеннің құпиясөзі.

`.env` файлындағы орта айнымалысының мәніне сәйкес келуі тиіс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Брокер тіркелгеннен кейін SaaS-қосымша дүкеннің тесттік кеңістігінде қолжетімді болады. Дүкеннің ашық кеңістігінде сервис жарияланғаннан кейін ғана қолжетімді болады (көбірек ақпарат — [Сервисті жариялау](../saas_upload_publish#saas_upload_publish) бөлімінде).