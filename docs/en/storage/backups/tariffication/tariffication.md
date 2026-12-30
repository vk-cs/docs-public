# Tariffication {params[number=1;position=prefix;anchor=backup-backup-cost]}

## About tariffication {params[number=1.1;position=prefix;anchor=backup-tariffication]}

The cost of using [backups](/en/storage/backups/concepts/about) in Cloud Backup is made up by the cost of storage for a temporary snapshot and then a backup copy:

1. To create a backup, the system first makes a temporary disk snapshot. The snapshot is kept in the disk storage and billed by the actual storage time.

2. Based on the disk snapshot, a compressed backup copy is generated. It is stored in [VK Object Storage](/en/storage/s3/concepts/about) in buckets with the `BackupBucket` storage class.

   <details>
   <summary>How data is compressed in backup copies</summary>


   Depending on the type of files on the disk, different compression levels are applied to them:

      - High for text documents, databases
      - Low for already compressed formats (images, videos, archives)

   The exact data compression ratio is unknown in advance, so the total volume of data can only be determined after the backup is completed.
   
   </details>

The total cost of storing a backup depends on the volume of data, the backup frequency, and the selected backup strategy.

The price of storing 1 GB of backups doesn't depend on the disk type, the strategy, or other backup settings. The retention strategy affects only how much data is stored, and so the total cost:

- With the [limitation on the number of backups](/en/storage/backups/concepts/forward-incremental#backup-forward-incremental), the service stores only the latest full backups (the plan sets how many) and their incremental backups.
- With [GFS](/en/storage/backups/concepts/gfs-backup#backup-gfs), the service stores weekly backups as chains of a full backup and incremental backups. It also keeps full backups from the beginning of each month and year until their retention period expires. The more levels you enable and the longer the retention periods, the more data is stored and the higher the cost.

To reduce the cost of using the service, follow the [best practices for configuring backups](/en/storage/backups/concepts/best-practices#backup-cost-manage).

You can see the cost of services in the [price list](https://cloud.vk.com/pricelist). For the details on how billing tools work, refer to the [Billing](/en/intro/billing) section.

To calculate the total price for the services, use the [calculator](https://cloud.vk.com/pricing).

## What is charged {params[number=1.2;position=prefix;anchor=backup-tariffication-yes]}

- Disk snapshots, per 1 GB of snapshot size, based on the actual storage time. See the prices in the **Virtual Servers** section of the [price list](https://cloud.vk.com/pricelist).
- Stored data, per 1 GB, at the VK Object Storage [tariffs](/en/storage/s3/tariffication) for the `BackupBucket` storage class. The fee covers all backups stored at the same time, both automatic and manual. A manual backup is stored and billed until you delete it.

## What is not charged {params[number=1.3;position=prefix;anchor=backup-tariffication-no]}

- Requests to VK Object Storage.
- Operations of creating backup copies.
- Operation of restoring from a backup. Restored resources are billed at the rates of the corresponding services.
- Incoming and outgoing traffic.
- Monitoring.
