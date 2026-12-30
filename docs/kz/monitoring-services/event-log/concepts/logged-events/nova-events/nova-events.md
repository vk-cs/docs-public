# Nova компонентісінің оқиғалары {params[number=1;position=prefix;anchor=event-log-nova]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Есептеу ресурстарын басқару сервисі](../../../../../computing/iaas/instructions/vm#iaas-vm) Cloud Audit-ке жібермелі оқиғалар.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 60%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Оқиға</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-vm`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-vm`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-vm`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-action`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ-мен әрекет орындалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-create-console`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ консолі жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-create-or-update-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ метадеректері жасалды немесе жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-delete-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ метадеректері жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-attach-interface`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ интерфейсі қосылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-detach-interface`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ интерфейсі ажыратылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-clear-password`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ құпиясөзі қайта орнатылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-attach-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ-ге диск қосылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-detach-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ-нен диск ажыратылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-update-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ дискі жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ конфигурациясының үлгісі (flavor) жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ конфигурациясының үлгісі жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ конфигурациясының үлгісі жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-modify-access`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ конфигурациясының үлгісіне рұқсат өзгертілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-create-extraspecs`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ конфигурациясының үлгісіне қосымша сипаттамалар қосылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-delete-extraspecs`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ конфигурациясының үлгісінен қосымша сипаттамалар жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-update-extraspecs`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ конфигурациясының үлгісіндегі қосымша сипаттамалар жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`keypair-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кілт жұбы жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`keypair-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кілт жұбы жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`aggregate-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Агрегат (aggregate) жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`aggregate-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Агрегат жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`aggregate-update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Агрегат жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`external-event`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сыртқы оқиға орын алды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`assisted-volume-snapshots-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Эмулятор немесе гипервизор көмегімен томның күй суреттері (снапшоттары) жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`assisted-volume-snapshots-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Эмулятор немесе гипервизор көмегімен томның күй суреттері (снапшоттары) жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-migration-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ миграциясы басталды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-migration-abort`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ миграциясы тоқтатылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`quota-update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Квота жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`quota-class-update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Квота сыныбы үшін квоталар жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`quota-revert-to-default`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Квота әдепкі мәнге қайтарылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`server-groups-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервер топтары жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`server-groups-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервер топтары жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`tags-replace`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Барлық теглер ауыстырылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`tags-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Барлық теглер жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`tag-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тег ауыстырылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`tag-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тег жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-security-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қауіпсіздік тобы жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-security-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қауіпсіздік тобы жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-security-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қауіпсіздік тобы жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-security-group-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қауіпсіздік тобының ережесі жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-security-group-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қауіпсіздік тобының ережесі жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-floating-ip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Floating IP-адрес](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip) жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-floating-ip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Floating IP-адрес жойылды</p></td>
</tr>
</tbody>
</table>