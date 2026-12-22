# Файл display.yaml {params[number=1;position=prefix;anchor=ib_display]}



<info>


This article was translated with the help of artificial intelligence.

</info>

To describe [Tariff plan configuration wizard](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_wizard), specify the parameters listed in [table 1](#tab_plans) in the `plans/<PLAN_NAME>/display.yaml` file.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_plans" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Параметры файла plans/<PLAN_NAME>/display.yaml</div>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">pages</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Описывает все страницы мастера конфигурации тарифного плана, кроме первой и последней.

Если параметр не указан, то мастер конфигурации будет состоять только из автоматически формируемых страниц</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив (подробнее — в разделе [Массив pages](../ib_display#IBdisplay_pages))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Нет</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">entities</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Описывает элементы инфраструктуры облачной платформы, чтобы в мастере конфигурации тарифного плана отображался расчет их стоимости:

* ВМ.
* Балансировщики нагрузки.
* Внешние IP-адреса.

Стоимость рассчитывается автоматически в соответствии с тарифами облачной платформы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив (подробнее — в разделе [Массив entities](../ib_display#IBdisplay_entities))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Да</p></td>
</tr>
</tbody>
</table>

</div>
</div>

## Массив pages {params[number=1.1;position=prefix;anchor=IBdisplay_pages]}

По умолчанию в мастере конфигурации тарифного плана отображаются и настраиваются все группы тарифных опций `groups`. Чтобы настроить отображение групп в зависимости от условий, используйте конструкцию `when` (подробнее — в разделе [Конструкция when](../ib_display#IBdisplay_when)).

Чтобы описать страницы мастера конфигурации тарифного плана ([рисунок 1](#pic_wizard_ib_page)):

1. В файле `plans/<PLAN_NAME>/display.yaml` укажите массив `pages`.
1. В `pages` задайте:

   * Параметр `name` — имя страницы. Не должно превышать 32 символа.
   * Массив `groups`.

1. В `groups` опишите группы тарифных опций для конкретной страницы мастера конфигурации тарифного плана. Для каждой группы задайте:

   * Параметр `name` — имя группы тарифных опций. Не должно превышать 255 символов.
   * Массив `parameters` — тарифные опции, входящие в группу.

1. В `parameters` для каждой тарифной опции укажите параметр `name` — имя ее YAML-файла.

   В интерфейсе магазина тарифные опции будут отображаться с именами, заданными в секции `schema` в их YAML-файлах.

   <warn>

   

   Одна и та же тарифная опция может быть указана только в одной группе.

   

   </warn>
1. Опишите последующие страницы мастера конфигурации тарифного плана таким же образом. Максимальное количество страниц — 5.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_wizard_ib_page" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../../assets/Wizard_IB_page.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 1 — Мастер конфигурации тарифного плана</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания страницы **Настройки сервиса** мастера конфигурации тарифного плана</div>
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



Все тарифные опции плана должны быть указаны в файле `plans/<PLAN_NAME>/display.yaml`.

</warn>

## Массив entities {params[number=1.2;position=prefix;anchor=IBdisplay_entities]}

По умолчанию в мастере конфигурации тарифного плана рассчитывается стоимость всех элементов инфраструктуры, описанных в массиве `entities`. Чтобы настроить отображение стоимости инфраструктуры в зависимости от условий, используйте конструкцию `when` (подробнее — в разделе [Конструкция when](../ib_display#IBdisplay_when)).

Тип элемента инфраструктуры определяется в параметре `entities.entity`:

* `vm` — ВМ.
* `load_balancing` — балансировщик нагрузки.
* `floating_ip` — внешний IP-адрес.

<warn>



Манифесты Terraform должны содержать описание элементов инфраструктуры из `entities`.

</warn>

### ВМ {params[number=1.2.1;position=prefix;anchor=IBdisplay_vm]}

Чтобы в мастере конфигурации тарифного плана рассчитывалась стоимость ВМ ([рисунок 2](#pic_wizard_ib_price)):

1. В файле `plans/<PLAN_NAME>/display.yaml` укажите массив `entities`.
1. В `entities` задайте следующие параметры:

   * `entity` — тип элемента инфраструктуры. Укажите `vm`.
   * `description` — описание ВМ (опционально).
   * `count.const` или `count.param` — количество ВМ.

      Чтобы задать константу, укажите параметр `count.const` и его значение.

      Чтобы количество ВМ определялось значением тарифной опции, укажите параметр `count.param` и имя соответствующего YAML-файла.
   * `flavor.const` или `flavor.param` — тип ВМ.

      Чтобы задать константу, укажите параметр `flavor.const` и ID типа ВМ.

      Чтобы тип ВМ определялся значением тарифной опции, укажите параметр `flavor.param` и имя YAML-файла, описывающего тип ВМ (`datasource.type` = `flavor`).

1. Опишите диски ВМ с помощью массива `disks` (опционально, если в конфигурации инфраструктуры нет тарифной опции типа `datasource.type` = `volume_type`).

   1. Для каждого диска задайте следующие параметры:

      * `type.const` или `type.param` — тип диска.

         Чтобы тип диска определялся значением тарифной опции, укажите параметр `type.param` и имя YAML-файла тарифной опции, описывающего тип диска (`datasource.type` = `volume_type`).

         Чтобы задать константу, укажите параметр `type.const` и одно из значений:

         * `ceph-ssd` — диск типа SSD.
         * `ceph-hdd` — диск типа HDD.
         * `high-iops` — диск типа High-IOPS SSD (SSD с повышенной производительностью).

      * `size.const` или `size.param` — размер диска.

         Чтобы задать константу, укажите параметр `size.const` и его значение.

         Чтобы размер диска определялся значением тарифной опции, укажите параметр `size.param` и имя соответствующего YAML-файла тарифной опции.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_wizard_ib_price" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../../assets/Wizard_IB_price.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 2 — Мастер конфигурации тарифного плана. Информация о стоимости инфраструктуры</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания ВМ для мастера конфигурации тарифного плана</div>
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



Если в конфигурации инфраструктуры сервиса используется тарифная опция типа `datasource`, описывающая тип диска, то при описании ВМ массив `disks` обязательно должен быть заполнен.

</warn>

### Балансировщик нагрузки {params[number=1.2.2;position=prefix;anchor=IBdisplay_lb]}

Чтобы в мастере конфигурации тарифного плана рассчитывалась стоимость балансировщика нагрузки:

1. В файле `plans/<PLAN_NAME>/display.yaml` укажите массив `entities`.
1. В `entities` задайте следующие параметры:

   * `entity` — тип элемента инфраструктуры. Укажите `load_balancing`.
   * `count.const` или `count.param` — количество балансировщиков нагрузки.

      Чтобы задать константу, укажите параметр `count.const` и его значение.

      Чтобы количество балансировщиков нагрузки определялось значением тарифной опции, укажите параметр `count.param` и имя соответствующего YAML-файла.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания балансировщика нагрузки для мастера конфигурации тарифного плана</div>
<div class="pp-caption-block__content">

```yaml
entities:
  - entity: load_balancing
    count:
      param: number_balancing # Имя YAML-файла тарифной опции
```

</div>
</div>

### Внешний IP-адрес {params[number=1.2.3;position=prefix;anchor=IBdisplay_floating_ip]}

Чтобы в мастере конфигурации тарифного плана рассчитывалась стоимость внешнего IP-адреса:

1. В файле `plans/<PLAN_NAME>/display.yaml` укажите массив `entities`.
1. В `entities` задайте следующие параметры:

   * `entity` — тип элемента инфраструктуры. Укажите `floating_ip`.
   * `count.const` или `count.param` — количество внешних IP-адресов.

      Чтобы задать константу, укажите параметр `count.const` и его значение.

      Чтобы количество внешних IP-адресов определялось значением тарифной опции, укажите параметр `count.param` и имя соответствующего YAML-файла.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример описания внешнего IP-адреса для мастера конфигурации тарифного плана</div>
<div class="pp-caption-block__content">

```yaml
entities:
  - entity: floating_ip
    count:
      const: 1
```

</div>
</div>

## Конструкция when {params[number=1.3;position=prefix;anchor=IBdisplay_when]}

Конструкция `when` управляет условным ветвлением. Она включает:

* Тип условия:

   * `when.in` — проверка равенства значений, заданных в параметрах `key` и `values`. Условие выполнено, если значение в `key` равно хотя бы одному из значений в `values`.
   * `when.not_in` — проверка неравенства значений, заданных в параметрах `key` и `values`. Условие выполнено, если значение в `key` не равно всем значениям в `values`.

* Критерии. Задаются в параметрах `key` и `values` одним из способов:

   * Через параметр `param` — чтобы использовать значение конкретной тарифной опции.
   * Через параметр `const` — чтобы использовать константу.

   В `key` можно задать одно значение, в `values` — одно или несколько.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Структура `when` в формате YAML</div>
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

Здесь:

* `<OPTION>` — имя YAML-файла тарифной опции.
* `<VALUE>` — значение константы.

<warn>



Ресурсы в манифестах Terraform должны быть описаны с учетом условий, заданных в конструкциях `when`.

</warn>

### В массиве pages {params[number=1.3.1;position=prefix;anchor=IBdisplay_when_in_pages]}

В массиве `pages` в конструкции `when` задается условие, определяющее отображать или нет группу тарифных опций.

<warn>



Поддерживается только первый уровень иерархии в зависимостях между группами. Если в группе указана конструкция `when`, тарифные опции этой группы (указанные в `parameters`) нельзя использовать в конструкции `when` в других группах.

</warn>

При использовании конструкции `when` страница с группами тарифных опций будет скрыта, если выполняются следующие условия:

* В рамках одной страницы все группы имеют конструкцию `when`.
* В мастере конфигурации тарифного плана заданы такие значения тарифных опций, что условия во всех группах на этой странице не выполняются.

Одна и та же тарифная опция может использоваться в конструкциях `when` в разных группах. В зависимости от значения тарифной опции будут отображаться те или иные группы.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример использования конструкции `when` в массиве `pages`</div>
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

В примере выше настраивается частота создания бекапов для метода high-frequency: если значение тарифной опции `backup_method` равно `high-frequency`, в мастере конфигурации тарифного плана отображать группу `High-frequency бекап` с тарифной опцией `frequency_per_day`.

Тарифная опция `backup_method`:

* Может использоваться в конструкции `when` в других группах.
* Должна быть задана в `parameters` в другой группе.

Тарифная опция `frequency_per_day` не может использоваться в других группах:

* В конструкции `when`, потому что поддерживается один уровень иерархии зависимостей.
* В `parameters`, потому что одна тарифная опция может быть указана только в одной группе.

### В массиве entities {params[number=1.3.2;position=prefix;anchor=IBdisplay_when_in_entities]}

В массиве `entities` в конструкции `when` задается условие, добавлять или нет стоимость элемента, описанного в `entities`, в стоимость инфраструктуры инстанса сервиса. Стоимость отображается в мастере конфигурации тарифного плана.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример использования конструкции `when` в массиве `entities`</div>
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

В примере выше приведена настройка отображения стоимости ВМ для ПО Алькаир: если значение тарифной опции `need_install_alkair_software` равно `true`, в мастере конфигурации тарифного плана отображать стоимость ВМ, описанной в `entities.entity` ([рисунок 3](#pic_alkair_included)).

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_alkair_included" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../../assets/when_entities.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 3 — Тарифная опция включена, стоимость ВМ для ПО Алькаир учитывается в стоимости инфраструктуры</div>
</div>