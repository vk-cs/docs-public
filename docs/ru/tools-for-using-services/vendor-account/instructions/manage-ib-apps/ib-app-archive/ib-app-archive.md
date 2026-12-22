# Перенос image-based приложения в архив {params[number=1;position=prefix;anchor=archive]}

В архив переносится конкретная ревизия image-based приложения, размещенная в тестовом пространстве имен.

Ревизия сервиса, перенесенная в архив, не будет отображаться в каталоге Marketplace.

Инстансы сервиса, созданные до переноса ревизии сервиса в архив, остаются доступными пользователю, но их нельзя обновить (изменить тарифный план или опции).

Чтобы перенести ревизию сервиса в архив:

<tabs>
<tablist>
<tab>Кабинет поставщика</tab>
<tab>Infra API</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. В разделе **Магазин приложений** нажмите кнопку **Перейти в кабинет поставщика**.
1. Перейдите на вкладку **Управление сервисами**.
1. Выберите нужный сервис в списке.
1. Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужной ревизии и выберите пункт **Архивировать**.
1. Подтвердите операцию, нажав кнопку **Архивировать**.

Для выбранной ревизии в списке будет отображаться статус `Архив`.

</tabpanel>
<tabpanel>



Выполните запрос с параметрами:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Значение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Метод запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`POST`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Путь запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/product/archive`

Здесь `<CLOUD_HOST>` — доменное имя облачной платформы `https://cloud.vk.ru`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`Content-Type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`application/json`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тело запроса (`--data`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
В теле запроса передается список сервисов.

Для каждого сервиса укажите следующие параметры:

* `id` — ID сервиса в формате UUID4.
* `revision` — ревизия сервиса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-service-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<SERVICE_TOKEN>` — сервисный ключ</p></td>
</tr>
</tbody>
</table>

Пример запроса на архивацию сервиса:

```console
$ curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/product/archive \
-H "Content-Type: application/json" \
-H "x-service-token: $token" \
--data '{
  "services": [
    {
      "id": "b27ee400-b045-43eb-8a7d-db48c280ba16",
      "revision": "v.1.1"
    }
  ]
}'
```

HTTP-коды ответа:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">204</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис перенесен в архив</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">400, 500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка выполнения запроса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка авторизации</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис не найден</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>