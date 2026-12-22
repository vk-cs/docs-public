# Сервисный файл service.yaml {params[number=1;position=prefix;anchor=ibservice_param]}



<info>


This article was translated with the help of artificial intelligence.

</info>

В файле `service.yaml` укажите параметры и разделы, показанные в [таблице 1](#tab_ibservice_param).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_ibservice_param" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Параметры и разделы в файле service.yaml</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательно</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">id</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
UUID4 идентификатор сервиса (ID), сгенерированный с помощью генератора UUID4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string (UUID4)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">revision</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Ревизия сервиса. Сочетание ревизии и ID сервиса определяет его уникальность в магазине. Остальные параметры описывают характеристики конкретной ревизии сервиса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Имя сервиса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">short_description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Краткое описание сервиса, которое будет отображаться на его карточке в магазине.

Полное описание сервиса предоставляется в файле `full_description.md`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 120 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">singleton</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет, есть ли ограничение в один экземпляр сервиса на один проект облачной платформы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">auto_bind</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет, нужно ли автоматически создавать сервисный биндинг после развертывания сервиса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">icon</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет файл с изображением для иконки сервиса. Укажите имя файла, находящегося в директории `images`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 512 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">help</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
URL документации сервиса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 512 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">bindable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет, можно ли создавать сервисные биндинги для этого сервиса. Значение должно быть `true`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">plan_updateable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет, может ли пользователь переключаться с одного тарифного плана на другой без удаления сервиса.

Значение параметра применяется ко всем планам сервиса.

Для image-based приложений значение должно быть `false`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">deactivatable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет, можно ли временно приостановить использование сервиса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">bindings_retrievable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет, следует ли повторять попытку создания сервисного биндинга в течение определенного времени, если предыдущая попытка не удалась</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">instances_retrievable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет, следует ли повторять попытку создания экземпляра сервиса в течение определенного времени, если предыдущая попытка не удалась</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">plans</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет тарифные планы сервиса (подробнее — в разделе [Тарифные планы сервиса](#service_plans))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">preview</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет тарифные опции для матрицы тарифных планов (подробнее — в разделе [Тарифные опции для матрицы тарифных планов](#ibservice_param-service_options_for_matrix))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<err>



Сочетание ID и ревизии сервиса должно быть уникальным в рамках магазина. Если сервис с таким же идентификатором и ревизией уже существует в магазине, пакет сервиса не будет обновлен.

</err>

На основе тарифных планов и опций, указанных в разделах `plans` и `preview`, формируется матрица тарифных планов (подробнее — в разделе [Tariff plan matrix](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix)).

Пример файла `service.yaml` приведен в [Пример файла service.yaml](#ibexample_service).

## Тарифные планы сервиса {params[number=1.1;position=prefix;anchor=service_plans]}

Чтобы указать все тарифные планы сервиса:

1. Укажите массив `plans`.
1. Внутри массива перечислите имена тарифных планов `<PLAN_NAME>` в ключах `name`. Имена тарифных планов должны соответствовать именам директорий этих планов.

   <warn>

   

   Пользователю будут доступны только тарифные планы, перечисленные в массиве `plans`.

   

   </warn>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Перечисление тарифных планов сервиса</div>
<div class="pp-caption-block__content">

```yaml
plans:
    - name: <PLAN_NAME1>
    - name: <PLAN_NAME2>
```

</div>
</div>

## Тарифные опции для матрицы тарифных планов {params[number=1.2;position=prefix;anchor=ibservice_param-service_options_for_matrix]}

Чтобы указать тарифные опции для матрицы тарифных планов (из всех возможных, описанных в директории `parameters`):

1. Укажите раздел `preview` с массивом `parameters` внутри.
1. Внутри массива перечислите имена тарифных опций `<OPTION_NAME>` с помощью ключей `name`. Имена тарифных опций должны соответствовать именам YAML-файлов `parameters/<OPTION_NAME>.yaml`.

   Массив может быть пустым.

   В матрице тарифных планов опции будут отображаться с именами, заданными в YAML-файлах.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Перечисление тарифных опций сервиса</div>
<div class="pp-caption-block__content">

```yaml
preview:
    parameters:
    - name: <OPTION_NAME1>
    - name: <OPTION_NAME2>
```

</div>
</div>

## Пример файла service.yaml {params[number=1.3;position=prefix;anchor=ibexample_service]}

```yaml
id: 72b70199-1823-40c8-aa7e-f43a23ddf380
revision: v. 1.0
name: VK Testers
short_description: Программа крауд-тестирования с сообществом из тысяч бета-тестировщиков и собственной платформой для работы с данными
singleton: false
auto_bind: true
icon: icon.png
help: http://vk.cc/vktesters_po_faq
bindable: true
plan_updateable: false
deactivatable: false
bindings_retrievable: true
instances_retrievable: true

plans:
- name: free
- name: basic

preview:
  parameters:
  - name: api_requests_daily_limit
  - name: groups
  - name: products
```