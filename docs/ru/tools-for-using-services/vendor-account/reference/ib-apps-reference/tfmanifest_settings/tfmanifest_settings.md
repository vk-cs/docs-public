Файл `settings.yaml` содержит параметры выполнения манифеста Terraform, описывающего развертывание вашего приложения.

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
<th class="tableblock halign-left valign-top">Обязательный</th>
<th class="tableblock halign-left valign-top">Значение по умолчанию</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`preset`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Версия пресета — набор провайдеров для манифестов Terraform. Возможные значения:

* `base_v2` — стабильный пресет с VK CS 0.5.5, iVK CS 1.0.1.
* `base_v3` — стабильный пресет с VK CS 0.7.1, iVK CS 1.2.0.
* `base_alpha` — текущий тестируемый пресет.

При появлении новых версий пресетов старые версии остаются доступными к использованию</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Последний стабильный пресет</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`retry`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет, выполнять или нет повторное развертывание инфраструктуры, если первое выполнение манифеста Terraform завершилось с ошибкой. Возможные причины ошибки:

* Синтаксические или логические ошибки в манифесте.
* Нет доступа к облачной платформе.
* Во время [мониторинга]() не получен `health check`.
* Выполнение скриптов завершилось с ошибкой.

Возможные значения:

* `yes` — включить повторные попытки развертывания инфраструктуры.
* `no` — отключить повторные попытки развертывания инфраструктуры</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`yes`</p></td>
</tr>
</tbody>
</table>

Пример файла `settings.yaml`:

```yaml
preset: base_v3
retry: no
```
