# Файл plan.yaml {params[number=1;position=prefix;anchor=ibplan]}

В файле `plans/<PLAN_NAME>/plan.yaml` описываются параметры конкретного тарифного плана. После загрузки сервисного пакета и публикации сервиса тарифный план будет доступен в открытых пространствах имен магазина (`namespace_public`), указанных в сервисном ключе (подробнее — в разделе [Загрузка image-based приложения в магазин](../../ibservice_upload)).

В файле `plans/<PLAN_NAME>/plan.yaml` укажите параметры и секции, приведенные в [таблице 1](#tab_plan_param).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_plan_param" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Параметры файла plans/<PLAN_NAME>/plan.yaml</div>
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
<th class="tableblock halign-left valign-top"> Имя</th>
<th class="tableblock halign-left valign-top"> Описание</th>
<th class="tableblock halign-left valign-top"> Формат</th>
<th class="tableblock halign-left valign-top"> Обязательный</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> id</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Идентификатор тарифного плана UUID4 (ID), сформированный с помощью генератора UUID4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> string (UUID4)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> revision</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Ревизия тарифного плана. Сочетание ревизии и ID тарифного плана определяет его уникальность в сервисе. Остальные параметры описывают характеристики конкретной ревизии тарифного плана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Техническое имя тарифного плана, которое не отображается в интерфейсе магазина. Должно быть указано латинскими буквами с использованием знака нижнего подчеркивания вместо пробелов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Имя тарифного плана, которое отображается в интерфейсе магазина</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> free</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Определяет, бесплатный этот тарифный план или нет</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> billing</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Определяет стоимость тарифного плана без учета платных тарифных опций (подробнее — в разделе [Секция billing тарифного плана](#plan_billing))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> parameters_patch</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Позволяет переопределить параметры тарифных опций для конкретного плана (подробнее — в разделе [Секция parameters_patch](#plan_options))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> resource_usages</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Содержит список постоплатных тарифных опций</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Да — для плана с постоплатными опциями</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<err>



Сочетание ID и ревизии тарифного плана должно быть уникальным в рамках сервиса. Если план с такими же идентификатором и ревизией уже существует в этом сервисе, то тарифный план не будет обновлен.

</err>

<warn>



В рамках одного тарифного плана допускаются опции одного типа тарификации: тарифный план с предоплатными опциями или тарифный план с постоплатными опциями.

</warn>

Примеры файлов `plans/<PLAN_NAME>/plan.yaml` приведены в разделе [Примеры файлов plan.yaml](#ibexample_plan).

## Секция billing тарифного плана {params[number=1.1;position=prefix;anchor=plan_billing]}

Для стоимости тарифного плана поддерживается только предоплатный тип тарификации (подробнее — в разделе [Тарификация](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing)).

Чтобы описать стоимость тарифного плана ([рисунок 1](#pic_plan_billing)), в файле `plans/<PLAN_NAME>/plan.yaml` укажите секцию `billing` и задайте параметры, приведенные в [таблице 2](#tab_plan_billing).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_plan_billing" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 2 — Параметры секции billing</div>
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
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
<th class="tableblock halign-left valign-top">Значение по умолчанию</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">cost</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет стоимость тарифного плана за отчетный период без учета платных тарифных опций.

Если план бесплатный, укажите `0`. Стоимость задается в валюте страны, где развернут магазин</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
—</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">refundable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет, возвращать или нет на бонусный счет проекта денежные средства за оставшиеся дни расчетного периода, если пользователь изменил тарифный план или удалил инстанс сервиса.

Параметр влияет на дату списания оплаты за сервис, когда пользователь изменяет тарифный план (редактирует тарифные опции или переходит на новый):

* Если значение равно `true`, дата не изменяется.
* Если значение равно `false`, дата обновляется до даты изменения тарифного плана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`true`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">billing_cycle_flat</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет длительность отчетного периода для тарификации.

Формат записи: `<КОЛИЧЕСТВО_МЕСЯЦЕВ> mons <КОЛИЧЕСТВО_ДНЕЙ> days`. Например, `1 mons 15 days`, `30 days`.

<info>



Количество дней в месяце `mons` рассчитывается на основе календарного значения. Поэтому периоды `1 mons 0 days` и `0 mons 31 days` не равны между собой.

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
<div class="pp-caption pp-caption--left pp-caption--above">Пример заполнения секции `billing`</div>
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
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 1 — Стоимость тарифного плана</div>
</div>

<warn>



Стоимость использования вычислительных ресурсов облачной платформы в стоимость тарифного плана сервиса не входит.

</warn>

К стоимости плана можно добавить платные тарифные опции. Для этого опишите их стоимость в YAML-файлах (подробнее — в разделе [Заполнение YAML-файлов тарифных опций](../ibopt_fill_in#IB_option_fill_in)).

<info>



Чтобы эффективно использовать бонусы, выдаваемые для тестирования и отладки сервиса в магазине (подробнее — в разделе [Загрузка сервисного пакета в магазин](../../ibservice_upload/ibservice_upload_package#ibservice_upload_package)), укажите тестовую стоимость тарифного плана и его опций.

</info>

## Секция parameters_patch {params[number=1.2;position=prefix;anchor=plan_options]}

Чтобы для конкретного тарифного плана переопределить параметры тарифных опций или добавить новые, не заданные в YAML-файлах:

1. В файле `plans/<PLAN_NAME>/plan.yaml` укажите:

   * Секцию `parameters_patch`.
   * Внутри `parameters_patch` — имена YAML-файлов тарифных опций.

1. Задайте значения параметров тарифных опций. Имена параметров укажите с путем до корневой секции. Имя параметра и имена его родительских секций разделите между собой точкой.

   Возможные параметры в зависимости от типа тарифной опции приведены в разделе [YAML-файл тарифной опции](../iboption).

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Пример переопределения параметров тарифных опций</div>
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

   Значения параметров, указанные в YAML-файле тарифной опции, не будут применяться в тарифном плане.

Чтобы переопределить секцию тарифной опции полностью:

1. В файле `plans/<PLAN_NAME>/plan.yaml` укажите:

   * Секцию `parameters_patch`.
   * Внутри `parameters_patch` — секцию тарифной опции. Например, `billing`.

1. Задайте параметры секции (подробнее — в разделе [YAML-файл тарифной опции](../iboption)).

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Пример переопределения секции `billing` тарифной опции</div>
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

   Параметры, указанные для этой секции в YAML-файле тарифной опции, не будут применяться в тарифном плане.

<warn>



Одновременное переопределение секции полностью и отдельного параметра из этой секции запрещено.

</warn>

<info>



Если в тарифных планах используются опции, которые сильно отличаются друг от друга, то рекомендуется описать каждую опцию отдельным YAML-файлом в директории `parameters`. Не рекомендуется описывать одну опцию и переопределять большинство ее параметров в рамках тарифных планов.

</info>

## Примеры файлов plan.yaml {params[number=1.3;position=prefix;anchor=ibexample_plan]}

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример тарифного плана с переопределением параметров тарифных опций</div>
<div class="pp-caption-block__content">

```yaml
id: b2b42648-XXXX-b4cddbf010b2
revision: v. 1.0
name: basic
description: Базовый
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
<div class="pp-caption pp-caption--left pp-caption--above">Пример тарифного плана с постоплатной тарифной опцией</div>
<div class="pp-caption-block__content">

```yaml
id: 3aa541d8-XXXX-6dbf542b3f90
revision: v. 1.1
name: postpaid
description: Постоплатный
free: true

billing:
  cost: 0

resource_usages:
  - storage
```

</div>
</div>
