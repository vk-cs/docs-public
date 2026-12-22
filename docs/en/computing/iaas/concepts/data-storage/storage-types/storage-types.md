# Data storage types {params[number=1;position=prefix;anchor=iaas-concepts-storage-types]}



<info>


This article was translated with the help of artificial intelligence.

</info>

VK Cloud supports the following storage types:

- _Block-based_. Stores data as logical blocks, similar to hard disks. Block storage is suitable for storing VM and container data, as well as disk snapshots. In VK Cloud, this type is represented by disks attached to VMs and [disks in Kubernetes clusters](../../../../../kubernetes/k8s/concepts/storage#k8s-storage).

  Block disks in VK Cloud can be network-based or local, and may differ in storage reliability, the number of replicas of replicated data, and [performance](../../../../../computing/iaas/concepts/data-storage/volume-sla#iaas-volume-sla) parameters. For more details, see the section on [block storage disks](../../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types).

- _Object-based_. Stores data as independent objects with metadata. It is suitable for storing large volumes of data (backups, BigData, large media files, etc.) that do not need to be accessed frequently. In VK Cloud, this type is represented by the [VK Object Storage](../../../../../storage/s3#s3-main) with S3 API support.
- _File-based_. A virtual file system that can be connected to multiple virtual machines. It provides centralized file sharing between clients located inside the cloud private network. It is suitable for regular tasks that require minimal latency when accessing data. For more details, see the section on [file storage](../../../../../computing/iaas/concepts/data-storage/file-share#iaas-file-share).

Each storage type has its own advantages and disadvantages. The choice of type depends on the application's needs, as well as the requirements for performance, scalability, and data management.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 10%;">
<col style="width: 30%;">
<col style="width: 30%;">
<col style="width: 30%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Interface</th>
<th class="tableblock halign-left valign-top">Advantages</th>
<th class="tableblock halign-left valign-top">Features</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Block</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Provides an interface for reading and writing data blocks.

A replacement for Amazon EBS, Google Persistent Disk, Microsoft Azure Managed Disks</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">High performance for input/output operations.

Easy integration with virtual machines and containers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Low scalability.

To access data, the storage must be connected to a VM or container</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Object</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Provides an interface for accessing and managing objects.

A replacement for Amazon S3, Google Object Storage, Microsoft Azure Blob Storage</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Low cost.

Unlimited scalability and high availability.

Easy integration with applications</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Relatively low performance. Less suitable than other types for working with frequent data changes.

Requires S3 protocol support on the application side.

Relatively high traffic cost for connecting to S3</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">File</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Provides an interface for working with files, similar to file systems. Optimized for working with files over the NFS, SMB, or CIFS protocol.

A replacement for Amazon EFS, Google Cloud Filestore, Microsoft Azure Files</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A file handling interface familiar to users.

Support for complex directory hierarchies.

Fast data access and modification.

Integration with a wide range of applications</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">More complex configuration and administration compared to other types.

Can only be connected within a single availability zone. Replication to other availability zones is not supported</p></td>
</tr>
</tbody>
</table>