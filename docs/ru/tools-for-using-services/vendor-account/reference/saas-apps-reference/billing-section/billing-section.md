Секция `billing` в [JSON-файле конфигурации сервиса](../../../instructions/manage-saas-apps/saas-add#service_config) содержит следующую информацию:

* Стоимость тарифного плана.
* Длительность отчетного периода для тарификации.
* Периодичность, с которой Marketplace запрашивает у брокера отчеты об использовании ресурсов.
* Порядок действий с неиспользованными бонусами.
* Шаг изменения для тарифных опций типа `integer`.
* Стоимость тарифных опций плана. Поддерживаются следующие типы платных тарифных опций:

  * Числовой (`integer`, `number`). Поддерживается предоплатная и постоплатная тарификация.
  * Логический (`boolean`). Поддерживается предоплатная тарификация.

Подробнее о типах тарификации — в разделе [Тарификация](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing).

<warn>



В тарифном плане нельзя одновременно использовать и предоплатные, и постоплатные опции. Постоплатные тарифные опции могут быть только в бесплатном тарифном плане.

</warn>

Применяемый тип тарификации зависит от того, где в [секции schemas](../schemas-section) описаны тарифные опции:

* Если опции описаны в секциях `service_instance.create` и `service_instance.update`, применяется предоплатная тарификация.
* Если опции описаны в секции `service_instance.resource_usages`, применяется постоплатная тарификация.

Секция `billing` имеет следующую структуру:

```json
"billing": {
            "cost": <СТОИМОСТЬ>,
            "billing_cycle_flat": <ОТЧЕТНЫЙ_ПЕРИОД>,
            "billing_cycle_step": <ПЕРИОДИЧНОСТЬ_ПРОВЕРКИ>,
            "refundable": <ПОДЛЕЖИТ_ВОЗВРАТУ>,
            "options": {
              "<ИМЯ_ОПЦИИ>": {
                <БИЛЛИНГ_ОПЦИИ>
                },
              ...
              }
            }
```

Здесь:

* `<СТОИМОСТЬ>` — стоимость плана за отчетный период без учета платных тарифных опций. Задается в валюте страны, где развернут Marketplace. Если план бесплатный, указывается значение `0`. Поддерживается только предоплатная тарификация.

* (Опционально) `<ОТЧЕТНЫЙ_ПЕРИОД>` — длительность отчетного периода для тарификации. Можно задать только для предоплатного тарифного плана.

  Задается в формате: `<КОЛИЧЕСТВО_МЕСЯЦЕВ> mons <КОЛИЧЕСТВО_ДНЕЙ> days`. Например, `1 mons 15 days` или `30 days`. Количество дней в месяце `mons` рассчитывается по календарю, поэтому периоды `1 mons 0 days` и `0 mons 31 days` не равны между собой.

* (Опционально) `<ПЕРИОДИЧНОСТЬ_ПРОВЕРКИ>` — длительность периода, с которым Marketplace проверяет, есть ли в брокере необработанные отчеты. Подробнее — в разделе [Тарификация](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing). Можно задать только для тарифного плана с постоплатными тарифными опциями.

  Задается в формате: `<КОЛИЧЕСТВО_МЕСЯЦЕВ> mons <КОЛИЧЕСТВО_ДНЕЙ> days`. Например, `1 mons 15 days` или `30 days`. Количество дней в месяце `mons` рассчитывается по календарю, поэтому периоды `1 mons 0 days` и `0 mons 31 days` не равны между собой.

* (Опционально) `<ПОДЛЕЖИТ_ВОЗВРАТУ>` — возвращать или нет на бонусный счет проекта денежные средства за оставшиеся дни расчетного периода, если пользователь изменил тарифный план или удалил инстанс сервиса. Можно указать только для предоплатного тарифного плана. По умолчанию — `true`.

  Параметр влияет на дату списания платы за сервис, когда пользователь изменяет тарифный план (редактирует тарифные опции или переходит на новый):

  * `true` — дата не изменяется.
  * `false` — дата обновляется до даты изменения тарифного плана.

* (Опционально) Секция `options` описывает стоимость платных тарифных опций.
  * `<ИМЯ_ОПЦИИ>` — имя тарифной опции в JSON-файле конфигурации сервиса.
  * `<БИЛЛИНГ_ОПЦИИ>` — стоимость тарифной опции и параметры шага изменения для опции типа `integer`. Сама тарифная опция (тип, настройки значения) описывается в [секции schemas](../schemas-section).

Параметры секции `<БИЛЛИНГ_ОПЦИИ>` зависят от типа опции:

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
<td class="tableblock halign-center valign-top" colspan="4"><p class="tableblock">**Предоплатная опция типа `integer` с шагом изменения**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`base`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет стандартное значение тарифной опции, входящее в стоимость тарифного плана.

Стандартное значение — это минимальное значение, которое может задать пользователь.

Если параметр не задан, стандартное значение равно `0`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cost`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет стоимость шага, на который можно изменить значение тарифной опции. Если указан `0`, изменение опции бесплатно</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float64, >= 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unit`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет параметры шага изменения опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">Параметры секции `unit`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unit.size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет размер шага, на который можно изменить значение тарифной опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unit.measurement`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет единицы измерения шага, заданного в параметре `unit.size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="4"><p class="tableblock">**Предоплатная опция-переключатель `boolean`**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cost`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет стоимость опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float64, >= 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="4"><p class="tableblock">**Постоплатная опция типа `integer` или `number`**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cost`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет стоимость единицы тарифной опции.

<warn>



Если сбор метрик происходит по [pull-модели](../../../manage-apps/concepts/about#billing_pull), стоимость должна соответствовать значению `price`, [указанному в методе брокера](../../../instructions/manage-saas-apps/saas-add) для передачи отчета в Marketplace.

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float64, >= 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unit`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет параметры шага изменения опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">Параметры секции `unit`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unit.size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет размер шага изменения опции. Значение должно быть равно `1`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unit.measurement`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет единицы измерения опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

<info>



Чтобы эффективно использовать [бонусы](../../../instructions/manage-saas-apps/saas-add#saas_test_marketplace), выдаваемые для тестирования и отладки сервиса в Marketplace, до публикации сервиса указывайте тестовую стоимость тарифного плана и его опций.

</info>

### Примеры описания секции billing

<details>
<summary>Пример секции billing с бесплатной тарифной опцией типа integer с шагом изменения</summary>


```json
"billing": {
  "cost": 2000,  // Стоимость тарифного плана
  "options": {
    "quantity": { // Имя опции в JSON-файле
      "base": 25, // Стандартное значение опции
      "cost": 0, // Стоимость шага изменения опции
      "unit": {
        "size": 100 // Шаг изменения опции
      }
    }
  }
}
```

Ниже показано, как стоимость тарифного плана и опция из этого примера отображаются в мастере конфигурации тарифного плана. Название опции, отображаемое в мастере, задается параметром `<ИМЯ_ОПЦИИ>.description` в секции `schemas`. В этом примере `quantity.description` имеет значение `Объем загружаемых сборок`.

* В настройках тарифного плана для опции выбрано стандартное значение:

  <img src="../assets/Option_int_with_user_step_prepayed4.png" alt="" class="pp-img--align-left" width="90%" />

* В настройках тарифного плана значение опции увеличено на 2 шага по сравнению со стандартным:

  <img src="../assets/Option_int_with_user_step_free_SaaS1.png" alt="" class="pp-img--align-left" width="90%" />

  Стоимость плана не изменилась, так как опция бесплатная.
</details>

<details>
<summary>Пример секции billing с предоплатной тарифной опцией типа integer с шагом изменения</summary>


```json
"billing": {
  "cost": 2000, // Стоимость тарифного плана
  "options": {
    "quantity": { // Имя опции в JSON-файле
      "base": 25, // Стандартное значение опции
      "cost": 150, // Стоимость шага изменения опции
      "unit": {
        "size": 100 // Шаг изменения опции
      }
    }
  }
}
```

Ниже показано, как стоимость тарифного плана и опция из этого примера отображаются в мастере конфигурации тарифного плана. Название опции, отображаемое в мастере, задается параметром `<ИМЯ_ОПЦИИ>.description` в секции `schemas`. В этом примере `quantity.description` имеет значение `Объем загружаемых сборок`.

* В настройках тарифного плана для опции выбрано стандартное значение:

  <img src="../assets/Option_int_with_user_step_prepayed4.png" alt="" class="pp-img--align-left" width="90%" />

* В настройках тарифного плана значение предоплатной опции увеличено на 1 шаг по сравнению со стандартным:

  <img src="../assets/Option_int_with_user_step_prepayed1.png" alt="" class="pp-img--align-left" width="90%" />

  Стоимость плана увеличилась на цену шага предоплатной опции.
</details>

<details>
<summary>Пример секции billing с предоплатной тарифной опцией-переключателем boolean</summary>


```json
"billing": {
  "cost": 2000, // Стоимость тарифного плана
  "options": {
    "notifications": { // Имя опции в JSON-файле
      "cost": 50 // Стоимость опции
    }
  }
}
```

Ниже показано, как стоимость тарифного плана и опция из этого примера отображаются в мастере конфигурации тарифного плана. Название опции, отображаемое в мастере, задается параметром `<ИМЯ_ОПЦИИ>.description` в секции `schemas`. В этом примере `notifications.description` имеет значение `Уведомления о новых отчетах`.

<img src="../assets/option_bool_paid.png" alt="" class="pp-img--align-left" width="90%" />
</details>

<details>
<summary>Пример секции billing с постоплатной числовой тарифной опцией</summary>


```json
"billing": {
  "cost": 0, // Стоимость тарифного плана
  "options": {
    "storage": { // Имя опции в JSON-файле
      "cost": 7,
      "unit": {
      "size": 1,
      "measurement": "ГБ"
      }
    }
  }
}
```

В приведенном примере тарифный план бесплатный, единица постоплатной тарифной опции `storage` составляет 1 ГБ и стоит 7 денежных единиц.

Вид мастера конфигурации тарифного плана приведен на рисунке. Название опции, отображаемое в мастере, задается параметром `<ИМЯ_ОПЦИИ>.description` в секции `schemas`. В этом примере `storage.description` имеет значение `Хранение в ДЦ Киберпротект для продуктов Кибер Бэкап Облачный`.

<img src="../assets/Option_postpayed_billing.png" alt="" class="pp-img--align-left" width="70%" />
</details>
