## Құрылымы {params[anchor=iboption_structure]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

<warn>



Постоплаталық тарифтік опцияның YAML-файлының атауы метриктерді жеткізуге арналған API-сұраудағы `param` мәніне сәйкес болуы тиіс (толығырақ — [Кейін төлемді тарификацияның Push-моделі](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#billing_push) бөлімінде).

</warn>

Тарифтік опция [1 кестеде](#tab_top_level_options) келтірілген параметрлер және секциялар арқылы сипатталады.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_top_level_options" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 1 — Тарифтік опцияны сипаттауға арналған параметрлер және секциялар</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 22.2222%;">
<col style="width: 55.5555%;">
<col style="width: 22.2223%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">actions</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Параметр опцияны тарифтендіру тәсілін анықтайды (толығырақ — [Тарификация](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing) бөлімінде). Мүмкін мәндері:

* Тегін немесе алдын ала төлемді тарифтендіру үшін бір немесе екі мәнді де көрсетиңіз:

   * `create` — опция сервисті қосқанда белсенді болады.
   * `update` — опция тарифтік жоспарды жаңартқанда белсенді болады.

   Егер опция белсенді болса, пайдаланушы оның мәнін өзгерте алады.
* Постоплаталық тарифтендіру үшін `resource_usages` мәнін көрсетиңіз</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">schema</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Секция анықтайды:

* Тарифтік опцияның түрін.
* Тарифтік опцияның атауы мен сипаттамасын ([1 сурет](#pic_tariff_option)).
* Тарифтік опцияның мәніне арналған баптауларды.

Секцияның параметрлері [schema секциясы](#iboption_schema) бөлімінде келтірілген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">billing</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Секция анықтайды:

* Тарифтік опцияның құнын.
* `integer` түріндегі тарифтік опцияға арналған өзгертудің пайдаланушылық қадамын.

Секцияның параметрлері [billing секциясы](#iboption_billing) бөлімінде келтірілген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_tariff_option" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_shema.png" alt="pic1" class="pp-img--align-left" width="45%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 1 — Тарифтік опция</div>
</div>

Түрлі типтегі тарифтік опцияларды сипаттау мысалдары [Tariftiқ опциялардың YAML-файлдарын толтыру](../ibopt_fill_in#IB_option_fill_in) бөлімінде келтірілген.

## billing секциясы {params[anchor=iboption_billing]}

Ақылы тарифтік опциялар мына түрдегі опциялар болуы мүмкін:

* Сандық (`integer`, `number`). Алдын ала төлемді және постоплаталық тарифтендіруге қолдау көрсетіледі.
* Логикалық (`boolean`). Алдын ала төлемді тарифтендіруге қолдау көрсетіледі.

Тарифтендіру түрлері туралы толығырақ — [Тарификация](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing) бөлімінде.

Тарифтендіру түріне және опция түріне байланысты `billing` секциясында [2 кестеде](#tab_billing_integer), [3 кестеде](#tab_billing_boolean), [4 кестеде](#tab_billing_number) келтірілген параметрлер мен еншілес секцияларды көрсетиңіз.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_billing_integer" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 2 — Қадаммен өзгертілетін integer түріндегі алдын ала төлемді опцияға арналған billing секциясының параметрлері</div>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">base</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік жоспардың құнына кіретін тарифтік опцияның стандартты мәнін анықтайды.

Стандартты мән — бұл пайдаланушы орната алатын минималды мән.

Егер параметр орнатылмаса, тарифтік опцияның стандартты мәні автоматты түрде `0`-ге тең болады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">cost</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның мәнін өзгертуге болатын қадамның құнын анықтайды.

Егер опцияны өзгерту тегін болса, `0` көрсетиңіз. Қадамның параметрлері `unit` секциясында анықталады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float64, >= 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Опцияны өзгерту қадамының параметрлерін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">`unit` секциясының параметрлері</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit.size</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның мәнін өзгертуге болатын қадамның өлшемін анықтайды.

Осы параметрде көрсетілген мән `billig.cost` параметріне орнатылған құнға сәйкес тарифтеленеді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit.measurement</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unit.size` параметрінде берілген қадамның өлшем бірліктерін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_billing_boolean" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 3 — boolean түріндегі ауыстырғыш-алдын ала төлемді опцияға арналған billing секциясының параметрлері</div>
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
Опцияның құнын анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float64, >= 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_billing_number" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 4 — integer немесе number түріндегі постоплаталық опцияға арналған billing секциясының параметрлері</div>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның бірлігінің құнын анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float64, >= 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Опцияның өлшем бірліктерін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">`unit` секциясының параметрлері</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit.size</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Опцияны тарифтендіру қадамы. Мән `1` болуы тиіс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit.measurement</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Опцияның өлшем бірліктерін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<warn>



Постоплаталық тарифтік опциялар тек тегін тарифтік жоспарда болуы мүмкін.

</warn>

## schema секциясы {params[anchor=iboption_schema]}

### Сандық тарифтік опцияларға арналған schema секциясы {params[anchor=iboption_numeric_schemas]}

#### integer түріндегі тегін немесе алдын ала төлемді тарифтік опция {params[anchor=iboption_option_integer]}

`integer` тарифтік опциясының ішкі түрлері:

* Константа ([2 сурет](#pic_tariff_option_integer)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_tariff_option_integer" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_int_const.png" alt="pic1" class="pp-img--align-left" width="40%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Сурет 2 — integer түріндегі константа-тарифтік опция</div>
   </div>
* Тізімнен мән таңдаумен ([3 сурет](#pic_tariff_option_select)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_tariff_option_select" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_int_enum.png" alt="pic1" class="pp-img--align-left" width="60%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Сурет 3 — Тізімнен мән таңдаумен integer түріндегі тарифтік опция</div>
   </div>
* Өзгеру қадамымен ([4 сурет](#pic_tariff_option_step), [5 сурет](#pic_tariff_option_step_plus)).

   Әдепкі бойынша опцияны өзгерту қадамы 1-ге тең. Қадамның өлшемін өзгертуді, сондай-ақ оны ақылы етуді [billing секциясы](#iboption_billing) секциясында жасауға болады.

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_tariff_option_step" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_int_with_step.png" alt="pic1" class="pp-img--align-left" width="35%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Сурет 4 — Өзгеру қадамымен integer түріндегі тарифтік опция</div>
   </div>

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_tariff_option_step_plus" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_int_with_step1.png" alt="pic1" class="pp-img--align-left" width="40%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Сурет 5 — Өзгеру қадамымен integer түріндегі тарифтік опция, мәні өзгеру қадамына ұлғайтылған</div>
   </div>

`integer` түріндегі тегін немесе алдын ала төлемді тарифтік опцияға арналған параметрлер [5 кестеде](#tab_tariff_option_integer) келтірілген. Опцияның құны [billing секциясы](#iboption_billing) секциясында сипатталады.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_tariff_option_integer" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 5 — integer түріндегі тарифтік опцияға арналған schema секциясы</div>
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
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Тарифтік опцияның барлық ішкі түрлері үшін бірдей негізгі параметрлері**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның атауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">hint</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның сипаттамасы бар кеңес</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның түрін анықтайды. `integer` мәнін көрсетиңіз</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Тарифтік опцияның ішкі түрін баптауға арналған параметрлер**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Константа-опцияға арналған параметр**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">const</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Константа-тарифтік опцияның мәнін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Мән таңдаумен опцияға арналған параметрлер**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">enum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы біреуін таңдай алатын мәндер тізімін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тізім, тізімнің ішінде — integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның әдепкі мәнін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**1 өзгеру қадамы бар опцияға арналған параметрлер**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның әдепкі мәнін анықтайды.

Егер параметр орнатылмаса, әдепкі мән `0`-ге тең болады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, >= 0 немесе `minimum`, &#8656; `maximum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">minimum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның минималды мәнін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, >= 0 және &#8656; `maximum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">maximum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның максималды мәнін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0 және >= `minimum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">tag</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тег. Бірнеше опцияны бір-бірімен байланыстыруға мүмкіндік береді.

Дискті сипаттау үшін қолданылады (толығырақ — [Дискті тарифтік опциялар файлдары арқылы сипаттау](../ibopt_fill_in#IBoption_fill_in_volume) бөлімінде)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Пайдаланушылық өзгеру қадамы бар опцияға арналған параметрлер. Өзгеру қадамы [billing секциясы](#iboption_billing) секциясында бапталады**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Стандартты мәнге қатысты есептелген тарифтік опцияның әдепкі мәнін анықтайды (стандартты мән `billing.base` параметріне орнатылады):

* Егер `0` мәні берілсе, тарифтік опцияның әдепкі мәні стандартты мәнге тең (`billing.base` параметріне орнатылған).
* Егер `n > 0` мәні берілсе, тарифтік опцияның әдепкі мәні стандартты мәннен және `n`-ге еселік өзгеру қадамынан құралады:

   ```
   billing.base + n * billing.unit.size
   ```</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, >= 0 немесе `minimum`, &#8656; `maximum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">minimum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Стандартты мәнге қатысты есептелген тарифтік опцияның минималды мәнін анықтайды (стандартты мән `billing.base` параметріне орнатылады):

* Егер `0` мәні берілсе, тарифтік опцияның минималды мәні стандартты мәнге тең.
* Егер `n > 0` мәні берілсе, тарифтік опцияның минималды мәні стандартты мәннен және `n`-ге еселік өзгеру қадамынан құралады:

   ```
   billing.base + n * billing.unit.size
   ```</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, >= 0 және &#8656; `maximum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">maximum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Стандартты мәнге қатысты есептелген тарифтік опцияның максималды мәнін анықтайды (стандартты мән `billing.base` параметріне орнатылады):

* Егер `0` мәні берілсе, тарифтік опцияның максималды мәні стандартты мәнге тең.
* Егер `n > 0` мәні берілсе, тарифтік опцияның максималды мәні стандартты мәннен және `n`-ге еселік өзгеру қадамынан құралады:

   ```
   billing.base + n * billing.unit.size
   ```</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0 және >= `minimum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

#### integer немесе number түріндегі постоплаталық тарифтік опция {params[anchor=iboption_option_postpaid]}

Постоплаталық сандық тарифтік опцияға арналған параметрлер [6 кестеде](#tab_tariff_option_postpaid) келтірілген. Опцияның құны [billing секциясы](#iboption_billing) секциясында сипатталады.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_tariff_option_postpaid" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 6 — Постоплаталық опцияға арналған schema секциясы</div>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның атауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">hint</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның сипаттамасы бар кеңес</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның түрін анықтайды. `integer` немесе `number` мәнін көрсетиңіз</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

### string түріндегі тарифтік опцияға арналған schema секциясы {params[anchor=iboption_option_string]}

`string` тарифтік опциясының ішкі түрлері:

* Константа ([6 сурет](#pic_option_string_const)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_string_const" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_string_const.png" alt="pic1" class="pp-img--align-left" width="60%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Сурет 6 — string түріндегі константа-тарифтік опция</div>
   </div>
* Мән енгізумен ([7 сурет](#pic_option_string_input)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_string_input" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_string_input.png" alt="pic1" class="pp-img--align-left" width="45%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Сурет 7 — Мән енгізумен string түріндегі тарифтік опция</div>
   </div>
* Тізімнен мән таңдаумен ([8 сурет](#pic_option_string_enum)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_string_enum" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_string_enum.png" alt="pic1" class="pp-img--align-left" width="60%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Сурет 8 — Тізімнен мән таңдаумен string түріндегі тарифтік опция</div>
   </div>

`string` түріндегі тарифтік опцияға арналған параметрлер [7 кестеде](#tab_option_string) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_option_string" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 7 — string түріндегі тарифтік опцияға арналған schema секциясы</div>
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
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Тарифтік опцияның барлық ішкі түрлері үшін бірдей негізгі параметрлері**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның атауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">hint</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның сипаттамасы бар кеңес</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның түрін анықтайды. `string` мәнін көрсетиңіз</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Тарифтік опцияның ішкі түрін баптауға арналған параметрлер**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Константа-опцияға арналған параметр**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">const</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Константа-тарифтік опцияның мәнін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Мән енгізумен опцияға арналған параметрлер**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әдепкі мәнді анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">pattern</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның мәні сәйкес болуы тиіс шаблонды анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">regex</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">minLength</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның мәніне арналған таңбалардың минималды санын анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0 және &#8656; `maxLength`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">maxLength</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның мәніне арналған таңбалардың максималды санын анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0 және >= `minLength`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Тізімнен мән таңдаумен опцияға арналған параметрлер**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">enum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы біреуін таңдай алатын мәндер тізімін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тізім, тізімнің ішінде — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әдепкі мәнді анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

### boolean түріндегі тарифтік опцияға арналған schema секциясы {params[anchor=iboption_option_boolean]}

`boolean` тарифтік опциясының ішкі түрлері:

* Константа ([9 сурет](#pic_option_boolean_const)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_boolean_const" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_bool_const.png" alt="pic1" class="pp-img--align-left" width="35%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Сурет 9 — boolean түріндегі константа-тарифтік опция</div>
   </div>
* Ауыстырғыш ([10 сурет](#pic_option_boolean)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_boolean" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_bool.png" alt="pic1" class="pp-img--align-left" width="50%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Сурет 10 — boolean ауыстырғышы</div>
   </div>

`boolean` түріндегі тарифтік опцияға арналған параметрлер [8 кестеде](#tab_option_boolean) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_option_boolean" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 8 — boolean түріндегі тарифтік опцияға арналған schema секциясы</div>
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
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Тарифтік опцияның барлық ішкі түрлері үшін бірдей негізгі параметрлері**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның атауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">hint</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның сипаттамасы бар кеңес</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның түрін анықтайды. `boolean` мәнін көрсетиңіз</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Тарифтік опцияның ішкі түрін баптауға арналған параметрлер**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Константа-опцияға арналған параметр**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">const</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Константа-тарифтік опцияның мәнін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Ауыстырғыш-опцияға арналған параметр**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның әдепкі мәнін анықтайды.

<warn>



Егер `boolean` ауыстырғышы үшін `default` параметрі орнатылмаса, әдепкі мән `false` болады.

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

`boolean` түріндегі тарифтік опцияны ақылы ету үшін оның құнын [billing секциясы](#iboption_billing) секциясында сипаттаңыз.

### Деректер көзі түріндегі тарифтік опцияға арналған schema секциясы {params[anchor=iboption_option_datasource]}

`datasource` түріндегі тарифтік опцияның параметрлері [9 кестесінде](#pic_option_datasource) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="pic_option_datasource" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">9 кесте — Деректер көзі түріндегі тарифтік опцияға арналған schema секциясы</div>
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
<th class="tableblock halign-left valign-top">Аты</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Пішімі</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияның аты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">hint</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опцияны сипаттайтын кеңес</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`datasource` секциясымен бірге тарифтік опцияны бұлт платформасының нысандарымен байланысты опция ретінде анықтайды.

`string` мәнін көрсету керек</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әдепкі мәнді анықтайды.

Тек `datasource` түрлері үшін орнатуға болады:

* `az`.
* `volume_type`.

`az` үшін мүмкін мәндер (Мәскеу өңірі):

* `ms1`.
* `gz1`.

`volume_type` үшін мүмкін мәндер:

* `ceph-ssd` — SSD типті диск.
* `ceph-hdd` — HDD типті диск.
* `high-iops` — High-IOPS SSD типті диск (жоғары өнімділікті SSD)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">tag</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тег. Бірнеше опцияны бір-бірімен байланыстыруға мүмкіндік береді.

Дискті сипаттау үшін қолданылады (толығырақ — [Дискті тарифтік опциялар файлдары арқылы сипаттау](../ibopt_fill_in#IBoption_fill_in_volume) бөлімінде)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`type` параметрімен бірге тарифтік опцияны бұлт платформасының нысандарымен байланысты опция ретінде анықтайтын секция.

Секция бұлт платформасының нақты нысан түрін сипаттайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**`datasource` секциясының параметрлері**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бұлт платформасының нысан түрін анықтайтын параметр.

Мүмкін мәндер:

* `flavor` — бұлт платформасының пайдаланушы жобасында қолжетімді ВМ типтері.
* `az` — бұлт платформасының қолжетімділік аймақтары.
* `network` — бұлт платформасының жобасында қолжетімді желілер.
* `subnet` — бұлт платформасының жобасында қолжетімді ішкі желілер.
* `volume_type` — диск типі.

Пайдаланушыға көрсетілген типке сәйкес келетін мәндер тізімі фильтрлер ескеріле отырып көрсетіледі (фильтрлер `datasource.filter` секциясында орнатылады). Осы мәндердің ішінен пайдаланушы біреуін таңдауы қажет</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Секцияны тек `datasource` түрлері үшін орнатуға болады:

* `flavor`
* `network`
* `volume_type`

ВМ, желі немесе диск типі үшін фильтрлерді анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**ВМ типі `datasource.filter` үшін фильтрлер**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter.vcpus</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ процессоры (CPU) үшін фильтрлерді анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[ВМ арналған CPU және RAM шектеулері](#tab_CPU_RAM) кестесінде келтірілген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter.ram</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ жадысы (RAM) үшін фильтрлерді анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[ВМ арналған CPU және RAM шектеулері](#tab_CPU_RAM) кестесінде келтірілген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Желі типі `datasource.filter` үшін фильтрлер**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter.kind</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Желі типі бойынша фильтрлерді анықтайды.

Мүмкін мәндер:

* `external` — тек сыртқы желілер.
* `internal` — тек ішкі желілер.
* `all` — барлық желілер</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тізім</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter.shared</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Желіні бірлесіп пайдалану бойынша фильтрлерді анықтайды.

Мүмкін мәндер:

* `true` — желі барлық жобалар пайдалануына қолжетімді.
* `false` — желі тек пайдаланушы жобасында қолжетімді.

Әдепкі мәні: `false`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тізім</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Диск типі `datasource.filter` үшін фильтрлер**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter.disk_class.enum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск типі бойынша фильтрлерді анықтайды.

Мүмкін мәндер:

* `ssd` — SSD типті диск.
* `hdd` — HDD типті диск.
* `high_iops_disk` — High-IOPS SSD типті диск (жоғары өнімділікті SSD)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тізім</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter.name.enum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск аты бойынша фильтрлерді анықтайды.

Мүмкін мәндер:

* `ceph-ssd` — SSD типті диск.
* `ceph-hdd` — HDD типті диск.
* `high-iops` — High-IOPS SSD типті диск (жоғары өнімділікті SSD)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тізім</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

ВМ арналған CPU және RAM шектеулері [10 кестесінде](#tab_CPU_RAM) келтірілген параметрлер көмегімен орнатылады.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_CPU_RAM" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">10 кесте — ВМ арналған CPU және RAM шектеулері</div>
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
<th class="tableblock halign-left valign-top">Аты</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Пішімі</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">minimum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Осы параметр қай секцияда орнатылғанына қарай CPU немесе RAM үшін ең аз мәнді анықтайды.

RAM үшін мән МБ бірлігінде көрсетіледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0 және &#8656;  `maximum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">maximum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Осы параметр қай секцияда орнатылғанына қарай CPU немесе RAM үшін ең үлкен мәнді анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0 және >= `minimum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>