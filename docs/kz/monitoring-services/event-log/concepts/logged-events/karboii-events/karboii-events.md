# Karboii компонентінің оқиғалары {params[number=1;position=prefix;anchor=event-log-karboii]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Сақтық көшірме жасау [қызметі](../../../../../storage/backups/concepts/about#backup-about) Cloud Audit қызметіне жіберетін оқиғалар.

Толық атауда `vkcloud.cloud_backup` префиксі бар.

## Домендік оқиғалар {params[number=1.1;position=prefix;anchor=event-log-domain-events]}


Домендік оқиғалар ресурстардың күйіндегі өзгерістерді тіркейді.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 40%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Оқиға</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
<th class="tableblock halign-left valign-top">Ресурс</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`complete-checkpoint`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірмені жасау аяқталды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`complete-restore`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірмені қалпына келтіру аяқталды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`restore`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-checkpoint`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірмені қолмен жасау іске қосылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-checkpoint-from-trigger`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірмені кесте бойынша жасау іске қосылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшіру жоспары құрылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-plan-checkpoint`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоспардың резервтік көшірмелерін жасау іске қосылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint` операция сәтті болғанда, `plan` қате болғанда</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-plan-resource`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ресурс резервтік көшіру жоспарына қосылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-restore`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірмені қалпына келтіру іске қосылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`restore`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-trigger`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшіру кестесі құрылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`trigger`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-trigger`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшіру кестесі өзгертілді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`trigger`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-checkpoint-resource`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірме ресурсы жойылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint_resource`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшіру жоспары жойылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-plan-resource`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ресурс резервтік көшіру жоспарынан жойылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disable-plan-object-lock`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоспар үшін Object Lock өшірілді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`enable-plan-object-lock`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоспар үшін Object Lock қосылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`extend-checkpoint-lock`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірмені бұғаттау мерзімі ұзартылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mark-checkpoint-for-deletion`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірме жоюға белгіленді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unlock-checkpoint`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірмеден бұғаттау алынды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшіру жоспары өзгертілді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-plan-object-lock`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Object Lock жоспарының параметрлері өзгертілді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
</tbody>
</table>



## API-ге сұраулар оқиғалары {params[number=1.2;position=prefix;anchor=event-log-api-events]}



API-ға сұраулар оқиғалары деректерді оқуды, сондай-ақ аутентификация және авторизация нәтижелерін тіркейді.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 40%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Оқиға</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
<th class="tableblock halign-left valign-top">Ресурс</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`authenticate-api-request`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">API-сұраудың аутентификация қатесі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`api`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`authorize-api-request`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">API-сұраудың авторизация қатесі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`api`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-default-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау кезінде әдепкі жоспар құрылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-default-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әдепкі жоспар сұратылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нақты жоспар сұратылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list-plans`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоспарлар тізімі сұратылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plan`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-checkpoint`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірме сұратылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-checkpoint-consistency-status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Көшірменің консистенттілік мәртебесі сұратылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-checkpoint-deleted-status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Көшірмені жою мәртебесі сұратылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-checkpoint-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Көшірменің метадеректері сұратылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list-checkpoints`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірмелер тізімі сұратылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list-checkpoints-by-plan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоспарлар бойынша топтастырылған резервтік көшірмелер сұратылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`checkpoint`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-trigger`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кесте сұратылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`trigger`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list-triggers`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кестелер тізімі сұратылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`trigger`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-plans-statistics`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоспарлар бойынша статистика сұратылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`statistics`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-checkpoints-statistics`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшірмелер бойынша статистика сұратылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`statistics`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-restores-statistics`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қалпына келтірулер бойынша статистика сұратылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`statistics`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-provider`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Провайдер сұратылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`provider`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`get-resources-in-use`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоспарларда пайдаланылатын ресурстар сұратылды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`resources`</p></td>
</tr>
</tbody>
</table>

