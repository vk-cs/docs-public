# Service architecture {params[number=1;position=prefix;anchor=backup-architecture]}

Cloud Backup consists of two parts: the *orchestrator* and the *backup storage*. The orchestrator runs jobs, tracks schedules, and applies retention rules. The storage keeps backups separately from the source resources.

## Orchestrator {params[number=1.1;position=prefix;anchor=backup-architecture-orchestrator]}

The orchestrator is a set of VK Cloud components that:

- accepts user commands from the management console and through the API
- stores backup plan settings and tracks schedule execution
- runs backup jobs and tracks their statuses
- applies storage strategies and automatically deletes outdated backups

If an error occurs while creating a backup, you can see the job status and error details in the management console. For troubleshooting recommendations, refer to [Troubleshooting](../../troubleshooting#backup-troubleshooting).

## Backup storage {params[number=1.2;position=prefix;anchor=backup-architecture-storage]}

All backups are stored in VK Object Storage, in buckets that are created automatically with the `BackupBucket` [storage class](../../../s3/concepts/about#s3-concepts-about). This class is designed for backups.

A backup plan sets the schedule and retention rules for automatic backups. Manual backups are stored until you delete them. Data is compressed before it is uploaded to the storage, so it takes up less space.

The storage cost depends on the size of the backups, which is affected by the backup type and retention rules. For details, refer to [Tariffication](../../tariffication#backup-backup-cost).

## Manual and automatic backups {params[number=1.3;position=prefix;anchor=backup-architecture-manual-auto]}

You can create backups manually or automatically with a backup plan. The plan sets the schedule and retention rules for automatic backups.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Characteristic</th>
<th class="tableblock halign-left valign-top">Manual backups</th>
<th class="tableblock halign-left valign-top">Automatic backups</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">How they are created</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">On the service or instance page</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">On the schedule set in the backup plan</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backup type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Always full</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Full and incremental, depending on the plan settings</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deletion lock for VM backups</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Set when the backup is created</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Inherited from the plan</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Retention period</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Until you delete the backup</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Set by the retention strategy in the plan</p></td>
</tr>
</tbody>
</table>

## Backup types {params[number=1.4;position=prefix;anchor=backup-architecture-types]}

Backups can be full or incremental. A full backup contains all data. An incremental backup contains only the changes made since the previous backup, so it takes up less space. The storage strategy defines how long backups are stored:

- [Limitation on the number of backups](../forward-incremental#backup-forward-incremental). With this strategy, if the number of full backups exceeds the limit, the service deletes the oldest ones, taking into account the retention rules and deletion locks.
- [GFS](../gfs-backup#backup-gfs) (Grandfather-Father-Son). This strategy sets different retention periods for weekly, monthly, and yearly backups.

### Comparison of retention strategies {params[number=1.4.1;position=prefix;anchor=backup-architecture-strategies-comparison]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Characteristic</th>
<th class="tableblock halign-left valign-top">Limitation on the number of backups</th>
<th class="tableblock halign-left valign-top">GFS</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">What is deleted</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The oldest full backups and their incremental backups, when there are more full backups than the limit allows</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Backups that have reached the end of the retention period for their level</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Incremental backups</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Stored with their full backup and deleted with it</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Only weekly backups can be incremental. They are stored with their full backup. Monthly and yearly backups are always full</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Long-term storage</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">No</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Yes. Monthly and yearly full backups</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deletion lock</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Can be enabled</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Not available with GFS</p></td>
</tr>
</tbody>
</table>

## Backup creation {params[number=1.5;position=prefix;anchor=backup-architecture-creation]}

The backup process depends on the resource type:

- [Virtual machine (VM)](#backup-architecture-creation-vm) — the backup is created from a disk snapshot with the help of the QEMU guest agent.
- [Database instance](#backup-architecture-creation-db) or analytical database instance — the backup is created with the native DBMS tools, without a disk snapshot.

### Virtual machine {params[number=1.5.1;position=prefix;anchor=backup-architecture-creation-vm]}

The service creates snapshots of the selected VM disks and then builds a backup from them. Data is processed and uploaded to the storage in the background.

The service creates a full or incremental backup, depending on the plan settings. It reads disk data and VM metadata from the snapshot, compresses the data, and uploads it to the storage. Then the service applies the retention rules.

You choose which attached disks to include in the backup when you configure backups. Excluding some disks, such as large data disks, helps to reduce the backup time and size. You can select disks for both manual and automatic backups.

### Database instance {params[number=1.5.2;position=prefix;anchor=backup-architecture-creation-db]}

For database instances and analytical database instances, the orchestrator also starts the backup, but the backup is created with the native DBMS tools through the Cloud Databases service — without a disk snapshot and without the QEMU guest agent. The DBMS ensures data consistency. The finished backup is uploaded to the storage in the same way as a VM backup.

## RPO and RTO metrics {params[number=1.6;position=prefix;anchor=backup-architecture-rpo-rto]}

Two metrics are used when planning backups:

- *RPO* (Recovery Point Objective) — the acceptable period of data loss after a failure. For example, an RPO of 15 minutes means that you can lose the changes made in the last 15 minutes.
- *RTO* (Recovery Time Objective) — the acceptable time to restore a service after a failure.

For recommended RPO and RTO values for different data categories, refer to [Best practices for configuring backups](../best-practices#backup-categorization).

### Factors that affect RPO {params[number=1.6.1;position=prefix;anchor=backup-architecture-rpo]}

The amount of data you can lose depends on how often backups run, how long they take, and whether any runs fail.

The plan settings define the interval between backup runs:

- If a full backup is created once a day, the interval between runs is 24 hours.
- For a database instance, if you select the **Every 3 hours** or **Every 12 hours** schedule, the interval between runs is 3 or 12 hours, respectively.
- For PostgreSQL with [PITR](../../instructions/point-in-time-recovery-pitr#backup-pitr), the possible data loss depends on the interval between DBMS log backups.

If recovery points are available at the same frequency, the backup type alone doesn't change the possible data loss.

### Factors that affect RTO {params[number=1.6.2;position=prefix;anchor=backup-architecture-rto]}

The recovery time depends on the following factors:

- Backup type — restoring from an incremental backup takes longer because the service first restores the data from the full backup and then applies the changes from later incremental backups one by one.
- Data size — the larger the total disk size, the longer the restoration takes.
- [Disk performance](../../../../computing/iaas/concepts/data-storage/volume-sla#iaas-volume-sla) of the target VM — the higher it is, the faster the restoration.
- Restore type — restoring to the original VM takes less time than creating a new one.

The exact recovery time is not fixed in advance because it depends on a combination of these factors. To estimate the duration, use the statistics of previous restores in the project. For details, refer to [Restoring from backups](../../instructions/restore-from-backup#backup-restore).

## Security {params[number=1.7;position=prefix;anchor=backup-architecture-security]}

The following mechanisms ensure the integrity and security of backups:

- Deletion protection — a configurable [lock](../blocked-backup#backup-blocked) for VM backups that prevents deleting or overwriting them. The lock type and mode define the protection period and whether you can remove the lock.
- Data isolation — backups of each project are stored in separate buckets and are not accessible from other projects.
- Access control — backup operations are available to the project owner and superadministrator.

## Availability and reliability {params[number=1.8;position=prefix;anchor=backup-architecture-availability]}

The Cloud Backup orchestrator runs as part of VK Cloud. You don't need to do anything to keep it available.

Backups in VK Object Storage are stored in two different data centers (DCs) with double replication, which makes storage more reliable.
