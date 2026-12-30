# ivkcs_monitoring_user дереккөзі {params[number=1;position=prefix;anchor=ivkcs_monitoring_user]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

`ivkcs_monitoring_user` дереккөзі [1 кестеде](#tab_attributes) келтірілген атрибуттарды қайтарады. Атрибуттар мониторинг агентінің (Telegraf) output-плагинін бұлттық платформаның Cloud Monitoring жүйесіне метрикалар жіберу үшін баптауға мүмкіндік береді (толығырақ — [Бұлттық платформаның Cloud Monitoring жүйесімен интеграция](../../../ib_cloud_monitoring) бөлімінде).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_attributes" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">1 кесте — ivkcs_monitoring_user дереккөзінің атрибуттары</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 50%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Мәні</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`user_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бұлттық платформаның Keycloak жүйесіндегі сервистік пайдаланушы идентификаторы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Провайдерден</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`password`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бұлттық платформаның Keycloak жүйесіндегі сервистік пайдаланушының құпиясөзі. Сезімтал деректерді қамтиды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Мониторинг агентін орнату кезінде генерацияланады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`project_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бұлттық платформаның жобасының идентификаторы (OpenStack PID)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Провайдерден</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`auth_url`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бұлттық платформадағы авторизация URL-адресі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://infra.mail.ru/infra/identity/v3/`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`namespace`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Cloud Monitoring сервисіндегі namespace</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`mcs/vm`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`endpoint`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Метрикаларды Cloud Monitoring жүйесіне жіберу үшін арналған URL-адрес</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`monitoring.mcs.mail.ru:443`</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">`ivkcs_monitoring_user` дереккөзінің мысалы</div>
<div class="pp-caption-block__content">

```hcl
data "ivkcs_monitoring_user" "write" {}
```

</div>
</div>