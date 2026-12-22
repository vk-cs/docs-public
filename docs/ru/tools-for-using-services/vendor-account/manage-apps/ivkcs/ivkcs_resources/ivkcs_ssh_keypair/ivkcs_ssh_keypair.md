# Ресурс ivkcs_ssh_keypair {params[number=1;position=prefix;anchor=ivkcs_ssh_keypair]}

Аргумент ресурса `ivkcs_ssh_keypair` приведен в [таблице 1](#tab_arguments).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_arguments" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Аргумент ресурса ivkcs_ssh_keypair</div>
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
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
<th class="tableblock halign-left valign-top">Значение по умолчанию</th>
<th class="tableblock halign-left valign-top">Пересоздание ресурса при изменении значения</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`bit_size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Размер закрытого и открытого SSH-ключей.

<info>



Проверьте, есть ли в ОС ограничение на минимальный размер SSH-ключей.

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

Ресурс `ivkcs_ssh_keypair` возвращает атрибуты, приведенные в [таблице 2](#tab_attributes).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_attributes" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 2 — Атрибуты ресурса ivkcs_ssh_keypair</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`public_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Открытый SSH-ключ в формате `RSA`. Используется в аргументе `ssh_authorized_keys` ресурса [Ресурс ivkcs_user_data](../ivkcs_user_data/#ivkcs_user_data)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`private_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Закрытый SSH-ключ в формате `RSA`, чтобы устанавливать соединение с ВМ</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример ресурса `ivkcs_ssh_keypair`</div>
<div class="pp-caption-block__content">

```hcl
resource "ivkcs_ssh_keypair" "key" {
  bit_size = 3072
}
```

</div>
</div>