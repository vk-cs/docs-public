# Quotas and limits {params[number=1;position=prefix;anchor=iaas-concepts-quotasandlimits]}



<info>


This article was translated with the help of artificial intelligence.

</info>


Quotas are the restrictions applied to the project:

- on the use of virtual computing resources of the platform;
- on the creation of objects in specific services.

Technical limits are restrictions due to the architectural specifics of VK Cloud that cannot be exceeded.

For more information on what quotas and limits in a project are and how to increase them, see the [Quotas and limits](/en/tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) section of the project.

<!-- Kubernetes containers -->


<!--Networks-->




<!--Cloud Backup-->


<!--S3-->



Below is a list of quotas and limits on resources in the CLoud Servers service.



## Virtual machines {params[number=1.1;position=prefix;anchor=include-quotasandlimits-vm]}

### Total number of VMs and vCPUs {params[number=1.1.1;position=prefix;anchor=include-quotasandlimits-vm-vcpu]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in management console</th>
<th class="tableblock halign-left valign-top"> Quota in CLI</th>
<th class="tableblock halign-left valign-top"> Basic tier</th>
<th class="tableblock halign-left valign-top"> Increased tier</th>
<th class="tableblock halign-left valign-top"> Limit</th>
<th class="tableblock halign-left valign-top"> Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of instances in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Virtual machines**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`instances`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1000 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of vCPUs in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **vCPU**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `cores`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 16 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 40 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Total amount of RAM in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **RAM**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `ram`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 64 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 160 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> HEAVY aggregates</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

The limit on the number of instances in the project can be exceeded if you [increase](/ru/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) the corresponding quota.

<info>


No more than 1000 virtual machines can be displayed in the management console.

</info>

### Limits without quotas {params[number=1.1.2;position=prefix;anchor=include-quotasandlimits-vm-no-quotas-limits]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Limit</th>
<th class="tableblock halign-left valign-top"> Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of vCPUs per instance</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 32 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of High-Freq vCPUs per instance</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 24 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of GPUs per instance</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 pcs.

(8 pcs. for [Tesla H200](/ru/computing/gpu/concepts/about#gpu-about-flavors))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Amount of RAM per instance</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

The limits on the number of processors (vCPU and High-Freq vCPU) and RAM are related to the restrictions of standard hypervisors. If you need a larger number of vCPUs or High-Freq vCPUs, coordinate the quota increase with a manager by email at [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru) and order a dedicated hypervisor with the required specifications.

The GPU limit per instance is related to the limitation of KVM technology, which does not allow connecting more video cards to a single virtual machine.

## Disks and images {params[number=1.2;position=prefix;anchor=include-quotasandlimits-images-volumes]}

### Disk volume {params[number=1.2.1;position=prefix;anchor=include-quotasandlimits-images-volumes-size]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 10%;">
<col style="width: 10%;">
<col style="width: 10%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in management console</th>
<th class="tableblock halign-left valign-top"> Quota in CLI</th>
<th class="tableblock halign-left valign-top"> Basic tier</th>
<th class="tableblock halign-left valign-top"> Increased tier</th>
<th class="tableblock halign-left valign-top"> Limit</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Total disk volume in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Disk size**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1000 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Total volume of High-IOPS SSD disks</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS SSD size**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1000 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Total volume of High-IOPS HA SSD disks</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS HA SSD size**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_high-iops-ha`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1000 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Total volume of High-IOPS SSD disks in the [availability zone](/ru/start/concepts/architecture#architecture-az) GZ1 (legacy)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS SSD size in zone - (DP1)**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_dp1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1000 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Total volume of High-IOPS SSD disks in the [availability zone](/ru/start/concepts/architecture#architecture-az) MS1 (legacy)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS SSD size in Moscow zone (MS1)**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_ko1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1000 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
</tbody>
</table>

The total volume of Low Latency NVMe disks is not quota-controlled and is not restricted by limits.

Quotas on the total disk volume in the project take into account disks of all types, including High-IOPS SSD. Quotas on the total volume of High-IOPS SSD disks take into account disks created in both availability zones. If you [request](/ru/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) an increase of a quota that is included in another quota, the higher-level quota will be increased proportionally.

### Number of disks {params[number=1.2.2;position=prefix;anchor=include-quotasandlimits-iv-number]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 10%;">
<col style="width: 10%;">
<col style="width: 10%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in management console</th>
<th class="tableblock halign-left valign-top"> Quota in CLI</th>
<th class="tableblock halign-left valign-top"> Basic tier</th>
<th class="tableblock halign-left valign-top"> Increased tier</th>
<th class="tableblock halign-left valign-top"> Limit</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of disks in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Disks**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of High-IOPS SSD disks in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS SSD disks**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of High-IOPS HA SSD disks in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS HA SSD disks**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_high-iops-ha`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of High-IOPS SSD disks in the [availability zone](/ru/start/concepts/architecture#architecture-az) GZ1 (legacy)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS SSD disks in zone - (DP1)**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_dp1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of High-IOPS SSD disks in the [availability zone](/ru/start/concepts/architecture#architecture-az) MS1 (legacy)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS SSD disks in Moscow zone (MS1)**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_ko1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
</tbody>
</table>

The number of Low Latency NVMe disks is not quota-controlled and is not restricted by limits.

Quotas on the total number of disks in the project take into account disks of all types, including High-IOPS SSD. Quotas on the total number of High-IOPS SSD disks take into account disks created in both availability zones. If you [request](/ru/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) an increase of a quota that is included in another quota, the higher-level quota will be increased proportionally.

### Limits without quotas {params[number=1.2.3;position=prefix;anchor=include-quotasandlimits-iv-no-quotas-limits]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 37.5%;">
<col style="width: 12.5%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Limit</th>
<th class="tableblock halign-left valign-top">Comment</th>
<th class="tableblock halign-left valign-top">Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of disks per instance</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">25 pcs. when a configuration disk is attached.

26 pcs. if the configuration disk is disabled</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The limit is related to PCI bus restrictions.

If the **Use configuration disk** option is enabled in the management console or the `--use-config-drive` parameter is used in the OpenStack CLI when [creating a virtual machine](/ru/computing/iaas/instructions/vm/vm-create#iaas-vm-create), the maximum number of disks is 25. Use a configuration disk in networks without a [DHCP server](/ru/networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-network-addressing).

If the **Use configuration disk** option is disabled or the `--use-config-drive` parameter is not used, the maximum number of disks is 26</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Size of a single HDD disk</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5 TB via the management console

100 TB using the OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Some VK Cloud services may have their own restrictions on disk size.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Size of a single SSD disk</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5 TB via the management console

100 TB using the OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Some VK Cloud services may have their own restrictions on disk size.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Size of a single High-IOPS SSD disk</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 TB via the management console

10 TB using the OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A disk created in excess of the limit (10 TB) does not differ in performance, but restoring or migrating such a disk will take considerable time and involve risks. The limit can be exceeded by contacting a manager by email at [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).

Some VK Cloud services may have their own restrictions on disk size</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Size of a single High-IOPS HA SSD disk</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 TB via the management console

10 TB using the OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A disk created in excess of the limit (10 TB) does not differ in performance, but restoring or migrating such a disk will take considerable time and involve risks. The limit can be exceeded by contacting a manager by email at [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).

Some VK Cloud services may have their own restrictions on disk size</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Size of a single Low Latency NVMe disk</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 TB via the management console

10 TB using the OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The limit (10 TB) can be exceeded by contacting a manager by email at [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).

Some VK Cloud services may have their own restrictions on disk size</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Size of a single image</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100 GB via the management console.

 500 GB using the OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The limit is hard for the Glance service.

If you need to upload a larger image, use the [instructions](/ru/storage/s3/how-to-guides/load-large-image)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Total volume of images</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 TB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The limit can be exceeded by contacting a manager by email at [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Total number of disk snapshots</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">200 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The limit can be exceeded by contacting a manager by email at [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

## File storages {params[number=1.3;position=prefix;anchor=include-quotasandlimits-fs]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 22.2222%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1112%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in management console</th>
<th class="tableblock halign-left valign-top"> Basic tier</th>
<th class="tableblock halign-left valign-top"> Increased tier</th>
<th class="tableblock halign-left valign-top"> Limit</th>
<th class="tableblock halign-left valign-top"> Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of file storages in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **NFS/CIFS file storages**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Total volume of all file storages in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **NFS/CIFS file storage size**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Total volume of file storage snapshots in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **NFS/CIFS file storage snapshot size**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of file storage networks</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **NFS/CIFS file storage networks**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Size of a single file storage</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 TB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

The quota on the number of file storage networks (**NFS/CIFS file storage networks**) is a quota for internal use.
