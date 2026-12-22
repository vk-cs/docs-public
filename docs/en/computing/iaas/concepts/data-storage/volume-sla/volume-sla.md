# Block storage disk performance {params[number=1;position=prefix;anchor=iaas-volume-sla]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The VK Cloud data storage system uses disks of various types:

- HDD;
- SSD;
- High-IOPS SSD;
- High-IOPS HA SSD;
- Low Latency NVMe.

For more information, see the section on [block storage disks](../../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types) in VK Cloud.

Each disk type is guaranteed certain performance characteristics. Quotas and limits on the number and size of disks are provided in the article [Quotas and limits](../../../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits).

<info>


The latency value is guaranteed only for Low Latency NVMe disks.<br/>
For other disk types, the latency value is approximate and provided for reference only.

</info>

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2858%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Disk type<br/>(API name)</th>
<th class="tableblock halign-left valign-top">Read, IOPS<br/>min.—max.</th>
<th class="tableblock halign-left valign-top">Read,<br/>IOPS/GB</th>
<th class="tableblock halign-left valign-top">Write, IOPS <br/>min.—max.</th>
<th class="tableblock halign-left valign-top">Write,<br/>IOPS/GB</th>
<th class="tableblock halign-left valign-top">Latency, ms<br/>max.</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Network HDD disk<br/>(ceph-hdd)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300–2400</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">150–800</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">20</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Network SSD disk<br/>(ceph-ssd)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1000–16000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">30</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500–8000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">15</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">High-IOPS SSD<br/>(high-iops)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10000–45000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">30</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000–30000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">25</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">High-IOPS HA SSD<br/>(high-iops-ha)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">7500–35000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">25</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2000–12000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">15</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Low Latency NVMe<br/>(ef-nvme)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10000–75000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">75</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000–50000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">35</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.5</p></td>
</tr>
</tbody>
</table>

<info>


Disk performance depends on its volume. In some cases, to increase the data processing speed, it is enough to increase the disk size.

</info>

## Network HDD disk {params[number=1.1;position=prefix;anchor=iaas-volume-sla-hdd]}

Below are detailed performance characteristics for network HDD disks of different volumes.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Size, GB</th>
<th class="tableblock halign-left valign-top">Read, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Read, MB/s<br/>bs=1M,<br/>iodepth=16</th>
<th class="tableblock halign-left valign-top">Write, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Write, MB/s<br/>bs=1M,<br/>iodepth=16</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">10</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">38</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">150</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">19</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">50</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">38</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">150</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">19</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">100</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">38</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">150</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">19</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">250</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">38</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">250</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">31</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">63</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">63</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">125</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">800</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">188</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">800</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">2000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">250</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">800</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100</p></td>
</tr>
</tbody>
</table>

Here `bs` and `iodepth` are the [performance testing](#iaas-volume-sla-volume-test) parameters.

## Network SSD disk {params[number=1.2;position=prefix;anchor=iaas-volume-sla-ssd]}

Below are detailed performance characteristics for network SDD disks of different volumes.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Size, GB</th>
<th class="tableblock halign-left valign-top">Read, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Read, MB/s<br/>bs=1M,<br/>iodepth=16</th>
<th class="tableblock halign-left valign-top">Write, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Write, MB/s<br/>bs=1M,<br/>iodepth=16</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">10</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">125</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">63</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">50</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">188</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">750</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">94</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">100</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">375</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">188</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">250</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">7500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3750</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">15000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">7500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">16000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">8000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">16000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">8000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">2000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">16000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">8000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">400</p></td>
</tr>
</tbody>
</table>

Here `bs` and `iodepth` are the [performance testing](#iaas-volume-sla-volume-test) parameters.

## High-IOPS SSD {params[number=1.3;position=prefix;anchor=iaas-volume-sla-high-iops-ssd]}

Below are detailed performance characteristics for network High-IOPS SSD disks of different volumes.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Size, GB</th>
<th class="tableblock halign-left valign-top">Read, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Read, MB/s<br/>bs=1M,<br/>iodepth=16</th>
<th class="tableblock halign-left valign-top">Write, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Write, MB/s<br/>bs=1M,<br/>iodepth=16</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">10</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">50</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">100</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">250</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">6250</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">15000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">12500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">30000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">25000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">45000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">30000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">2000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">45000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">30000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
</tbody>
</table>

Here `bs` and `iodepth` are the [performance testing](#iaas-volume-sla-volume-test) parameters.

## High-IOPS HA SSD {params[number=1.4;position=prefix;anchor=iaas-volume-sla-high-iops-ha-ssd]}

Below are detailed performance characteristics for network High-IOPS HA SSD disks of different volumes.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Size, GB</th>
<th class="tableblock halign-left valign-top">Read, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Read, MB/s<br/>bs=1M,<br/>iodepth=16</th>
<th class="tableblock halign-left valign-top">Write, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Write, MB/s<br/>bs=1M,<br/>iodepth=16</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">10</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">7500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">375</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">250</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">50</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">7500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">375</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">250</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">100</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">7500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">375</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">250</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">250</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">7500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">375</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3750</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">12500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">375</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">7500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">25000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">375</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">12000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">35000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">375</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">12000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">2000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">35000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">375</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">12000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">300</p></td>
</tr>
</tbody>
</table>

Here `bs` and `iodepth` are the [performance testing](#iaas-volume-sla-volume-test) parameters.

## Low Latency NVMe {params[number=1.5;position=prefix;anchor=iaas-volume-sla-llnvme]}

Below are detailed performance characteristics for local Low Latency NVMe disks of different volumes.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Size, GB</th>
<th class="tableblock halign-left valign-top">Read, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Read, MB/s<br/>bs=1M,<br/>iodepth=16</th>
<th class="tableblock halign-left valign-top">Write, IOPS<br/>bs=4k,<br/>iodepth=32</th>
<th class="tableblock halign-left valign-top">Write, MB/s<br/>bs=1M,<br/>iodepth=16</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">10</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">50</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">100</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">250</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">18750</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">586</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">8750</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">37500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1172</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">17500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">547</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">75000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">35000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">900</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">75000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">900</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">2000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">75000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50000</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">900</p></td>
</tr>
</tbody>
</table>

Here `bs` and `iodepth` are the [performance testing](#iaas-volume-sla-volume-test) parameters.

## Disk performance testing {params[number=1.6;position=prefix;anchor=iaas-volume-sla-volume-test]}

1. Before testing, make sure that the following conditions are met:

   - the disk is [non-bootable](../../../../../computing/iaas/instructions/vm/vm-root-replace#iaas-vm-root-replace);
   - there is no load on the disk from the operating system.

   If these conditions are met, the IOPS measurement results should match the following values:

   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 60%;">
   <col style="width: 40%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Test type</th>
   <th class="tableblock halign-left valign-top">Result, IOPS</th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Read and write with 4 KB blocks in 32 threads</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Matches the SLA</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Read and write with 8 KB blocks in 32 threads</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">At least 75% of the SLA</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Read and write with 16 KB blocks in 32 threads</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">At least 50% of the SLA</p></td>
   </tr>
   </tbody>
   </table>

1. Test the disk.

   <tabs>
   <tablist>
   <tab>Windows</tab>
   <tab>Linux</tab>
   </tablist>
   <tabpanel>
   
   
      
   To measure IOPS for reading and writing, use the DiskSpd or FIO utilities.

   <info>

   
   The measurement results obtained with DiskSpd and FIO may differ. DiskSpd is a utility created and recommended by Microsoft for testing disks in Windows OS.
   

   </info>

   **DiskSpd**

   1. Run the command prompt as administrator.
   1. Create a `temp` directory and an empty file of at least 10 GB:

      ```console
      md C:\temp
      fsutil file createnew C:\temp\test.bin 10485760000
      ```

   1. [Download the utility](https://github.com/microsoft/diskspd/releases/latest) and extract it to the desired directory.
   1. Navigate to the `amd64` directory of the extracted utility.
   1. Run the `diskspd` command with parameters corresponding to the test type:

      - `-w` — percentage of write operations, `-w0` for a read test, `-w100` for a write test;
      - `-b` — block size in bytes.

      For a detailed description of all `diskspd` command parameters, see the [official documentation](https://github.com/Microsoft/diskspd/wiki/Command-line-and-parameters).

      - Random write test with 4 KB blocks:

        ```console
        diskspd -Suw -b4K -o1 -t32 -r -w100 C:\temp\test.bin > C:\temp\random_write_results.txt
        ```

      - Random read test with 4 KB blocks:

        ```console
        diskspd -Suw -b4K -o1 -t32 -r -w0 C:\temp\test.bin > C:\temp\random_read_results.txt
        ```

   **FIO**

   1. [Download](https://bsdio.com/fio/) and install FIO.
   1. Run the `fio` command with parameters corresponding to the test type:

      - `--rw` — `randread` or `randwrite`.
      - `--bs` — block size.
      - `--filename` — name of the test file.
      - `--rate_iops` — target IOPS value (optional). Use this parameter to obtain a more accurate latency value when testing the target IOPS value.

      For a detailed description of all command parameters, see the [FIO documentation](https://fio.readthedocs.io/en/latest/fio_doc.html#command-line-options).

      - Random write test with 4 KB blocks:

        <err>

        
        Do not specify the name of a file with the needed data in the `filename` parameter! During write tests, the contents of this file will be overwritten.
        

        </err>

        <tabs>
        <tablist>
        <tab>PowerShell</tab>
        <tab>Command prompt</tab>
        </tablist>
        <tabpanel>
        
        
                  
        ```console
        fio `
           --name=randwrite `
           --iodepth=32 `
           --rw=randwrite `
           --bs=4k `
           --direct=1 `
           --size=10G `
           --numjobs=1 `
           --runtime=240 `
           --group_reporting `
           --filename=C:\Users\ADMIN\test
        ```

        
        
        </tabpanel>
        <tabpanel>
        
        
         
        ```console
        fio ^
           --name=randwrite ^
           --iodepth=32 ^
           --rw=randwrite ^
           --bs=4k ^
           --direct=1 ^
           --size=10G ^
           --numjobs=1 ^
           --runtime=240 ^
           --group_reporting ^
           --filename=C:\Users\ADMIN\test
        ```

        
        
        </tabpanel>
        </tabs>

      - Random read test with 4 KB blocks:

        <tabs>
        <tablist>
        <tab>PowerShell</tab>
        <tab>Command prompt</tab>
        </tablist>
        <tabpanel>
        
        
                  
        ```console
        fio `
           --name=randread `
           --iodepth=32 `
           --rw=randread `
           --bs=4k `
           --direct=1 `
           --size=10G `
           --numjobs=1 `
           --runtime=240 `
           --group_reporting `
           --filename=C:\Users\ADMIN\test
        ```

        
        
        </tabpanel>
        <tabpanel>
        
        
         
        ```console
        fio ^
           --name=randread ^
           --iodepth=32 ^
           --rw=randread ^
           --bs=4k ^
           --direct=1 ^
           --size=10G ^
           --numjobs=1 ^
           --runtime=240 ^
           --group_reporting ^
           --filename=C:\Users\ADMIN\test
        ```

        
        
        </tabpanel>
        </tabs>

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   To measure IOPS for reading and writing, use the FIO utility.

   <info>

   
   This method is applicable only for testing partitions with the `ext2`, `ext3`, `ext4`, or `xfs` file system.
   

   </info>

   1. Update the package list:

      ```console
      sudo apt update
      ```

   1. Install FIO:

      ```console
      sudo apt install fio
      ```

   1. Run the `fio` command with parameters corresponding to the test type:

      - `--rw` — `randread` or `randwrite`.
      - `--bs` — block size.
      - `--filename` — name of the test file. The user must have read and write permissions for `filename` to run the tests.
      - `--rate_iops` — target IOPS value (optional). Use this parameter to obtain a more accurate latency value when testing the target IOPS value.

      For a detailed description of all command parameters, see the [FIO documentation](https://fio.readthedocs.io/en/latest/fio_doc.html#command-line-options).

      - Random write test with 4 KB blocks:

        <err>

        
        Do not specify the name of a file with the needed data in the `filename` parameter! During write tests, the contents of this file will be overwritten.
        

        </err>

        ```console
        fio \
           --name=randwrite \
           --ioengine=libaio \
           --iodepth=32 \
           --rw=randwrite \
           --bs=4k \
           --direct=1 \
           --size=512M \
           --numjobs=1 \
           --runtime=240 \
           --group_reporting \
           --filename=/home/user/test
        ```

      - Random read test with 4 KB blocks:

        ```console
        fio \
           --name=randread \
           --ioengine=libaio \
           --iodepth=32 \
           --rw=randread \
           --bs=4k \
           --direct=1 \
           --size=512M \
           --numjobs=1 \
           --runtime=240 \
           --group_reporting \
           --filename=/home/user/test
        ```

   
   
   </tabpanel>
   </tabs>

1. If, after meeting all the conditions, the test results do not match the specified values, contact [technical support](/en/contacts).
1. After testing is completed and the results are processed, delete the large test files to free up disk space. Quotas and limits on the use of VK Cloud resources are provided in the article [Quotas and limits](../../../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits).