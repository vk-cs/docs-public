## Құрылымы {params[anchor=saas_plan_structure]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

`plans` секциясында сервистің тарифтік жоспарларын келесідей құрылым бойынша сипаттаңыз:

```json
      "plans": [
        {
          <PLAN_PARAMETERS>,
          "display": {
          },
          "billing": {
          },
          "schemas": {
          }
        },
        ...
      ]
```

Мұнда:

* `<PLAN_PARAMETERS>` — жоспардың параметрлері (көбірек білу — [Тарифтік жоспардың параметрлері](#saas_plan_param) бөлімінде).
* `display` секциясы — нақты тарифтік жоспардың конфигурация шеберін сипаттайды (көбірек білу — [display секциясы](#saas_plan_display) бөлімінде).
* `billing` секциясы — жоспардың және оның опцияларының құнын сипаттайды (көбірек білу — [billing секциясы](#saas_plan_billing) бөлімінде).
* `schemas` секциясы — жоспардың тарифтік опцияларын сипаттайды (көбірек білу — [schemas секциясы](#saas_plan_schema) бөлімінде).

## Тарифтік жоспардың параметрлері {params[anchor=saas_plan_param]}

Тарифтік жоспар үшін [2 кестеде](#tab_plan_params) келтірілген параметрлерді көрсетіңіз.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_plan_params" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">1 кесте — Тарифтік жоспардың параметрлері</div>
<div class="pp-caption-block__content">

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
<td class="tableblock halign-left valign-top"><p class="tableblock">id</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
UUID4 генераторымен жасалған тарифтік жоспардың UUID4 идентификаторы (ID)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string (UUID4)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">revision</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тарифтік жоспардың ревизиясы. Ревизия мен тарифтік жоспар ID-нің тіркесімі оның сервис ішіндегі бірегейлігін анықтайды. Қалған параметрлер тарифтік жоспардың нақты ревизиясының сипаттамаларын білдіреді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Дүкен интерфейсінде көрсетілмейтін тарифтік жоспардың техникалық атауы. Бос орындардың орнына астынғы сызық белгісін қолдана отырып, латын әріптерімен көрсетілуі тиіс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Дүкен интерфейсінде көрсетілетін тарифтік жоспардың атауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">free</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тарифтік жоспардың тегін екенін немесе екені емесін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">plan_updateable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Пайдаланушы сервисті жоймай-ақ бір тарифтік жоспардан екіншісіне өте алатынын анықтайды.

Сервистің аттас параметрінде берілген мәнді қайта анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">metadata</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тарифтік жоспар қолжетімді болатын дүкеннің тесттік және ашық аттар кеңістіктерін анықтайды.

Тесттік аттар кеңістігі `test_ns` кілтінде көрсетіледі.

Ашық аттар кеңістігі `prod_ns` кілтінде көрсетіледі.

Аттар кеңістіктерінің атауларын алу үшін [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына хат жіберіңіз.

Егер аттар кеңістіктері көрсетілмесе, сервистің аттас параметрінде көрсетілген мәндер қолданылады (көбірек білу — [Сервистің параметрлері](../saas_param#saas_param) бөлімінде)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">map, кілттері — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<err>



Тарифтік жоспардың ID және ревизия тіркесімі сервис аясында бірегей болуы тиіс. Егер осындай идентификаторы және ревизиясы бар жоспар бұл сервисте бұрыннан бар болса, тарифтік жоспар жаңартылмайды.

</err>

## display секциясы {params[anchor=saas_plan_display]}

`display` секциясында тарифтік жоспардың конфигурация шеберін (көбірек білу — [Тарифтік жоспар конфигурациясының шебері](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_wizard) бөлімінде) келесідей құрылым бойынша сипаттаңыз:

```json
"display": {
  "pages": [
    {
      <PAGE_PARAMETERS>,
      "groups": [
        {
          <GROUP_PARAMETERS>,
          "parameters": [
            {
              <OPTION_PARAMETERS>
            },
            ...
          ]
        }
        ...
      ]
    },
  ...
  ]
}
```

Мұнда:

* `pages` секциясы — тарифтік жоспардың конфигурация шеберінің беттерін сипаттайды. Бос болуы мүмкін.
* `<PAGE_PARAMETERS>` — бір беттің параметрлері.
* `groups` секциясы — бір бет аясындағы тарифтік опциялар топтарын сипаттайды.
* `<GROUP_PARAMETERS>` — тарифтік опциялар тобының параметрлері.
* `parameters` секциясы — бір топ аясындағы тарифтік опцияларды анықтайды.

   <warn>

   

   Бір тарифтік опция тек бір ғана топта көрсетілуі мүмкін.

   

   </warn>
* `<OPTION_PARAMETERS>` — тарифтік опциялардың параметрлері.

`display` секциясында тарифтік жоспардың конфигурация шеберінің барлық беттері, бірінші және соңғы беттерден басқа, сипатталады. Беттердің максималды саны — 5.

Беттердің, топтардың және топтардағы тарифтік опциялардың параметрлері бірдей және олар [2 кестеде](#tab_plan_params) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_plan_params" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">2 кесте — Тарифтік жоспардың конфигурация шебері үшін беттердің, топтардың және тарифтік опциялардың параметрлері</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 15.3846%;">
<col style="width: 38.4615%;">
<col style="width: 30.7692%;">
<col style="width: 15.3847%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
JSON-файлдағы беттің, топтың немесе тарифтік опцияның атауы.

<warn>



Дүкеннің интерфейсінде тарифтік опциялар олардың `description` параметрінде (`plans.schemas` секциясы) берілген атаулармен көрсетіледі.

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string.

Бет атауы — 32 таңбаға дейін.

Топ атауы — 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">index</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Беттің, беттегі топтың немесе топтағы тарифтік опцияның реттік нөмірі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

[1 суретте](#pic_wizard_saas) келтірілген тарифтік жоспардың конфигурация шебері `display` секциясының келесідей мазмұнына сәйкес келеді:

```json
"display": {
  "pages": [
    {
      "name": "Настройки", // Бет атауы
      "index": 0,
      "groups": [
        {
          "name": "", // Топ атауы
          "index": 0,
          "parameters": [
            {
              "name": "api_requests_daily_limit", // JSON-файлдағы тарифтік опцияның атауы
              "index": 0,
            },
            {
              "name": "groups",
              "index": 1,
            },
            {
              "name": "products",
              "index": 2,
            },
            {
              "name": "reports",
              "index": 3
            }
          ]
        }
      ]
    }
  ]
}
```

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_wizard_saas" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../../assets/Wizard_SaaS.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">1 сурет — Тарифтік жоспардың конфигурация шебері</div>
</div>

Әдепкі бойынша тарифтік жоспардың конфигурация шеберінде `groups` тарифтік опцияларының барлық топтары көрсетіледі және бапталады. Топтың белгілі бір шарттар орындалғанда ғана көрсетілуі үшін `when` конструкциясын қолданыңыз. Конструкцияның сипаттамасы [when құрылымы](/kz/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/ib_display#IBdisplay_when) бөлімінде берілген.

<warn>



Брокер `when` конструкцияларында берілген шарттарды ескере отырып, сервистің инстансын жасауды қолдауы тиіс.

</warn>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">JSON форматындағы `when` құрылымы</div>
<div class="pp-caption-block__content">

```json
{
  "when": {
    "in": { // Немесе "not_in"
      "key": {
        "param": "<OPTION>" // Немесе "const": "<VALUE>"
      },
      "values": [
        {
          "const": "<VALUE>"
        },
        {
          "param": "<OPTION>"
        },
      ...
      ]
    }
  },
  "parameters": [
  ...
  ]
}
```

</div>
</div>

Мұнда:

* `<OPTION>` — JSON-файлдағы тарифтік опцияның атауы.
* `<VALUE>` — константаның мәні.

`pages` секциясындағы `when` конструкциясы image-based қосымшалардағыдай қолданылады (көбірек білу — [pages массивінде](/kz/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/ib_display#IBdisplay_when_in_pages) бөлімінде).

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">`pages` секциясындағы when конструкциясын қолдану мысалы</div>
<div class="pp-caption-block__content">

```json
{
  "pages": [
    {
      "name": "Настройки бекапа", // Бет атауы
      "groups": [
        {
          "name": "High-frequency бекап", // Тарифтік опциялар тобының атауы
          "parameters": [
            {
              "name": "frequency_per_day" // JSON-файлдағы тарифтік опцияның атауы
            }
          ],
          "when": {
            "in": {
              "key": {
                "param": "backup_method" // JSON-файлдағы тарифтік опцияның атауы
              },
              "values": [
                {
                  "const": "high-frequency"
                }
              ]
            }
          }
        }
      ]
    }
  ]
}
```

</div>
</div>

Жоғарыдағы мысалда high-frequency әдісі үшін бекап жасау жиілігі бапталады: егер `backup_method` тарифтік опциясының мәні `high-frequency` тең болса, тарифтік жоспардың конфигурация шеберінде `frequency_per_day` тарифтік опциясы бар `High-frequency бекап` тобын көрсету керек.

`backup_method` тарифтік опциясы:

* Басқа топтардағы `when` конструкциясында қолданылуы мүмкін.
* Басқа топтың `parameters` бөлігінде берілген болуы тиіс.

`frequency_per_day` тарифтік опциясы басқа топтарда қолданыла алмайды:

* `when` конструкциясында, өйткені тәуелділіктер иерархиясының бір деңгейі ғана қолдау көрсетіледі.
* `parameters` бөлігінде, өйткені бір тарифтік опция тек бір ғана топта көрсетіле алады.

## billing секциясы {params[anchor=saas_plan_billing]}

`billing` секциясында көрсетіледі:

* Нақты тарифтік жоспардың құны.
* Тарифтеу үшін есепті кезеңнің ұзақтығы.
* Marketplace ресурстарды пайдалану туралы есептерді брокерден сұрайтын жиілік.
* Қолданылмаған бонустармен жасалатын әрекеттер тәртібі.
* `integer` типті тарифтік опциялар үшін өзгертуге арналған пайдаланушы қадамы.
* Жоспардың тарифтік опцияларының құны. Ақылы тарифтік опциялар мына типтердегі опциялар болуы мүмкін:

  * Сандық (`integer`, `number`). Алдын ала төлемді және кейінгі төлемді тарифтеу қолдау көрсетіледі.
  * Логикалық (`boolean`). Алдын ала төлемді тарифтеу қолдау көрсетіледі.

Тарифтеу түрлері туралы толығырақ [Тарификация](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing) бөлімінде сипатталған.

<warn>



Бір тарифтік жоспар аясында бір типті тарифтеудің опцияларына рұқсат етіледі: алдын ала төлемді опциялары бар тарифтік жоспар немесе кейінгі төлемді опциялары бар тарифтік жоспар.

</warn>

Қолданылатын тарифтеу тәсілі тарифтік опциялардың `plans.schemas` секциясында сипатталған орнымен анықталады (көбірек білу — [schemas секциясы](#saas_plan_schema) бөлімінде):

* Егер опциялар `service_instance.create` және `service_instance.update` секцияларында сипатталса, алдын ала төлемді тарифтеу қолданылады.
* Егер опциялар `service_instance.resource_usages` секциясында сипатталса, кейінгі төлемді тарифтеу қолданылады.

`billing` секциясын келесідей құрылым бойынша сипаттаңыз:

```json
"billing": {
            "cost": <COST>,
            "billing_cycle_flat": <PERIOD>,
            "billing_cycle_step": <STEP>,
            "refundable": <IS_REFUNDABLE>,
            "options": {
              "<OPTION>": {
                <OPTION_BILLING>
                },
              ...
              }
            }
```

Мұнда:

* `cost` параметрі — ақылы тарифтік опцияларды есептемегендегі жоспардың есепті кезеңдегі `<COST>` құнын анықтайды. Дүкен орналасқан елдің валютасында көрсетіледі. Егер жоспар тегін болса, `0` көрсетіледі. Тек алдын ала төлемді тарифтеу қолдау көрсетіледі.
* (Қалау бойынша) `billing_cycle_flat` параметрі — тарифтеу үшін есепті кезеңнің ұзақтығын анықтайды. Тек алдын ала төлемді тарифтік жоспар үшін көрсетуге болады. Әдепкі бойынша — `1 mons 0 days`.

  Мына форматта көрсетіледі: `<АЙ_САНЫ> mons <КҮН_САНЫ> days`, мысалы: `1 mons 15 days`, `30 days`. `mons` айындағы күндер саны күнтізбелік мән негізінде есептеледі, сондықтан `1 mons 0 days` және `0 mons 31 days` кезеңдері бір-біріне тең емес.

* (Қалау бойынша) `billing_cycle_step` параметрі — дүкеннің өңделмеген есептердің бар-жоғын брокерден сұрау кезеңінің ұзақтығын анықтайды (көбірек білу — [Тарифтеу](../../../concepts/about#xaas_billing) бөлімінде). Тек кейінгі төлемді тарифтік опциялары бар тарифтік жоспар үшін көрсетуге болады. Әдепкі бойынша — `1 mons 0 days`.

  Мына форматта көрсетіледі: `<АЙ_САНЫ> mons <КҮН_САНЫ> days`, мысалы: `1 mons 15 days`, `30 days`. `mons` айындағы күндер саны күнтізбелік мән негізінде есептеледі, сондықтан `1 mons 0 days` және `0 mons 31 days` кезеңдері бір-біріне тең емес.

* (Қалау бойынша) `refundable` параметрі — пайдаланушы тарифтік жоспарды өзгерткен немесе сервистің инстансын жойған жағдайда, есепті кезеңнің қалған күндері үшін ақшаны жобаның бонусдық шотына қайтару керектігін анықтайды. Тек алдын ала төлемді тарифтік жоспар үшін көрсетуге болады. Әдепкі бойынша — `true`.

  Параметр пайдаланушы тарифтік жоспарды өзгерткенде (тарифтік опцияларды өңдегенде немесе жаңасына ауысқанда) сервиске төлем алу күніне әсер етеді:

  * Егер мәні `true` тең болса, күн өзгеріссіз қалады.
  * Егер мәні `false` тең болса, күн тарифтік жоспар өзгертілген күнге жаңартылады.

* (Қалау бойынша) `options` секциясы — ақылы тарифтік опциялардың құнын сипаттайды.

  * `<OPTION>` — JSON-файлдағы тарифтік опцияның атауы.
  * `<OPTION_BILLING>` — тарифтік опцияның құны және `integer` типті опция үшін өзгерту қадамының параметрлері. Тарифтік опцияның өзі (типі, мәннің баптаулары) [schemas секциясы](#saas_plan_schema) секциясында сипатталады.

<info>



Дүкенде сервисті тестілеу және отладкалау үшін берілетін бонустарды тиімді пайдалану үшін (көбірек білу — [Дүкендегі қызметті тестілеу](../../saas_upload/saas_upload_testmarketplace#saas_upload_testmarketplace) бөлімінде) тарифтік жоспардың және оның опцияларының тесттік құнын көрсетіңіз.

</info>

### Пайдаланушы өзгерту қадамы бар integer типті тегін тарифтік опциясы бар billing секциясы {params[anchor=option_int_step_free]}

`<OPTION_BILLING>` ішіндегі `integer` типті тарифтік опцияның өзгерту қадамы image-based қосымша үшін берілген параметрлер сияқты сипатталады (көбірек білу — [billing секциясы](/kz/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_billing) бөлімінде).

Опцияның тегін болуы үшін `billing.options.<OPTION>.cost` параметрінде `0` көрсетіңіз.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Қадамы бар `integer` типті тегін тарифтік опциясы бар жоспар үшін `billing` секциясын сипаттау мысалы</div>
<div class="pp-caption-block__content">

```json
"billing": {
  "cost": 2000,  // Тарифтік жоспардың құны
  "options": {
    "quantity": { // JSON-файлдағы опцияның атауы
      "base": 25, // Опцияның стандартты мәні
      "cost": 0, // Опцияның өзгерту қадамының құны
      "unit": {
        "size": 100 // Опцияның өзгерту қадамы
      }
    }
  }
}
```

</div>
</div>

1, 2, 3 суреттерде жоғарыда сипатталған тарифтік жоспардың құны мен опциясының тарифтік жоспардың конфигурация шеберінде қалай көрсетілетіні келтірілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_prepayed" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_with_user_step_prepayed4.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">2 сурет — Өзгерту қадамы бар integer типті тегін опциясы бар тарифтік жоспар (base = 25, size = 100)</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_free" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_with_user_step_free_SaaS.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">3 сурет — Өзгерту қадамы бар integer типті тегін опциясы бар тарифтік жоспар, опцияның мәні 1 қадамға ұлғайтылған (base = 25, size = 100)</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_free1" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_with_user_step_free_SaaS1.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">4 сурет — Өзгерту қадамы бар integer типті тегін опциясы бар тарифтік жоспар, опцияның мәні 2 қадамға ұлғайтылған (base = 25, size = 100)</div>
</div>

### Өзгерту қадамы бар integer типті алдын ала төлемді тарифтік опциясы бар billing секциясы {params[anchor=option_int_step_prepaid]}

`<OPTION_BILLING>` ішіндегі `integer` типті алдын ала төлемді тарифтік опцияның құны мен өзгерту қадамы image-based қосымша үшін берілген параметрлер сияқты сипатталады (көбірек білу — [billing секциясы](/kz/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_billing) бөлімінде).

Опцияның алдын ала төлемді болуы үшін 1 өзгерту қадамының құнын `billing.options.<OPTION>.cost` параметрінде көрсетіңіз.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Өзгерту қадамы бар `integer` типті алдын ала төлемді тарифтік опциясы бар жоспар үшін `billing` секциясын сипаттау мысалы</div>
<div class="pp-caption-block__content">

```json
"billing": {
  "cost": 2000, // Тарифтік жоспардың құны
  "options": {
    "quantity": { // JSON-файлдағы опцияның атауы
      "base": 25, // Опцияның стандартты мәні
      "cost": 150, // Опцияның өзгерту қадамының құны
      "unit": {
        "size": 100 // Опцияның өзгерту қадамы
      }
    }
  }
}
```

</div>
</div>

4, 5, 6 суреттерде жоғарыда сипатталған тарифтік жоспардың құны мен опциясының тарифтік жоспардың конфигурация шеберінде қалай көрсетілетіні келтірілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_prepayed4" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_with_user_step_prepayed4.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">5 сурет — Өзгерту қадамы бар integer типті алдын ала төлемді опциясы бар тарифтік жоспар (base = 25, size = 100)</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_prepayed1" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_with_user_step_prepayed1.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">6 сурет — Өзгерту қадамы бар integer типті алдын ала төлемді опциясы бар тарифтік жоспар, опцияның мәні 1 қадамға ұлғайтылған (base = 25, size = 100)</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_prepayed2" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_with_user_step_prepayed2.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">7 сурет — Өзгерту қадамы бар integer типті алдын ала төлемді опциясы бар тарифтік жоспар, опцияның мәні 2 қадамға ұлғайтылған (base = 25, size = 100)</div>
</div>

### Биллинг секциясы алдын ала төлемді boolean қосқыш тарифтік опциясымен {params[anchor=option_boolean]}

`boolean` қосқыш опциясы алдын ала төлемді болуы үшін, `billing.options.<OPTION>.cost` параметрінде құнын көрсетіңіз.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Алдын ала төлемді `boolean` қосқыш тарифтік опциясы бар жоспар үшін `billing` секциясын сипаттау мысалы</div>
<div class="pp-caption-block__content">

```json
"billing": {
  "cost": 2000, // Тарифтік жоспардың құны
  "options": {
    "notifications": { // JSON-файлдағы опция атауы
      "cost": 50 // Опцияның құны
    }
  }
}
```

</div>
</div>

[суретте 8](#pic_option_bool) жоғарыда сипатталған тарифтік жоспардың құны мен опциясының тарифтік жоспарды конфигурациялау шеберінде қалай көрсетілетіні берілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_bool" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/option_bool_paid.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 8 — Алдын ала төлемді boolean қосқыш опциясы бар тарифтік жоспар</div>
</div>

### Биллинг секциясы кейін төлемді сандық тарифтік опциясымен {params[anchor=option_number]}

`integer` немесе `number` типті кейін төлемді опцияның құны `<OPTION_BILLING>` ішінде [кестеде 3](#tab_option_number) келтірілген параметрлермен сипатталады.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_option_number" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 3 — Сандық кейін төлемді тарифтік опцияның параметрлері</div>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">cost</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тарифтік опцияның бірлігінің құнын анықтайды.

<warn>



Метрикаларды жинау pull-модель бойынша жүргізілсе, құн дүкенге есеп беру үшін брокер әдісінде көрсетілген `price` мәніне сәйкес болуы тиіс ( толығырақ — [SaaS-қосымшасына арналған брокер](../../saas_broker#saas_broker) бөлімінде).

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float64, >= 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Опцияның өлшеу бірліктерін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">`unit` секциясының параметрлері</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit.size</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Опцияны тарифттеу қадамы. Мән `1` болуы тиіс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit.measurement</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Опцияның өлшеу бірліктерін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<warn>



Кейін төлемді тарифтік опциялар тек тегін тарифтік жоспарда болуы мүмкін.

</warn>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Кейін төлемді `storage` тарифтік опциясы бар жоспар үшін `billing` секциясын сипаттау мысалы</div>
<div class="pp-caption-block__content">

```json
"billing": {
  "cost": 0, // Тарифтік жоспардың құны
  "options": {
    "storage": { // JSON-файлдағы опция атауы
      "cost": 7,
      "unit": {
      "size": 1,
      "measurement": "ГБ"
      }
    }
  }
}
```

</div>
</div>

Жоғарыдағы мысалда тарифтік жоспар тегін, `storage` тарифтік опциясының бірлігі 7 ақша бірлігіне тұрады ([сурет 9](#pic_option_postpaid)).

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_postpaid" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_postpayed_billing.png" alt="pic1" class="pp-img--align-left" width="70%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 9 — Кейін төлемді опциясы бар тарифтік жоспар (billing.cost = 7, billing.unit.size = 1)</div>
</div>

## schemas секциясы {params[anchor=saas_plan_schema]}

`schemas` секциясында нақты жоспардың тарифтік опцияларын сипаттаңыз (толығырақ — [Тарифтік опциялардың түрлері](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_option_types) бөлімінде) келесі құрылым бойынша:

```json
"schemas": {
            "service_instance": {
              "create": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                  }
                }
              },
              "update": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                  }
                }
              },
              "resource_usages": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                  }
                }
              }
            },
            "service_binding": {
              "create": {
                "parameters": {
                  "type": "object",
                  "properties": {
                  }
                }
              }
            }
          }
```

Мұнда:

* `service_instance` секциясы — жоспардың тарифтік опцияларын сипаттайды және ақылы опциялар үшін ақша алу тәсілін анықтайды.

   * `service_instance.create` секциясы — қызметке қосылған кезде тарифтік жоспарды конфигурациялау шеберінде белсенді болатын тегін және алдын ала төлемді тарифтік опцияларды сипаттайды.
   * `service_instance.update` секциясы — қызметтің тарифтік жоспарын жаңартқан кезде тарифтік жоспарды конфигурациялау шеберінде белсенді болатын тегін және алдын ала төлемді тарифтік опцияларды сипаттайды.
   * `service_instance.resource_usages` секциясы — кейін төлемді тарифтік опцияларды сипаттайды.

   <warn>

   

   Барлық кейін төлемді тарифтік опциялар брокерде сипаталуы тиіс (толығырақ — [SaaS-қосымшасына арналған брокер](../../saas_broker#saas_broker) бөлімінде).

   

   </warn>
* `service_binding` секциясы — сервистік байланыстарды (service binding) жасауды сипаттайды.

<warn>



Бір тарифтік жоспар шеңберінде тек бір типті тарифттеуі бар опциялар болуы мүмкін. Сипатталуы мүмкін:

* Тек `service_instance.create` және `service_instance.update` секциялары (екеуі де немесе тек біреуі).
* Немесе тек `service_instance.resource_usages` секциясы.

</warn>

`schemas` ішіндегі барлық секциялар JSON-файлда жариялау үшін міндетті. Секциялар бос болуы мүмкін.

Тарифтік опциялардың параметрлері JSON-схемалармен сипатталады. Ақылы опциялардың құны, сондай-ақ `integer` типті опция үшін өзгеру қадамы `plans.billing.options` секциясында сипатталады (толығырақ — [billing секциясы](#saas_plan_billing) бөлімінде).

SaaS-қосымшасы үшін `datasource` типінен басқа барлық типті тарифтік опциялар қолданылады (толығырақ — [Тарифтік опциялардың түрлері](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_option_types) бөлімінде). Тарифтік опциялар image-based қосымша үшінгі сияқты параметрлермен сипатталады (толығырақ — [schema секциясы](/kz/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_schema) бөлімінде). Опцияның құны [billing секциясы](#saas_plan_billing) секциясында сипатталады.

Дүкеннің интерфейсінде опциялардың әртүрлі типтерінің көрсетілу мысалдарымен `schema` секциясын толтыру [Tariftiқ опциялардың YAML-файлдарын толтыру](/kz/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/ibopt_fill_in#IB_option_fill_in) бөлімінде сипатталған.

`JSON` форматындағы опциялардың әртүрлі типтерін сипаттау мысалдары төменде келтірілген.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Тегін және алдын ала төлемді тарифтік опциялар үшін `schemas` секциясын сипаттау мысалы</div>
<div class="pp-caption-block__content">

```json
"schemas": {
            "service_instance": {
              "create": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                    "int_const": {  // integer типті тұрақты тарифтік опция-константа
                      "type": "integer",
                      "description": "Жүйелік дискінің көлемі",
                      "hint": "ГБ есебінен",
                      "const": 20
                    },
                    "int_enum": {  // Тізімнен мән таңдау мүмкіндігі бар integer типті тарифтік опция
                      "type": "integer",
                      "description": "Кластердегі серверлер саны",
                      "enum": [3, 5, 7],
                      "default": 5
                    },
                    "int_step_1": {  // Өзгеру қадамы 1 болатын integer типті тарифтік опция
                      "type": "integer",
                      "description": "Қатысушылар саны",
                      "hint": "Тапсырыс беруші компанияның тестілеу инфрақұрылымын пайдалана алатын және VK Testers тестерлерінің есептерін өңдей алатын қызметкерлер саны.",
                      "default": 20,
                      "minimum": 20
                    },
                    "int_step_user": {  // Пайдаланушылық өзгеру қадамы бар integer типті тарифтік опция. Қадам параметрлері billing секциясында сипатталады
                      "type": "integer",
                      "description": "Жүктеп салынатын жинақтардың көлемі",
                      "hint": "Платформаға тапсырыс берушінің қызметкерлеріне және VK Testers тестерлеріне тарату үшін қосымшалардың тесттік жинақтарын жүктеп салуға болады. Сақтау орны неғұрлым үлкен болса, платформада тестілеуде соғұрлым көп өнім нұсқаларын сақтауға болады. Қолдау көрсетілетін платформалар: iOS, Android, Windows, MacOS, Linux.",
                      "default": 0
                    },
                    "string_const": {  // string типті тұрақты тарифтік опция-константа
                      "type": "string",
                      "description": "Әкімшінің логині",
                      "const": "admin@example.ru"
                    },
                    "string_input": {  // Мәнді енгізу мүмкіндігі бар string типті тарифтік опция
                      "type": "string",
                      "description": "Әкімшінің Email мекенжайы",
                      "hint": "SSL-сертификат шығаруға арналған Email"
                    },
                    "string_enum": {  // Тізімнен мән таңдау мүмкіндігі бар string типті тарифтік опция
                      "type": "string",
                      "description": "OS түрі",
                      "hint": "Операциялық жүйе",
                      "enum": ["Ubuntu 20.4", "Windows 8.1", "Windows 10"],
                      "default": "Windows 8.1"
                    },
                    "boolean_const": {  // boolean типті тұрақты тарифтік опция-константа
                      "type": "boolean",
                      "description": "Premium қолдау көрсету",
                      "hint": "Тәулік бойы техникалық қолдау көрсету",
                      "const": false
                    },
                    "boolean": {  // boolean типті қосқыш тарифтік опция
                      "type": "boolean",
                      "description": "Жаңартулар туралы хабарламалар",
                      "hint": "Қызметтің жаңа нұсқалары туралы хабарламаларды поштаға алу қажет пе.",
                      "default": true
                    }
                  }
                }
              },
              "update": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                  }
                }
              },
              "resource_usages": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                  }
                }
              }
            },
            "service_binding": {
              "create": {
                "parameters": {
                  "type": "object",
                  "properties": {
                  }
                }
              }
            }
}
```

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Кейін төлемді тарифтік опциялар үшін `schemas` секциясын сипаттау мысалы</div>
<div class="pp-caption-block__content">

```json
"schemas": {
            "service_instance": {
              "create": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                  }
                }
              },
              "update": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                  }
                }
              },
              "resource_usages": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                    "storage": {
                      "description": "Бэкап Облачный өнімдері үшін ДЦ Киберпротектте сақтау",
                      "type": "number"
                    }
                  }
                }
              }
            },
            "service_binding": {
              "create": {
                "parameters": {
                  "type": "object",
                  "properties": {
                  }
                }
              }
            }
          }
```

</div>
</div>

<warn>



Метрикаларды жинау pull-модель бойынша жүргізілсе, JSON-файлдағы опция атауы дүкенге есеп беру үшін брокер әдісінде көрсетілген `kind` мәніне сәйкес болуы тиіс (толығырақ — [SaaS-қосымшасына арналған брокер](../../saas_broker#saas_broker) бөлімінде).

Метрикаларды жинау push-модель бойынша жүргізілсе, JSON-файлдағы опция атауы метрикаларды беру бойынша API-сұраныстағы `param` мәніне сәйкес болуы тиіс (толығырақ — [Кейін төлемді тарификацияның Push-моделі](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#billing_push) бөлімінде).

</warn>