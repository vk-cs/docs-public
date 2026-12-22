# IAM сервисінің оқиғалары {params[number=1;position=prefix;anchor=event-log-iam]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Cloud Audit пайдаланушылардың аутентификациясы мен авторизациясын басқаруға қатысты IAM сервисі оқиғаларын нақты уақыт режимінде жинауға мүмкіндік береді:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 37.5%;">
<col style="width: 37.5%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Оқиға</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
<th class="tableblock halign-left valign-top">Қай жерде көрсетіледі</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`user-signin` параметрі `success == yes` болғанда</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушының аккаунтқа кіруі</p></td>
<td class="tableblock halign-left valign-top" rowspan="6"><p class="tableblock">Пайдаланушы қол жеткізе алатын барлық жобалардың оқиғалар журналдары</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`user-signin` параметрі `success == no` болғанда</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушының аккаунтқа кіруге сәтсіз талпынысы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`user-signout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушының аккаунттан шығуы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`tfa-enable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы аккаунты үшін екі факторлы авторизацияны қосу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`tfa-disable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы аккаунты үшін екі факторлы авторизацияны өшіру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`password-change`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушының есептік жазба паролін өзгерту</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`invite_create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушыны жобаға шақыруды жасау</p></td>
<td class="tableblock halign-left valign-top" rowspan="3"><p class="tableblock">Пайдаланушы шақырылған жобаның оқиғалар журналы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`invite_update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы шақыруын өзгерту</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`invite_remove`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы шақыруын жою</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update_user_in_project`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жобада пайдаланушыға рөл тағайындау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоба оқиғаларының журналы</p></td>
</tr>
</tbody>
</table>
