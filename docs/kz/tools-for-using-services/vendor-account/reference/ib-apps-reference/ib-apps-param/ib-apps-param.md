`service.yaml` конфигурациялық файлы мына ақпаратты қамтиды:

- [Қосымшаның жалпы параметрлері](#app_parameters).
- [plans массиві](#ib-apps-param-service-plans) тарифтік жоспарлардың атауларымен. Бұл атаулар тек сервистік пакетті сипаттау үшін қолданылады және Marketplace интерфейсінде көрсетілмейді.
- [preview секциясы](#service_options_for_matrix) тарифтік опциялардың атауларымен. Бұл атаулар тек сервистік пакетті сипаттау үшін қолданылады және Marketplace интерфейсінде көрсетілмейді.

## Қосымшаның жалпы параметрлері {params[anchor=app_parameters]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 20%;">
<col style="width: 20%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">UUID4 генераторының көмегімен жасалған қызметтің идентификаторы (ID) UUID4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string (UUID4)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`revision`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қызметтің ревизиясы. Ревизия мен қызметтің ID тіркесімі оның Marketplace шеңберіндегі бірегейлігін анықтайды. Қалған параметрлер қызметтің нақты ревизиясының сипаттамаларын білдіреді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қызметтің атауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`short_description`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қызметтің карточкасында көрсетілетін қысқаша сипаттама:

* Marketplace каталогында;
* қызмет бетіндегі **Қызмет сипаттамасы** қойындысында.

Қызметтің толық сипаттамасы [full_description.md файлында](/kz/tools-for-using-services/vendor-account/reference/ib-apps-full-description) көрсетіледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 120 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`singleton`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бұлттық платформаның бір жобасына қызметтің бір ғана инстансы шектелетінін немесе шектелмейтінін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`auto_bind`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қызметті орналастырғаннан кейін қызметтік байланыстыруды автоматты түрде жасау қажет пе екенін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`icon`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Қызметтік пакеттің](../../../instructions/manage-ib-apps/ib-add) `images` директориясында орналасқан қызмет иконкасы файлының атауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 512 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`help`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қызмет құжаттамасының URL мекенжайы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 512 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`bindable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Осы қызмет үшін қызметтік байланыстыруларды жасауға болатынын анықтайды. Мәні `true` болуы тиіс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan_updateable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы қызметті өшірместен бір тарифтік жоспардан екіншісіне өте алатынын анықтайды.

Параметрдің мәні қызметтің барлық жоспарларына қолданылады.

Image-based қосымшалар үшін мән `false` болуы тиіс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`deactivatable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қызметті пайдалануды уақытша тоқтатуға болатынын анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`bindings_retrievable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Алдыңғы әрекет сәтсіз аяқталған жағдайда, белгілі бір уақыт ішінде қызметтік байланыстыруды жасау әрекетін қайталау қажет пе екенін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`instances_retrievable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Алдыңғы әрекет сәтсіз аяқталған жағдайда, белгілі бір уақыт ішінде қызмет инстансын жасау әрекетін қайталау қажет пе екенін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plans`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қосымшаның [тарифтік жоспарларының атауларын](/kz/tools-for-using-services/vendor-account/reference/ib-apps-reference/ib-apps-param#ib-apps-param-service-plans) қамтиды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`preview`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік жоспарлар матрицасы үшін [тарифтік опциялардың атауларын](/kz/tools-for-using-services/vendor-account/reference/ib-apps-reference/ib-apps-param#service_options_for_matrix) қамтиды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

<warn>



`id` және `revision` параметрлерінің тіркесімі Marketplace шеңберінде бірегей болуы тиіс. Егер осындай идентификатор мен ревизиясы бар қосымша Marketplace-те бұрыннан бар болса, қызметтік пакет жаңартылмайды.

</warn>

`plans` және `preview` массивтерінде көрсетілген тарифтік жоспарлар мен опциялар негізінде [тарифтік жоспарлар матрицасы](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix) құрылады.


























## plans массиві {params[anchor=ib-apps-param-service-plans]}



`plans` массивінде `name` кілттерінің көмегімен Marketplace пайдаланушысына қолжетімді болатын тарифтік жоспарлардың атаулары (`<ЖОСПАР_АТЫ>`) тізіледі.

`plans` массивінің мысалы:

```yaml
plans:
    - name: free
    - name: basic
```

Бұл мысалда `free` және `basic` тарифтік жоспарлары тізілген. Олардың конфигурациялары `plans/free` және `plans/basic` директорияларында сипатталуы тиіс. Тарифтік жоспарлар матрицасында бұл жоспарлар `plans/free/plan.yaml` және `plans/basic/plan.yaml` файлдарының `description` параметрінде көрсетілген атаулармен беріледі.

<warn>



`plans` массивінде көрсетілмеген тарифтік жоспарлар Marketplace-тегі [тарифтік жоспарлар матрицасында](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix) көрсетілмейді.

</warn>

























## preview секциясы {params[anchor=service_options_for_matrix]}




`preview` секциясы `parameters` массивін қамтиды. Бұл массивте `name` кілттерінің көмегімен Marketplace пайдаланушысына қолжетімді болатын тарифтік опциялардың атаулары (`<ОПЦИЯ_АТЫ>`) тізіледі. Массив бос болуы мүмкін.

`preview` секциясының мысалы:

```yaml
preview:
  parameters:
  - name: groups
  - name: products
```

Бұл мысалда `groups` және `products` тарифтік опциялары тізілген. Олар `parameters` директориясында сәйкесінше `groups.yaml` және `products.yaml` файлдарында сипатталуы тиіс. Тарифтік жоспарлар матрицасында опциялар көрсетілген YAML-файлдардың `description` параметрінде берілген атаулармен көрсетіледі.

<warn>



`preview` секциясында көрсетілмеген тарифтік опциялар Marketplace-тегі [тарифтік жоспарлар матрицасында](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix) көрсетілмейді.

</warn>
























## service.yaml файлының мысалы {params[anchor=ibexample_service]}





```yaml
id: 72b70199-1823-40c8-aa7e-f43a23ddf380
revision: v. 1.0
name: VK Testers
short_description: Мыңдаған бета-тестерлер қауымдастығы мен деректермен жұмыс істеуге арналған өз платформасы бар крауд-тестілеу бағдарламасы
singleton: false
auto_bind: true
icon: icon.png
help: http://vk.cc/vktesters_po_faq
bindable: true
plan_updateable: false
deactivatable: false
bindings_retrievable: true
instances_retrievable: true

plans:
- name: free
- name: basic

preview:
  parameters:
  - name: api_requests_daily_limit
  - name: groups
  - name: products
```





















