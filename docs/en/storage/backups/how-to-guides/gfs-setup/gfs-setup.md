# Setting up a GFS strategy for automating data retention compliance {params[number=1;position=prefix;anchor=gfs-setup]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Using the Cloud Backup service, you can configure a [GFS strategy](../../concepts/gfs-backup#backup-gfs) (Grandfather-Father-Son) to automatically comply with backup retention periods. The strategy creates full and incremental backups on a schedule and automatically deletes outdated copies according to the specified retention periods, ensuring compliance with regulatory and audit requirements without manual intervention.

The following data is used as an example:

- Virtual machine name: `audit-vm`.
- Backup plan name: `gfs-compliance-plan`.
- Retain weekly full copies: `4` weeks.
- Retain monthly full copies: `12` months.
- Retain yearly full copies: `5` years.

The retention settings specified in this example correspond to the best practices of VK Cloud.

## Preparation steps {params[number=1.1;position=prefix;anchor=gfs-setup-prepare]}

1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console and make sure the Cloud Backup service is available in the project.
1. Make sure the project contains a virtual machine for which you need to configure backups. The VM `audit-vm` is used as an example.

## 1. Create a backup plan with a GFS strategy {params[number=1.2;position=prefix;anchor=gfs-setup-step1]}

1. Go to **Cloud Backup → Backup**.
1. Go to the **Automatic** tab.
1. Click **Add**.
1. Enter the plan name: `gfs-compliance-plan`.
1. Select the resource type: `Virtual machine`.
1. In the **Backup** field, select **Choose**, click **Select from the list**, and select the VM `audit-vm`.
1. Select the **Incremental** backup type and configure the schedule:

   - Select the day for creating a full backup (for example, Sunday) and specify the time (for example, `02:00`).
   - Incremental backups will be created on the other days of the week.

   <info>

   
   Incremental backups contain only the data changed since the last backup. This speeds up backup creation, reduces their size, and lowers storage costs, but restoring a VM from such a backup takes longer.
   

   </info>

1. Make sure that **Full backup retention strategy (GFS)** is enabled and configure the retention periods for backups according to your compliance requirements, for example:

   1. In the **Keep weekly backups** field, specify `4` weeks.
   1. Enable the **Keep monthly backups** option and specify `12` months.
   1. Enable the **Keep yearly backups** option and specify `5` years.

   <info>

   
   The retention period for yearly backups includes the current year. For example, with a retention period of five years, yearly copies for the previous four years and the current year will be retained.
   

   </info>

1. (Optional) Enable **Configure disks for selected virtual machines** and specify which disks to include in the backup. By default, all disks are backed up.

   <warn>

   
   If the boot disk is not included in the backup, restoring a VM from that backup will not be possible.
   

   </warn>

1. Click **Create a plan**. The created plan will appear in the list.

## 2. Verify backup creation {params[number=1.3;position=prefix;anchor=gfs-setup-step2]}

1. Wait for the first scheduled backup run.
1. [Open](../../instructions/manage-backup-plan#backup-plan-view) the `gfs-compliance-plan` backup plan for review.
1. In the plan parameters, check:

   - **Plan status**: `Enabled`.
   - The number of successful, failed, and incomplete runs.
   - The date and time of the last and next runs.

1. Open the list of backups of the `audit-vm` VM:

   - Click the plan name `gfs-compliance-plan` in the list.
   - Click the VM name `audit-vm` or the right arrow icon.

1. Make sure the backups have been created:

   - A full backup — on the day selected for full backups.
   - Incremental backups — on the other days of the week.

   For each copy in the list, the name, size, type (full or incremental), and start and end date and time are displayed.

## 3. Verify operability {params[number=1.4;position=prefix;anchor=gfs-setup-check]}

1. [Restore](../../instructions/restore-from-backup#backup-restore-instance) the `audit-vm` VM from a backup:

   - In the **Recovery type** field, select `To a new instance` for a test recovery.
   - Wait for the recovery to complete.

1. Check the restored VM:

   - Make sure the VM is created and running.
   - Verify the integrity of the data on the restored VM.

## Delete unused resources {params[number=1.5;position=prefix;anchor=gfs-setup-delete]}

The created resources are [billed](../../tariffication#backup-tariffication). If you no longer need them:

1. [Delete the backup plan](../../instructions/manage-backup-plan#backup-plan-activate-stop-delete).

   <err>

   
   Deleting a backup plan will delete all backups created under that plan.
   

   </err>

1. [Delete](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete) the VM restored from the backup if it is no longer needed.
1. [Delete](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete) the `audit-vm` virtual machine if it is no longer needed.