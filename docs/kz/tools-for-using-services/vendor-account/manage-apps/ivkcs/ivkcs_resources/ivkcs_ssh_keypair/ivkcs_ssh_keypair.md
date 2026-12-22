# ivkcs_ssh_keypair ресурсы {params[number=1;position=prefix;anchor=ivkcs_ssh_keypair]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

`ivkcs_ssh_keypair` ресурсының аргументі [1 кестеде](#tab_arguments) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_arguments" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">1 кесте — ivkcs_ssh_keypair ресурсының аргументі</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 13.3333%;">
<col style="width: 33.3333%;">
<col style="width: 13.3333%;">
<col style="width: 13.3333%;">
<col style="width: 13.3333%;">
<col style="width: 13.3335%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Пішімі</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
<th class="tableblock halign-left valign-top">Әдепкі мәні</th>
<th class="tableblock halign-left valign-top">Мән өзгергенде ресурсты қайта жасау</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`bit_size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Жабық және ашық SSH-кілттердің өлшемі.

<info>



ОЖ-де SSH-кілттердің ең аз өлшеміне шектеу бар-жоғын тексеріңіз.

</info></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2048</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

`ivkcs_ssh_keypair` ресурсы [2 кестеде](#tab_attributes) келтірілген атрибуттарды қайтарады.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_attributes" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">2 кесте — ivkcs_ssh_keypair ресурсының атрибуттары</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`public_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`RSA` пішіміндегі ашық SSH-кілт. [ivkcs_user_data ресурсы](../ivkcs_user_data/#ivkcs_user_data) ресурсының `ssh_authorized_keys` аргументінде қолданылады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`private_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
ВМ-мен байланыс орнатуға арналған `RSA` пішіміндегі жабық SSH-кілт</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">`ivkcs_ssh_keypair` ресурсының мысалы</div>
<div class="pp-caption-block__content">

```hcl
resource "ivkcs_ssh_keypair" "key" {
  bit_size = 3072
}
```

</div>
</div>