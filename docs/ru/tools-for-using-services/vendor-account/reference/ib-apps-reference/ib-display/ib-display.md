Конфигурационный файл `display.yaml` описывает, как тарифный план будет отображаться в [матрице тарифных планов](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_wizard) вашего приложения.

Основные секции файла:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`pages`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Описывает все [страницы](#wizard_pages) мастера конфигурации тарифного плана, кроме первой и последней.

Если параметр не указан, мастер конфигурации будет состоять только из автоматически формируемых страниц</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`entities`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Описывает тарифицируемые [элементы инфраструктуры VK Cloud](#wizard_entities):

* ВМ;
* балансировщики нагрузки;
* внешние IP-адреса.

В мастере конфигурации тарифного плана будет отображаться стоимость этих элементов. Она рассчитывается автоматически в соответствии с тарифами VK Cloud</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

## Массив pages {params[anchor=wizard_pages]}




















Массив описывает страницы мастера конфигурации для тарифного плана. На каждой странице отображается одна или несколько групп тарифных опций. Максимальное количество страниц — 5.

<warn>



Каждая тарифная опция плана должна входить в одну и только одну группу.

</warn>

Параметры массива `pages`:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя страницы мастера конфигурации, не более 32 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`groups`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Группы тарифных опций, отображаемые на конкретной странице мастера конфигурации</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`groups.name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя группы тарифных опций, не более 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`groups.parameters`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Список имен тарифных опций, входящих в группу.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Список, элемент списка — `string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`groups.parameters.name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции, совпадающее с именем YAML-файла этой опции: `<ИМЯ_ОПЦИИ>`.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

По умолчанию в мастере конфигурации тарифного плана отображаются все группы тарифных опций (`groups`), указанные в массиве `pages`. Для отображения или скрытия групп в зависимости от заданных условий используется [конструкция when](#when_construction).








Ниже показано, как будет отображаться мастер конфигурации тарифного плана из этого примера.

<img src="/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/assets/Wizard_IB_page.png" alt="pic1" class="pp-img--align-left" width="90%" />

## Массив entities {params[anchor=wizard_entities]}





















Массив описывает элементы инфраструктуры VK Cloud, которые будут тарифицироваться в рамках тарифного плана.

<warn>



[Манифесты Terraform](/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/tf-manifest) должны содержать описание элементов инфраструктуры из `entities`.

</warn>

По умолчанию в мастере конфигурации тарифного плана указывается стоимость всех элементов инфраструктуры, описанных в массиве `entities`. Для отображения или скрытия стоимости инфраструктуры в зависимости от заданных условий используется [конструкция when](#when_construction).

Общие параметры массива `entities`:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`entity`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип элемента инфраструктуры:

* `vm` — ВМ.
* `load_balancing` — балансировщик нагрузки.
* `floating_ip` — внешний IP-адрес.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`description`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Описание элемента инфраструктуры</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Пример описания страницы **Настройки сервиса** в мастере конфигурации тарифного плана:

```yaml
pages:
- name: Настройки сервиса # Имя страницы
  groups:
  - name: Сервер # Имя группы тарифных опций
    parameters:
    - name: network # Имя тарифной опции
    - name: vm
    - name: az

  - name: Системный диск
    parameters:
    - name: volume_size
    - name: volume_type
```







### ВМ {params[anchor=IBdisplay_vm]}






















Параметры массива `entities` для ВМ:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`count`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество ВМ, задается параметром `const` или `param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`count.const`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество ВМ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`count.param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции (`<ИМЯ_ОПЦИИ>`), значение которой определяет количество ВМ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип ВМ, задается параметром `const` или `param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor.const`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[ID шаблона конфигурации ВМ](/ru/tools-for-using-services/cli/openstack-cli#openstack-example)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor.param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции (`<ИМЯ_ОПЦИИ>`), описывающей тип ВМ: `datasource.type` = `flavor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диски ВМ. Каждый диск описывается секциями `type` и `size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline"), если в массиве `pages` указана опция типа `datasource.type` = `volume_type`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks.type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип диска, задается параметром `const` или `param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks.type.const`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип диска.

Возможные значения:

* `ceph-ssd` — диск типа SSD.
* `ceph-hdd` — диск типа HDD.
* `high-iops` — диск типа High-IOPS SSD (SSD с повышенной производительностью).</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks.type.param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции (`<ИМЯ_ОПЦИИ>`), описывающей тип диска: `datasource.type` = `volume_type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks.size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер диска, задается параметром `const` или `param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks.size.const`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер диска</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks.size.param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции (`<ИМЯ_ОПЦИИ>`), значение которой определяет размер диска</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
</tbody>
</table>

<warn>



Массив `disks` в описании ВМ является обязательным, если в массиве `pages` тарифного плана используется тарифная опция типа `datasource`, описывающая тип диска.

</warn>

Пример описания ВМ для мастера конфигурации тарифного плана:

```yaml
entities:
  - entity: vm
    description: Виртуальная машина
    count:
      const: 1
    flavor:
      param: ds-flavor # Имя тарифной опции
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






Ниже показано, как будет отображаться информация о стоимости инфраструктуры из этого примера в мастере конфигурации тарифного плана.

<img src="/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/assets/Wizard_IB_price.png" alt="pic1" class="pp-img--align-left" width="90%" />

### Балансировщик нагрузки {params[anchor=IBdisplay_lb]}























Параметры массива `entities` для балансировщика нагрузки:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`count`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество балансировщиков нагрузки, задается параметром `const` или `param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`count.const`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество балансировщиков</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`count.param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции (`<ИМЯ_ОПЦИИ>`), значение которой определяет количество балансировщиков</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
</tbody>
</table>

Пример описания балансировщика нагрузки для мастера конфигурации тарифного плана:

```yaml
entities:
  - entity: load_balancing
    count:
      param: number_balancing # Имя тарифной опции
```





### Внешний IP-адрес {params[anchor=IBdisplay_floating_ip]}
























Параметры массива `entities` для внешнего IP-адреса:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`count`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество внешних IP-адресов, задается параметром `const` или `param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`count.const`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество внешних IP-адресов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`count.param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции (`<ИМЯ_ОПЦИИ>`), значение которой определяет количество внешних IP-адресов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
</tbody>
</table>

Пример описания внешнего IP-адреса для мастера конфигурации тарифного плана:

```yaml
entities:
  - entity: floating_ip
    count:
      const: 1
```




## Конструкция when {params[anchor=when_construction]}

























Конструкция `when` управляет условным ветвлением при отображении мастера тарифного плана. Она содержит:

* Тип условия:

  * `when.in` — проверка равенства значений, заданных параметрами `key` и `values`. Условие выполнено, если значение `key` равно хотя бы одному из значений `values`.
  * `when.not_in` — проверка неравенства значений, заданных параметрами `key` и `values`. Условие выполнено, если значение `key` не равно ни одному из значений `values`.

* Критерии. Задаются параметрами `key` и `values` одним из способов:

  * Через параметр `param` — чтобы использовать значение конкретной тарифной опции.
  * Через параметр `const` — чтобы использовать фиксированное значение.

  В `key` можно задать одно значение, в `values` — одно или несколько.

Структура `when` в формате YAML:

```yaml
when:
  in: # или not_in
    key:
      param: <ИМЯ_ОПЦИИ> # или const: <ЗНАЧЕНИЕ>
    values:
      - const: <ЗНАЧЕНИЕ>
      - param: <ИМЯ_ОПЦИИ>
      ...
```
Здесь:

* `<ИМЯ_ОПЦИИ>` — имя тарифной опции, совпадающее с именем YAML-файла этой опции.
* `<ЗНАЧЕНИЕ>` — фиксированное значение.

<warn>



Ресурсы в [манифестах Terraform](/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/tf-manifest) должны быть описаны с учетом условий, заданных в конструкциях `when`.

</warn>



### Конструкция when в массиве pages {params[anchor=IBdisplay_when_in_pages]}


























В массиве `pages` конструкция `when` используется, чтобы задать условие, которое определяет, нужно ли в мастере конфигурации тарифного плана отображать группу тарифных опций.

<warn>



Поддерживается только первый уровень иерархии в условиях отображения групп. Если в группе опций указана конструкция `when`, тарифные опции из этой группы, перечисленные в массиве `parameters`, нельзя использовать в конструкции `when` в других группах.

</warn>

Одна и та же тарифная опция может использоваться в конструкциях `when` в разных группах. В зависимости от значения тарифной опции в мастере конфигурации будут отображаться те или иные группы.

При использовании конструкции `when` страница с группами тарифных опций будет скрыта, если одновременно выполняются следующие условия:

* В рамках одной страницы все группы имеют конструкцию `when`.
* В мастере конфигурации тарифного плана заданы такие значения тарифных опций, что условия во всех группах на этой странице не выполняются.

Пример использования конструкции `when` в массиве `pages`:

```yaml
pages:
- name: Настройки бекапа # Имя страницы
  groups:
  - name: High-frequency бекап # Имя группы тарифных опций
    parameters:
    - name: frequency_per_day # Имя тарифной опции
    when:
      in:
        key:
          param: backup_method # Имя тарифной опции
        values:
          - const: high-frequency
```

В этом примере группа `High-frequency бекап` с тарифной опцией `frequency_per_day` отобразится, если в мастере конфигурации пользователь выбрал значение `high-frequency` для тарифной опции `backup_method`. Далее пользователь сможет выбрать частоту создания бекапов.

Тарифная опция `backup_method`:

* может использоваться в конструкции `when` в других группах;
* должна быть указана в массиве `parameters` в другой группе.

Тарифная опция `frequency_per_day` не может использоваться в других группах:

* в конструкции `when` — потому что поддерживается только один уровень иерархии условий;
* в `parameters` — потому что одна тарифная опция может быть указана только в одной группе.


### Конструкция when в массиве entities {params[anchor=IBdisplay_when_in_entities]}



























В массиве `entities` конструкция `when` используется, чтобы задать условие, которое определяет, нужно ли в мастере конфигурации тарифного плана отображать стоимость элемента инфраструктуры, описанного в массиве `entities`.

Пример использования конструкции `when` в массиве `entities`:

```yaml
entities:
  - entity: vm
    description: alkair_software
    when:
      in:
        key:
          param: need_install_alkair_software # Имя тарифной опции
        values:
          - const: true
    flavor:
      const: 6a7a0690-943a-4921-936e-2849970ccfba # Тип ВМ (CPU, RAM). В этом примере ВМ с 2 CPU и 3 ГБ RAM
    count:
      const: 1
    disks:
      - type:
          const: high-iops # Тип диска
        size:
          const: 500 # Размер диска
```

В этом примере приведена настройка отображения стоимости ВМ для ПО Алькаир. Если пользователь выберет для тарифной опции `need_install_alkair_software` значение `true`, в мастере конфигурации тарифного плана будет отображена стоимость ВМ, описанной в элементе `entities.entity`.

<img src="/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/assets/when_entities.png" alt="pic1" class="pp-img--align-left" width="90%" />
