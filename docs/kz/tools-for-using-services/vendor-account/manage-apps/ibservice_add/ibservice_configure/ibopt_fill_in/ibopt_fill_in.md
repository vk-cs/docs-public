# Tariftiқ опциялардың YAML-файлдарын толтыру {params[number=1;position=prefix;anchor=IB_option_fill_in]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

`parameters/<OPTION_NAME>.yaml` файлдарында кем дегенде бір тарифтік жоспарда қолданылатын барлық тарифтік опцияларды сипаттаңыз (қосымша мәліметтер — [Тарифтік опциялардың түрлері](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_option_types) бөлімінде).

Әрбір жеке YAML-файл бір тарифтік опцияға сәйкес келеді. Онда тарифтік опцияның баптаулары, ал ақылы опциялар үшін — құны сипатталады.

Тарифтік опцияларды сипаттау үшін қолданылатын параметрлердің егжей-тегжейлі сипаттамасы [YAML-файл тарифной опции](../iboption) бөлімінде келтірілген.

## integer түріндегі тегін тарифтік константа-опциясы {params[number=1.1;position=prefix;anchor=option_int_const]}

`parameters/<OPTION_NAME>.yaml` файлын мынадай түрде толтырыңыз:

1. `actions` параметрін көрсетіңіз.
1. `schema` секциясында мынадай параметрлерді орнатыңыз:

   * `description` — тарифтік опцияның атауы.
   * `hint` — тарифтік опцияның сипаттамасы (міндетті емес).
   * `type` — тарифтік опцияның түрі. `integer` мәнін көрсетіңіз.
   * `const` — тарифтік опцияның мәні.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">`integer` түріндегі константа-опциясын сипаттау мысалы, `YAML` форматы</div>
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

[1 суретте](#pic_option_int_const) жоғарыда сипатталған опцияның тарифтік жоспарды баптау шеберінде қалай көрсетілетіні келтірілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_const" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_const_example.png" alt="pic1" class="pp-img--align-left" width="40%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 1 — integer түріндегі тарифтік константа-опциясы</div>
</div>

## Тізімнен мән таңдау мүмкіндігі бар integer түріндегі тегін тарифтік опциясы {params[number=1.2;position=prefix;anchor=option_int_enum]}

`parameters/<OPTION_NAME>.yaml` файлын мынадай түрде толтырыңыз:

1. `actions` параметрін көрсетіңіз.
1. `schema` секциясында мынадай параметрлерді орнатыңыз:

   * `description` — тарифтік опцияның атауы.
   * `hint` — тарифтік опцияның сипаттамасы (міндетті емес).
   * `type` — тарифтік опцияның түрі. `integer` мәнін көрсетіңіз.
   * `enum` — тарифтік опцияның мүмкін мәндері.
   * `default` — әдепкі мән.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Тізімнен мән таңдау мүмкіндігі бар `integer` түріндегі опцияны сипаттау мысалы, `YAML` форматы</div>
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

[2 суретте](#pic_option_int_enum) жоғарыда сипатталған опцияның тарифтік жоспарды баптау шеберінде қалай көрсетілетіні келтірілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_enum" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_int_enum_example.png" alt="pic1" class="pp-img--align-left" width="60%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 2 — Тізімнен мән таңдау мүмкіндігі бар integer түріндегі тарифтік опциясы</div>
</div>

## 1 өзгеру қадамы бар integer түріндегі тегін тарифтік опциясы {params[number=1.3;position=prefix;anchor=option_int_step]}

`parameters/<OPTION_NAME>.yaml` файлын мынадай түрде толтырыңыз:

1. `actions` параметрін көрсетіңіз.
1. `schema` секциясында мынадай параметрлерді орнатыңыз:

   * `description` — тарифтік опцияның атауы.
   * `hint` — тарифтік опцияның сипаттамасы (міндетті емес).
   * `type` — тарифтік опцияның түрі. `integer` мәнін көрсетіңіз.
   * `default` — әдепкі мән (міндетті емес).

      Егер параметр орнатылмаса, әдепкі мән `0` тең болады.
   * `minimum` және `maximum` — тарифтік опцияның ең үлкен және ең кіші мәндері (міндетті емес).

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">1 өзгеру қадамы бар `integer` түріндегі тегін опцияны сипаттау мысалы, `YAML` форматы</div>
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

3, 4 суреттерде жоғарыда сипатталған опцияның тарифтік жоспарды баптау шеберінде қалай көрсетілетіні келтірілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../../assets/Option_int_with_step_standart.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 3 — 1 өзгеру қадамы бар integer түріндегі тегін тарифтік опциясы</div>
</div>

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_int_step_plus" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../../assets/Option_int_with_step_standart1.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 4 — 1 өзгеру қадамы бар integer түріндегі тегін тарифтік опциясы, мән 1 қадамға ұлғайтылған</div>
</div>

## Пайдаланушылық өзгеру қадамы бар integer түріндегі тегін тарифтік опциясы {params[number=1.4;position=prefix;anchor=option_int_with_user_step_free]}

`parameters/<OPTION_NAME>.yaml` файлын мынадай түрде толтырыңыз:

1. `actions` параметрін көрсетіңіз.
1. `billing` секциясында мынадай параметрлерді орнатыңыз:

   * `base` — стандартты мән.
   * `cost` — өзгеру қадамының құны. `0` мәнін көрсетіңіз.
   * `unit.size` — өзгеру қадамының өлшемі.
   * `unit.measurement` — тарифтік опцияның өлшем бірліктері (міндетті емес).

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">`billing` секциясын толтыру мысалы</div>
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
1. `schema` секциясында мынадай параметрлерді орнатыңыз:

   * `description` — тарифтік опцияның атауы.
   * `hint` — тарифтік опцияның сипаттамасы (міндетті емес).
   * `type` — тарифтік опцияның түрі. `integer` мәнін көрсетіңіз.
   * `default` — әдепкі мән (міндетті емес). Опцияның стандартты мәніне қатысты орнатылады:

      * Әдепкі мән стандартты мәнге тең болуы үшін `default` параметрін көрсетпеңіз немесе `0` мәнін көрсетіңіз ([5 сурет](#pic_option_int_with_user_step_free)).

         <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
         <div id="pic_option_int_with_user_step_free" class="pp-caption-block__anchor"></div>
         <div class="pp-caption-block__content">

         ![pic1](../../../assets/Option_int_with_user_step_free.png)
         
         </div>
         <div class="pp-caption pp-caption--center pp-caption--under">Сурет 5 — Пайдаланушылық өзгеру қадамы бар integer түріндегі тегін тарифтік опциясы (billing.base = 25, schema.default = 0, billing.unit.size = 100)</div>
         </div>
      * Әдепкі мән стандартты мән және `n` мәні негізінде формула бойынша есептелуі үшін `n` мәнін көрсетіңіз ([6 сурет](#pic_option_int_with_user_step_free1), [7 сурет](#pic_option_int_with_user_step_free2)):

         ```txt
         billing.base + n * billing.unit.size
         ```

         <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
         <div id="pic_option_int_with_user_step_free1" class="pp-caption-block__anchor"></div>
         <div class="pp-caption-block__content">

         ![pic1](../../../assets/Option_int_with_user_step_free1.png)
         
         </div>
         <div class="pp-caption pp-caption--center pp-caption--under">Сурет 6 — Пайдаланушылық өзгеру қадамы бар integer түріндегі тегін тарифтік опциясы (billing.base = 25, schema.default = 1, billing.unit.size = 100)</div>
         </div>

         <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
         <div id="pic_option_int_with_user_step_free2" class="pp-caption-block__anchor"></div>
         <div class="pp-caption-block__content">

         ![pic1](../../../assets/Option_int_with_user_step_free2.png)
         
         </div>
         <div class="pp-caption pp-caption--center pp-caption--under">Сурет 7 — Пайдаланушылық өзгеру қадамы бар integer түріндегі тегін тарифтік опциясы (billing.base = 25, schema.default = 2, billing.unit.size = 100)</div>
         </div>

   * `minimum` және `maximum` — тарифтік опцияның ең үлкен және ең кіші мәндері (міндетті емес). Әдепкі мән үшін жасалғандай орнатылады.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пайдаланушылық өзгеру қадамы бар `integer` түріндегі тегін опцияны сипаттау мысалы, `YAML` форматы</div>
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



`billing` және `schema` секцияларының параметрлерінің егжей-тегжейлі сипаттамасы [billing секциясы](/kz/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_billing) және [schema секциясы](/kz/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_schema) бөлімдерінде келтірілген.

</info>

## Өзгеру қадамы бар integer түріндегі алдын ала төлемді тарифтік опциясы {params[number=1.5;position=prefix;anchor=option_int_step_prepayed]}

`parameters/<OPTION_NAME>.yaml` файлын мынадай түрде толтырыңыз:

1. `actions` параметрін көрсетіңіз.
1. `billing` секциясында мынадай параметрлерді орнатыңыз ([8 сурет](#pic_option_int_step_prepayed), [9 сурет](#pic_option_int_step_prepayed1), [10 сурет](#pic_option_int_step_prepayed2)):

   * `base` — стандартты мән. Стандартты мән тарифтік жоспардың құнына кіреді.
   * `cost` — өзгеру қадамының құны.
   * `unit.size` — өзгеру қадамының өлшемі.
   * `unit.measurement` — тарифтік опцияның өлшем бірліктері (міндетті емес).

      <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
      <div class="pp-caption pp-caption--left pp-caption--above">`billing` секциясын толтыру мысалы</div>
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

      Жоғарыдағы мысалда стандартты мәннен тыс әрбір 100 опция бірлігінің құны 150 ақша бірлігі.

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_int_step_prepayed" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   ![pic1](../../../assets/Option_int_with_user_step_prepayed.png)
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Сурет 8 — Өзгеру қадамы бар integer түріндегі ақылы тарифтік опциясы (billing.base = 25, billing.cost = 150, billing.unit.size = 100)</div>
   </div>

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_int_step_prepayed1" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   ![pic1](../../../assets/Option_int_with_user_step_prepayed1.png)
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Сурет 9 — Өзгеру қадамы бар integer түріндегі ақылы тарифтік опциясы, мән 1 қадамға ұлғайтылған (billing.base = 25, billing.cost = 150, billing.unit.size = 100)</div>
   </div>

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_int_step_prepayed2" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   ![pic1](../../../assets/Option_int_with_user_step_prepayed2.png)
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Сурет 10 — Өзгеру қадамы бар integer түріндегі ақылы тарифтік опциясы, мән 2 қадамға ұлғайтылған (billing.base = 25, billing.cost = 150, billing.unit.size = 100)</div>
   </div>
1. `schema` секциясын пайдаланушылық өзгеру қадамы бар тегін тарифтік опция үшін жасалғандай толтырыңыз (қосымша мәліметтер — [Пайдаланушылық өзгеру қадамы бар integer түріндегі тегін тарифтік опциясы](../ibopt_fill_in#option_int_with_user_step_free) бөлімінде).

   Егер тарифтік опцияның әдепкі мәні стандартты мәнге тең болмаса (`schema.default ≠ 0`), пайдаланушы тарифтік жоспарды баптау шеберіне өткенде мұндай тарифтік опция үшін оның құны көрсетіледі ([11 сурет](#pic_option_int_step_prepayed3)). Пайдаланушы опцияның мәнін тарифтік жоспардың құнына кіретін стандартты мәнге дейін азайта алады.

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_option_int_step_prepayed3" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   ![pic1](../../../assets/Option_int_with_user_step_prepayed3.png)
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Сурет 11 — Өзгеру қадамы бар integer түріндегі ақылы тарифтік опциясы (billing.base = 25, billing.cost = 150, billing.unit.size = 100, schema.default = 1)</div>
   </div>

<info>



`billing` және `schema` секцияларының параметрлерінің егжей-тегжейлі сипаттамасы [billing секциясы](/kz/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_billing) және [schema секциясы](/kz/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_schema) бөлімдерінде келтірілген.

</info>

## integer немесе number түріндегі кейін төлемді тарифтік опциясы {params[number=1.6;position=prefix;anchor=option_postpayed_ib]}

<warn>



Кейін төлемді тарифтік опциясының YAML-файлының атауы метрикаларды беру жөніндегі API-сұранымдағы `param` мәніне сәйкес болуы тиіс (қосымша мәліметтер — [Кейін төлемді тарификацияның Push-моделі](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#billing_push) бөлімінде).

</warn>

`parameters/<OPTION_NAME>.yaml` файлын мынадай түрде толтырыңыз:

1. `actions` параметрінің мәнін — `resource_usages` деп орнатыңыз.
1. `billing` секциясында мынадай параметрлерді орнатыңыз:

   * `cost` — тарифтік опция бірлігінің құны.
   * `unit.size` — тарифтік қадам. `1` мәнін көрсетіңіз.
   * `unit.measurement` — тарифтік опцияның өлшем бірліктері (міндетті емес).

1. `schema` секциясында мынадай параметрлерді орнатыңыз:

   * `description` — тарифтік опцияның атауы.
   * `hint` — тарифтік опцияның сипаттамасы (міндетті емес).
   * `type` — тарифтік опцияның түрі. `integer` немесе `number` мәнін көрсетіңіз.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Кейін төлемді сандық тарифтік опциясын сипаттау мысалы</div>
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

[12 суретте](#pic_option_postpayed_ib) жоғарыда сипатталған опцияның тарифтік жоспарды баптау шеберінде қалай көрсетілетіні келтірілген. Тарифтік опция бірлігінің құны 7 ақша бірлігі.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_postpayed_ib" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/option_postpayed_ib.png" alt="pic1" class="pp-img--align-left" width="75%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 12 — Кейін төлемді тарифтік опциясы</div>
</div>

## string түріндегі тегін тарифтік константа-опциясы {params[number=1.7;position=prefix;anchor=option_string]}

`parameters/<OPTION_NAME>.yaml` файлын мынадай түрде толтырыңыз:

1. `actions` параметрін көрсетіңіз.
1. `schema` секциясында мынадай параметрлерді орнатыңыз:

   * `description` — тарифтік опцияның атауы.
   * `hint` — тарифтік опцияның сипаттамасы (міндетті емес).
   * `type` — тарифтік опцияның түрі. `string` мәнін көрсетіңіз.
   * `const` — тарифтік опцияның мәні.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">`string` түріндегі константа-опциясын сипаттау мысалы, `YAML` форматы</div>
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

[13 суретте](#pic_option_string) жоғарыда сипатталған опцияның тарифтік жоспарды баптау шеберінде қалай көрсетілетіні келтірілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_string" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_string_const_example.png" alt="pic1" class="pp-img--align-left" width="60%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 13 — string түріндегі тарифтік константа-опциясы</div>
</div>

## Мән енгізу мүмкіндігі бар string түріндегі тегін тарифтік опциясы {params[number=1.8;position=prefix;anchor=option_string_input]}

`parameters/<OPTION_NAME>.yaml` файлын мынадай түрде толтырыңыз:

1. `actions` параметрін көрсетіңіз.
1. `schema` секциясында мынадай параметрлерді орнатыңыз:

   * `description` — тарифтік опцияның атауы.
   * `hint` — тарифтік опцияның сипаттамасы (міндетті емес).
   * `type` — тарифтік опцияның түрі. `string` мәнін көрсетіңіз.
   * `default` — әдепкі мән.
   * [string түріндегі тарифтік опцияға арналған schema секциясы](/kz/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_option_string) бөлімінде келтірілген қосымша параметрлер (міндетті емес).

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Мән енгізу мүмкіндігі бар `string` түріндегі опцияны сипаттау мысалы, `YAML` форматы</div>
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

[14 суретте](#pic_option_string_input) жоғарыда сипатталған опцияның тарифтік жоспарды баптау шеберінде қалай көрсетілетіні келтірілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_string_input" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_string_input.png" alt="pic1" class="pp-img--align-left" width="40%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 14 — Мән енгізу мүмкіндігі бар string түріндегі тарифтік опциясы</div>
</div>

## Тізімнен мән таңдау мүмкіндігі бар string түріндегі тегін тарифтік опциясы {params[number=1.9;position=prefix;anchor=option_string_enum]}

`parameters/<OPTION_NAME>.yaml` файлын мынадай түрде толтырыңыз:

1. `actions` параметрін көрсетіңіз.
1. `schema` секциясында мынадай параметрлерді орнатыңыз:

   * `description` — тарифтік опцияның атауы.
   * `hint` — тарифтік опцияның сипаттамасы (міндетті емес).
   * `type` — тарифтік опцияның түрі. `string` мәнін көрсетіңіз.
   * `enum` — тарифтік опцияның мүмкін мәндері.
   * `default` — әдепкі мән.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Тізімнен мән таңдау мүмкіндігі бар `string` түріндегі опцияны сипаттау мысалы, `YAML` форматы</div>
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

[15 суретте](#pic_option_string_enum) жоғарыда сипатталған опцияның тарифтік жоспарды баптау шеберінде қалай көрсетілетіні келтірілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_string_enum" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_string_enum_example.png" alt="pic1" class="pp-img--align-left" width="55%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 15 — Тізімнен мән таңдау мүмкіндігі бар string түріндегі тарифтік опциясы</div>
</div>

## boolean түріндегі тегін тарифтік константа-опциясы {params[number=1.10;position=prefix;anchor=option_bool_const]}

`parameters/<OPTION_NAME>.yaml` файлын мынадай түрде толтырыңыз:

1. `actions` параметрін көрсетіңіз.
1. `schema` секциясында мынадай параметрлерді орнатыңыз:

   * `description` — тарифтік опцияның атауы.
   * `hint` — тарифтік опцияның сипаттамасы (міндетті емес).
   * `type` — тарифтік опцияның түрі. `boolean` мәнін көрсетіңіз.
   * `const` — тарифтік опцияның мәні.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">`boolean` түріндегі константа-опциясын сипаттау мысалы, `YAML` форматы</div>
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

[16 суретте](#pic_option_bool_const) жоғарыда сипатталған опцияның тарифтік жоспарды баптау шеберінде қалай көрсетілетіні келтірілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_bool_const" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_bool_const.png" alt="pic1" class="pp-img--align-left" width="40%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 16 — boolean түріндегі тарифтік константа-опциясы (const = false)</div>
</div>

## Boolean қосқышы бар тегін тегін опциясы {params[number=1.11;position=prefix;anchor=option_bool]}

`parameters/<OPTION_NAME>.yaml` файлын келесі түрде толтырыңыз:

1. `actions` параметрін көрсетіңіз.
1. `schema` бөлімінде келесі параметрлерді орнатыңыз:

   * `description` — тарифтік опцияның атауы.
   * `hint` — тарифтік опцияның сипаттамасы (міндетті емес).
   * `type` — тарифтік опцияның түрі. `boolean` мәнін көрсетіңіз.
   * `default` — әдепкі мән (міндетті емес).

      Егер `default` параметрі орнатылмаса, әдепкі мән `false` болады.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Тегін `boolean` қосқышы бар опцияның сипаттамасының мысалы, `YAML` форматы</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Жаңартулар туралы хабарландырулар
  hint: Жаңа нұсқалар туралы хабарландыруларды поштаға алу керек пе.
  type: boolean
  default: true
```

</div>
</div>

[17 суретте](#pic_option_bool) жоғарыда сипатталған опцияның тарифтік жоспарды конфигурациялау шеберінде қалай көрсетілетіні берілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_bool" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_bool.png" alt="pic1" class="pp-img--align-left" width="50%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">17 сурет — Boolean қосқышы бар тарифтік опция</div>
</div>

## Алдын ала төлеммен boolean қосқышы бар тарифтік опция {params[number=1.12;position=prefix;anchor=option_bool_paid]}

`parameters/<OPTION_NAME>.yaml` файлын келесі түрде толтырыңыз:

1. `actions` параметрін көрсетіңіз.
1. `schema` бөлімінде келесі параметрлерді орнатыңыз:

   * `description` — тарифтік опцияның атауы.
   * `hint` — тарифтік опцияның сипаттамасы (міндетті емес).
   * `type` — тарифтік опцияның түрі. `boolean` мәнін көрсетіңіз.
   * `default` — әдепкі мән (міндетті емес).

      Егер `default` параметрі орнатылмаса, әдепкі мән `false` болады.

1. `billing` бөлімінде қосқыш белсенді күйде тұрғандағы опция құны болып табылатын `cost` параметрін орнатыңыз.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Ақылы `boolean` қосқышы бар опцияның сипаттамасының мысалы, `YAML` форматы</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Жаңа есептер туралы хабарландырулар
  hint: Жаңа есептер туралы хабарландыруларды поштаға алу керек пе.
  type: boolean
  default: true

billing:
  cost: 50
```

</div>
</div>

[18 суретте](#pic_option_bool_paid) жоғарыда сипатталған опцияның тарифтік жоспарды конфигурациялау шеберінде қалай көрсетілетіні берілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_bool_paid" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/option_bool_paid.png" alt="pic1" class="pp-img--align-left" width="90%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">18 сурет — Ақылы boolean қосқышы бар тарифтік опция</div>
</div>

## datasource типті тарифтік опция (ВМ түрі) {params[number=1.13;position=prefix;anchor=option_datasource_flavor]}

`parameters/<OPTION_NAME>.yaml` файлын келесі түрде толтырыңыз:

1. `actions` параметрін көрсетіңіз.
1. `schema` бөлімінде келесі параметрлерді орнатыңыз:

   * `description` — тарифтік опцияның атауы.
   * `hint` — тарифтік опцияның сипаттамасы (міндетті емес).
   * `type` — тарифтік опцияның түрі. `string` мәнін көрсетіңіз.
   * `datasource.type` — бұлттық платформа нысанының түрі. `flavor` мәнін көрсетіңіз.
   * `datasource.filter` — фильтрлер (міндетті емес). Мүмкін фильтрлер [Деректер көзі түріндегі тарифтік опцияға арналған schema секциясы](/kz/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_option_datasource) бөлімінде берілген.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">ВМ түрі үшін `datasource` опциясының сипаттамасының мысалы, `YAML` форматы</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Виртуалды машинаның түрі
  type: string
  datasource:
    type: flavor
```

</div>
</div>

[19 суретте](#pic_option_datasource_flavor) жоғарыда сипатталған опцияның тарифтік жоспарды конфигурациялау шеберінде қалай көрсетілетіні берілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_datasource_flavor" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_datasource_flavor.png" alt="pic1" class="pp-img--align-left" width="45%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">19 сурет — datasource типті тарифтік опция (ВМ түрі)</div>
</div>

## datasource типті тарифтік опция (қолжетімділік аймағы) {params[number=1.14;position=prefix;anchor=option_datasource_az]}

`parameters/<OPTION_NAME>.yaml` файлын келесі түрде толтырыңыз:

1. `actions` параметрін көрсетіңіз.
1. `schema` бөлімінде келесі параметрлерді орнатыңыз:

   * `description` — тарифтік опцияның атауы.
   * `hint` — тарифтік опцияның сипаттамасы (міндетті емес).
   * `type` — тарифтік опцияның түрі. `string` мәнін көрсетіңіз.
   * `default` — әдепкі мән (міндетті емес). Мүмкін мәндер [Деректер көзі түріндегі тарифтік опцияға арналған schema секциясы](/kz/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_option_datasource) бөлімінде берілген.
   * `datasource.type` — бұлттық платформа нысанының түрі. `az` мәнін көрсетіңіз.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Қолжетімділік аймағы үшін `datasource` опциясының сипаттамасының мысалы, `YAML` форматы</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Қолжетімділік аймағы
  type: string
  default: gz1
  datasource:
    type: az
```

</div>
</div>

[20 суретте](#pic_option_datasource_az) жоғарыда сипатталған опцияның тарифтік жоспарды конфигурациялау шеберінде қалай көрсетілетіні берілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_datasource_az" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_datasource_az.png" alt="pic1" class="pp-img--align-left" width="45%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">20 сурет — datasource типті тарифтік опция (қолжетімділік аймағы)</div>
</div>

## datasource типті тарифтік опция (желі ішкі желісі) {params[number=1.15;position=prefix;anchor=option_datasource_subnet]}

`parameters/<OPTION_NAME>.yaml` файлын келесі түрде толтырыңыз:

1. `actions` параметрін көрсетіңіз.
1. `schema` бөлімінде келесі параметрлерді орнатыңыз:

   * `description` — тарифтік опцияның атауы.
   * `hint` — тарифтік опцияның сипаттамасы (міндетті емес).
   * `type` — тарифтік опцияның түрі. `string` мәнін көрсетіңіз.
   * `datasource.type` — бұлттық платформа нысанының түрі. `subnet` мәнін көрсетіңіз.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Желі ішкі желісі үшін `datasource` опциясының сипаттамасының мысалы, `YAML` форматы</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Желі
  type: string
  datasource:
    type: subnet
```

</div>
</div>

[21 суретте](#pic_option_datasource_subnet) жоғарыда сипатталған опцияның тарифтік жоспарды конфигурациялау шеберінде қалай көрсетілетіні берілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_datasource_subnet" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_datasource_subnet.png" alt="pic1" class="pp-img--align-left" width="40%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">21 сурет — datasource типті тарифтік опция (желі ішкі желісі)</div>
</div>

## datasource типті тарифтік опция (желі) {params[number=1.16;position=prefix;anchor=option_datasource_net]}

`parameters/<OPTION_NAME>.yaml` файлын келесі түрде толтырыңыз:

1. `actions` параметрін көрсетіңіз.
1. `schema` бөлімінде келесі параметрлерді орнатыңыз:

   * `description` — тарифтік опцияның атауы.
   * `hint` — тарифтік опцияның сипаттамасы (міндетті емес).
   * `type` — тарифтік опцияның түрі. `string` мәнін көрсетіңіз.
   * `datasource.type` — бұлттық платформа нысанының түрі. `network` мәнін көрсетіңіз.
   * `datasource.value_is` — ақпарат шығару түрі. Мәндер қолжетімді:
      * `uuid` — желінің UUID-ін көрсету.
      * `name` — желінің атауын көрсету.
   * `datasource.filter` — фильтрлер (міндетті емес). Мүмкін фильтрлер [Деректер көзі түріндегі тарифтік опцияға арналған schema секциясы](/kz/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_option_datasource) бөлімінде берілген.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Желі үшін `datasource` опциясының сипаттамасының мысалы, `YAML` форматы</div>
<div class="pp-caption-block__content">

```yaml
actions:
- create
- update

schema:
  description: Ішкі желі
  hint: Ішкі желі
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

[22 суретте](#pic_option_datasource_net) жоғарыда сипатталған опцияның тарифтік жоспарды конфигурациялау шеберінде қалай көрсетілетіні берілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_datasource_net" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_datasource_net.png" alt="pic1" class="pp-img--align-left" width="55%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">22 сурет — datasource типті тарифтік опция (желі)</div>
</div>

## Дискті тарифтік опциялар файлдары арқылы сипаттау {params[number=1.17;position=prefix;anchor=IBoption_fill_in_volume]}

Диск екі тарифтік опциямен (екі бөлек YAML-файлмен) сипатталады:

* Диск түрі — `datasource` типті тарифтік опция арқылы.
* Диск өлшемі — өзгеру қадамы 1 болатын `integer` типті тарифтік опция арқылы.

Дискті сипаттау үшін:

1. Бұлттық платформаның диск түрлері туралы деректерін алатын `datasource` типті тарифтік опцияны `parameters/<OPTION_NAME>.yaml` файлында сипаттаңыз:

   1. `actions` параметрін көрсетіңіз.
   1. `schema` бөлімінде келесі параметрлерді орнатыңыз:

      * `description` — тарифтік опцияның атауы.
      * `hint` — тарифтік опцияның сипаттамасы (міндетті емес).
      * `type` — тарифтік опцияның түрі. `string` мәнін көрсетіңіз.
      * `default` — әдепкі мән (міндетті емес). Мүмкін мәндер [Деректер көзі түріндегі тарифтік опцияға арналған schema секциясы](/kz/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_option_datasource) бөлімінде берілген.
      * `tag` — тег. Тег диск түрін сипаттайтын опцияны диск өлшемін сипаттайтын опциямен байланыстырады.
      * `datasource.type` — бұлттық платформа нысанының түрі. `volume_type` мәнін көрсетіңіз.
      * `datasource.filter` — фильтрлер (міндетті емес). Мүмкін фильтрлер [Деректер көзі түріндегі тарифтік опцияға арналған schema секциясы](/kz/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/iboption#iboption_option_datasource) бөлімінде берілген.

         Егер фильтрлер көрсетілмесе, бұлттық платформа қолдайтын барлық диск түрлері көрсетіледі.

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Диск түрі үшін `datasource` опциясының сипаттамасының мысалы, `YAML` форматы</div>
   <div class="pp-caption-block__content">

   ```yaml
   actions:
   - create
   - update

   schema:
     description: Диск түрі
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
1. Бөлек `parameters/<OPTION_NAME>.yaml` файлында диск өлшемін өзгеру қадамы 1 болатын `integer` типті тарифтік опция арқылы сипаттаңыз:

   1. `actions` параметрін көрсетіңіз.
   1. `schema` бөлімінде келесі параметрлерді орнатыңыз:

      * `description` — тарифтік опцияның атауы.
      * `hint` — тарифтік опцияның сипаттамасы (міндетті емес).
      * `type` — тарифтік опцияның түрі. `integer` мәнін көрсетіңіз.
      * `default` — әдепкі мән (міндетті емес).
      * `maximum` және `minimum` — максималды және минималды мәндер (міндетті емес).
      * `tag` — тег. Мән диск түрін сипаттайтын файлдағыдай болуы керек.

      <info>

      

      Диск өлшемі ГБ-пен өлшенеді.

      

      </info>

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Өзгеру қадамы 1 болатын `integer` типті тарифтік опция арқылы диск өлшемін сипаттау мысалы, `YAML` форматы</div>
   <div class="pp-caption-block__content">

   ```yaml
   actions:
   - create
   - update

   schema:
     description: Диск өлшемі
     type: integer
     default: 100
     minimum: 100
     tag: disk1
   ```
   
   </div>
   </div>

<warn>



Диск құны бұлттық платформаның тарифтерімен анықталады, сондықтан оны тарифтік опцияның сипаттамасында орнату мүмкін емес.

</warn>

[23 суретте](#pic_option_fill_in_volume) жоғарыда сипатталған опциялардың (диск түрі мен өлшемі) тарифтік жоспарды конфигурациялау шеберінде қалай көрсетілетіні берілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_option_fill_in_volume" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/Option_datasource_volume.png" alt="pic1" class="pp-img--align-left" width="40%" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">23 сурет — Диск өлшемі мен түрін теңшеуге мүмкіндік беретін integer және datasource типті тарифтік опциялар</div>
</div>