# About the service {params[number=1;position=prefix;anchor=s3-cyber-backup-about]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The S3 Gateway allows the [Cyber Backup Cloud](../../../../applications-and-services/marketplace/initial-configuration/cyber-backup-quick-start#marketplace-cyber-backup-quick-start) service to use the public cloud service [VK Object Storage](../../../../storage/s3#s3-main) for storing backups. This provides the ability to access backups over the internet.

When connecting the S3 Gateway for Cyber Backup Cloud in the VK Cloud infrastructure, a cluster for storing backups is created, consisting of the following elements:

- Virtual machines. When configuring and connecting the gateway, at least one server will be deployed on a VM. To achieve fault tolerance, a cluster of several VMs is created.
- Virtual disks.
- A VK Object Storage bucket for storing backups.
- A network load balancer with an external IP address for distributing load between VMs (for a fault-tolerant configuration).

Service architecture:

<img src="./assets/cyber-s3.png" alt="Service architecture" class="pp-img--align-left pp-img-noBorder" />

Data intended for uploading to the public cloud is first saved locally and only then sent to the destination.

<err>


Use permanent local storage for storing intermediate copies. Using temporary disks may result in data loss.

</err>

The local storage cluster must have enough logical space. For example, with daily backups, there should be enough space for backups not just for one day, but for at least a day and a half.

Backups are cold data with a specific access pattern: these data are rarely accessed, but they must be immediately available when requested. To store backups in [VK Object Storage](../../../../storage/s3#s3-main), buckets with the Hotbox and Icebox storage classes are used.

The table shows the minimum VM configurations for creating a storage cluster.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Resources</th>
<th class="tableblock halign-left valign-top">One server</th>
<th class="tableblock halign-left valign-top">Three servers (fault-tolerant configuration)</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">vCPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">12</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">RAM (GB)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">8</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">SSD (GB)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">120</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">360</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Standart-4-8</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Standart-4-8</p></td>
</tr>
</tbody>
</table>

The number of servers for configuring the gateway directly affects the performance of transferring backups to the cloud. For large projects with a large amount of data and infrastructure, it is recommended to create a fault-tolerant cluster.

To connect and configure the S3 Gateway for Cyber Backup Cloud, use the [practical guide](../../how-to-guides/s3-gateway#s3-cyber-backup-s3-gateway): it creates a storage cluster in a fault-tolerant configuration of three nodes, where one of the nodes acts as the management server. You can also set up a cluster of a single node that is used both for management and for storage. In this case, skip the guide steps related to creating subordinate nodes and configuring high availability.

If you are unable to configure the gateway, contact [technical support](mailto:support@mcs.mail.ru). In your request, provide information about the volume of infrastructure (VMs) and data (GB) for which backups need to be performed. A request for gateway deployment is reviewed within one working week.

Before deploying the gateway, make sure the project has enough [quotas](../../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits).

During the gateway deployment process in your VK Cloud project, the necessary cloud resources will be created, as well as accounts and tenants configured.

After deployment, the Cyber Backup Cloud service panel is used for management.