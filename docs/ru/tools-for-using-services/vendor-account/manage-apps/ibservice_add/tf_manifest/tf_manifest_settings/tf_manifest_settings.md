# Файл settings.yaml {params[number=1;position=prefix;anchor=tf_manifest_settings]}

В файле `settings.yaml` укажите параметры, приведенные в [таблице 1](#tab_setting).

<info>



Если в сервисном пакете нет файла `settings.yaml`, к манифестам Terraform будут применены значения параметров по умолчанию.

</info>

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_setting" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Параметры в файле settings.yaml</div>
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
<th class="tableblock halign-left valign-top">Обязательный</th>
<th class="tableblock halign-left valign-top">Значение по умолчанию</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">preset</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Версия пресета — набор провайдеров для манифестов Terraform. Возможные значения:

* `base_v2` — стабильный пресет с VK CS 0.5.5, iVK CS 1.0.1.
* `base_v3` — стабильный пресет с VK CS 0.7.1, iVK CS 1.2.0.
* `base_alpha` — текущий тестируемый пресет.

При появлении новых версий пресетов старые версии остаются доступными к использованию</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Последний стабильный пресет</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">retry</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет, выполнять или нет повторное развертывание инфраструктуры, если первое выполнение манифеста Terraform завершилось с ошибкой. Возможные причины ошибки:

* Синтаксические или логические ошибки в манифесте.
* Нет доступа к облачной платформе.
* Во время мониторинга не получен `health check` (подробнее — в разделе [Мониторинг](../tf_manifest_monitoring/#tf_manifest_monitoring)).
* Выполнение скриптов завершилось с ошибкой.

Возможные значения:

* `yes` — включить повторные попытки развертывания инфраструктуры.
* `no` — отключить повторные попытки развертывания инфраструктуры</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`yes`</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример файла `settings.yaml`</div>
<div class="pp-caption-block__content">

```yaml
preset: base_v3
retry: no
```

</div>
</div>