


<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Кестеде келтірілген параметрлер [сервис конфигурациясының JSON-файлында](../../../instructions/manage-saas-apps/saas-add#service_config) `plans` бөлімінде көрсетіледі.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 18.1818%;">
<col style="width: 36.3636%;">
<col style="width: 18.1818%;">
<col style="width: 9.0909%;">
<col style="width: 18.1819%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Аты</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Форматы</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
<th class="tableblock halign-left valign-top">Әдепкі мәні</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
UUID4 генераторы арқылы жасалған тарифтік жоспардың UUID4 идентификаторы (ID)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string (UUID4)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`revision`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тарифтік жоспардың ревизиясы. Ревизия мен тарифтік жоспар ID-сыны тіркесімі оның сервис ішіндегі бірегейлігін анықтайды. Қалған параметрлер тарифтік жоспардың нақты ревизиясының сипаттамаларын баяндайды.

<err>



Тарифтік жоспардың ID және ревизия тіркесімі сервис аясында бірегей болуы тиіс. Егер осындай ID және ревизиясы бар жоспар сервисде болса, тарифтік жоспар жаңартылмайды

</err></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Дүкен интерфейсінде көрсетілмейтін тарифтік жоспардың техникалық атауы. Бос орындардың орнына астынғы сызық белгісін қолдана отырып, латын әріптерімен көрсетілуі тиіс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`description`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Дүкен интерфейсінде көрсетілетін тарифтік жоспардың атауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`free`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тарифтік жоспардың тегін екенін немесе емес екенін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan_updateable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Пайдаланушының сервисді жоймай-ақ бір тарифтік жоспардан екіншісіне өтуі мүмкін екенін анықтайды.

Сервисдің аттас параметрінде берілген мәнді қайта анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тарифтік жоспар қолжетімді болатын дүкеннің тесттік және ашық кеңістіктерін (namespace) анықтайды.

Тесттік кеңістіктер `test_ns` кілтінде көрсетіледі.

Ашық кеңістіктер `prod_ns` кілтінде көрсетіледі.

Егер кеңістіктер көрсетілмесе, аттас [сервис параметрінде](../saas-param) көрсетілген мәндер қолданылады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">map, кілттері — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>