# plan.yaml файлы {params[number=1;position=prefix;anchor=ibplan]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

`plans/<PLAN_NAME>/plan.yaml` файлында нақты тарифтік жоспардың параметрлері сипатталады. Сервисный пакетті жүктеп, сервисті жариялағаннан кейін тарифтік жоспар сервисный кілтте көрсетілген дүкеннің ашық кеңістіктерінде (`namespace_public`) қолжетімді болады (көбірек ақпарат — [Image-based қосымшаны дүкенге жүктеу](../../ibservice_upload) бөлімінде).

`plans/<PLAN_NAME>/plan.yaml` файлында [1 кестеде](#tab_plan_param) келтірілген параметрлер мен секцияларды көрсетіңіз.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_plan_param" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">1 кесте — plans/<PLAN_NAME>/plan.yaml файлының параметрлері</div>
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
<th class="tableblock halign-left valign-top"> Атауы</th>
<th class="tableblock halign-left valign-top"> Сипаттамасы</th>
<th class="tableblock halign-left valign-top"> Форматы</th>
<th class="tableblock halign-left valign-top"> Міндетті</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> id</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> UUID4 генераторының көмегімен жасалған тарифтік жоспардың идентификаторы (ID) UUID4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> string (UUID4)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> revision</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Тарифтік жоспардың ревизиясы. Ревизия мен тарифтік жоспар ID-сының тіркесімі оның сервис ішіндегі бірегейлігін анықтайды. Қалған параметрлер тарифтік жоспардың нақты ревизиясының сипаттамаларын білдіреді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Дүкен интерфейсінде көрсетілмейтін тарифтік жоспардың техникалық атауы. Бос орындар орнына астынғы сызық белгісін қолданып, латын әріптерімен көрсетілуі тиіс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Дүкен интерфейсінде көрсетілетін тарифтік жоспардың атауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> free</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Бұл тарифтік жоспардың тегін екенін немесе емес екенін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> billing</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Ақылы тарифтік опцияларды есепке алмай, тарифтік жоспардың құнын анықтайды (көбірек ақпарат — [Тарифтік жоспардың billing секциясы](#plan_billing) бөлімінде)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> parameters_patch</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Нақты жоспар үшін тарифтік опциялардың параметрлерін қайта анықтауға мүмкіндік береді (көбірек ақпарат — [parameters_patch секциясы](#plan_options) бөлімінде)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> resource_usages</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кейін төленетін тарифтік опциялардың тізімін қамтиды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Иә — кейін төленетін опциялары бар жоспар үшін</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<err>



Тарифтік жоспардың ID мен ревизиясының тіркесімі сервис аясында бірегей болуы тиіс. Егер осы сервисте осындай идентификатормен және ревизиясымен жоспар бұрыннан бар болса, тарифтік жоспар жаңартылмайды.

</err>

<warn>



Бір тарифтік жоспар аясында бір ғана тарификация түрінің опцияларына рұқсат етіледі: алдын ала төленетін опциялары бар тарифтік жоспар немесе кейін төленетін опциялары бар тарифтік жоспар.

</warn>

`plans/<PLAN_NAME>/plan.yaml` файлдарының мысалдары [plan.yaml файлдарының мысалдары](#ibexample_plan) бөлімінде келтірілген.

## Тарифтік жоспардың billing секциясы {params[number=1.1;position=prefix;anchor=plan_billing]}

Тарифтік жоспардың құны үшін тек алдын ала төленетін тарификация түріне қолдау көрсетіледі (көбірек ақпарат — [Тарификация](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing) бөлімінде).

Тарифтік жоспардың құнын сипаттау үшін ([1 сурет](#pic_plan_billing)) `plans/<PLAN_NAME>/plan.yaml` файлында `billing` секциясын көрсетіп, [2 кестеде](#tab_plan_billing) келтірілген параметрлерді қойыңыз.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_plan_billing" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">2 кесте — billing секциясының параметрлері</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 23.0769%;">
<col style="width: 38.4615%;">
<col style="width: 15.3846%;">
<col style="width: 7.6923%;">
<col style="width: 15.3847%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Форматы</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
<th class="tableblock halign-left valign-top">Әдепкі мәні</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">cost</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Ақылы тарифтік опцияларды есепке алмай, есептік кезең үшін тарифтік жоспардың құнын анықтайды.

Егер жоспар тегін болса, `0` мәнін көрсетіңіз. Құн дүкен орналастырылған елдің валютасында белгіленеді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
—</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">refundable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Пайдаланушы тарифтік жоспарды өзгерткенде немесе сервис инстансын өшіргенде, есептік кезеңнің қалған күндері үшін ақшаны жобаның бонусдық шотына қайтару керектігін анықтайды.

Параметр пайдаланушы тарифтік жоспарды өзгерткенде (тарифтік опцияларды өңдегенде немесе жаңасына ауысқанда) сервис үшін төлем алу күніне әсер етеді:

* Егер мәні `true` болса, күн өзгермейді.
* Егер мәні `false` болса, күн тарифтік жоспар өзгерген күнге дейін жаңартылады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`true`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">billing_cycle_flat</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тарификация үшін есептік кезеңнің ұзақтығын анықтайды.

Жазу форматы: `<АЙ_САНЫ> mons <КҮН_САНЫ> days`. Мысалы, `1 mons 15 days`, `30 days`.

<info>



`mons` айындағы күндер саны күнтізбелік мән негізінде есептеледі. Сондықтан `1 mons 0 days` және `0 mons 31 days` кезеңдері бір-біріне тең емес.

</info></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`1 mons 0 days`</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">`billing` секциясын толтыру мысалы</div>
<div class="pp-caption-block__content">

```yaml
billing:
  cost: 2000
  refundable: true
  billing_cycle_flat: 1 mons 0 days
```

</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_plan_billing" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../../assets/plan_billing.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">1 сурет — Тарифтік жоспардың құны</div>
</div>

<warn>



Бұлт платформасының есептеу ресурстарын пайдалану құны сервис тарифтік жоспарының құнына кірмейді.

</warn>

Жоспардың құнына ақылы тарифтік опцияларды қосуға болады. Ол үшін олардың құнын YAML-файлдарда сипаттаңыз (көбірек ақпарат — [Tariftiқ опциялардың YAML-файлдарын толтыру](../ibopt_fill_in#IB_option_fill_in) бөлімінде).

<info>



Дүкенде сервисді тестілеу мен жөндеу үшін берілетін бонустарды тиімді пайдалану үшін (көбірек ақпарат — [Сервистік пакетті дүкенге жүктеу](../../ibservice_upload/ibservice_upload_package#ibservice_upload_package) бөлімінде) тарифтік жоспар мен оның опцияларының тестілік құнын көрсетіңіз.

</info>

## parameters_patch секциясы {params[number=1.2;position=prefix;anchor=plan_options]}

Нақты тарифтік жоспар үшін тарифтік опциялардың параметрлерін қайта анықтау немесе YAML-файлдарда берілмеген жаңаларын қосу үшін:

1. `plans/<PLAN_NAME>/plan.yaml` файлында көрсетіңіз:

   * `parameters_patch` секциясын.
   * `parameters_patch` ішінде — тарифтік опциялардың YAML-файлдарының атауларын.

1. Тарифтік опциялардың параметрлерінің мәндерін қойыңыз. Параметрлердің атауларын түбірлік секцияға дейінгі жолмен көрсетіңіз. Параметр атауы мен оның ата-секцияларының атауларын нүктемен бөліңіз.

   Тарифтік опцияның түріне қарай мүмкін параметрлер [Тарифтік опцияның YAML-файлы](../iboption) бөлімінде келтірілген.

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Тарифтік опциялардың параметрлерін қайта анықтау мысалы</div>
   <div class="pp-caption-block__content">

   ```yaml
   parameters_patch:
     users:
       schema.const: 5000
     volume_data_size:
       schema.default: 550
       schema.minimum: 550
   ```
   
   </div>
   </div>

   Тарифтік опцияның YAML-файлында көрсетілген параметрлердің мәндері тарифтік жоспарда қолданылмайды.

Тарифтік опцияның секциясын толығымен қайта анықтау үшін:

1. `plans/<PLAN_NAME>/plan.yaml` файлында көрсетіңіз:

   * `parameters_patch` секциясын.
   * `parameters_patch` ішінде — тарифтік опцияның секциясын. Мысалы, `billing`.

1. Секцияның параметрлерін қойыңыз (көбірек ақпарат — [Тарифтік опцияның YAML-файлы](../iboption) бөлімінде).

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Тарифтік опцияның `billing` секциясын қайта анықтау мысалы</div>
   <div class="pp-caption-block__content">

   ```yaml
   parameters_patch:
     assemblies_size:
       billing:
         base: 25
         cost: 0
         unit:
           size: 100
   ```
   
   </div>
   </div>

   Тарифтік опцияның YAML-файлында осы секция үшін көрсетілген параметрлер тарифтік жоспарда қолданылмайды.

<warn>



Секцияны толығымен және осы секцияданғы жеке параметрді бір мезгілде қайта анықтауға тыйым салынады.

</warn>

<info>



Егер тарифтік жоспарларда бір-бірінен айтарлықтай ерекшеленетін опциялар қолданылса, әрбір опцияны `parameters` директориясында жеке YAML-файлмен сипаттау ұсынылады. Бір опцияны сипаттап, оның параметрлерінің көпшілігін тарифтік жоспарлар аясында қайта анықтау ұсынылмайды.

</info>

## plan.yaml файлдарының мысалдары {params[number=1.3;position=prefix;anchor=ibexample_plan]}

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Тарифтік опциялардың параметрлерін қайта анықтаумен тарифтік жоспар мысалы</div>
<div class="pp-caption-block__content">

```yaml
id: b2b42648-XXXX-b4cddbf010b2
revision: v. 1.0
name: basic
description: Негізгі
free: false

billing:
  cost: 2000
  refundable: true
  billing_cycle_flat: 1 mons

parameters_patch:
  users:
    schema.const: 5000
  volume_data_size:
    schema.default: 550
    schema.minimum: 550
```

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Кейін төленетін тарифтік опциясы бар тарифтік жоспар мысалы</div>
<div class="pp-caption-block__content">

```yaml
id: 3aa541d8-XXXX-6dbf542b3f90
revision: v. 1.1
name: postpaid
description: Кейін төленетін
free: true

billing:
  cost: 0

resource_usages:
  - storage
```

</div>
</div>