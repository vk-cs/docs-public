# Параметры сервиса {params[number=1;position=prefix;anchor=saas_param]}

В JSON-файле укажите параметры сервиса, приведенные в [таблице 1](#tab_params).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_params" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Параметры сервиса</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 50%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">id</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Идентификатор сервиса UUID4 (ID), сформированный с помощью генератора UUID4</p></td>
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
Краткое описание сервиса, которое будет отображаться в его карточке в магазине</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, до 120 символов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">full_description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Полное описание сервиса, которое будет отображаться на его странице (подробнее — в разделе [Полное описание сервиса](/ru/tools-for-using-services/vendor-account/manage-apps/service_description#service_description_full))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">singleton</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет, есть ли ограничение в один инстанс сервиса на один проект облачной платформы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">auto_bind</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет, нужно ли после развертывания сервиса автоматически создавать сервисную привязку</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">icon</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
URL иконки сервиса (подробнее — в разделе [Иконка](/ru/tools-for-using-services/vendor-account/manage-apps/service_description#service_description_icon)).

Размер файла с иконкой не должен превышать 1 МБ. Размер изображения должен быть не менее 62×62 пикселя</p></td>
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
Определяет, можно ли создавать сервисные привязки для этого сервиса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">plan_updateable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет, может ли пользователь переходить с одного тарифного плана на другой без удаления сервиса.

Значение параметра применяется для всех планов сервиса.

Значение можно переопределить для конкретного плана (подробнее в разделе — [Параметры тарифного плана](../saas_plan#saas_plan_param))</p></td>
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
Определяет, нужно ли повторять попытку создания сервисной привязки в течение определенного времени, если предыдущая попытка не удалась</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">instances_retrievable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет, нужно ли повторять попытку создания инстанса сервиса в течение определенного времени, если предыдущая попытка не удалась</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">metadata</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет тестовые и открытые пространства имен магазина, в которых будут доступны тарифные планы сервиса.

Тестовые пространства имен задаются в ключе `test_ns`.

Открытые пространства имен задаются в ключе `prod_ns`.

Чтобы получить имена пространств имен, отправьте письмо на [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com).

Значение можно переопределить для конкретного тарифного плана.

Если параметр не задан, в секции `plans` укажите одноименный параметр для каждого тарифного плана отдельно (подробнее в разделе — [Параметры тарифного плана](../saas_plan#saas_plan_param)).

<warn>



Если `metadata` не задан в параметрах сервиса и в параметрах тарифного плана, такой план не будет отображаться в магазине.

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">map, ключи — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<err>



Сочетание ID и ревизии сервиса должно быть уникальным в рамках магазина. Если сервис с такими же идентификатором и ревизией уже существует в магазине, то конфигурация сервиса не будет обновлена.

</err>