# ivkcs_s3 ресурсы {params[number=1;position=prefix;anchor=ivkcs_s3]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

`ivkcs_s3` ресурсының аргументі [1 кестеде](#tab_arguments) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_arguments" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">1 кесте — ivkcs_s3 ресурсының аргументтері</div>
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
<th class="tableblock halign-left valign-top">Аты</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Форматы</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
<th class="tableblock halign-left valign-top">Мән өзгергенде ресурсты қайта жасау</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
VK Object Storage бакетінің бірегей атауы.

<info>



Атаудың бірегейлігін қамтамасыз ету үшін қызметтің UUID орналастыру идентификаторын атау бөлігі ретінде пайдаланыңыз.

</info></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

`ivkcs_s3` ресурсы [2 кестеде](#tab_attributes) келтірілген атрибуттарды қайтарады.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_attributes" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">2 кесте — ivkcs_s3 ресурсының атрибуттары</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 22.2222%;">
<col style="width: 55.5555%;">
<col style="width: 22.2223%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Аты</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Форматы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`access`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакетке кіруге арналған ашық кілт</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`secret`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакетке кіруге арналған жабық кілт</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">`ivkcs_s3` ресурсының мысалы</div>
<div class="pp-caption-block__content">

```hcl
resource "ivkcs_s3" "test" {
  name = "<UUID>_bucket_test"
}
```

</div>
</div>