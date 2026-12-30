# Block storage disks {params[number=1;position=prefix;anchor=iaas-disk-types]}



<info>


This article was translated with the help of artificial intelligence.

</info>

A disk in VK Cloud is a block data storage device that is attached to a VM. The amount of stored data and the access speed depend on the disk size and type.

The disk subsystem of VK Cloud uses local and network disks:

- A local disk is a physical disk located on the same storage system (data storage system, DSS) server as the VM.

  In VK Cloud, local disks of the [Low Latency NVMe](#iaas-disk-types-list) type are available in high-performance configurations. To create such a configuration, contact [technical support](/en/contacts)

- A network disk is a virtual disk attached to a VM over the network. All other things being equal, a network disk may be slower than a local disk due to network latency, but it has a number of advantages:

  - A network disk is not tied to a specific VM. It can be detached from one VM and attached to another, or left unattached.
  - Multiple network disks can be attached to a single VM.
  - The size of a network disk can be changed in either direction without interrupting the operation of the VM it is attached to. You can also change the disk type and its availability zone. A disk can be cloned or deleted. A bootable disk can be made non-bootable and vice versa.

All disks in VK Cloud are provided with data replication, i.e. maintaining several identical copies of a disk on one or different devices in the network. This ensures fault tolerance of disks: continuous access to data and their safety. VK Cloud provides disks with double and triple replication. For more details, see the table below.

A virtual machine can have multiple disks of the same or different types attached, but at least one of them must be bootable and contain an installed operating system.

## Block storage disk types {params[number=1.1;position=prefix;anchor=iaas-disk-types-list]}


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 28.5714%;">
<col style="width: 28.5715%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Disk type</th>
<th class="tableblock halign-left valign-top">API name</th>
<th class="tableblock halign-left valign-top">Availability zones</th>
<th class="tableblock halign-left valign-top">Replication</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Network </br>HDD disk</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ceph-hdd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1, GZ1, ME1, PA2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3 replicas on different storage system servers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Suitable for storing large amounts of information</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Network </br>SSD disk</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ceph-ssd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1, GZ1, ME1, PA2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3 replicas on different storage system servers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Performance, read and write speeds are higher than those of an HDD disk</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Network </br>High-IOPS </br>SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">high-iops</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1, GZ1, ME1, PA2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 replicas: both are located on the same storage system server.

In case of a storage system server failure, preparing a new server and transferring physical disks with user data to the new server will be required</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">SSD disk with increased performance</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Network </br>High-IOPS </br>HA SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">high-iops-ha</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ME1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 replicas on different storage system servers. Switchover time in case of a storage system server failure is from 30 s to 5 min.

Using the ISCSI protocol, the disk wait time upon loss of availability is 300 s. During this time, the VM operating system will switch to the backup storage system server. Perform additional testing with disk failure emulation if you plan to use the disk for hosting high-load DBMS</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">SSD disk with increased performance and data storage reliability</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Local </br>Low Latency </br>NVMe</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ef-nvme</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1, GZ1, ME1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 replicas: both are located on the same hypervisor</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">High-speed NVMe disk located on the same hypervisor as the VM. With high performance and fast response</p></td>
</tr>
</tbody>
</table>

<details>
<summary>Information about outdated resource names</summary>


Some disk type and availability zone names are outdated but still appear in command output.

Correspondence between outdated and current names:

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
<th class="tableblock halign-left valign-top">Disk type</th>
<th class="tableblock halign-left valign-top">Outdated<br/>API name</th>
<th class="tableblock halign-left valign-top">Availability<br/>zone</th>
<th class="tableblock halign-left valign-top">Current<br/>API name</th>
<th class="tableblock halign-left valign-top">Current availability<br/>zone</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">Network HDD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">dp1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DP1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ceph-hdd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GZ1</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ms1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ceph-hdd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">Network SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">dp1-ssd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DP1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ceph-ssd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GZ1</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ko1-ssd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ceph-ssd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">Network High-IOPS SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">dp1-high-iops</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">DP1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">high-iops</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GZ1</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ko1-high-iops</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">high-iops</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MS1</p></td>
</tr>
</tbody>
</table>

Unavailable disk types:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Disk type</th>
<th class="tableblock halign-left valign-top">API name</th>
<th class="tableblock halign-left valign-top">Availability zone</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Network HDD with geo-replication</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ceph</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">nova</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Network SSD with geo-replication</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ssd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">nova</p></td>
</tr>
</tbody>
</table>
</details>


## Boot and root disks {params[number=1.2;position=prefix;anchor=iaas-disk-types-root-boot]}

A root disk is the main disk of a virtual machine from which the operating system starts when the VM boots. Such a disk is created and mounted to the virtual machine automatically upon its creation, but it can be [replaced](../../../../../computing/iaas/instructions/vm/vm-root-replace#iaas-vm-root-replace).

A boot disk is a disk that contains the components and system files necessary for starting and operating the virtual machine's operating system.

A disk automatically becomes bootable if it is attached to a VM as a root disk.

A virtual machine can have multiple boot disks attached, but the operating system starts only from the root disk when the VM boots.