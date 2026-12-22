


<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Сервисті конфигурациялау JSON-файлында](../../../instructions/manage-saas-apps/saas-add#service_config) кестеде келтірілген параметрлер көрсетіледі.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
UUID4 генераторы көмегімен жасалған сервистің UUID4 идентификаторы (ID)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string (UUID4)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`revision`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервистің ревизиясы. Ревизия мен сервистің ID комбинациясы оның дүкендегі бірегейлігін анықтайды. Қалған параметрлер сервистің нақты ревизиясының сипаттамаларын баяндайды.

<err>



Сервистің ID мен ревизиясының комбинациясы дүкен аясында бірегей болуы тиіс. Егер осындай ID және ревизиясы бар сервис дүкенде бұрыннан бар болса, сервистің конфигурациясы жаңартылмайды

</err></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервистің аты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`short_description`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервистің карточкасында көрсетілетін қысқаша сипаттамасы:

- Marketplace каталогында;
- сервис бетіндегі **Сервис сипаттамасы** қойындысында</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 120 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`full_description`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Marketplace-тегі бетінде көрсетілетін [сервистің толық сипаттамасы](../../ib-apps-full-description)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`singleton`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Бір бұлтты платформа жобасына сервистің бір инстансына шектеу бар-жоғын анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`auto_bind`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервис орналастырылғаннан кейін сервистік байланысты автоматты түрде жасау қажет пе екенін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`icon`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервис иконкасының URL мекенжайы, [Marketplace-тен алынған](../../../instructions/manage-saas-apps/saas-add#preparatory_steps)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 512 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`help`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервис құжаттамасының URL мекенжайы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 512 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`bindable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Осы сервис үшін сервистік байланыстарды жасауға болатынын анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan_updateable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Пайдаланушы сервисті жоймай-ақ бір тарифтік жоспардан екіншісіне өте алатынын анықтайды.

Параметр мәні сервистің барлық жоспарына қолданылады.

Мәнді нақты бір [жоспар](../saas-plan) үшін ауыстыруға болады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`deactivatable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервисті пайдалануды уақытша тоқтатуға болатынын анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`bindings_retrievable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Алдыңғы әрекет сәтсіз аяқталған жағдайда сервистік байланысты жасау әрекетін біраз уақыт бойы қайталау қажет пе екенін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`instances_retrievable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Алдыңғы әрекет сәтсіз аяқталған жағдайда сервистің инстансын жасау әрекетін біраз уақыт бойы қайталау қажет пе екенін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервистің тарифтік жоспарлары қолжетімді болатын дүкеннің тестілік және ашық кеңістіктерін (namespace) анықтайды.

Тестілік кеңістіктер `test_ns` кілтінде көрсетіледі.

Ашық кеңістіктер `prod_ns` кілтінде көрсетіледі.

Мәнді нақты бір тарифтік жоспар үшін ауыстыруға болады.

Егер параметр көрсетілмесе, [plans секциясында](../saas-plan) бірдей аталған параметрді әр тарифтік жоспар үшін бөлек көрсетіңіз.

<warn>



Егер `metadata` сервистің параметрлерінде де, тарифтік жоспардың параметрлерінде де көрсетілмесе, мұндай жоспар Marketplace-те көрсетілмейді

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">map, кілттері — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>