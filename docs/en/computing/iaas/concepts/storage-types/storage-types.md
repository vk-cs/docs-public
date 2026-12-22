VK Cloud supports the following types of storages:

- _Block-based_. It stores data in logical blocks, similar to hard disks. Block-based storage is suitable for storing VM and container data, as well as disk snapshots. In VK Cloud, the type is represented by [disks connected to VMs](/en/computing/iaas/concepts/about#disks) and [disks in Kubernetes clusters](/en/kubernetes/mk8s/concepts/storage).
- _Object-based_. It stores data as independent objects with metadata. It is suitable for storing large data volumes (backups, BigData, large media files, etc.) with predictably infrequent need to access them. In VK Cloud the type is represented by [object storage](/en/storage/s3) with AWS S3 API support.
- _File-based_. A virtual file system that can be connected to multiple virtual machines. It implements centralized file sharing between clients inside a private cloud network. File-based storage is suitable for regular tasks that require minimal latency when referring to data. For more information, see the [File storage](/en/computing/iaas/concepts/about#file_storage) article.

Each storage type has its own advantages and disadvantages. The choice of type depends on the needs of the application, as well as performance requirements, scalability, and data management.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 10%;">
<col style="width: 30%;">
<col style="width: 30%;">
<col style="width: 30%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Type</th>
<th class="tableblock halign-left valign-top"> Special features</th>
<th class="tableblock halign-left valign-top"> Advantages</th>
<th class="tableblock halign-left valign-top"> Disadvantages</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Block</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Provides an interface for reading/writing data blocks.

Examples: Amazon EBS, Google Persistent Disk, Microsoft Azure Managed Disks</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> High performance for I/O operations.

Easy integration with virtual machines and containers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Low scalability.

To get access to data, the storage is required to be connected to the VM or container</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Object</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Provides an interface for accessing/managing objects.

Examples: Amazon S3, Google Cloud Storage, Microsoft Azure Blob Storage</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> High scalability and availability.

Simplicity of integration with applications.

Low cost</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Relatively low performance. Less suitable than other types for handling frequent data changes.

It requires application support for the S3 protocol.

Relatively high cost of traffic to connect to S3</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> File</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Provides an interface for working with files, similar to file systems. Optimized to work with files using NFS, SMB or CIFS protocol.

Examples: Amazon EFS, Google Cloud Filestore, Microsoft Azure Files</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> User-friendly interface for working with files.

Support for complex directory hierarchy.

Ability to quickly access and modify data.
 
Integration with a wide range of applications</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> More difficult to configure and administer than other types.

Connects within only one availability zone. Replication to other availability zones is not provided</p></td>
</tr>
</tbody>
</table>
