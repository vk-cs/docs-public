## Структура {params[anchor=iboption_structure]}

<warn>



Имя YAML-файла постоплатной тарифной опции должно соответствовать значению `param` в API-запросе на передачу метрик (подробнее — в разделе [Push-модель постоплатной тарификации](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#billing_push)).

</warn>

Тарифная опция описывается параметрами и секциями, приведенными в [таблице 1](#tab_top_level_options).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_top_level_options" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Параметры и секции для описания тарифной опции</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 22.2222%;">
<col style="width: 55.5555%;">
<col style="width: 22.2223%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">actions</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Параметр определяет способ тарификации опции (подробнее — в разделе [Тарификация](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing)). Возможные значения:

* Для бесплатной или предоплатной тарификации укажите одно или оба значения:

   * `create` — опция будет активна при подключении сервиса.
   * `update` — опция будет активна при обновлении тарифного плана.

   Если опция активна, пользователь сможет изменить ее значение.
* Для постоплатной тарификации укажите значение `resource_usages`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">schema</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Секция определяет:

* Тип тарифной опции.
* Имя и описание тарифной опции ([рисунок 1](#pic_tariff_option)).
* Настройки значения тарифной опции.

Параметры секции приведены в разделе [Секция schema](#iboption_schema)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">billing</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Секция определяет:

* Стоимость тарифной опции.
* Пользовательский шаг изменения для тарифной опции типа `integer`.

Параметры секции приведены в разделе [Секция billing](#iboption_billing)</p></td>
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
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 1 — Тарифная опция</div>
</div>

Примеры описания разных типов тарифных опций приведены в разделе [Заполнение YAML-файлов тарифных опций](../ibopt_fill_in#IB_option_fill_in).

## Секция billing {params[anchor=iboption_billing]}

Платными тарифными опциями могут быть опции следующих типов:

* Числовой (`integer`, `number`). Поддерживается предоплатная и постоплатная тарификация.
* Логический (`boolean`). Поддерживается предоплатная тарификация.

Подробнее о типах тарификации — в разделе [Тарификация](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing).

В зависимости от типа тарификации и типа опции в секции `billing` укажите параметры и дочерние секции, приведенные в [таблице 2](#tab_billing_integer), [таблице 3](#tab_billing_boolean), [таблице 4](#tab_billing_number).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_billing_integer" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 2 — Параметры секции billing для предоплатной опции типа integer с шагом изменения</div>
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
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">base</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет стандартное значение тарифной опции, входящее в стоимость тарифного плана.

Стандартное значение — это минимальное значение, которое может задать пользователь.

Если параметр не задан, то стандартное значение тарифной опции автоматически будет равно `0`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">cost</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет стоимость шага, на который можно изменить значение тарифной опции.

Если изменение опции бесплатно, то укажите `0`. Параметры шага определяются в секции `unit`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float64, >= 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет параметры шага изменения опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">Параметры секции `unit`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit.size</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет размер шага, на который можно изменить значение тарифной опции.

Значение, указанное в этом параметре, тарифицируется в соответствии со стоимостью, заданной в параметре `billig.cost`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit.measurement</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет единицы измерения шага, заданного в параметре `unit.size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_billing_boolean" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 3 — Параметры секции billing для предоплатной опции-переключателя boolean</div>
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
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">cost</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет стоимость опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float64, >= 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_billing_number" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 4 — Параметры секции billing для постоплатной опции типа integer или number</div>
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
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">cost</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет стоимость единицы тарифной опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float64, >= 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет единицы измерения опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">Параметры секции `unit`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit.size</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шаг тарификации опции. Значение должно быть `1`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit.measurement</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет единицы измерения опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<warn>



Постоплатные тарифные опции могут быть только в бесплатном тарифном плане.

</warn>

## Секция schema {params[anchor=iboption_schema]}

### Секция schema для числовых тарифных опций {params[anchor=iboption_numeric_schemas]}

#### Бесплатная или предоплатная тарифная опция типа integer {params[anchor=iboption_option_integer]}

Подтипы тарифной опции `integer`:

* Константа ([рисунок 2](#pic_tariff_option_integer)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_tariff_option_integer" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_int_const.png" alt="pic1" class="pp-img--align-left" width="40%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Рисунок 2 — Тарифная опция-константа типа integer</div>
   </div>
* С выбором значения из списка ([рисунок 3](#pic_tariff_option_select)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_tariff_option_select" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_int_enum.png" alt="pic1" class="pp-img--align-left" width="60%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Рисунок 3 — Тарифная опция типа integer c выбором значения из списка</div>
   </div>
* С шагом изменения ([рисунок 4](#pic_tariff_option_step), [рисунок 5](#pic_tariff_option_step_plus)).

   По умолчанию шаг изменения опции равен 1. Изменить размер шага, а также сделать его платным можно в секции [Секция billing](#iboption_billing).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_tariff_option_step" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_int_with_step.png" alt="pic1" class="pp-img--align-left" width="35%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Рисунок 4 — Тарифная опция типа integer с шагом изменения</div>
   </div>

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_tariff_option_step_plus" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_int_with_step1.png" alt="pic1" class="pp-img--align-left" width="40%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Рисунок 5 — Тарифная опция типа integer с шагом изменения, значение увеличено на шаг изменения</div>
   </div>

Параметры для бесплатной или предоплатной тарифной опции типа `integer` приведены в [таблице 5](#tab_tariff_option_integer). Стоимость опции описывается в секции [Секция billing](#iboption_billing).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_tariff_option_integer" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 5 — Секция schema для тарифной опции типа integer</div>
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
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Основные параметры тарифной опции, одинаковые для всех подтипов**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">hint</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Подсказка с описанием тарифной опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет тип тарифной опции. Укажите значение `integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Параметры, чтобы настроить подтип тарифной опции**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Параметр для опции-константы**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">const</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет значение тарифной опции-константы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Параметры для опции с выбором значения**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">enum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет список значений, среди которых пользователь сможет выбрать одно</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Список, внутри списка — integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет значение тарифной опции по умолчанию</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Параметры для опции c шагом изменения 1**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет значение тарифной опции по умолчанию.

Если параметр не задан, то значение по умолчанию равно `0`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, >= 0 или `minimum`, &#8656; `maximum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">minimum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет минимальное значение тарифной опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, >= 0 и &#8656; `maximum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">maximum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет максимальное значение тарифной опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0 и >= `minimum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">tag</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тег. Позволяет связать несколько опций между собой.

Используется, чтобы описать диск (подробнее — в разделе [Описание диска с помощью файлов тарифных опций](../ibopt_fill_in#IBoption_fill_in_volume))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Параметры для опции c пользовательским шагом изменения. Шаг изменения настраивается в секции [Секция billing](#iboption_billing)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет значение тарифной опции по умолчанию, рассчитанное относительно стандартного значения (стандартное значение задается в параметре `billing.base`):

* Если задано значение `0`, то значение по умолчанию тарифной опции равно стандартному значению (задано в параметре `billing.base`).
* Если задано значение `n > 0`, то значение по умолчанию тарифной опции складывается из стандартного значения и шага изменения, кратного `n`:

   ```
   billing.base + n * billing.unit.size
   ```</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, >= 0 или `minimum`, &#8656; `maximum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">minimum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет минимальное значение тарифной опции, рассчитанное относительно стандартного значения (стандартное значение задается в параметре `billing.base`) :

* Если задано значение `0`, то минимальное значение тарифной опции равно стандартному значению.
* Если задано значение `n > 0`, то минимальное значение тарифной опции складывается из стандартного значения и шага изменения, кратного `n`:

   ```
   billing.base + n * billing.unit.size
   ```</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, >= 0 и &#8656; `maximum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">maximum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет максимальное значение тарифной опции, рассчитанное относительно стандартного значения (стандартное значение задается в параметре `billing.base`):

* Если задано значение `0`, то максимальное значение тарифной опции равно стандартному значению.
* Если задано значение `n > 0`, то максимальное значение тарифной опции складывается из стандартного значения и шага изменения, кратного `n`:

   ```
   billing.base + n * billing.unit.size
   ```</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0 и >= `minimum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

#### Постоплатная тарифная опция типа integer или number {params[anchor=iboption_option_postpaid]}

Параметры для постоплатной числовой тарифной опции приведены в [таблице 6](#tab_tariff_option_postpaid). Стоимость опции описывается в секции [Секция billing](#iboption_billing).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_tariff_option_postpaid" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 6 — Секция schema для постоплатной опции</div>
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
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">hint</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Подсказка с описанием тарифной опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет тип тарифной опции. Укажите значение `integer` или `number`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

### Секция schema для тарифной опции типа string {params[anchor=iboption_option_string]}

Подтипы тарифной опции `string`:

* Константа ([рисунок 6](#pic_option_string_const)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_string_const" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_string_const.png" alt="pic1" class="pp-img--align-left" width="60%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Рисунок 6 — Тарифная опция-константа типа string</div>
   </div>
* С вводом значения ([рисунок 7](#pic_option_string_input)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_string_input" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_string_input.png" alt="pic1" class="pp-img--align-left" width="45%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Рисунок 7 — Тарифная опция типа string c вводом значения</div>
   </div>
* С выбором значения из списка ([рисунок 8](#pic_option_string_enum)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_string_enum" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_string_enum.png" alt="pic1" class="pp-img--align-left" width="60%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Рисунок 8 — Тарифная опция типа string c выбором значения из списка</div>
   </div>

Параметры для тарифной опции типа `string` приведены в [таблице 7](#tab_option_string).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_option_string" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 7 — Секция schema для тарифной опции типа string</div>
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
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Основные параметры тарифной опции, одинаковые для всех подтипов**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">hint</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Подсказка с описанием тарифной опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет тип тарифной опции. Укажите значение `string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Параметры, чтобы настроить подтип тарифной опции**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Параметр для опции-константы**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">const</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет значение тарифной опции-константы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Параметры для опции c вводом значения**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет значение по умолчанию</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">pattern</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет шаблон, которому должно соответствовать значение тарифной опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">regex</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">minLength</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет минимальное количество символов для значения тарифной опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0 и &#8656; `maxLength`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">maxLength</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет максимальное количество символов для значения тарифной опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0 и >= `minLength`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Параметры для опции с выбором значения из списка**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">enum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет список значений, среди которых пользователь сможет выбрать одно</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Список, внутри списка — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет значение по умолчанию</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

### Секция schema для тарифной опции типа boolean {params[anchor=iboption_option_boolean]}

Подтип тарифной опции `boolean`:

* Константа ([рисунок 9](#pic_option_boolean_const)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_boolean_const" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_bool_const.png" alt="pic1" class="pp-img--align-left" width="35%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Рисунок 9 — Тарифная опция-константа типа boolean</div>
   </div>
* Переключатель ([рисунок 10](#pic_option_boolean)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_boolean" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   <img src="../../../assets/Option_bool.png" alt="pic1" class="pp-img--align-left" width="50%" />
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Рисунок 10 — Переключатель boolean</div>
   </div>

Параметры для тарифной опции типа `boolean` приведены в [таблице 8](#tab_option_boolean).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_option_boolean" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 8 — Секция schema для тарифной опции типа boolean</div>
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
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Основные параметры тарифной опции, одинаковые для всех подтипов**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">hint</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Подсказка с описанием тарифной опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет тип тарифной опции. Укажите значение `boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Параметры, чтобы настроить подтип тарифной опции**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Параметр для опции-константы**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">const</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет значение тарифной опции-константы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Параметр для опции-переключателя**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет значение тарифной опции по умолчанию.

<warn>



Если для переключателя `boolean` не задан параметр `default`, то значение по умолчанию будет равно `false`.

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Чтобы тарифную опцию типа `boolean` сделать платной, опишите ее стоимость в секции [Секция billing](#iboption_billing).

### Секция schema для тарифной опции типа datasource {params[anchor=iboption_option_datasource]}

Параметры для тарифной опции типа `datasource` приведены в [таблице 9](#pic_option_datasource).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="pic_option_datasource" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 9 — Секция schema для тарифной опции типа datasource</div>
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
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">hint</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Подсказка с описанием тарифной опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Совместно с секцией `datasource` определяет тарифную опцию как опцию, связанную с сущностями облачной платформы.

Укажите значение `string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">default</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет значение по умолчанию.

Может быть задан только для типов `datasource`:

* `az`.
* `volume_type`.

Возможные значения для `az` (регион Москва):

* `ms1`.
* `gz1`.

Возможные значения для `volume_type`:

* `ceph-ssd` — диск типа SSD.
* `ceph-hdd` — диск типа HDD.
* `high-iops` — диск типа High-IOPS SSD (SSD с повышенной производительностью)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">tag</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тег. Позволяет связать несколько опций между собой.

Используется, чтобы описать диск (подробнее — в разделе [Описание диска с помощью файлов тарифных опций](../ibopt_fill_in#IBoption_fill_in_volume))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Секция, которая совместно с параметром `type` определяет тарифную опцию как опцию, связанную с сущностями облачной платформы.

Секция описывает конкретный тип сущности облачной платформы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Параметры секции `datasource`**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Параметр, определяющий тип сущности облачной платформы.

Возможные значения:

* `flavor` — типы ВМ, доступные в проекте пользователя облачной платформы.
* `az` — зоны доступности облачной платформы.
* `network` — сети, доступные в проекте облачной платформы.
* `subnet` — подсети, доступные в проекте облачной платформы.
* `volume_type` — тип диска.

Пользователю будет отображаться список значений, соответствующий указанному типу с учетом фильтров (фильтры задаются в секции `datasource.filter`). Среди этих значений пользователю нужно будет выбрать одно</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Секция может быть задана только для типов `datasource`:

* `flavor`
* `network`
* `volume_type`

Определяет фильтры для типа ВМ, сети или диска</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Фильтры для типа ВМ `datasource.filter`**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter.vcpus</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет фильтры для CPU ВМ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Приведен в таблице [Ограничения по CPU и RAM для ВМ](#tab_CPU_RAM)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter.ram</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет фильтры для RAM ВМ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Приведен в таблице [Ограничения по CPU и RAM для ВМ](#tab_CPU_RAM)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Фильтры для сети `datasource.filter`**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter.kind</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет фильтры по типу сети.

Возможные значения:

* `external` — только внешние сети.
* `internal` — только внутренние сети.
* `all` — все сети</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Список</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter.shared</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет фильтры по совместному использованию сети.

Возможные значения:

* `true` — сеть доступна для использования всеми проектами.
* `false` — сеть доступна только в проекте пользователя.

Значение по умолчанию: `false`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Список</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">**Фильтры для типа диска `datasource.filter`**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter.disk_class.enum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет фильтры по типу диска.

Возможные значения:

* `ssd` — диск типа SSD.
* `hdd` — диск типа HDD.
* `high_iops_disk` — диск типа High-IOPS SSD (SSD с повышенной производительностью)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Список</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">datasource.filter.name.enum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет фильтры по имени диска.

Возможные значения:

* `ceph-ssd` — диск типа SSD.
* `ceph-hdd` — диск типа HDD.
* `high-iops` — диск типа High-IOPS SSD (SSD с повышенной производительностью)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Список</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Ограничения по CPU и RAM для ВМ задаются с помощью параметров, приведенных в [таблице 10](#tab_CPU_RAM).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_CPU_RAM" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 10 — Ограничения по CPU и RAM для ВМ</div>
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
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">minimum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет минимальное значение для CPU или RAM — в зависимости от того, в какой секции этот параметр задан.

Для RAM значение указывается в МБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0 и &#8656;  `maximum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">maximum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет максимальное значение для CPU или RAM — в зависимости от того, в какой секции этот параметр задан</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0 и >= `minimum`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>
