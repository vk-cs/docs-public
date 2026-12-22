# service.yaml файлы {params[number=1;position=prefix;anchor=ibservice_param]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

`service.yaml` файлінде [1 кестеде](#tab_ibservice_param) келтірілген параметрлер мен секцияларды көрсетіңіз.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_ibservice_param" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">1-кесте — service.yaml файлындағы параметрлер мен секциялар</div>
<div class="pp-caption-block__content">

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
<td class="tableblock halign-left valign-top"><p class="tableblock">id</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
UUID4 генераторымен жасалған қызметтің UUID4 идентификаторы (ID)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string (UUID4)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">revision</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Қызметтің ревизиясы. Ревизия мен қызметтің ID комбинациясы оның дүкендегі бірегейлігін анықтайды. Қалған параметрлер қызметтің нақты ревизиясының сипаттамаларын білдіреді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Қызметтің атауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">short_description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Дүкендегі қызмет карточкасында көрсетілетін қызметтің қысқаша сипаттамасы.

Қызметтің толық сипаттамасы `full_description.md` файлында толтырылады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 120 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">singleton</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Бұлтты платформаның бір жобасына қызметтің бір инстансына шектеу бар-жоғын анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">auto_bind</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Қызмет орналастырылғаннан кейін қызметтік байланыстыруды автоматты түрде жасау қажет пе екенін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">icon</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Қызмет иконкасының суреті бар файлды анықтайды. `images` директориясында орналасқан файлдың атауын көрсетіңіз</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 512 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">help</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Қызмет құжаттамасының URL мекенжайы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 512 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">bindable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Осы қызмет үшін қызметтік байланыстыруларды жасауға болатынын анықтайды. Мәні `true` болуы тиіс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">plan_updateable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Пайдаланушы қызметті өшірмей-ақ бір тарифтік жоспардан екіншісіне өте алатынын анықтайды.

Параметрдің мәні қызметтің барлық жоспарына қолданылады.

Image-based қосымшалар үшін мән `false` болуы тиіс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">deactivatable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Қызметті пайдалануды уақытша тоқтатуға болатынын анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">bindings_retrievable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Алдыңғы әрекет сәтсіз аяқталған жағдайда, белгілі бір уақыт ішінде қызметтік байланыстыруды жасау әрекетін қайталау қажет пе екенін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">instances_retrievable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Алдыңғы әрекет сәтсіз аяқталған жағдайда, белгілі бір уақыт ішінде қызмет инстансын жасау әрекетін қайталау қажет пе екенін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">plans</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Қызметтің тарифтік жоспарларын анықтайды (көбірек білу — [Қызметтің тарифтік жоспарлары](#service_plans) бөлімінде)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">preview</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тарифтік жоспарлар матрицасы үшін тарифтік опцияларды анықтайды (көбірек білу — [Тарифтік жоспарлар матрицасы үшін тарифтік опциялар](#ibservice_param-service_options_for_matrix) бөлімінде)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<err>



Қызметтің ID және ревизия комбинациясы дүкен аясында бірегей болуы тиіс. Егер дүкенде осындай идентификатор мен ревизиясы бар қызмет бұрыннан болса, қызметтік пакет жаңартылмайды.

</err>

`plans` және `preview` секцияларында көрсетілген тарифтік жоспарлар мен опциялар негізінде тарифтік жоспарлар матрицасы құрылады (көбірек білу — [Тарифтік жоспарлар матрицасы](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix) бөлімінде).

`service.yaml` файлының мысалы [service.yaml файлының мысалы](#ibexample_service) қосымшада келтірілген.

## Қызметтің тарифтік жоспарлары {params[number=1.1;position=prefix;anchor=service_plans]}

Қызметтің барлық тарифтік жоспарларын көрсету үшін:

1. `plans` массивін көрсетіңіз.
1. Массив ішінде `name` кілттерінде `<PLAN_NAME>` тарифтік жоспарларының атауларын тізіңіз. Тарифтік жоспарлардың атаулары осы жоспарлардың директорияларының атауларына сәйкес болуы тиіс.

   <warn>

   

   Пайдаланушыға `plans` массивінде көрсетілген тарифтік жоспарлар ғана қолжетімді болады.

   

   </warn>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Қызметтің тарифтік жоспарларын тізуі</div>
<div class="pp-caption-block__content">

```yaml
plans:
    - name: <PLAN_NAME1>
    - name: <PLAN_NAME2>
```

</div>
</div>

## Тарифтік жоспарлар матрицасы үшін тарифтік опциялар {params[number=1.2;position=prefix;anchor=ibservice_param-service_options_for_matrix]}

Тарифтік жоспарлар матрицасы үшін тарифтік опцияларды (мүмкін болатын барлық опциялардан, `parameters` директориясында сипатталған) көрсету үшін:

1. Ішінде `parameters` массиві бар `preview` секциясын көрсетіңіз.
1. Массив ішінде `name` кілттері арқылы `<OPTION_NAME>` тарифтік опцияларының атауларын тізіңіз. Тарифтік опциялардың атаулары `parameters/<OPTION_NAME>.yaml` YAML-файлдарының атауларына сәйкес болуы тиіс.

   Массив бос болуы мүмкін.

   Тарифтік жоспарлар матрицасында опциялар YAML-файлдарында берілген атаулармен көрсетіледі.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Қызметтің тарифтік опцияларын тізуі</div>
<div class="pp-caption-block__content">

```yaml
preview:
    parameters:
    - name: <OPTION_NAME1>
    - name: <OPTION_NAME2>
```

</div>
</div>

## service.yaml файлының мысалы {params[number=1.3;position=prefix;anchor=ibexample_service]}

```yaml
id: 72b70199-1823-40c8-aa7e-f43a23ddf380
revision: v. 1.0
name: VK Testers
short_description: Бета-тестers tolerant қауымдастығы мен деректермен жұмыс істеуге арналған өз платформасы бар мыңдаған мүшеден тұратын крауд-тестілеу бағдарламасы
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