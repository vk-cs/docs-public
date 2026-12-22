# Автомасштабирование дисков {params[number=1;position=prefix;anchor=dbaas-disks-autoscaling]}

VK Cloud поддерживает автоматическое масштабирование дисков баз данных. Когда объем свободного места на диске достигает *порогового значения*, его размер автоматически увеличивается на *шаг расширения*. Это увеличение ограничено заданным максимальным размером диска.

Автомасштабирование поддерживается для следующих видов дисков:

- Data-диск — диск с данными, подключенный к ВМ в дополнение к основному диску.
- WAL-диск — диск, на котором хранится журнал предзаписи (Write-Ahead Log, WAL). Только для БД PostgreSQL в конфигурациях Single, Master-Replica и Кластер.

## Параметры автомасштабирования для разных видов дисков {params[number=1.1;position=prefix;anchor=dbaas-disks-autoscaling-autoscaling-params]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Максимальный размер диска, ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Задается](../../instructions/manage-instance/postgresql#dbaas-postgresql-disk-autoscaling) вручную и не может превышать:

- 10 ТБ — для High-IOPS SSD;
- 10 ТБ — для High-IOPS HA SSD;
- 25 ТБ — для SSD-дисков;
- 2 ТБ — для Low Latency NVMe (только для PostgreSQL)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Рассчитывается автоматически и не может быть задан пользователем</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пороговое значение, ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Вычисляется по формуле: `2` + `текущий размер data-диска` / `25`.

Если полученное по формуле значение больше `25`, то пороговое значение приравнивается к 25 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Вычисляется по формуле: `0,5` + `текущий размер WAL-диска` / `25`.

Если полученное по формуле значение больше `2`, то пороговое значение приравнивается к 2 ГБ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шаг расширения, ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Вычисляется по формуле: `2` + `текущий размер data-диска` / `25`.

Если полученное по формуле значение больше `25`, то пороговое значение приравнивается к 25 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Вычисляется по формуле: `0,5` + `текущий размер WAL-диска` / `25`.

Если полученное по формуле значение больше `2`, то пороговое значение приравнивается к 2 ГБ</p></td>
</tr>
</tbody>
</table>

## Алгоритм работы автомасштабирования {params[number=1.2;position=prefix;anchor=dbaas-disks-autoscaling-algorithm]}

<tabs>
<tablist>
<tab>Data-диск</tab>
<tab>WAL-диск</tab>
</tablist>
<tabpanel>



1. Пользователь включает автомасштабирование и задает максимальный размер диска: при [создании](../../instructions/create#dbaas-create) инстанса или после его [развертывания](../../instructions/manage-instance/postgresql#dbaas-postgresql-disk-autoscaling).
1. Свободное место на диске достигает порогового значения, при котором должно сработать автомасштабирование.
1. Сервис вычисляет шаг расширения и определяет, можно ли масштабировать диск:

   - Если новый размер диска (текущий размер + шаг расширения) не превышает заданный максимальный размер, размер диска увеличивается.
   - Если новый размер диска превышает заданный максимальный размер, автомасштабирование не выполняется.

</tabpanel>
<tabpanel>



1. Пользователь указывает размер data-диска при создании инстанса PostgreSQL.
1. Размер WAL-диска автоматически рассчитывается как `размер data-диска` × `0,2`.
1. Пользователь включает автомасштабирование и задает максимальный размер data-диска: при [создании](../../instructions/create#dbaas-create) инстанса или после его [развертывания](../../instructions/manage-instance/postgresql#dbaas-postgresql-disk-autoscaling).
1. В процессе эксплуатации свободное место на WAL-диске достигает порогового значения, при котором должно сработать его автомасштабирование.
1. Сервис вычисляет шаг расширения для WAL-диска и определяет, можно ли масштабировать диск:

   - Если новый размер WAL-диска (текущий размер + шаг расширения) не превышает 2048 ГБ, размер WAL-диска увеличивается.
   - Если новый размер WAL-диска превышает 2048 ГБ, автомасштабирование не выполняется.

</tabpanel>
</tabs>

<info>


В [конфигурации](../work-configs#dbaas-work-configs) **Кластер** настройки автомасштабирования изменяются сразу для всех хостов, входящих в кластер.

Автомасштабирование будет проходить синхронно на всех хостах.

</info>

## СУБД с поддержкой автомасштабирования {params[number=1.3;position=prefix;anchor=dbaas-disks-autoscaling-autoscaling]}

В таблице ниже указано, для каких [конфигураций](../work-configs#dbaas-work-configs) и версий СУБД поддерживается автомасштабирование дисков.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Тип СУБД</th>
<th class="tableblock halign-left valign-top"> Single</th>
<th class="tableblock halign-left valign-top"> Master-Replica</th>
<th class="tableblock halign-left valign-top"> Кластер</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> MySQL (все версии)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> PostgreSQL (все версии)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ClickHouse (все версии)</p></td>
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