Входные переменные для конфигурации ресурсов условно делятся на специальные, внешние и локальные.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Переменные, позволяющие использовать данные, полученные от брокера.

Поддерживаются следующие переменные:

* `instance_uuid` — идентификатор развертывания сервиса. Используется для описании большинства ресурсов провайдера iVK CS.
* `email` — email пользователя, подключившего сервис.

При объявлении таких переменных в манифесте, их значение будет получено Terraform автоматически</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Внешние</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Переменные, позволяющие задать значения тарифных опций, которые настраиваются в мастере конфигурации тарифного плана.

Имя переменной должно соответствовать имени YAML-файла тарифной опции.

Кроме объявления такой переменной в манифесте, она должна быть:

* Описана как тарифная опция в своем YAML-файле.
* Указана в тарифном плане (файл `plans/<ИМЯ_ПЛАНА>/plan.yaml`).
* Указана в мастере конфигурации тарифного плана (файл `plans/<ИМЯ_ПЛАНА>/display.yaml`).

Для внешней переменной можно задать значение по умолчанию. Оно будет применено, если не удалось получить внешнее значение</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`number`, `string`, `boolean`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Локальные</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Переменные, использующиеся только в манифесте. Значение переменной задается при ее объявлении в аргументе `default`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Любые типы, поддерживаемые Terraform</p></td>
</tr>
</tbody>
</table>

<warn>



Тип переменной должен быть указан при ее объявлении в параметре `type`.

</warn>

Пример объявления специальных переменных:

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

Пример объявления внешних и локальных переменных:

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

При описании входных переменных можно использовать блоки `locals`. Они позволяют вычислять значения переменных при их объявлении, в том числе через значения других объявленных переменных. Пример: [указание имени хоста с помощью локальной переменной](../../../manage-apps/ivkcs/ivkcs_resources/ivkcs_agent_init#if-hosts-names-examples).
