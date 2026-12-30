# Входные переменные для конфигурации ресурсов {params[number=1;position=prefix;anchor=tf_manifest_variable]}

Опишите входные переменные для конфигурации ресурсов. Переменные можно условно поделить на группы, приведенные в [таблице 1](#tab_tf_variables).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_tf_variables" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Переменные Terraform</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 22.2222%;">
<col style="width: 55.5555%;">
<col style="width: 22.2223%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Группа</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Возможные типы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Специальные</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Переменные, позволяющие использовать данные, полученные от брокера.

Поддерживаются следующие переменные:

* `instance_uuid` — идентификатор развертывания сервиса. Используется для описании большинства ресурсов провайдера iVK CS.
* `email` — email пользователя, подключившего сервис.

При объявлении таких переменных в манифесте, их значение будет получено Terraform автоматически</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Внешние</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Переменные, позволяющие задать значения тарифных опций, которые настраиваются в мастере конфигурации тарифного плана.

Имя переменной должно соответствовать имени YAML-файла тарифной опции.

Кроме объявления такой переменной в манифесте, она должна быть:

* Описана как тарифная опция в своем YAML-файле.
* Указана в тарифном плане (файл `plans/<PLAN_NAME>/plan.yaml`).
* Указана в мастере конфигурации тарифного плана (файл `plans/<PLAN_NAME>/display.yaml`).

Для внешней переменной можно задать значение по умолчанию. Оно будет применено, если не удалось получить внешнее значение</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">number, string, boolean</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Локальные</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Переменные, использующиеся только в манифесте. Задайте значение в аргументе `default` при объявлении переменной</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Типы, поддерживаемые Terraform</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<warn>



При объявлении переменной укажите тип в параметре `type`.

</warn>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример объявления специальных переменных</div>
<div class="pp-caption-block__content">

```hcl
# Идентификатор развертывания сервиса
variable "instance_uuid" {
  type    = string
}

# Email пользователя
variable "email" {
  type    = string
}
```

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример объявления внешних и локальных переменных</div>
<div class="pp-caption-block__content">

```hcl
# Имя виртуальной сети, где будет создана ВМ
variable "sub_network" {
  type    = string
  default = "test-net"
}

# Количество CPU для ВМ
variable "flavor_vcpus" {
  type    = number
  default = 2
}
```

</div>
</div>

При описании входных переменных можно использовать блоки `locals`. С помощью них можно задать переменные с использованием вычислений, в том числе вычислений на основе других объявленных переменных.
