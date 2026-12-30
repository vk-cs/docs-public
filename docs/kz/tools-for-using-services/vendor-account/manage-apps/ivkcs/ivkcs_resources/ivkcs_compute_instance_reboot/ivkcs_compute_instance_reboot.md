# ivkcs_compute_instance_reboot ресурсы {params[number=1;position=prefix;anchor=ivkcs_compute_instance_reboot]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

`ivkcs_compute_instance_reboot` ресурсының аргументі [1 кестеде](#tab_arguments) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_arguments" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">1 кесте — ivkcs_compute_instance_reboot ресурсының аргументі</div>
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
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Пішімі</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
<th class="tableblock halign-left valign-top">Мән өзгергенде ресурсты қайта жасау</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`instance`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қайта жүктелетін хосттың ID-ы.

ID хостты жасайтын ресурс (VK CS провайдерінің `vkcs_compute_instance` ресурсы) арқылы есептеледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Егер қайта жүктеу ВМ жасалғаннан кейін бірден орындалса, жасау мен қайта жүктеу арасында кідірісті қолданыңыз. Кідіріс ВМ жасау кезінде жүріп жатқан барлық процестердің аяқталуын қамтамасыз етеді.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">`ivkcs_compute_instance_reboot` ресурсының кідіріспен мысалы</div>
<div class="pp-caption-block__content">

```hcl

# Кідіріс жасау
resource "time_sleep" "before_reboot" {
  create_duration = "30s"

  depends_on = [

# ВМ жасалуына және дискілердің қосылуына тәуелділік
    vkcs_compute_instance.compute,
    vkcs_compute_volume_attach.attached,
  ]
}

# ВМ қайта жүктеу
resource "ivkcs_compute_instance_reboot" "reboot" {
  instance = vkcs_compute_instance.compute.id

  depends_on = [

# Кідіріске тәуелділік
    time_sleep.before_reboot,
  ]
}

# Скрипттерді орындау
resource "ivkcs_agent_exec" "start" {
  …
  depends_on = [

# ВМ қайта жүктелуіне тәуелділік
    ivkcs_compute_instance_reboot.reboot,
  ]
  …
}
```

</div>
</div>