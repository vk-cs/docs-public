# Ресурс ivkcs_compute_instance_reboot {params[number=1;position=prefix;anchor=ivkcs_compute_instance_reboot]}

Аргумент ресурса `ivkcs_compute_instance_reboot` приведен в [таблице 1](#tab_arguments).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_arguments" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Аргумент ресурса ivkcs_compute_instance_reboot</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 15.3846%;">
<col style="width: 38.4615%;">
<col style="width: 15.3846%;">
<col style="width: 15.3846%;">
<col style="width: 15.3847%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
<th class="tableblock halign-left valign-top">Пересоздание ресурса при изменении значения</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`instance`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
ID хоста, который будет перезагружен.

ID вычисляется ресурсом, создающим хост (ресурс `vkcs_compute_instance` провайдера VK CS)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Если перезагрузка происходит сразу после создания ВМ, используйте паузу между созданием и перезагрузкой. Пауза обеспечит завершение всех процессов, происходящих во время создания ВМ.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример ресурса `ivkcs_compute_instance_reboot` с паузой</div>
<div class="pp-caption-block__content">

```hcl
# Создание паузы
resource "time_sleep" "before_reboot" {
  create_duration = "30s"

  depends_on = [
    # Зависимость от создания ВМ и присоединения дисков
    vkcs_compute_instance.compute,
    vkcs_compute_volume_attach.attached,
  ]
}

# Перезагрузка ВМ
resource "ivkcs_compute_instance_reboot" "reboot" {
  instance = vkcs_compute_instance.compute.id

  depends_on = [
    # Зависимость от паузы
    time_sleep.before_reboot,
  ]
}

# Выполнение скриптов
resource "ivkcs_agent_exec" "start" {
  …
  depends_on = [
    # Зависимость от перезагрузки ВМ
    ivkcs_compute_instance_reboot.reboot,
  ]
  …
}
```

</div>
</div>
