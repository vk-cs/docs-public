# Сервистің параметрлері {params[number=1;position=prefix;anchor=saas_param]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

JSON-файлда [1 кестеде](#tab_params) келтірілген сервистің параметрлерін көрсетіңіз.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_params" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 1 — Сервистің параметрлері</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 50%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Аты</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Форматы</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">id</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
UUID4 генераторы арқылы құрылған сервистің UUID4 идентификаторы (ID)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string (UUID4)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">revision</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервистің ревизиясы. Ревизия мен сервистің ID комбинациясы оның дүкендегі бірегейлігін анықтайды. Қалған параметрлер сервистің нақты ревизиясының сипаттамаларын білдіреді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервистің аты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">short_description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервистің қысқаша сипаттамасы, ол дүкендегі оның карточкасында көрсетіледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 120 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">full_description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервистің толық сипаттамасы, ол оның бетінде көрсетіледі (толығырақ — [Сервисдің толық сипаттамасы](/kz/tools-for-using-services/vendor-account/manage-apps/service_description#service_description_full) бөлімінде)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">singleton</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Бұлттық платформаның бір жобасына сервистің бір инстансына шектеу бар-жоғын анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">auto_bind</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервисті орналастырғаннан кейін сервистік байланысты автоматты түрде жасау қажет пе екенін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">icon</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервис иконкасының URL мекенжайы (толығырақ — [Белгіше](/kz/tools-for-using-services/vendor-account/manage-apps/service_description#service_description_icon) бөлімінде).

Иконкасы бар файлдың өлшемі 1 МБ аспауы керек. Суреттің өлшемі кемінде 62×62 пиксель болуы тиіс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 512 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">help</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервистің құжаттамасының URL мекенжайы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 512 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">bindable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Бұл сервис үшін сервистік байланыстар жасауға болатынын анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">plan_updateable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Пайдаланушы сервисті жоймай-ақ бір тарифтік жоспардан екіншісіне өте алатынын анықтайды.

Параметрдің мәні сервистің барлық жоспарларына қолданылады.

Мәнді нақты бір жоспар үшін өзгертуге болады (толығырақ — [Тарифтік жоспардың параметрлері](../saas_plan#saas_plan_param) бөлімінде)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">deactivatable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервисті пайдалануды уақытша тоқтатуға болатынын анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">bindings_retrievable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Алдыңғы әрекет сәтсіз аяқталған жағдайда, белгілі бір уақыт ішінде сервистік байланысты жасау әрекетін қайталау қажет пе екенін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">instances_retrievable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Алдыңғы әрекет сәтсіз аяқталған жағдайда, белгілі бір уақыт ішінде сервистің инстансын жасау әрекетін қайталау қажет пе екенін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">metadata</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервистің тарифтік жоспарлары қолжетімді болатын дүкеннің тестілік және ашық есімдер кеңістіктерін анықтайды.

Тестілік есімдер кеңістіктері `test_ns` кілтінде көрсетіледі.

Ашық есімдер кеңістіктері `prod_ns` кілтінде көрсетіледі.

Есімдер кеңістіктерінің атауларын алу үшін [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына хат жіберіңіз.

Мәнді нақты бір тарифтік жоспар үшін өзгертуге болады.

Егер параметр көрсетілмеген болса, `plans` бөлімінде әр тарифтік жоспар үшін бірдей атаулы параметрді бөлек көрсету керек (толығырақ — [Тарифтік жоспардың параметрлері](../saas_plan#saas_plan_param) бөлімінде).

<warn>



Егер `metadata` сервистің параметрлерінде де, тарифтік жоспардың параметрлерінде де көрсетілмесе, мұндай жоспар дүкенде көрсетілмейді.

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">map, кілттер — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<err>



Сервистің ID мен ревизиясының комбинациясы дүкен ауқымында бірегей болуы тиіс. Егер дүкенде осындай идентификатор мен ревизиясы бар сервис бұрыннан бар болса, сервистің конфигурациясы жаңартылмайды.

</err>