# Заполнение YAML-файлов тарифных опций {params[number=1;position=prefix;anchor=IB_option_fill_in]}

В файлах `parameters/<OPTION_NAME>.yaml` опишите все тарифные опции (подробнее — в разделе [Типы тарифных опций](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_option_types)), которые будут использоваться хотя бы в одном тарифном плане.

Каждый отдельный YAML-файл соответствует одной тарифной опции. В нем описываются настройки тарифной опции, а для платных опций — стоимость.

Подробное описание параметров, используемых для описания тарифных опций, приведено в разделе [YAML-файл тарифной опции](../iboption).

## Бесплатная тарифная опция-константа типа integer {params[number=1.1;position=prefix;anchor=option_int_const]}

Заполните файл `parameters/<OPTION_NAME>.yaml` следующим образом:

1. Укажите параметр `actions`.
1. В секции `schema` задайте следующие параметры:

   * `description` — имя тарифной опции.
   * `hint` — описание тарифной опции (опционально).
   * `type` — тип тарифной опции. Укажите `integer`.
   * `const` — значение тарифной опции.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания опции-константы типа `integer`, формат `YAML`</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Размер системного диска
  hint: В ГБ
  type: integer
  const: 20
```

</div>
</div>

На [рисунке 1](#pic_option_int_const) приведено, как вышеописанная опция будет отображаться в мастере конфигурации тарифного плана.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_const" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_const_example.png" alt="pic1" class="pp-img--align-left" width="40%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 1 — Тарифная опция-константа типа integer</div>
</div>

## Бесплатная тарифная опция типа integer с выбором значения из списка {params[number=1.2;position=prefix;anchor=option_int_enum]}

Заполните файл `parameters/<OPTION_NAME>.yaml` следующим образом:

1. Укажите параметр `actions`.
1. В секции `schema` задайте следующие параметры:

   * `description` — имя тарифной опции.
   * `hint` — описание тарифной опции (опционально).
   * `type` — тип тарифной опции. Укажите `integer`.
   * `enum` — возможные значения тарифной опции.
   * `default` — значение по умолчанию.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания опции типа `integer` с выбором значения из списка, формат `YAML`</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Количество серверов в кластере
  type: integer
  enum: [3, 5, 7]
  default: 5
```

</div>
</div>

На [рисунке 2](#pic_option_int_enum) приведено, как вышеописанная опция будет отображаться в мастере конфигурации тарифного плана.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_enum" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_enum_example.png" alt="pic1" class="pp-img--align-left" width="60%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 2 — Тарифная опция типа integer c выбором значения из списка</div>
</div>

## Бесплатная тарифная опция типа integer с шагом изменения 1 {params[number=1.3;position=prefix;anchor=option_int_step]}

Заполните файл `parameters/<OPTION_NAME>.yaml` следующим образом:

1. Укажите параметр `actions`.
1. В секции `schema` задайте следующие параметры:

   * `description` — имя тарифной опции.
   * `hint` — описание тарифной опции (опционально).
   * `type` — тип тарифной опции. Укажите `integer`.
   * `default` — значение по умолчанию (опционально).

      Если параметр не задан, то значение по умолчанию будет равно `0`.
   * `minimum` и `maximum` — максимальное и минимальное значения тарифной опции (опционально).

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания бесплатной опции типа `integer` с шагом изменения 1, формат `YAML`</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Количество участников
  hint: Количество сотрудников компании заказчика, которые могут использовать инфраструктуру тестирования и обрабатывать отчеты от тестировщиков VK Testers.
  type: integer
  default: 20
  minimum: 20
```

</div>
</div>

На рисунках 3, 4 приведено, как вышеописанная опция будет отображаться в мастере конфигурации тарифного плана.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../../assets/Option_int_with_step_standart.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 3 — Бесплатная тарифная опция типа integer с шагом изменения 1</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_plus" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../../assets/Option_int_with_step_standart1.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 4 — Бесплатная тарифная опция типа integer с шагом изменения 1, значение увеличено на 1 шаг</div>
</div>

## Бесплатная тарифная опция типа integer с пользовательским шагом изменения {params[number=1.4;position=prefix;anchor=option_int_with_user_step_free]}

Заполните файл `parameters/<OPTION_NAME>.yaml` следующим образом:

1. Укажите параметр `actions`.
1. В секции `billing` задайте следующие параметры:

   * `base` — стандартное значение.
   * `cost` — стоимость шага изменения. Укажите `0`.
   * `unit.size` — размер шага изменения.
   * `unit.measurement` — единицы измерения тарифной опции (опционально).

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Пример заполнения секции `billing`</div>
   <div class="pp-caption-block__content">

   ```yaml
   billing:
     base: 25
     cost: 0
     unit:
        size: 100
   ```
   
   </div>
   </div>
1. В секции `schema` задайте следующие параметры:

   * `description` — имя тарифной опции.
   * `hint` — описание тарифной опции (опционально).
   * `type` — тип тарифной опции. Укажите `integer`.
   * `default` — значение по умолчанию (опционально). Задается относительно стандартного значения опции:

      * Не указывайте параметр `default` или укажите `0`, чтобы значение по умолчанию было равно стандартному значению ([рисунок 5](#pic_option_int_with_user_step_free)).

         <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
         <div id="pic_option_int_with_user_step_free" class="pp-caption-block__anchor"></div>
         <div class="pp-caption-block__content">

         ![pic1](../../../assets/Option_int_with_user_step_free.png)
         
         </div>
         <div class="pp-caption pp-caption--center pp-caption--under">Рисунок 5 — Бесплатная тарифная опция типа integer с пользовательским шагом изменения (billing.base = 25, schema.default = 0, billing.unit.size = 100)</div>
         </div>
      * Укажите `n`, чтобы значение по умолчанию рассчитывалось по формуле на основе стандартного значения и значения `n` ([рисунок 6](#pic_option_int_with_user_step_free1), [рисунок 7](#pic_option_int_with_user_step_free2)):

         ```txt
         billing.base + n * billing.unit.size
         ```

         <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
         <div id="pic_option_int_with_user_step_free1" class="pp-caption-block__anchor"></div>
         <div class="pp-caption-block__content">

         ![pic1](../../../assets/Option_int_with_user_step_free1.png)
         
         </div>
         <div class="pp-caption pp-caption--center pp-caption--under">Рисунок 6 — Бесплатная тарифная опция типа integer с пользовательским шагом изменения (billing.base = 25, schema.default = 1, billing.unit.size = 100)</div>
         </div>

         <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
         <div id="pic_option_int_with_user_step_free2" class="pp-caption-block__anchor"></div>
         <div class="pp-caption-block__content">

         ![pic1](../../../assets/Option_int_with_user_step_free2.png)
         
         </div>
         <div class="pp-caption pp-caption--center pp-caption--under">Рисунок 7 — Бесплатная тарифная опция типа integer с пользовательским шагом изменения (billing.base = 25, schema.default = 2, billing.unit.size = 100)</div>
         </div>

   * `minimum` и `maximum` — максимальное и минимальное значения тарифной опции (опционально). Задается так же, как это было сделано для значения по умолчанию.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания бесплатной опции типа `integer` с пользовательским шагом изменения, формат `YAML`</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

billing:
  base: 25
  cost: 0
  unit:
     size: 100

schema:
  description: Объем загружаемых сборок
  hint: На платформу можно загружать тестовые сборки приложений для раздачи сотрудникам заказчика и тестировщикам VK Testers. Чем больше хранилище, тем больше версий ваших продуктов можно сохранять на платформе тестирования. Поддерживаемые платформы: iOS, Android, Windows, MacOS, Linux.
  type: integer
  default: 0
```

</div>
</div>

<info>



Подробное описание параметров секций `billing` и `schema` приведено в разделах [Секция billing](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_billing) и [Секция schema](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_schema) соответственно.

</info>

## Предоплатная тарифная опция типа integer с шагом изменения {params[number=1.5;position=prefix;anchor=option_int_step_prepayed]}

Заполните файл `parameters/<OPTION_NAME>.yaml` следующим образом:

1. Укажите параметр `actions`.
1. В секции `billing` задайте следующие параметры ([рисунок 8](#pic_option_int_step_prepayed), [рисунок 9](#pic_option_int_step_prepayed1), [рисунок 10](#pic_option_int_step_prepayed2)):

   * `base` — стандартное значение. Стандартное значение входит в стоимость тарифного плана.
   * `cost` — стоимость шага изменения.
   * `unit.size` — размер шага изменения.
   * `unit.measurement` — единицы измерения тарифной опции (опционально).

      <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
      <div class="pp-caption pp-caption--left pp-caption--above">Пример заполнения секции `billing`</div>
      <div class="pp-caption-block__content">

      ```yaml
      billing:
        base: 25
        cost: 150
        unit:
           size: 100
      ```
      
      </div>
      </div>

      В примере выше каждые 100 единиц опции, дополнительные к стандартному значению, стоят 150 денежных единиц.

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_int_step_prepayed" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   ![pic1](../../../assets/Option_int_with_user_step_prepayed.png)
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Рисунок 8 — Платная тарифная опция типа integer c шагом изменения (billing.base = 25, billing.cost = 150, billing.unit.size = 100)</div>
   </div>

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_int_step_prepayed1" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   ![pic1](../../../assets/Option_int_with_user_step_prepayed1.png)
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Рисунок 9 — Платная тарифная опция типа integer c шагом изменения, значение увеличено на 1 шаг (billing.base = 25, billing.cost = 150, billing.unit.size = 100)</div>
   </div>

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_int_step_prepayed2" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   ![pic1](../../../assets/Option_int_with_user_step_prepayed2.png)
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Рисунок 10 — Платная тарифная опция типа integer c шагом изменения, значение увеличено на 2 шага (billing.base = 25, billing.cost = 150, billing.unit.size = 100)</div>
   </div>
1. Заполните секцию `schema` таким же образом, как для бесплатной тарифной опции с пользовательским шагом изменения (подробнее — в разделе [Бесплатная тарифная опция типа integer с пользовательским шагом изменения](../ibopt_fill_in#option_int_with_user_step_free)).

   Если для тарифной опции значение по умолчанию не равно стандартному значению (`schema.default ≠ 0`), то, когда пользователь переходит в мастер конфигурации тарифного плана, для такой тарифной опции будет отображаться ее стоимость ([рисунок 11](#pic_option_int_step_prepayed3)). Пользователь может уменьшить значение опции до стандартного, которое входит в стоимость тарифного плана.

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_int_step_prepayed3" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   ![pic1](../../../assets/Option_int_with_user_step_prepayed3.png)
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Рисунок 11 — Платная тарифная опция типа integer c шагом изменения (billing.base = 25, billing.cost = 150, billing.unit.size = 100, schema.default = 1)</div>
   </div>

<info>



Подробное описание параметров секций `billing` и `schema` приведено в разделах [Секция billing](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_billing) и [Секция schema](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_schema) соответственно.

</info>

## Постоплатная тарифная опция типа integer или number {params[number=1.6;position=prefix;anchor=option_postpayed_ib]}

<warn>



Имя YAML-файла постоплатной тарифной опции должно соответствовать значению `param` в API-запросе на передачу метрик (подробнее — в разделе [Push-модель постоплатной тарификации](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#billing_push)).

</warn>

Заполните файл `parameters/<OPTION_NAME>.yaml` следующим образом:

1. Задайте значение параметра `actions` — `resource_usages`.
1. В секции `billing` задайте следующие параметры:

   * `cost` — стоимость единицы тарифной опции.
   * `unit.size` — шаг тарификации. Укажите `1`.
   * `unit.measurement` — единицы измерения тарифной опции (опционально).

1. В секции `schema` задайте следующие параметры:

   * `description` — имя тарифной опции.
   * `hint` — описание тарифной опции (опционально).
   * `type` — тип тарифной опции. Укажите `integer` или `number`.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания постоплатной числовой тарифной опции</div>
<div class="pp-caption-block__content">

```yaml
actions:
- resource_usages

billing:
  cost: 7
  unit:
    size: 1
    measurement: ГБ

schema:
  description: Хранение в ДЦ Киберпротект для продуктов Бэкап Облачный
  type: number
```

</div>
</div>

На [рисунке 12](#pic_option_postpayed_ib) приведено, как вышеописанная опция будет отображаться в мастере конфигурации тарифного плана. Единица тарифной опции стоит 7 денежных единиц.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_postpayed_ib" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/option_postpayed_ib.png" alt="pic1" class="pp-img--align-left" width="75%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 12 — Постоплатная тарифная опция</div>
</div>

## Бесплатная тарифная опция-константа типа string {params[number=1.7;position=prefix;anchor=option_string]}

Заполните файл `parameters/<OPTION_NAME>.yaml` следующим образом:

1. Укажите параметр `actions`.
1. В секции `schema` задайте следующие параметры:

   * `description` — имя тарифной опции.
   * `hint` — описание тарифной опции (опционально).
   * `type` — тип тарифной опции. Укажите `string`.
   * `const` — значение тарифной опции.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания опции-константы типа `string`, формат `YAML`</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Логин администратора
  type: string
  const: admin@example.ru
```

</div>
</div>

На [рисунке 13](#pic_option_string) приведено, как вышеописанная опция будет отображаться в мастере конфигурации тарифного плана.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_string" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_string_const_example.png" alt="pic1" class="pp-img--align-left" width="60%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 13 — Тарифная опция-константа типа string</div>
</div>

## Бесплатная тарифная опция типа string с вводом значения {params[number=1.8;position=prefix;anchor=option_string_input]}

Заполните файл `parameters/<OPTION_NAME>.yaml` следующим образом:

1. Укажите параметр `actions`.
1. В секции `schema` задайте следующие параметры:

   * `description` — имя тарифной опции.
   * `hint` — описание тарифной опции (опционально).
   * `type` — тип тарифной опции. Укажите `string`.
   * `default` — значение по умолчанию.
   * Дополнительные параметры, приведенные в разделе [Секция schema для тарифной опции типа string](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_option_string) (опционально).

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания опции типа `string` с вводом значения, формат `YAML`</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Email администратора
  hint: Email для выпуска SSL-сертификата
  type: string
```

</div>
</div>

На [рисунке 14](#pic_option_string_input) приведено, как вышеописанная опция будет отображаться в мастере конфигурации тарифного плана.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_string_input" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_string_input.png" alt="pic1" class="pp-img--align-left" width="40%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 14 — Тарифная опция типа string с вводом значения</div>
</div>

## Бесплатная тарифная опция типа string с выбором значения из списка {params[number=1.9;position=prefix;anchor=option_string_enum]}

Заполните файл `parameters/<OPTION_NAME>.yaml` следующим образом:

1. Укажите параметр `actions`.
1. В секции `schema` задайте следующие параметры:

   * `description` — имя тарифной опции.
   * `hint` — описание тарифной опции (опционально).
   * `type` — тип тарифной опции. Укажите `string`.
   * `enum` — возможные значения тарифной опции.
   * `default` — значение по умолчанию.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания опции типа `string` с выбором значения из списка, формат `YAML`</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: OS тип
  hint: Операционная система
  type: string
  enum: ["Ubuntu 20.4", "Windows 8.1", "Windows 10"]
  default: Windows 8.1
```

</div>
</div>

На [рисунке 15](#pic_option_string_enum) приведено, как вышеописанная опция будет отображаться в мастере конфигурации тарифного плана.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_string_enum" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_string_enum_example.png" alt="pic1" class="pp-img--align-left" width="55%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 15 — Тарифная опция типа string c выбором значения из списка</div>
</div>

## Бесплатная тарифная опция-константа типа boolean {params[number=1.10;position=prefix;anchor=option_bool_const]}

Заполните файл `parameters/<OPTION_NAME>.yaml` следующим образом:

1. Укажите параметр `actions`.
1. В секции `schema` задайте следующие параметры:

   * `description` — имя тарифной опции.
   * `hint` — описание тарифной опции (опционально).
   * `type` — тип тарифной опции. Укажите `boolean`.
   * `const` — значение тарифной опции.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания опции-константы типа `boolean`, формат `YAML`</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Premium поддержка
  hint: Техническая поддержка 24/7
  type: boolean
  const: false
```

</div>
</div>

На [рисунке 16](#pic_option_bool_const) приведено, как вышеописанная опция будет отображаться в мастере конфигурации тарифного плана.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_bool_const" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_bool_const.png" alt="pic1" class="pp-img--align-left" width="40%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 16 — Тарифная опция-константа типа boolean (const = false)</div>
</div>

## Бесплатная тарифная опция-переключатель boolean {params[number=1.11;position=prefix;anchor=option_bool]}

Заполните файл `parameters/<OPTION_NAME>.yaml` следующим образом:

1. Укажите параметр `actions`.
1. В секции `schema` задайте следующие параметры:

   * `description` — имя тарифной опции.
   * `hint` — описание тарифной опции (опционально).
   * `type` — тип тарифной опции. Укажите `boolean`.
   * `default` — значение по умолчанию (опционально).

      Если параметр `default` не задан, то значение по умолчанию будет равно `false`.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания бесплатной опции-переключателя `boolean`, формат `YAML`</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Уведомления об обновлениях
  hint: Получать ли на почту уведомления о новых версиях сервиса.
  type: boolean
  default: true
```

</div>
</div>

На [рисунке 17](#pic_option_bool) приведено, как вышеописанная опция будет отображаться в мастере конфигурации тарифного плана.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_bool" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_bool.png" alt="pic1" class="pp-img--align-left" width="50%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 17 — Тарифная опция-переключатель boolean</div>
</div>

## Предоплатная тарифная опция-переключатель boolean {params[number=1.12;position=prefix;anchor=option_bool_paid]}

Заполните файл `parameters/<OPTION_NAME>.yaml` следующим образом:

1. Укажите параметр `actions`.
1. В секции `schema` задайте следующие параметры:

   * `description` — имя тарифной опции.
   * `hint` — описание тарифной опции (опционально).
   * `type` — тип тарифной опции. Укажите `boolean`.
   * `default` — значение по умолчанию (опционально).

      Если параметр `default` не задан, то значение по умолчанию будет равно `false`.

1. В секции `billing` задайте параметр `cost` — стоимость опции, когда переключатель находится в активном положении.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания платной опции-переключателя `boolean`, формат `YAML`</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Уведомления о новых отчетах
  hint: Получать ли на почту уведомления о новых отчетах
  type: boolean
  default: true

billing:
  cost: 50
```

</div>
</div>

На [рисунке 18](#pic_option_bool_paid) приведено, как вышеописанная опция будет отображаться в мастере конфигурации тарифного плана.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_bool_paid" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/option_bool_paid.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 18 — Платная тарифная опция-переключатель boolean</div>
</div>

## Тарифная опция типа datasource (тип ВМ) {params[number=1.13;position=prefix;anchor=option_datasource_flavor]}

Заполните файл `parameters/<OPTION_NAME>.yaml` следующим образом:

1. Укажите параметр `actions`.
1. В секции `schema` задайте следующие параметры:

   * `description` — имя тарифной опции.
   * `hint` — описание тарифной опции (опционально).
   * `type` — тип тарифной опции. Укажите `string`.
   * `datasource.type` — тип сущности облачной платформы. Укажите `flavor`.
   * `datasource.filter` — фильтры (опционально). Возможные фильтры приведены в разделе [Секция schema для тарифной опции типа datasource](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_option_datasource).

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания опции `datasource` для типа ВМ, формат `YAML`</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Тип виртуальной машины
  type: string
  datasource:
    type: flavor
```

</div>
</div>

На [рисунке 19](#pic_option_datasource_flavor) приведено, как вышеописанная опция будет отображаться в мастере конфигурации тарифного плана.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_datasource_flavor" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_datasource_flavor.png" alt="pic1" class="pp-img--align-left" width="45%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 19 — Тарифная опция datasource (тип ВМ)</div>
</div>

## Тарифная опция типа datasource (зона доступности) {params[number=1.14;position=prefix;anchor=option_datasource_az]}

Заполните файл `parameters/<OPTION_NAME>.yaml` следующим образом:

1. Укажите параметр `actions`.
1. В секции `schema` задайте следующие параметры:

   * `description` — имя тарифной опции.
   * `hint` — описание тарифной опции (опционально).
   * `type` — тип тарифной опции. Укажите `string`.
   * `default` — значение по умолчанию (опционально). Возможные значения приведены в разделе [Секция schema для тарифной опции типа datasource](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_option_datasource).
   * `datasource.type` — тип сущности облачной платформы. Укажите `az`.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания опции `datasource` для зоны доступности, формат `YAML`</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Зона доступности
  type: string
  default: gz1
  datasource:
    type: az
```

</div>
</div>

На [рисунке 20](#pic_option_datasource_az) приведено, как вышеописанная опция будет отображаться в мастере конфигурации тарифного плана.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_datasource_az" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_datasource_az.png" alt="pic1" class="pp-img--align-left" width="45%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 20 — Тарифная опция datasource (зона доступности)</div>
</div>

## Тарифная опция опция типа datasource (подсеть) {params[number=1.15;position=prefix;anchor=option_datasource_subnet]}

Заполните файл `parameters/<OPTION_NAME>.yaml` следующим образом:

1. Укажите параметр `actions`.
1. В секции `schema` задайте следующие параметры:

   * `description` — имя тарифной опции.
   * `hint` — описание тарифной опции (опционально).
   * `type` — тип тарифной опции. Укажите `string`.
   * `datasource.type` — тип сущности облачной платформы. Укажите `subnet`.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания опции `datasource` для подсети, формат `YAML`</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Сеть
  type: string
  datasource:
    type: subnet
```

</div>
</div>

На [рисунке 21](#pic_option_datasource_subnet) приведено, как вышеописанная опция будет отображаться в мастере конфигурации тарифного плана.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_datasource_subnet" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_datasource_subnet.png" alt="pic1" class="pp-img--align-left" width="40%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 21 — Тарифная опция datasource (подсеть)</div>
</div>

## Тарифная опция типа datasource (сеть) {params[number=1.16;position=prefix;anchor=option_datasource_net]}

Заполните файл `parameters/<OPTION_NAME>.yaml` следующим образом:

1. Укажите параметр `actions`.
1. В секции `schema` задайте следующие параметры:

   * `description` — имя тарифной опции.
   * `hint` — описание тарифной опции (опционально).
   * `type` — тип тарифной опции. Укажите `string`.
   * `datasource.type` — тип сущности облачной платформы. Укажите `network`.
   * `datasource.value_is` — тип вывода информации. Доступны значения:
      * `uuid` — отображать UUID сети.
      * `name` — отображать имя сети.
   * `datasource.filter` — фильтры (опционально). Возможные фильтры приведены в разделе [Секция schema для тарифной опции типа datasource](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_option_datasource).

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания опции `datasource` для сети, формат `YAML`</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Внутренняя сеть
  hint: Внутренняя сеть
  type: string
  datasource:
    type: network
    value_is: name
    filter:
      kind: private
      shared: false
```

</div>
</div>

На [рисунке 22](#pic_option_datasource_net) приведено, как вышеописанная опция будет отображаться в мастере конфигурации тарифного плана.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_datasource_net" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_datasource_net.png" alt="pic1" class="pp-img--align-left" width="55%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 22 — Тарифная опция datasource (сеть)</div>
</div>

## Описание диска с помощью файлов тарифных опций {params[number=1.17;position=prefix;anchor=IBoption_fill_in_volume]}

Диск описывается двумя тарифными опциями (двумя отдельными YAML-файлами):

* Тип диска — с помощью тарифной опции типа `datasource`.
* Размер диска — с помощью тарифной опции типа `integer` с шагом изменения 1.

Чтобы описать диск:

1. Опишите тарифную опцию типа `datasource`, получающую данные облачной платформы о типах дисков, в файле `parameters/<OPTION_NAME>.yaml`:

   1. Укажите параметр `actions`.
   1. В секции `schema` задайте следующие параметры:

      * `description` — имя тарифной опции.
      * `hint` — описание тарифной опции (опционально).
      * `type` — тип тарифной опции. Укажите `string`.
      * `default` — значение по умолчанию (опционально). Возможные значения приведены в разделе [Секция schema для тарифной опции типа datasource](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_option_datasource).
      * `tag` — тег. Тег связывает опцию, описывающую тип диска, с опцией, описывающей размер диска.
      * `datasource.type` — тип сущности облачной платформы. Укажите `volume_type`.
      * `datasource.filter` — фильтры (опционально). Возможные фильтры приведены в разделе [Секция schema для тарифной опции типа datasource](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_option_datasource).

         Если фильтры не указаны, то будут отображаться все типы дисков, поддерживаемые облачной платформой.

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Пример описания опции `datasource` для типа диска, формат `YAML`</div>
   <div class="pp-caption-block__content">

   ```yaml
   actions:
   - create
   - update

   schema:
     description: Тип диска
     type: string
     default: ceph-ssd
     tag: disk1
     datasource:
       type: volume_type
       filter:
         disk_class:
           enum: ["ssd", "hdd"]
   ```
   
   </div>
   </div>
1. В отдельном файле `parameters/<OPTION_NAME>.yaml` опишите размер диска с помощью тарифной опции типа `integer` с шагом изменения 1:

   1. Укажите параметр `actions`.
   1. В секции `schema` задайте следующие параметры:

      * `description` — имя тарифной опции.
      * `hint` — описание тарифной опции (опционально).
      * `type` — тип тарифной опции. Укажите `integer`.
      * `default` — значение по умолчанию (опционально).
      * `maximum` и `minimum` — максимальное и минимальное значения (опционально).
      * `tag` — тег. Значение должно быть такое же, как в файле, описывающем тип диска.

      <info>

      

      Размер диска измеряется в ГБ.

      

      </info>

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Пример описания размера диска через тарифную опцию типа `integer` с шагом изменения 1, формат `YAML`</div>
   <div class="pp-caption-block__content">

   ```yaml
   actions:
   - create
   - update

   schema:
     description: Размер диска
     type: integer
     default: 100
     minimum: 100
     tag: disk1
   ```
   
   </div>
   </div>

<warn>



Стоимость диска определяется тарифами облачной платформы, поэтому ее нельзя задать в описании тарифной опции.

</warn>

На [рисунке 23](#pic_option_fill_in_volume) приведено, как вышеописанные опции (тип и размер диска) будут отображаться в мастере конфигурации тарифного плана.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_fill_in_volume" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_datasource_volume.png" alt="pic1" class="pp-img--align-left" width="40%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 23 — Тарифные опции типа integer и datasource, позволяющие настроить размер и тип диска</div>
</div>
