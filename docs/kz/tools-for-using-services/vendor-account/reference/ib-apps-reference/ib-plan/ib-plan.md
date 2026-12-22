`plans/<ПЛАН_АТЫ>/plan.yaml` конфигурациялық файлы мынада ақпаратты қамтиды:

- [<ПЛАН_АТЫ> тарифтік жоспарының жалпы параметрлері](#plan_parameters).
- [billing секциясы](#plan_billing) — `<ПЛАН_АТЫ>` тарифтік жоспарының құнын платалы тарифтік опцияларсыз көрсететін параметрлерімен.
- (Қосымша) [parameters_patch секциясы](#plan_options), ол `<ПЛАН_АТЫ>` жоспары үшін тарифтік опциялардың параметрлерін таңдамалы түрде қайта анықтайды.

## Тарифтік жоспардың жалпы параметрлері {params[anchor=plan_parameters]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>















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
<td class="tableblock halign-left valign-top"><p class="tableblock"> `id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> UUID4 генераторының көмегімен жасалған тарифтік жоспардың идентификаторы (ID) UUID4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `string (UUID4)`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `revision`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Тарифтік жоспардың ревизиясы. Ревизия мен тарифтік жоспар ID-сының тіркесімі оның қызмет шеңберіндегі бірегейлігін анықтайды. Қалған параметрлер тарифтік жоспардың нақты ревизиясының сипаттамаларын білдіреді.

<warn>



Егер осы қызметте осындай идентификатор мен ревизиясы бар тарифтік жоспар бұрыннан бар болса, жоспар жаңартылмайды

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `string`, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Marketplace интерфейсінде көрсетілмейтін тарифтік жоспардың техникалық атауы. Тек латын әріптерін және `_` таңбасын қамтуы мүмкін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `string`, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `description`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Marketplace интерфейсінде көрсетілетін тарифтік жоспардың атауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `string`, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `free`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Тарифтік жоспардың тегін екенін немесе емес екенін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `billing`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Ақылы тарифтік опцияларды есепке алмай тарифтік жоспардың құнын анықтайтын [тарифтік жоспардың billing секциясы](#plan_billing)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `parameters_patch`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Нақты жоспар үшін тарифтік опциялардың параметрлерін таңдамалы түрде қайта анықтайтын [parameters_patch секциясы](#plan_options)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `resource_usages`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Кейін төленетін тарифтік опциялардың тізімі.

<warn>



Алдын ала төленетін тарифтік опциялары бар тарифтік жоспар үшін көрсетуге болмайды

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Иә — кейін төленетін опциялары бар жоспар үшін</p></td>
</tr>
</tbody>
</table>














## Тарифтік жоспардың billing секциясы {params[anchor=plan_billing]}















Секция параметрлері:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`cost`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ақылы тарифтік опцияларды есепке алмай, есептік кезең үшін тарифтік жоспардың құны. Marketplace орналастырылған елдің валютасында көрсетіледі.

Тегін тарифтік жоспар үшін — `0`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`float`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`refundable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы тарифтік жоспарды өзгерткенде немесе қызмет инстансын жойғанда, есептік кезеңнің қалған күндері үшін ақшаны жобаның бонустық шотына қайтару керектігін анықтайды.

Параметр пайдаланушы тарифтік жоспарды өзгерткенде (тарифтік опцияларды өңдегенде немесе жаңасына ауысқанда) қызмет үшін төлем алынатын күнге әсер етеді:

- Егер `true` болса, күн өзгермейді.
- Егер `false` болса, күн тарифтік жоспар өзгерген күнге дейін жаңартылады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`true`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`billing_cycle_flat`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтеу үшін есептік кезеңнің ұзақтығы.

Жазу форматы: `<АЙ_САНЫ> mons <КҮН_САНЫ> days`. Мысалы, `1 mons 15 days`, `30 days`.

<info>



`mons` айындағы күндер саны күнтізбелік мән негізінде есептеледі, сондықтан `1 mons 0 days` және `0 mons 31 days` кезеңдері бір-біріне тең емес.

</info></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`1 mons 0 days`</p></td>
</tr>
</tbody>
</table>

`billing` секциясын толтыру мысалы:

```yaml
billing:
  cost: 2000
  refundable: true
  billing_cycle_flat: 1 mons 0 days
```













Төменде тарифтік жоспарды конфигурациялау шеберінде осы мысалдан алынған тарифтік жоспардың құны қалай көрсетілетіні көрсетілген.

<img src="/kz/tools-for-using-services/vendor-account/reference/ib-apps-reference/assets/plan_billing.png" alt="pic1" class="pp-img--align-left" width="80%" />

## parameters_patch секциясы {params[anchor=plan_options]}
















Секцияда тарифтік жоспар үшін тарифтік опциялардың параметрлері — жекелеген параметрлер немесе тарифтік опция сипаттамасының бүкіл секциялары — таңдамалы түрде қайта анықталады.

<tabs>
<tablist>
<tab>Тарифтік опциялардың жекелеген параметрлерін қайта анықтау</tab>
<tab>Тарифтік опция секциясын толығымен қайта анықтау</tab>
</tablist>
<tabpanel>



Қайта анықталатын әрбір параметр үшін оның атауы түбірлік секцияға дейінгі жолмен бірге көрсетіледі. Параметр атауы мен оның ата-секцияларының атаулары нүктемен бөлінеді.

Тарифтік опциялардың параметрлерін қайта анықтау мысалы:

```yaml
parameters_patch:
  users:
    schema.const: 5000
  volume_data_size:
    schema.default: 550
    schema.minimum: 550
```

Бұл мысалда жаңа мәндерді мыналар алады:

- `users` тарифтік опциясының `schema` секциясындағы `cost` параметрі;
- `volume_data_size` тарифтік опциясының `schema` секциясындағы `default` және `minimum` параметрлері.

Тарифтік опция түріне байланысты мүмкін параметрлер [Тарифтік опцияның YAML-файлы](/kz/tools-for-using-services/vendor-account/reference/ib-apps-reference/tariff-options) бөлімінде келтірілген.

</tabpanel>
<tabpanel>



Қайта анықталатын тарифтік опция секциясы тарифтік опцияның YAML-файлындағыдай форматта көрсетіледі.

Тарифтік опцияның `billing` секциясын қайта анықтау мысалы:

```yaml
parameters_patch:
  assemblies_size:
    billing:
      base: 25
      cost: 0
      unit:
        size: 100
```

Бұл мысалда `assemblies_size` тарифтік опциясының `billing` секциясы толығымен жаңасына ауыстырылады.

</tabpanel>
</tabs>

<warn>


Секцияны толығымен және осы секциядағы жекелеген параметрді бір мезгілде қайта анықтауға тыйым салынады.

</warn>

`parameters_patch` секциясында көрсетілген параметр мәндері тарифтік опциялардың YAML-файлдарындағы мәндерден басым болады.

Тарифтік жоспарларда бір-бірінен айтарлықтай ерекшеленетін опциялар қолданылса:

- Әрбір опцияны `parameters` директориясында жеке YAML-файлмен сипаттау ұсынылады.
- Барлық тарифтік жоспарлар үшін бір тарифтік опцияны сипаттап, оның параметрлерінің көпшілігін әртүрлі тарифтік жоспарларда қайта анықтау ұсынылмайды.












## plan.yaml файлдарының мысалдары {params[anchor=ibexample_plan]}

Тарифтік опциялардың параметрлерін қайта анықтаумен тарифтік жоспардың мысалы:

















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











Постоплаталық тарифтік опциясы бар тегін тарифтік жоспардың мысалы:


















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








