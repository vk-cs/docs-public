# Manila компонентінің оқиғалары {params[number=1;position=prefix;anchor=event-log-manila]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Cloud Audit-ке [файлдық қоймалар сервисі](../../../../../computing/iaas/concepts/data-storage/file-share#iaas-file-share) жіберетін оқиғалар:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 80%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Әдіс</th>
<th class="tableblock halign-left valign-top">Эндпоинт және онда жасалатын оқиғалар, соның ішінде сәтсіз әрекет талпыныстары</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Файлдық қоймаларды жасау, жою және параметрлерін өзгерту](https://docs.openstack.org/api-ref/shared-file-system/index.html#create-share)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/shares/`

[Жасалған](../../../../../computing/iaas/instructions/fs-manage/fs-create#iaas-fs-create) файлдық қойма</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/shares/manage`

Файлдық қоймалар сервисінен тыс жасалған файлдық қойма осы сервистің басқаруына берілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/shares/{share_id}`

Файлдық қойманың параметрлері өзгертілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/shares/{share_id}`

[Жойылған](../../../../../computing/iaas/instructions/fs-manage/fs-operations#iaas-fs-operations-delete) файлдық қойма</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Файлдық қоймалардың метадеректерімен операциялар](https://docs.openstack.org/api-ref/shared-file-system/index.html#delete-share-metadata-item)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/shares/{share_id}/metadata`

* Кілт/мән жұптары түріндегі жаңа метадеректер қосылды.
* Қолданыстағы метадеректердің мәндері өзгертілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/shares/{share_id}/metadata`

Файлдық қойманың барлық метадеректері жаңаларымен алмастырылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/shares/{share_id}/metadata/{key}`

Берілген кілті бар метадерек элементі жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Файлдық қоймалармен қосымша операциялар](https://docs.openstack.org/api-ref/shared-file-system/index.html#grant-access)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/shares/{share_id}/action`

* [Берілген](../../../../../computing/iaas/instructions/fs-manage/fs-access-rules#iaas-fs-access-rules-adding) файлдық қоймаға қолжетімділік.
* [Қайтарып алынған](../../../../../computing/iaas/instructions/fs-manage/fs-access-rules#iaas-fs-access-rules-deleting) файлдық қоймаға қолжетімділік.
* [Өлшемі өзгертілген](../../../../../computing/iaas/instructions/fs-manage/fs-operations#iaas-fs-operations-size) файлдық қойма</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Файлдық қойма снапшоттарымен операциялар](https://docs.openstack.org/api-ref/shared-file-system/index.html#share-snapshots)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/snapshots`

[Жасалған](../../../../../computing/iaas/instructions/fs-manage/fs-snapshots#iaas-fs-snapshots-creating) файлдық қойма снапшоты</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/snapshots/manage`

Файлдық қоймалар сервисінен тыс жасалған файлдық қойманың снапшоты осы сервистің басқаруына берілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/snapshots/{snapshot_id}/action`

Файлдық қоймалар сервисінен тыс жасалған файлдық қойма снапшотын басқару тоқтатылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/snapshots/{snapshot_id}`

Файлдық қойма снапшотының параметрлері өзгертілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/snapshots/{snapshot_id}`

[Жойылған](../../../../../computing/iaas/instructions/fs-manage/fs-snapshots#iaas-fs-snapshots-deleting) файлдық қойма снапшоты</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Файлдық қойма снапшоттарының метадеректерімен операциялар](https://docs.openstack.org/api-ref/shared-file-system/index.html#snapshot-metadata-since-api-v2-73)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/snapshots/{snapshot_id}/metadata`

* Кілт/мән жұптары түріндегі жаңа метадеректер қосылды
* Қолданыстағы метадеректердің мәндері өзгертілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/snapshots/{snapshot_id}/metadata`

Файлдық қойма снапшотының барлық метадеректері жаңаларымен алмастырылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/snapshots/{snapshot_id}/metadata/{key}`

Берілген кілті бар метадерек элементі жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Файлдық қойма желілерін басқару](https://docs.openstack.org/api-ref/shared-file-system/index.html#share-networks)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-networks`

[Жасалған](../../../../../computing/iaas/instructions/fs-manage/fs-create#iaas-fs-create) файлдық қойма желісі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-networks/{share_network_id}/action`

Файлдық қойма желісі үшін қауіпсіздік қызметімен әрекеттер:

* қызмет қосылды, жойылды немесе ауыстырылды;
* қызметті қосу немесе ауыстыру мүмкіндігі тексерілді.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-networks/{share_network_id}`

Файлдық қойма желісінің параметрлері өзгертілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-networks/{share_network_id}`

[Жойылған](../../../../../computing/iaas/instructions/fs-manage/fs-operations#iaas-fs-operations-delete) файлдық қойма желісі</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Файлдық қойма желілеріндегі ішкі желілерді басқару](https://docs.openstack.org/api-ref/shared-file-system/index.html#share-network-subnets-since-api-v2-51)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-networks/{share_network_id}/subnets`

Берілген файлдық қойма желісінде ішкі желі жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-networks/{share_network_id}/subnets/{share_network_subnet_id}`

Берілген файлдық қойма желісінен ішкі желі жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Файлдық қойма желілерінің метадеректерін басқару](https://docs.openstack.org/api-ref/shared-file-system/index.html#share-network-subnets-metadata-since-api-v2-78)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-networks/{share_network_id}/subnets/{share_network_subnet_id}/metadata`

* Кілт/мән жұптары түріндегі жаңа метадеректер қосылды.
* Қолданыстағы метадеректердің мәндері өзгертілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-networks/{share_network_id}/subnets/{share_network_subnet_id}/metadata`

Берілген ішкі желінің барлық метадеректері жаңаларымен алмастырылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-networks/{share_network_id}/subnets/{share_network_subnet_id}/metadata/{key}`

Берілген кілті бар метадерек элементі жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Файлдық қойма түрлерімен операциялар](https://docs.openstack.org/api-ref/shared-file-system/index.html#share-types)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/types`

Файлдық қоймалардың жаңа түрі жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/types/{share_type_id}/extra_specs`

Берілген файлдық қойма түріне қосымша спецификация тағайындалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/types/{share_type_id}/extra_specs/{extra-spec-key}`

Файлдық қойма түрі үшін қосымша спецификацияны тағайындау тоқтатылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/types/{share_type_id}/action`

* Файлдық қойма түріне қолжетімділік берілді.
* Файлдық қойма түріне қолжетімділік қайтарып алынды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/types/{share_type_id}`

Файлдық қоймалар түрі жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/types/{share_type_id}`

Файлдық қойма түрінің параметрлері өзгертілді</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Квоталарды басқару](https://docs.openstack.org/api-ref/shared-file-system/index.html#quota-sets)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/quota-sets/{project_id_quota_request_path}?user_id={user_id}`

Жоба немесе жоба ішіндегі пайдаланушы үшін квоталар өзгертілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/quota-sets/{project_id_quota_request_path}?user_id={user_id}`

Жоба немесе жоба ішіндегі пайдаланушы үшін квоталардың өзгерісі тоқтатылды, яғни квоталар әдепкі мәндерге қайтарылды</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Қолжетімділік ережелері үшін метадеректермен операциялар](https://docs.openstack.org/api-ref/shared-file-system/index.html#share-access-rule-metadata-since-api-v2-45)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-access-rules/{access_id}/metadata`

Файлдық қоймаға қолжетімділік ережесінің метадеректері өзгертілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-access-rules/{access_id}/metadata/{key}`

* Файлдық қоймаға қолжетімділік ережесі үшін метадеректерді баптау тоқтатылды.
* Берілген кілті бар метадерек элементінің мәні жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="2"><p class="tableblock">[Файлдық қойманың резервтік көшірмесін басқару](https://docs.openstack.org/api-ref/shared-file-system/index.html#share-backups-since-api-v2-80)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-backups`

Файлдық қойманың резервтік көшірмесі жасалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">PUT</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-backups/{backup_id}`

Файлдық қойманың резервтік көшірмесінің параметрлері өзгертілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">DELETE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-backups/{backup_id}`

Файлдық қойманың резервтік көшірмесі жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">POST</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`/v2/share-backups/{backup_id}/action`

* Файлдық қойма резервтік көшірмеден қалпына келтірілді.
* Әкімші резервтік көшірменің күйін өзгертті</p></td>
</tr>
</tbody>
</table>
