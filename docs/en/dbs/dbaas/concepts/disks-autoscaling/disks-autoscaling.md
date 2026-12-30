# Disk autoscaling {params[number=1;position=prefix;anchor=dbaas-disks-autoscaling]}



<info>


This article was translated with the help of artificial intelligence.

</info>

VK Cloud supports automatic scaling of database disks. When the amount of free disk space reaches a *threshold value*, the disk size is automatically increased by the *expansion step*. This increase is limited by the specified maximum disk size.

Autoscaling is supported for the following types of disks:

- Data disk — a disk with data connected to the VM in addition to the main disk.
- WAL disk — a disk storing the write-ahead log (Write-Ahead Log, WAL). Only for PostgreSQL databases in Single, Master-Replica, and Cluster configurations.

## Autoscaling parameters for different types of disks {params[number=1.1;position=prefix;anchor=dbaas-disks-autoscaling-autoscaling-params]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Data disk</th>
<th class="tableblock halign-left valign-top">WAL disk</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Maximum disk size, GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Set](../../instructions/manage-instance/postgresql#dbaas-postgresql-disk-autoscaling) manually and cannot exceed:

- 10 TB — for High-IOPS SSD;
- 10 TB — for High-IOPS HA SSD;
- 25 TB — for SSD disks;
- 2 TB — for Low Latency NVMe (PostgreSQL only)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Calculated automatically and cannot be set by the user</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Threshold value, GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Calculated by the formula: `2` + `current data disk size` / `25`.

If the value obtained by the formula is greater than `25`, the threshold value is set equal to 25 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Calculated by the formula: `0.5` + `current WAL disk size` / `25`.

If the value obtained by the formula is greater than `2`, the threshold value is set equal to 2 GB</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Expansion step, GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Calculated by the formula: `2` + `current data disk size` / `25`.

If the value obtained by the formula is greater than `25`, the threshold value is set equal to 25 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Calculated by the formula: `0.5` + `current WAL disk size` / `25`.

If the value obtained by the formula is greater than `2`, the threshold value is set equal to 2 GB</p></td>
</tr>
</tbody>
</table>

## Autoscaling algorithm {params[number=1.2;position=prefix;anchor=dbaas-disks-autoscaling-algorithm]}

<tabs>
<tablist>
<tab>Data disk</tab>
<tab>WAL disk</tab>
</tablist>
<tabpanel>



1. The user enables autoscaling and sets the maximum disk size: when [creating](../../instructions/create#dbaas-create) an instance or after its [deployment](../../instructions/manage-instance/postgresql#dbaas-postgresql-disk-autoscaling).
1. The free disk space reaches the threshold value at which autoscaling should trigger.
1. The service calculates the expansion step and determines whether the disk can be scaled:

   - If the new disk size (current size + expansion step) does not exceed the specified maximum size, the disk size is increased.
   - If the new disk size exceeds the specified maximum size, autoscaling is not performed.

</tabpanel>
<tabpanel>



1. The user specifies the data disk size when creating a PostgreSQL instance.
1. The WAL disk size is automatically calculated as `data disk size` × `0.2`.
1. The user enables autoscaling and sets the maximum data disk size: when [creating](../../instructions/create#dbaas-create) an instance or after its [deployment](../../instructions/manage-instance/postgresql#dbaas-postgresql-disk-autoscaling).
1. During operation, the free WAL disk space reaches the threshold value at which its autoscaling should trigger.
1. The service calculates the expansion step for the WAL disk and determines whether the disk can be scaled:

   - If the new WAL disk size (current size + expansion step) does not exceed 2048 GB, the WAL disk size is increased.
   - If the new WAL disk size exceeds 2048 GB, autoscaling is not performed.

</tabpanel>
</tabs>

<info>


In the **Cluster** [configuration](../work-configs#dbaas-work-configs), autoscaling settings are changed at once for all hosts in the cluster.

Autoscaling will proceed synchronously on all hosts.

</info>

## DBMSs supporting autoscaling {params[number=1.3;position=prefix;anchor=dbaas-disks-autoscaling-autoscaling]}

The table below shows for which [configurations](../work-configs#dbaas-work-configs) and DBMS versions disk autoscaling is supported.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> DBMS type</th>
<th class="tableblock halign-left valign-top"> Single</th>
<th class="tableblock halign-left valign-top"> Master-Replica</th>
<th class="tableblock halign-left valign-top"> Cluster</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> MySQL (all versions)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> PostgreSQL (all versions)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ClickHouse (all versions)</p></td>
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