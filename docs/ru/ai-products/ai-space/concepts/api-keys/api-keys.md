# API-ключи {params[number=1;position=prefix;anchor=ai-space-concepts-api-keys]}

API-ключ нужен, чтобы отправлять запросы к [моделям](../models#ai-space-concepts-models) из кода, скриптов, IDE и внешних систем. Ключ передается в каждом запросе. API совместим с API OpenAI.

Запрос к модели по ключу выполняется с правами владельца ключа — [пользователя или виртуального пользователя](../organization#ai-space-concepts-organization-users). Расход по ключу учитывается в [лимитах расходов](../billing#ai-space-concepts-balance-control) владельца, а также в лимитах проекта и организации.

В VK AI Space есть два вида ключей: личные ключи и ключи виртуального пользователя. Они различаются тем, от чьего имени выполняется запрос, где действует ключ и когда он перестает работать.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Личный ключ</th>
<th class="tableblock halign-left valign-top">Ключ виртуального пользователя</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">От чьего имени выполняется запрос</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">От имени пользователя, который создал ключ, с его правами</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">От имени виртуального пользователя проекта, с его правами</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Где действует</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Во всех проектах организации, в которых состоит пользователь</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">В проекте виртуального пользователя</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">В каком лимите учитывается расход</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">В лимите пользователя</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">В лимите виртуального пользователя. Лимит ограничивает суммарный расход по всем его ключам</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кто создает</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Любой пользователь — для себя</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Владелец и администраторы проекта, а также администраторы организации</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Когда перестает работать</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Когда пользователя исключают из организации, его ключи удаляются</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Когда виртуального пользователя отключают или удаляют. Уход сотрудников на ключ не влияет</p></td>
</tr>
</tbody>
</table>

Сервис хранит не само значение ключа, а только его хеш, и показывает его значение один раз при создании или перевыпуске.

Для каждого ключа сервис хранит дату последнего использования.

