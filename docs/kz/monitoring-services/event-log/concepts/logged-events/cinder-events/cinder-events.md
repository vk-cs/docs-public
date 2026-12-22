# Cinder компонентінің оқиғалары {params[number=1;position=prefix;anchor=event-log-cinder]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Cloud Audit-ке [дискілерді және олардың снапшоттарын басқару сервисі](/kz/computing/iaas/instructions/volumes) жіберетін оқиғалар.

## Cinder компонентінің v2 оқиғалары {params[number=1.1;position=prefix;anchor=event-log-cinder-v2]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`force-delete-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірме мәжбүрлі түрде жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`accept-volume-transfer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Томды (volume transfer) бір пайдаланушыдан екіншісіне беру рұқсат етілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume-transfer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Томды беру жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-volume-transfer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Томды беру жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірме жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірме жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`restore-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірмеден қалпына келтіру орындалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`reset-snapshot-status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Снапшот күйі қалпына келтірілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Снапшот жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-snapshot-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Снапшот метадеректері жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Снапшот жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Снапшот жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume-type-action`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том түрімен әрекет орындалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-consistency-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Снапшоттар жасауға арналған консистенттілік тобы жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-consistency-group-from-source`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Консистенттілік тобы дереккөзден жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-consistency-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Консистенттілік тобы жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-consistency-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Консистенттілік тобы жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`extend-volume-size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том өлшемі ұлғайтылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`manage-existing-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолданыстағы том Cinder басқаруына берілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unset-keys-in-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">QoS спецификациясының кілттері өшірілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`set-keys-in-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">QoS спецификациясының кілттері орнатылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">QoS спецификациясы жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">QoS спецификациясы жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-quotas-for-user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы квоталары жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-quotas-for-user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы квоталары жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-quotas`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Квоталар жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-quotas`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Квоталар жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том метадеректері жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-volume-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том метадеректері жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-consistency-group-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Консистенттілік тобының снапшоты жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-consistency-group-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Консистенттілік тобының снапшоты жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-volume-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том түрі жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-volume-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том түрі жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том түрі жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`action-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Томмен әрекет орындалды</p></td>
</tr>
</tbody>
</table>

## Cinder компонентінің v3 оқиғалары {params[number=1.2;position=prefix;anchor=event-log-cinder-v3]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`accept-volume-transfer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Томды (volume transfer) бір пайдаланушыдан екіншісіне беру рұқсат етілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume-transfer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Томды беру жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-volume-transfer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Томды беру жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`force-delete-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірме мәжбүрлі түрде жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-group-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Топ снапшоты жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-group-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Топ снапшоты жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірме жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірме жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`restore-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірмеден қалпына келтіру орындалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`add-private-volume-type-access-to-project`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жобаға томның жеке түріне қолжетімділік қосылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-consistency-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Снапшоттар жасауға арналған консистенттілік тобы жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-consistency-group-from-source`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Консистенттілік тобы дереккөзден жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-consistency-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Консистенттілік тобы жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-consistency-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Консистенттілік тобы жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unset-keys-in-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">QoS спецификациясының кілттері өшірілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`set-keys-in-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">QoS спецификациясының кілттері орнатылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">QoS спецификациясы жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">QoS спецификациясы жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`extend-volume-size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том өлшемі ұлғайтылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-metadata-for-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том метадеректері жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-volume-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том метадеректері жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`manage-an-existing-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолданыстағы том Cinder басқаруына берілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`reset-snapshot-status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Снапшот күйі қалпына келтірілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-group-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Топ түрі өзгертілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-group-specs-for-group-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Топ түрі үшін топ спецификациялары жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-group-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Топ түрі жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-group-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Топ түрі жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-quotas-for-user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы квоталары жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-quotas-for-user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы квоталары жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-quotas-for-project`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жобаға арналған квоталар жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-quotas-for-project`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жобаға арналған квоталар жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-volume-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том түрі жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-volume-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том түрі жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Том түрі жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-an-encryption-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шифрлау түрі жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-an-encryption-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шифрлау түрі жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Топ жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-group-from-source`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Топ дереккөзден жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Топ жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Топ жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Снапшот жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-snapshot-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Снапшот метадеректері жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Снапшот жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Снапшот жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-consistency-group-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Консистенттілік тобының снапшоты жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-consistency-group-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Консистенттілік тобының снапшоты жасалды</p></td>
</tr>
</tbody>
</table>
