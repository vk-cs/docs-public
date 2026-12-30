## Структура {params[anchor=saas_plan_structure]}

В секции `plans` опишите тарифные планы сервиса по следующей структуре:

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

Здесь:

* `<PLAN_PARAMETERS>` — параметры плана (подробнее — в разделе [Параметры тарифного плана](#saas_plan_param)).
* Секция `display` — описывает мастер конфигурации конкретного тарифного плана (подробнее — в разделе [Секция display](#saas_plan_display)).
* Секция `billing` — описывает стоимость плана и его опций (подробнее — в разделе [Секция billing](#saas_plan_billing)).
* Секция `schemas` — описывает тарифные опции плана (подробнее — в разделе [Секция schemas](#saas_plan_schema)).

## Параметры тарифного плана {params[anchor=saas_plan_param]}

Для тарифного плана укажите параметры, приведенные в [таблице 2](#tab_plan_params).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_plan_params" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Параметры тарифного плана</div>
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
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
<th class="tableblock halign-left valign-top">Значение по умолчанию</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">id</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Идентификатор тарифного плана UUID4 (ID), сформированный с помощью генератора UUID4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string (UUID4)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">revision</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Ревизия тарифного плана. Сочетание ревизии и ID тарифного плана определяет его уникальность в сервисе. Остальные параметры описывают характеристики конкретной ревизии тарифного плана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Техническое имя тарифного плана, которое не отображается в интерфейсе магазина. Должно быть указано латинскими буквами с использованием знака нижнего подчеркивания вместо пробелов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Имя тарифного плана, которое отображается в интерфейсе магазина</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">free</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет, бесплатный тарифный план или нет</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">plan_updateable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет, может ли пользователь переходить с одного тарифного плана на другой без удаления сервиса.

Переопределяет значение, заданное в одноименном параметре сервиса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">metadata</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет тестовые и открытые пространства имен магазина, в которых тарифный план будет доступен.

Тестовые пространства имен задаются в ключе `test_ns`.

Открытые пространства имен задаются в ключе `prod_ns`.

Чтобы получить имена пространств имен, отправьте письмо на [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com).

Если пространства имен не заданы, то будут использованы значения, указанные в одноименном параметре сервиса (подробнее — в разделе [Параметры сервиса](../saas_param#saas_param))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">map, ключи — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<err>



Сочетание ID и ревизии тарифного плана должно быть уникальным в рамках сервиса. Если план с такими же идентификатором и ревизией уже существует в этом сервисе, то тарифный план не будет обновлен.

</err>

## Секция display {params[anchor=saas_plan_display]}

В секции `display` опишите мастер конфигурации тарифного плана (подробнее — в разделе [Мастер конфигурации тарифного плана](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_wizard)) по следующей структуре:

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

Здесь:

* Секция `pages` — описывает страницы мастера конфигурации тарифного плана. Может быть пустой.
* `<PAGE_PARAMETERS>` — параметры одной страницы.
* Секция `groups` — описывает группы тарифных опций в рамках одной страницы.
* `<GROUP_PARAMETERS>` — параметры группы тарифных опций.
* Секция `parameters` — определяет тарифные опции в рамках одной группы.

   <warn>

   

   Одна и та же тарифная опция может быть указана только в одной группе.

   

   </warn>
* `<OPTION_PARAMETERS>` — параметры тарифных опций.

В секции `display` описываются все страницы мастера конфигурации тарифного плана, кроме первой и последней. Максимальное количество страниц — 5.

Параметры страниц, групп и тарифных опций в группах одинаковые и приведены в [таблице 2](#tab_plan_params).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_plan_params" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 2 — Параметры страниц, групп и тарифных опций для мастера конфигурации тарифного плана</div>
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
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Имя страницы, группы или тарифной опции в JSON-файле.

<warn>



В интерфейсе магазина тарифные опции будут отображаться с именами, заданными в параметре `description` этих опций (секция `plans.schemas`).

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string.

Имя страницы — до 32 символов.

Имя группы — до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">index</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Порядковый номер страницы, группы на странице или тарифной опции в группе</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Мастер конфигурации тарифного плана, приведенный на [рисунке 1](#pic_wizard_saas), соответствует следующему содержимому секции `display`:

```json
"display": {
  "pages": [
    {
      "name": "Настройки", // Имя страницы
      "index": 0,
      "groups": [
        {
          "name": "", // Имя группы
          "index": 0,
          "parameters": [
            {
              "name": "api_requests_daily_limit", // Имя тарифной опции в JSON-файле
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
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 1 — Мастер конфигурации тарифного плана</div>
</div>

По умолчанию в мастере конфигурации тарифного плана отображаются и настраиваются все группы тарифных опций `groups`. Чтобы группа отображалась только при определенных условиях, используйте конструкцию `when`. Описание конструкции приведено в разделе [Конструкция when](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/ib_display#IBdisplay_when).

<warn>



Брокер должен поддерживать создание инстанса сервиса с учетом условий, заданных в конструкциях `when`.

</warn>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Структура `when` в формате JSON</div>
<div class="pp-caption-block__content">

```json
{
  "when": {
    "in": { // Или "not_in"
      "key": {
        "param": "<OPTION>" // Или "const": "<VALUE>"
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

Здесь:

* `<OPTION>` — имя тарифной опции в JSON-файле.
* `<VALUE>` — значение константы.

Конструкция `when` в секции `pages` используется таким же образом, как в image-based приложениях (подробнее — в разделе [В массиве pages](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/ib_display#IBdisplay_when_in_pages)).

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример использования конструкции when в секции `pages`</div>
<div class="pp-caption-block__content">

```json
{
  "pages": [
    {
      "name": "Настройки бекапа", // Имя страницы
      "groups": [
        {
          "name": "High-frequency бекап", // Имя группы тарифных опций
          "parameters": [
            {
              "name": "frequency_per_day" // Имя тарифной опции в JSON-файле
            }
          ],
          "when": {
            "in": {
              "key": {
                "param": "backup_method" // Имя тарифной опции в JSON-файле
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

В примере выше настраивается частота создания бекапов для метода high-frequency: если значение тарифной опции `backup_method` равно `high-frequency`, в мастере конфигурации тарифного плана отображать группу `High-frequency бекап` с тарифной опцией `frequency_per_day`.

Тарифная опция `backup_method`:

* Может использоваться в конструкции `when` в других группах.
* Должна быть задана в `parameters` в другой группе.

Тарифная опция `frequency_per_day` не может использоваться в других группах:

* В конструкции `when`, потому что поддерживается один уровень иерархии зависимостей.
* В `parameters`, потому что одна тарифная опция может быть указана только в одной группе.

## Секция billing {params[anchor=saas_plan_billing]}

В секции `billing` указывается:

* Стоимость конкретного тарифного плана.
* Длительность отчетного периода для тарификации.
* Периодичность, с которой Marketplace запрашивает у брокера отчеты об использовании ресурсов.
* Порядок действий с неиспользованными бонусами.
* Пользовательский шаг изменения для тарифных опций типа `integer`.
* Стоимость тарифных опций плана. Платными тарифными опциями могут быть опции следующих типов:

  * Числовой (`integer`, `number`). Поддерживается предоплатная и постоплатная тарификация.
  * Логический (`boolean`). Поддерживается предоплатная тарификация.

Подробнее типы тарификации описаны в разделе [Тарификация](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing).

<warn>



В рамках одного тарифного плана допускаются опции одного типа тарификации: тарифный план с предоплатными опциями или тарифный план с постоплатными опциями.

</warn>

Применяемый способ тарификации определяется местом описания тарифных опций в секции `plans.schemas` (подробнее — в разделе [Секция schemas](#saas_plan_schema)):

* Если опции описаны в секциях `service_instance.create` и `service_instance.update`, применяется предоплатная тарификация.
* Если опции описаны в секции `service_instance.resource_usages`, применяется постоплатная тарификация.

Опишите секцию `billing` по следующей структуре:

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

Здесь:

* Параметр `cost` — определяет стоимость плана за отчетный период `<COST>` без учета платных тарифных опций. Задается в валюте страны, где развернут магазин. Если план бесплатный, указывается `0`. Поддерживается только предоплатная тарификация.
* (Опционально) Параметр `billing_cycle_flat` — определяет длительность отчетного периода для тарификации. Можно указать только для предоплатного тарифного плана. По умолчанию — `1 mons 0 days`.

  Задается в формате: `<КОЛИЧЕСТВО_МЕСЯЦЕВ> mons <КОЛИЧЕСТВО_ДНЕЙ> days`, например: `1 mons 15 days`, `30 days`. Количество дней в месяце `mons` рассчитывается на основе календарного значения, поэтому периоды `1 mons 0 days` и `0 mons 31 days` не равны между собой.

* (Опционально) Параметр `billing_cycle_step` — определяет длительность периода, с которым магазин опрашивает брокера на наличие необработанных отчетов (подробнее — в разделе [Тарификация](../../../concepts/about#xaas_billing)). Можно указать только для тарифного плана с постоплатными тарифными опциями. По умолчанию — `1 mons 0 days`.

  Задается в формате: `<КОЛИЧЕСТВО_МЕСЯЦЕВ> mons <КОЛИЧЕСТВО_ДНЕЙ> days`, например: `1 mons 15 days`, `30 days`. Количество дней в месяце `mons` рассчитывается на основе календарного значения, поэтому периоды `1 mons 0 days` и `0 mons 31 days` не равны между собой.

* (Опционально) Параметр `refundable` — определяет, возвращать или нет на бонусный счет проекта денежные средства за оставшиеся дни расчетного периода, если пользователь изменил тарифный план или удалил инстанс сервиса. Можно указать только для предоплатного тарифного плана. По умолчанию — `true`.

  Параметр влияет на дату списания оплаты за сервис, когда пользователь изменяет тарифный план (редактирует тарифные опции или переходит на новый):

  * Если значение равно `true`, дата не изменяется.
  * Если значение равно `false`, дата обновляется до даты изменения тарифного плана.

* (Опционально) Секция `options` — описывает стоимость платных тарифных опций.

  * `<OPTION>` — имя тарифной опции в JSON-файле.
  * `<OPTION_BILLING>` — стоимость тарифной опции и параметры шага изменения для опции типа `integer`. Сама тарифная опция (тип, настройки значения) описывается в секции [Секция schemas](#saas_plan_schema).

<info>



Чтобы эффективно использовать бонусы, выдаваемые для тестирования и отладки сервиса в магазине (подробнее — в разделе [Тестирование сервиса в магазине](../../saas_upload/saas_upload_testmarketplace#saas_upload_testmarketplace)), укажите тестовую стоимость тарифного плана и его опций.

</info>

### Секция billing с бесплатной тарифной опцией типа integer с пользовательским шагом изменения {params[anchor=option_int_step_free]}

Шаг изменения тарифной опции типа `integer` в `<OPTION_BILLING>` описывается такими же параметрами, как и для image-based приложения (подробнее — в разделе [Секция billing](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_billing)).

Чтобы опция была бесплатной, укажите `0` в параметре `billing.options.<OPTION>.cost`.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания секции `billing` для плана с бесплатной тарифной опцией типа `integer` с шагом изменения</div>
<div class="pp-caption-block__content">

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

</div>
</div>

На рисунках 1, 2, 3 приведено, как будет отображаться в мастере конфигурации тарифного плана стоимость тарифного плана и опция, описанные выше.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_prepayed" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_with_user_step_prepayed4.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 2 — Тарифный план с бесплатной опцией типа integer с шагом изменения (base = 25, size = 100)</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_free" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_with_user_step_free_SaaS.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 3 — Тарифный план с бесплатной опцией типа integer с шагом изменения, значение опции увеличено на 1 шаг (base = 25, size = 100)</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_free1" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_with_user_step_free_SaaS1.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 4 — Тарифный план с бесплатной опцией типа integer с шагом изменения, значение опции увеличено на 2 шага (base = 25, size = 100)</div>
</div>

### Секция billing с предоплатной тарифной опцией типа integer с шагом изменения {params[anchor=option_int_step_prepaid]}

Стоимость и шаг изменения предоплатной тарифной опции типа `integer` в `<OPTION_BILLING>` описывается такими же параметрами, как и для image-based приложения (подробнее — в разделе [Секция billing](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_billing)).

Чтобы опция была предоплатной, укажите стоимость за 1 шаг изменения в параметре `billing.options.<OPTION>.cost`.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания секции `billing` для плана с предоплатной тарифной опцией типа `integer` с шагом изменения</div>
<div class="pp-caption-block__content">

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

</div>
</div>

На рисунках 4, 5, 6 приведено, как будет отображаться в мастере конфигурации тарифного плана стоимость тарифного плана и опция, описанные выше.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_prepayed4" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_with_user_step_prepayed4.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 5 — Тарифный план с предоплатной опцией типа integer с шагом изменения (base = 25, size = 100)</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_prepayed1" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_with_user_step_prepayed1.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 6 — Тарифный план с предоплатной опцией типа integer с шагом изменения, значение опции увеличено на 1 шаг (base = 25, size = 100)</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_prepayed2" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_with_user_step_prepayed2.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 7 — Тарифный план с предоплатной опцией типа integer с шагом изменения, значение опции увеличено на 2 шага (base = 25, size = 100)</div>
</div>

### Секция billing с предоплатной тарифной опцией-переключателем boolean {params[anchor=option_boolean]}

Чтобы опция-переключатель `boolean` была предоплатной, укажите стоимость в параметре `billing.options.<OPTION>.cost`.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания секции `billing` для плана с предоплатной тарифной опцией-переключателем `boolean`</div>
<div class="pp-caption-block__content">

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

</div>
</div>

На [рисунке 8](#pic_option_bool) приведено, как будет отображаться в мастере конфигурации тарифного плана стоимость тарифного плана и опция, описанные выше.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_bool" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/option_bool_paid.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 8 — Тарифный план с предоплатной опцией-переключателем boolean</div>
</div>

### Секция billing с постоплатной числовой тарифной опцией {params[anchor=option_number]}

Стоимость постоплатной опции типа `integer` или `number` в `<OPTION_BILLING>` описывается параметрами, приведенными в [таблице 3](#tab_option_number).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_option_number" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 3 — Параметры числовой постоплатной тарифной опции</div>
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
Определяет стоимость единицы тарифной опции.

<warn>



Если сбор метрик происходит по pull-модели, стоимость должна соответствовать значению `price`, указанному в методе брокера для передачи отчета магазину (подробнее — в разделе [Брокер для SaaS-приложения](../../saas_broker#saas_broker)).

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float64, >= 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет единицы измерения опции</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">Параметры секции `unit`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit.size</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Шаг тарификации опции. Значение должно быть `1`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">unit.measurement</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет единицы измерения опции</p></td>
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

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания секции `billing` для плана с постоплатной тарифной опцией `storage`</div>
<div class="pp-caption-block__content">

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

</div>
</div>

В примере выше тарифный план бесплатный, единица тарифной опции `storage` стоит 7 денежных единиц ([рисунок 9](#pic_option_postpaid)).

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_postpaid" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_postpayed_billing.png" alt="pic1" class="pp-img--align-left" width="70%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 9 — Тарифный план с постоплатной опцией (billing.cost = 7, billing.unit.size = 1)</div>
</div>

## Секция schemas {params[anchor=saas_plan_schema]}

В секции `schemas` опишите тарифные опции конкретного плана (подробнее — в разделе [Типы тарифных опций](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_option_types)) по следующей структуре:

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

Здесь:

* Секция `service_instance` — описывает тарифные опции плана и определяет способ списания денежных средств для платных опций.

   * Секция `service_instance.create` — описывает бесплатные и предоплатные тарифные опции, которые будут активными в мастере конфигурации тарифного плана при подключении сервиса.
   * Секция `service_instance.update` — описывает бесплатные и предоплатные тарифные опции, которые будут активными в мастере конфигурации тарифного плана при обновлении тарифного плана сервиса.
   * Секция `service_instance.resource_usages` — описывает постоплатные тарифные опции.

   <warn>

   

   Все постоплатные тарифные опции должны быть описаны в брокере (подробнее — в разделе [Брокер для SaaS-приложения](../../saas_broker#saas_broker)).

   

   </warn>
* Секция `service_binding` — описывает создание сервисных привязок.

<warn>



В рамках одного тарифного плана могут быть опции только с одним типом тарификации. Могут быть описаны:

* Только секции `service_instance.create` и `service_instance.update` (обе или только одна).
* Или только секция `service_instance.resource_usages`.

</warn>

Все секции внутри `schemas` являются обязательными для объявления в JSON-файле. Секции могут быть пустыми.

Параметры тарифных опций описываются JSON-схемами. Стоимость платных опций, а также шаг изменения для опции типа `integer` описывается в секции `plans.billing.options` (подробнее — в разделе [Секция billing](#saas_plan_billing)).

Для SaaS-приложения поддерживаются все типы тарифных опций, кроме `datasource` (подробнее — в разделе [Типы тарифных опций](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_option_types)). Тарифные опции описываются такими же параметрами, как для image-based приложения (подробнее — в разделе [Секция schema](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_schema)). Стоимость опции описывается в секции [Секция billing](#saas_plan_billing).

Заполнение секции `schema` с примерами отображения разных типов опций в интерфейсе магазина описано в разделе [Заполнение YAML-файлов тарифных опций](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/ibopt_fill_in#IB_option_fill_in).

Примеры описания разных типов опций в формате `JSON` приведены ниже.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания секции `schemas` для бесплатных и предоплатных тарифных опций</div>
<div class="pp-caption-block__content">

```json
"schemas": {
            "service_instance": {
              "create": {
                "parameters": {
                  "$schema": "http://json-schema.org/draft-04/schema#",
                  "type": "object",
                  "properties": {
                    "int_const": {  // Тарифная опция-константа типа integer
                      "type": "integer",
                      "description": "Размер системного диска",
                      "hint": "В ГБ",
                      "const": 20
                    },
                    "int_enum": {  // Тарифная опция типа integer с выбором значения из списка
                      "type": "integer",
                      "description": "Количество серверов в кластере",
                      "enum": [3, 5, 7],
                      "default": 5
                    },
                    "int_step_1": {  // Тарифная опция типа integer с шагом изменения 1
                      "type": "integer",
                      "description": "Количество участников",
                      "hint": "Количество сотрудников компании заказчика, которые могут использовать инфраструктуру тестирования и обрабатывать отчеты от тестировщиков VK Testers.",
                      "default": 20,
                      "minimum": 20
                    },
                    "int_step_user": {  // Тарифная опция типа integer с пользовательским шагом изменения. Параметры шага описываются в секции billing
                      "type": "integer",
                      "description": "Объем загружаемых сборок",
                      "hint": "На платформу можно загружать тестовые сборки приложений для раздачи сотрудникам заказчика и тестировщикам VK Testers. Чем больше хранилище, тем больше версий ваших продуктов можно сохранять на платформе тестирования. Поддерживаемые платформы: iOS, Android, Windows, MacOS, Linux.",
                      "default": 0
                    },
                    "string_const": {  // Тарифная опция-константа типа string
                      "type": "string",
                      "description": "Логин администратора",
                      "const": "admin@example.ru"
                    },
                    "string_input": {  // Тарифная опция типа string с вводом значения
                      "type": "string",
                      "description": "Email администратора",
                      "hint": "Email для выпуска SSL-сертификата"
                    },
                    "string_enum": {  // Тарифная опция типа string с выбором значения из списка
                      "type": "string",
                      "description": "OS тип",
                      "hint": "Операционная система",
                      "enum": ["Ubuntu 20.4", "Windows 8.1", "Windows 10"],
                      "default": "Windows 8.1"
                    },
                    "boolean_const": {  // Тарифная опция-константа типа boolean
                      "type": "boolean",
                      "description": "Premium поддержка",
                      "hint": "Техническая поддержка 24/7",
                      "const": false
                    },
                    "boolean": {  // Тарифная опция-переключатель типа boolean
                      "type": "boolean",
                      "description": "Уведомления об обновлениях",
                      "hint": "Получать ли на почту уведомления о новых версиях сервиса.",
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
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания секции `schemas` для постоплатных тарифных опций</div>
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
                      "description": "Хранение в ДЦ Киберпротект для продуктов Бэкап Облачный",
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



Если сбор метрик происходит по pull-модели, имя опции в JSON-файле должно соответствовать значению `kind`, указанному в методе брокера для передачи отчета магазину (подробнее — в разделе [Брокер для SaaS-приложения](../../saas_broker#saas_broker)).

Если сбор метрик осуществляется по push-модели, имя опции в JSON-файле должно соответствовать значению `param` в API-запросе на передачу метрик (подробнее — в разделе [Push-модель постоплатной тарификации](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#billing_push)).

</warn>
