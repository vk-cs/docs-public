# display.yaml файлы {params[number=1;position=prefix;anchor=ib_display]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Тарифтік жоспар конфигурациясының шебері](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_wizard) сипаттау үшін `plans/<PLAN_NAME>/display.yaml` файлында [1 кестеде](#tab_plans) келтірілген параметрлерді көрсетіңіз.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_plans" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 1 — plans/<PLAN_NAME>/display.yaml файлының параметрлері</div>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">pages</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тарифтік жоспарды баптау шеберінің бірінші және соңғы беттерден басқа барлық беттерін сипаттайды.

Параметр көрсетілмесе, баптау шебері тек автоматты түрде қалыптастырылатын беттерден тұрады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив (толығырақ — [pages массиві](../ib_display#IBdisplay_pages) бөлімінде)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Жоқ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">entities</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Бұлттық платформаның инфрақұрылым элементтерін сипаттайды, чтобы тарифтік жоспарды баптау шеберінде олардың құнының есебі көрсетілді:

* ВМ.
* Жүктеме балансирлеушілері.
* Сыртқы IP-адрестер.

Құн бұлттық платформаның тарифтеріне сәйкес автоматты түрде есептеледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив (толығырақ — [entities массиві](../ib_display#IBdisplay_entities) бөлімінде)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Иә</p></td>
</tr>
</tbody>
</table>

</div>
</div>

## pages массиві {params[number=1.1;position=prefix;anchor=IBdisplay_pages]}

Әдепкі бойынша тарифтік жоспарды баптау шеберінде `groups` тарифтік опциялар топтарының барлығы көрсетіледі және бапталады. Топтардың көрсетілуін шарттарға байланысты баптау үшін `when` құрылымын пайдаланыңыз (толығырақ — [when құрылымы](../ib_display#IBdisplay_when) бөлімінде).

Тарифтік жоспарды баптау шеберінің беттерін сипаттау үшін ([1 сурет](#pic_wizard_ib_page)):

1. `plans/<PLAN_NAME>/display.yaml` файлында `pages` массивін көрсетіңіз.
1. `pages` ішінде көрсетіңіз:

   * `name` параметрі — бет атауы. 32 таңбадан аспауы тиіс.
   * `groups` массиві.

1. `groups` ішінде тарифтік жоспарды баптау шеберінің нақты беті үшін тарифтік опциялар топтарын сипаттаңыз. Әр топ үшін көрсетіңіз:

   * `name` параметрі — тарифтік опциялар тобының атауы. 255 таңбадан аспауы тиіс.
   * `parameters` массиві — топқа кіретін тарифтік опциялар.

1. `parameters` ішінде әр тарифтік опция үшін `name` параметрін көрсетіңіз — оның YAML-файлының атауы.

   Дүкен интерфейсінде тарифтік опциялар олардың YAML-файлдарындағы `schema` бөлімінде берілген атаулармен көрсетіледі.

   <warn>

   

   Бір тарифтік опция тек бір топта ғана көрсетілуі мүмкін.

   

   </warn>
1. Тарифтік жоспарды баптау шеберінің келесі беттерін де осылай сипаттаңыз. Беттердің максималды саны — 5.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_wizard_ib_page" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../../assets/Wizard_IB_page.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 1 — Тарифтік жоспарды баптау шебері</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Тарифтік жоспарды баптау шеберінің **Сервисті баптау** бетін сипаттау мысалы</div>
<div class="pp-caption-block__content">

```yaml
pages:
- name: Настройки сервиса # Имя страницы
  groups:
  - name: Сервер # Имя группы тарифных опций
    parameters:
    - name: network # Имя YAML-файла тарифной опции
    - name: vm
    - name: az

  - name: Системный диск
    parameters:
    - name: volume_size
    - name: volume_type
```

</div>
</div>

<warn>



Жоспардың барлық тарифтік опциялары `plans/<PLAN_NAME>/display.yaml` файлында көрсетілуі тиіс.

</warn>

## entities массиві {params[number=1.2;position=prefix;anchor=IBdisplay_entities]}

Әдепкі бойынша тарифтік жоспарды баптау шеберінде `entities` массивінде сипатталған инфрақұрылым элементтерінің бәрінің құны есептеледі. Инфрақұрылым құнының көрсетілуін шарттарға байланысты баптау үшін `when` құрылымын пайдаланыңыз (толығырақ — [when құрылымы](../ib_display#IBdisplay_when) бөлімінде).

Инфрақұрылым элементінің түрі `entities.entity` параметрінде анықталады:

* `vm` — ВМ.
* `load_balancing` — жүктеме балансирлеуші.
* `floating_ip` — сыртқы IP-адрес.

<warn>



Terraform манифесттері `entities` құрамындағы инфрақұрылым элементтерінің сипаттамасын қамтуы тиіс.

</warn>

### ВМ {params[number=1.2.1;position=prefix;anchor=IBdisplay_vm]}

Тарифтік жоспарды баптау шеберінде ВМ құны есептелуі үшін ([2 сурет](#pic_wizard_ib_price)):

1. `plans/<PLAN_NAME>/display.yaml` файлында `entities` массивін көрсетіңіз.
1. `entities` ішінде келесі параметрлерді көрсетіңіз:

   * `entity` — инфрақұрылым элементінің түрі. `vm` көрсетіңіз.
   * `description` — ВМ сипаттамасы (міндетті емес).
   * `count.const` немесе `count.param` — ВМ саны.

      Константаны берсу үшін `count.const` параметрін және оның мәнін көрсетіңіз.

      ВМ саны тарифтік опцияның мәнімен анықталса, `count.param` параметрін және сәйкес YAML-файлдың атауын көрсетіңіз.
   * `flavor.const` немесе `flavor.param` — ВМ түрі.

      Константаны берсу үшін `flavor.const` параметрін және ВМ түрінің ID-сын көрсетіңіз.

      ВМ түрі тарифтік опцияның мәнімен анықталса, ВМ түрін сипаттайтын YAML-файлдың атауын (`datasource.type` = `flavor`) және `flavor.param` параметрін көрсетіңіз.

1. ВМ дисктерін `disks` массиві арқылы сипаттаңыз (инфрақұрылым баптауында `datasource.type` = `volume_type` түріндегі тарифтік опция болмаса, міндетті емес).

   1. Әр диск үшін келесі параметрлерді көрсетіңіз:

      * `type.const` немесе `type.param` — диск түрі.

         Диск түрі тарифтік опцияның мәнімен анықталса, диск түрін сипаттайтын тарифтік опцияның YAML-файлының атауын (`datasource.type` = `volume_type`) және `type.param` параметрін көрсетіңіз.

         Константаны берсу үшін `type.const` параметрін және мына мәндердің бірін көрсетіңіз:

         * `ceph-ssd` — SSD түріндегі диск.
         * `ceph-hdd` — HDD түріндегі диск.
         * `high-iops` — High-IOPS SSD түріндегі диск (жоғары өнімді SSD).

      * `size.const` немесе `size.param` — диск өлшемі.

         Константаны берсу үшін `size.const` параметрін және оның мәнін көрсетіңіз.

         Диск өлшемі тарифтік опцияның мәнімен анықталса, `size.param` параметрін және сәйкес тарифтік опция YAML-файлының атауын көрсетіңіз.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_wizard_ib_price" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../../assets/Wizard_IB_price.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 2 — Тарифтік жоспарды баптау шебері. Инфрақұрылым құны туралы ақпарат</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Тарифтік жоспарды баптау шебері үшін ВМ сипаттамасының мысалы</div>
<div class="pp-caption-block__content">

```yaml
entities:
  - entity: vm
    description: Виртуальная машина
    count:
      const: 1
    flavor:
      param: ds-flavor # Имя YAML-файла тарифной опции
    disks:
      - type:
          param: root_type
        size:
          param: root_size
      - type:
          param: data_type
        size:
          param: data_size
```

</div>
</div>

<warn>



Егер сервис инфрақұрылымының баптауында диск түрін сипаттайтын `datasource` түріндегі тарифтік опция қолданылса, онда ВМ сипаттау кезінде `disks` массиві міндетті түрде толтырылуы тиіс.

</warn>

### Жүктеме балансирлеуші {params[number=1.2.2;position=prefix;anchor=IBdisplay_lb]}

Тарифтік жоспарды баптау шеберінде жүктеме балансирлеушінің құны есептелуі үшін:

1. `plans/<PLAN_NAME>/display.yaml` файлында `entities` массивін көрсетіңіз.
1. `entities` ішінде келесі параметрлерді көрсетіңіз:

   * `entity` — инфрақұрылым элементінің түрі. `load_balancing` көрсетіңіз.
   * `count.const` немесе `count.param` — жүктеме балансирлеушілерінің саны.

      Константаны берсу үшін `count.const` параметрін және оның мәнін көрсетіңіз.

      Жүктеме балансирлеушілерінің саны тарифтік опцияның мәнімен анықталса, `count.param` параметрін және сәйкес YAML-файлдың атауын көрсетіңіз.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Тарифтік жоспарды баптау шебері үшін жүктеме балансирлеушісінің сипаттамасының мысалы</div>
<div class="pp-caption-block__content">

```yaml
entities:
  - entity: load_balancing
    count:
      param: number_balancing # Имя YAML-файла тарифной опции
```

</div>
</div>

### Сыртқы IP-адрес {params[number=1.2.3;position=prefix;anchor=IBdisplay_floating_ip]}

Тарифтік жоспарды баптау шеберінде сыртқы IP-адрестің құны есептелуі үшін:

1. `plans/<PLAN_NAME>/display.yaml` файлында `entities` массивін көрсетіңіз.
1. `entities` ішінде келесі параметрлерді көрсетіңіз:

   * `entity` — инфрақұрылым элементінің түрі. `floating_ip` көрсетіңіз.
   * `count.const` немесе `count.param` — сыртқы IP-адрестердің саны.

      Константаны берсу үшін `count.const` параметрін және оның мәнін көрсетіңіз.

      Сыртқы IP-адрестердің саны тарифтік опцияның мәнімен анықталса, `count.param` параметрін және сәйкес YAML-файлдың атауын көрсетіңіз.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Тарифтік жоспарды баптау шебері үшін сыртқы IP-адрестің сипаттамасының мысалы</div>
<div class="pp-caption-block__content">

```yaml
entities:
  - entity: floating_ip
    count:
      const: 1
```

</div>
</div>

## when құрылымы {params[number=1.3;position=prefix;anchor=IBdisplay_when]}

`when` құрылымы шартты тармақталуды басқарады. Оған кіреді:

* Шарттың түрі:

   * `when.in` — `key` және `values` параметрлерінде берілген мәндердің теңдігін тексеру. `key` ішіндегі мән `values` ішіндегі мәндердің кем дегенде біріне тең болса, шарт орындалады.
   * `when.not_in` — `key` және `values` параметрлерінде берілген мәндердің тең еместігін тексеру. `key` ішіндегі мән `values` ішіндегі мәндердің барлығына тең болмаса, шарт орындалады.

* Өлшемшарттар. `key` және `values` параметрлерінде мына тәсілдердің бірімен беріледі:

   * `param` параметрі арқылы — нақты тарифтік опцияның мәнін пайдалану үшін.
   * `const` параметрі арқылы — константаны пайдалану үшін.

   `key` ішінде бір мән, `values` ішінде бір немесе бірнеше мән беруге болады.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">YAML пішіміндегі `when` құрылымы</div>
<div class="pp-caption-block__content">

```yaml
when:
  in: # Или not_in
    key:
      param: <OPTION> # Или const: <VALUE>
    values:
      - const: <VALUE>
      - param: <OPTION>
      ...
```

</div>
</div>

Мұнда:

* `<OPTION>` — тарифтік опция YAML-файлының атауы.
* `<VALUE>` — константаның мәні.

<warn>



Terraform манифесттеріндегі ресурстар `when` құрылымдарында берілген шарттарды ескере отырып сипатталуы тиіс.

</warn>

### pages массивінде {params[number=1.3.1;position=prefix;anchor=IBdisplay_when_in_pages]}

`pages` массивінде `when` құрылымында тарифтік опциялар тобын көрсетуге болатынын анықтайтын шарт беріледі.

<warn>



Топтар арасындағы тәуелділіктерде иерархияның тек бірінші деңгейі қолдау көрсетіледі. Егер топта `when` құрылымы көрсетілсе, бұл топтың тарифтік опцияларын (`parameters` ішінде көрсетілген) басқа топтардағы `when` құрылымында пайдалануға болмайды.

</warn>

`when` құрылымын пайдаланған кезде тарифтік опциялары бар бет келесі шарттар орындалғанда жасырылады:

* Бір бет шеңберінде барлық топтарда `when` құрылымы бар.
* Тарифтік жоспарды баптау шеберінде осы бетте барлық топтардағы шарттар орындалмайтындай тарифтік опциялардың мәндері берілген.

Бір тарифтік опция әр түрлі топтардағы `when` құрылымдарында пайдаланылуы мүмкін. Тарифтік опцияның мәніне байланысты сол немесе басқа топтар көрсетіледі.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">`pages` массивінде `when` құрылымын пайдалану мысалы</div>
<div class="pp-caption-block__content">

```yaml
pages:
- name: Настройки бекапа # Имя страницы
  groups:
  - name: High-frequency бекап # Имя группы тарифных опций
    parameters:
    - name: frequency_per_day # Имя YAML-файла тарифной опции
    when:
      in:
        key:
          param: backup_method # Имя YAML-файла тарифной опции
        values:
          - const: high-frequency
```

</div>
</div>

Жоғарыдағы мысалда high-frequency әдісі үшін бекап жасау жиілігі бапталады: егер `backup_method` тарифтік опциясының мәні `high-frequency` болса, тарифтік жоспарды баптау шеберінде `frequency_per_day` тарифтік опциясы бар `High-frequency бекап` тобын көрсетеді.

`backup_method` тарифтік опциясы:

* Басқа топтардағы `when` құрылымында пайдаланылуы мүмкін.
* Басқа топтағы `parameters` ішінде берілгені тиіс.

`frequency_per_day` тарифтік опциясы басқа топтарда пайдаланылуы мүмкін емес:

* `when` құрылымында, себебі тәуелділіктер иерархиясының бір деңгейі қолдау көрсетіледі.
* `parameters` ішінде, себебі бір тарифтік опция тек бір топта көрсетілуі мүмкін.

### entities массивінде {params[number=1.3.2;position=prefix;anchor=IBdisplay_when_in_entities]}

`entities` массивінде `when` құрылымында `entities` ішінде сипатталған элементтің құнын сервис инстансының инфрақұрылымының құнына қосу керектігін анықтайтын шарт беріледі. Құн тарифтік жоспарды баптау шеберінде көрсетіледі.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">`entities` массивінде `when` құрылымын пайдалану мысалы</div>
<div class="pp-caption-block__content">

```yaml
entities:
  - entity: vm
    description: alkair_software
    when:
      in:
        key:
          param: need_install_alkair_software # Имя YAML-файла тарифной опции
        values:
          - const: true
    flavor:
      const: 6a7a0690-943a-4921-936e-2849970ccfba # Тип ВМ (CPU, RAM). В данном примере тип ВМ с 2 CPU и 3 ГБ RAM
    count:
      const: 1
    disks:
      - type:
          const: high-iops # Тип диска
        size:
          const: 500 # Размер диска
```

</div>
</div>

Жоғарыдағы мысалда Алькаир БӘЖ үшін ВМ құнының көрсетілуі бапталған: егер `need_install_alkair_software` тарифтік опциясының мәні `true` болса, тарифтік жоспарды баптау шеберінде `entities.entity` ішінде сипатталған ВМ құны көрсетіледі ([3 сурет](#pic_alkair_included)).

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_alkair_included" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../../assets/when_entities.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 3 — Тарифтік опция қосылған, Алькаир БӘЖ үшін ВМ құны инфрақұрылым құнына ескеріледі</div>
</div>