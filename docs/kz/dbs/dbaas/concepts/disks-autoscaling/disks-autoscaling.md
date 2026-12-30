# Дисктерді автомасштабтау {params[number=1;position=prefix;anchor=dbaas-disks-autoscaling]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Cloud дерекқор дисктерін автоматты түрде масштабтауды қолдайды. Дискідегі бос орын көлемі *шекті мәнге* жеткенде, оның өлшемі автоматты түрде *кеңейту қадамына* ұлғаяды. Бұл ұлғайту берілген дисктің максималды өлшемімен шектеледі.

Автомасштабтау дисктердің келесі түрлері үшін қолдау көрсетіледі:

- Data-диск — негізгі дискіге қосымша ретінде ВМ-ға қосылған деректер дискісі.
- WAL-диск — алдын ала жазу журналы (Write-Ahead Log, WAL) сақталатын диск. Тек Single, Master-Replica және Кластер конфигурацияларындағы PostgreSQL ДҚ үшін.

## Әртүрлі диск түрлері үшін автомасштабтау параметрлері {params[number=1.1;position=prefix;anchor=dbaas-disks-autoscaling-autoscaling-params]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Data-диск</th>
<th class="tableblock halign-left valign-top">WAL-диск</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Максималды диск өлшемі, ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Қолмен беріледі](../../instructions/manage-instance/postgresql#dbaas-postgresql-disk-autoscaling) және келесіден аспауы тиіс:

- 10 ТБ — High-IOPS SSD үшін;
- 10 ТБ — High-IOPS HA SSD үшін;
- 25 ТБ — SSD-дисктер үшін;
- 2 ТБ — Low Latency NVMe үшін (тек PostgreSQL үшін)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Автоматты түрде есептеледі және пайдаланушы тарапынан беріле алмайды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шекті мән, ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Формула бойынша есептеледі: `2` + `ағымдағы data-диск өлшемі` / `25`.

Егер формула бойынша алынған мән `25`-тен үлкен болса, онда шекті мән 25 ГБ-қа теңестіріледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Формула бойынша есептеледі: `0,5` + `ағымдағы WAL-диск өлшемі` / `25`.

Егер формула бойынша алынған мән `2`-ден үлкен болса, онда шекті мән 2 ГБ-қа теңестіріледі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кеңейту қадамы, ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Формула бойынша есептеледі: `2` + `ағымдағы data-диск өлшемі` / `25`.

Егер формула бойынша алынған мән `25`-тен үлкен болса, онда шекті мән 25 ГБ-қа теңестіріледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Формула бойынша есептеледі: `0,5` + `ағымдағы WAL-диск өлшемі` / `25`.

Егер формула бойынша алынған мән `2`-ден үлкен болса, онда шекті мән 2 ГБ-қа теңестіріледі</p></td>
</tr>
</tbody>
</table>

## Автомасштабтаудың жұмыс алгоритмі {params[number=1.2;position=prefix;anchor=dbaas-disks-autoscaling-algorithm]}

<tabs>
<tablist>
<tab>Data-диск</tab>
<tab>WAL-диск</tab>
</tablist>
<tabpanel>



1. Пайдаланушы автомасштабтауды қосады және дискінің максималды өлшемін береді: инстансты [жасау](../../instructions/create#dbaas-create) кезінде немесе оны [өрістеткеннен](../../instructions/manage-instance/postgresql#dbaas-postgresql-disk-autoscaling) кейін.
1. Дискідегі бос орын автомасштабтау іске қосылуы тиіс шекті мәнге жетеді.
1. Сервис кеңейту қадамын есептейді және дискіні масштабтауға болатынын анықтайды:

   - Егер дискінің жаңа өлшемі (ағымдағы өлшем + кеңейту қадамы) берілген максималды өлшемнен аспаса, диск өлшемі ұлғаяды.
   - Егер дискінің жаңа өлшемі берілген максималды өлшемнен асып кетсе, автомасштабтау орындалмайды.

</tabpanel>
<tabpanel>



1. Пайдаланушы PostgreSQL инстансын жасау кезінде data-диск өлшемін көрсетеді.
1. WAL-диск өлшемі автоматты түрде `data-диск өлшемі` × `0,2` ретінде есептеледі.
1. Пайдаланушы автомасштабтауды қосады және data-дискінің максималды өлшемін береді: инстансты [жасау](../../instructions/create#dbaas-create) кезінде немесе оны [өрістеткеннен](../../instructions/manage-instance/postgresql#dbaas-postgresql-disk-autoscaling) кейін.
1. Пайдалану барысында WAL-дискідегі бос орын оның автомасштабтауы іске қосылуы тиіс шекті мәнге жетеді.
1. Сервис WAL-диск үшін кеңейту қадамын есептейді және дискіні масштабтауға болатынын анықтайды:

   - Егер WAL-дискінің жаңа өлшемі (ағымдағы өлшем + кеңейту қадамы) 2048 ГБ-тан аспаса, WAL-диск өлшемі ұлғаяды.
   - Егер WAL-дискінің жаңа өлшемі 2048 ГБ-тан асып кетсе, автомасштабтау орындалмайды.

</tabpanel>
</tabs>

<info>



[Кластер](../work-configs#dbaas-work-configs) **конфигурациясында** автомасштабтау баптаулары кластерге кіретін барлық хосттар үшін бірден өзгертіледі.

Автомасштабтау барлық хосттарда синхронды түрде өтеді.

</info>

## Автомасштабтауды қолдайтын ДҚБЖ {params[number=1.3;position=prefix;anchor=dbaas-disks-autoscaling-autoscaling]}

Төмендегі кестеде дисктерді автомасштабтау қай [конфигурациялар](../work-configs#dbaas-work-configs) мен ДҚБЖ нұсқалары үшін қолдау көрсетілетіні көрсетілген.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> ДҚБЖ түрі</th>
<th class="tableblock halign-left valign-top"> Single</th>
<th class="tableblock halign-left valign-top"> Master-Replica</th>
<th class="tableblock halign-left valign-top"> Кластер</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> MySQL (барлық нұсқалар)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> PostgreSQL (барлық нұсқалар)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ClickHouse (барлық нұсқалар)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Redis 5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Redis 6</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> MongoDB 4.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> OpenSearch 2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>
