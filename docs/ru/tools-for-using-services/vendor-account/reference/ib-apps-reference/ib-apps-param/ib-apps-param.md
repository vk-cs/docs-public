Конфигурационный файл `service.yaml` содержит следующую информацию:

- [Общие параметры приложения](#app_parameters).
- [Массив plans](#ib-apps-param-service-plans) с именами тарифных планов. Эти имена используются только для описания сервисного пакета и не отображаются в интерфейсе Marketplace.
- [Секция preview](#service_options_for_matrix) с именами тарифных опций. Эти имена используются только для описания сервисного пакета и не отображаются в интерфейсе Marketplace.

## Общие параметры приложения {params[anchor=app_parameters]}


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
<th class="tableblock halign-left valign-top">Обязательный</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор сервиса UUID4 (ID), сформированный с помощью генератора UUID4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string (UUID4)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`revision`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ревизия сервиса. Сочетание ревизии и ID сервиса определяет его уникальность в Marketplace. Остальные параметры описывают характеристики конкретной ревизии сервиса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя сервиса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`short_description`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Краткое описание сервиса, которое будет отображаться в его карточке:

* в каталоге Marketplace;
* на вкладке **Описание сервиса** на странице сервиса.

Полное описание сервиса содержится в [файле full_description.md](/ru/tools-for-using-services/vendor-account/reference/ib-apps-full-description)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 120 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`singleton`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет, есть ли ограничение в один инстанс сервиса на один проект облачной платформы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`auto_bind`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет, нужно ли после развертывания сервиса автоматически создавать сервисную привязку</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`icon`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя файла с иконкой сервиса, находящегося в директории `images` [сервисного пакета](../../../instructions/manage-ib-apps/ib-add#service_pack_structure)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 512 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`help`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">URL документации сервиса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 512 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`bindable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет, можно ли создавать сервисные привязки для этого сервиса. Значение должно быть `true`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan_updateable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет, может ли пользователь переходить с одного тарифного плана на другой без удаления сервиса.

Значение параметра применяется для всех планов сервиса.

Для image-based приложений значение должно быть `false`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`deactivatable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет, можно ли временно приостановить использование сервиса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`bindings_retrievable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет, нужно ли повторять попытку создания сервисной привязки в течение определенного времени, если предыдущая попытка не удалась</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`instances_retrievable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет, нужно ли повторять попытку создания инстанса сервиса в течение определенного времени, если предыдущая попытка не удалась</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plans`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Содержит [имена тарифных планов](/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/ib-apps-param#ib-apps-param-service-plans) приложения</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`preview`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Содержит [имена тарифных опций](/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/ib-apps-param#service_options_for_matrix) для матрицы тарифных планов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

<warn>



Сочетание параметров `id` и `revision` должно быть уникальным в рамках Marketplace. Если приложение с такими же идентификатором и ревизией уже существует в Marketplace, то сервисный пакет не будет обновлен.

</warn>

На основании тарифных планов и опций, указанных в массивах `plans` и `preview`, формируется [матрица тарифных планов](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix).

























## Массив plans {params[anchor=ib-apps-param-service-plans]}



В массиве `plans` с помощью ключей `name` перечисляются имена тарифных планов (`<ИМЯ_ПЛАНА>`), которые будут доступны пользователю Marketplace.

Пример массива `plans`:

```yaml
plans:
    - name: free
    - name: basic
```

В этом примере перечислены тарифные планы `free` и `basic`. Их конфигурации должны быть описаны в директориях `plans/free` и `plans/basic` соответственно. В матрице тарифных планов эти планы будут отображаться с именами, заданными в параметре `description` файлов `plans/free/plan.yaml` и `plans/basic/plan.yaml`.

<warn>



Тарифные планы, не указанные в массиве `plans`, не отображаются в [матрице тарифных планов](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix) в Marketplace.

</warn>
























## Секция preview {params[anchor=service_options_for_matrix]}




Секция `preview` содержит массив `parameters`. В этом массиве с помощью ключей `name` перечисляются имена тарифных опций (`<ИМЯ_ОПЦИИ>`), которые будут доступны пользователю Marketplace. Массив может быть пустым.

Пример секции `preview`:

```yaml
preview:
  parameters:
  - name: groups
  - name: products
```

В этом примере перечислены тарифные опции `groups` и `products`. Они должны быть описаны в директории `parameters` в файлах `groups.yaml` и `products.yaml` соответственно. В матрице тарифных планов опции будут отображаться с именами, заданными в параметре `description` указанных YAML-файлов.

<warn>



Тарифные опции, не указанные в секции `preview`, не отображаются в [матрице тарифных планов](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix) в Marketplace.

</warn>























## Пример файла service.yaml {params[anchor=ibexample_service]}





```yaml
id: 72b70199-1823-40c8-aa7e-f43a23ddf380
revision: v. 1.0
name: VK Testers
short_description: Программа крауд-тестирования с многотысячным коммьюнити бета-тестировщиков и собственной платформой для работы с данными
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




















