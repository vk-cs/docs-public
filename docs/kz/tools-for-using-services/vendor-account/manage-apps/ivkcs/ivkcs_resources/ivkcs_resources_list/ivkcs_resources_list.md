# Ресурстар тізімі {params[number=1;position=prefix;anchor=ivkcs_resources_list]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

iVK CS провайдерінің ресурстары [1 кестеде](#tab_provider_resources) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_provider_resources" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">1 кесте — iVK CS провайдерінің ресурстары</div>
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
`ivkcs_ssh_keypair`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Бұлтты платформада сақталмайтын кілт жұбын жасау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_user_data`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервистің инстансын орналастыру барысында ВМ-ді теңшеу үшін cloud-config конфигурациясын жасау.

Хосттарда агентті инициализациялау және агентті конфигурацияларды басқару сервисімен жұптастыру.

VK CS провайдерінің `vkcs_compute_instance` ресурсымен бірге қолданылады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_agent_init`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Хосттарда агентті инициализациялау және агентті конфигурацияларды басқару сервисімен жұптастыру.

<warn>



Ресурс қолданыстан шығарылды. Terraform манифесттерінде `ivkcs_user_data` ресурсын қолданыңыз.

</warn></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_agent_exec`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервисті орналастыру барысында скрипттерді іске қосу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_agent_check`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Хосттарда сервистің инстансы күйін бақылау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_s3`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
S3 бакеттерін жасау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_dns`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Бұлтты платформаның DNS-інде A-жазбаларды жасау (5-ші және одан кейінгі деңгейлік домендер)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ivkcs_compute_instance_reboot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервисті орналастыру барысында хостты қайта жүктеу</p></td>
</tr>
</tbody>
</table>

</div>
</div>