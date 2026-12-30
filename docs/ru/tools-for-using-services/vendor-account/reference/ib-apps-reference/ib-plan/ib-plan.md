Конфигурационный файл `plans/<ИМЯ_ПЛАНА>/plan.yaml` содержит следующую информацию:

- [Общие параметры тарифного плана <ИМЯ_ПЛАНА>](#plan_parameters).
- [Секция billing](#plan_billing) с параметрами стоимости тарифного плана `<ИМЯ_ПЛАНА>` без учета платных тарифных опций.
- (Опционально) [Секция parameters_patch](#plan_options), которая выборочно переопределяет параметры тарифных опций для плана `<ИМЯ_ПЛАНА>`.

## Общие параметры тарифного плана {params[anchor=plan_parameters]}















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
<td class="tableblock halign-left valign-top"><p class="tableblock"> `id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Идентификатор тарифного плана UUID4 (ID), сформированный с помощью генератора UUID4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `string (UUID4)`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `revision`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Ревизия тарифного плана. Сочетание ревизии и ID тарифного плана определяет его уникальность в сервисе. Остальные параметры описывают характеристики конкретной ревизии тарифного плана.

<warn>



Если тарифный план с такими же идентификатором и ревизией уже существует в этом сервисе, план не будет обновлен

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `string`, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Техническое имя тарифного плана, которое не отображается в интерфейсе Marketplace. Может содержать только латинские буквы и символ `_`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `string`, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `description`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Имя тарифного плана, которое отображается в интерфейсе Marketplace</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `string`, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `free`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Определяет, является ли тарифный план бесплатным</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `billing`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Секция billing тарифного плана](#plan_billing), определяет стоимость тарифного плана без учета платных тарифных опций</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `parameters_patch`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Секция parameters_patch](#plan_options), выборочно переопределяет параметры тарифных опций для конкретного плана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `resource_usages`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Список постоплатных тарифных опций.

<warn>



Нельзя указать для тарифного плана с предоплатными тарифными опциями

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Да — для плана с постоплатными опциями</p></td>
</tr>
</tbody>
</table>













## Секция billing тарифного плана {params[anchor=plan_billing]}















Параметры секции:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`cost`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Стоимость тарифного плана за отчетный период без учета платных тарифных опций. Задается в валюте страны, где развернут Marketplace.

Для бесплатного тарифного плана — `0`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`float`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`refundable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет, возвращать или нет на бонусный счет проекта денежные средства за оставшиеся дни расчетного периода, если пользователь изменил тарифный план или удалил инстанс сервиса.

Параметр влияет на дату списания оплаты за сервис, когда пользователь изменяет тарифный план (редактирует тарифные опции или переходит на новый):

- Если `true`, дата не изменяется.
- Если `false`, дата обновляется до даты изменения тарифного плана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`true`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`billing_cycle_flat`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Длительность отчетного периода для тарификации.

Формат записи: `<КОЛИЧЕСТВО_МЕСЯЦЕВ> mons <КОЛИЧЕСТВО_ДНЕЙ> days`. Например, `1 mons 15 days`, `30 days`.

<info>



Количество дней в месяце `mons` рассчитывается на основе календарного значения, поэтому периоды `1 mons 0 days` и `0 mons 31 days` не равны между собой.

</info></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`1 mons 0 days`</p></td>
</tr>
</tbody>
</table>

Пример заполнения секции `billing`:

```yaml
billing:
  cost: 2000
  refundable: true
  billing_cycle_flat: 1 mons 0 days
```












Ниже показано, как в мастере конфигурации тарифного плана отображается стоимость тарифного плана из этого примера.

<img src="/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/assets/plan_billing.png" alt="pic1" class="pp-img--align-left" width="80%" />

## Секция parameters_patch {params[anchor=plan_options]}
















В секции выборочно переопределяются параметры тарифных опций для тарифного плана: отдельные параметры или целые секции описания тарифной опции.

<tabs>
<tablist>
<tab>Переопределение отдельных параметров тарифных опций</tab>
<tab>Переопределение секции тарифной опции целиком</tab>
</tablist>
<tabpanel>



Для каждого переопределяемого параметра указывается его имя с путем до корневой секции. Имя параметра и имена его родительских секций разделяются точками.

Пример переопределения параметров тарифных опций:

```yaml
parameters_patch:
  users:
    schema.const: 5000
  volume_data_size:
    schema.default: 550
    schema.minimum: 550
```

В этом примере новые значения получают:

- параметр `cost` в секции `schema` тарифной опции `users`;
- параметры `default` и `minimum` в секции `schema` тарифной опции `volume_data_size`.

Возможные параметры в зависимости от типа тарифной опции приведены в разделе [YAML-файл тарифной опции](/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/tariff-options).

</tabpanel>
<tabpanel>



Переопределяемая секция тарифной опции указывается в том же формате, что и в YAML-файле тарифной опции.

Пример переопределения секции `billing` тарифной опции:

```yaml
parameters_patch:
  assemblies_size:
    billing:
      base: 25
      cost: 0
      unit:
        size: 100
```

В этом примере секция `billing` тарифной опции `assemblies_size` целиком заменяется на новую.

</tabpanel>
</tabs>

<warn>


Одновременное переопределение секции целиком и отдельного параметра из этой секции запрещено.

</warn>

Значения параметров, указанные в секции `parameters_patch`, имеют приоритет над значениями из YAML-файлов тарифных опций.

Если в тарифных планах используются опции, которые сильно отличаются друг от друга:

- Рекомендуется описать каждую опцию отдельным YAML-файлом в директории `parameters`.
- Не рекомендуется описывать одну тарифную опцию для всех тарифных планов и переопределять большинство ее параметров в разных тарифных планах.











## Примеры файлов plan.yaml {params[anchor=ibexample_plan]}

Пример тарифного плана с переопределением параметров тарифных опций:

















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










Пример бесплатного тарифного плана с постоплатной тарифной опцией:


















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







