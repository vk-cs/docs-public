# Ensuring data protection against cyberattacks or insider threats {params[number=1;position=prefix;anchor=backups-data-security]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Using the Cloud Backup service, you can protect backups from deletion or integrity changes by enabling [deletion lock](../../concepts/blocked-backup#backup-blocked) in `Compliance` mode for a backup plan. In this mode, backups or part of them cannot be deleted until the specified period expires — including via technical support. This guarantees data safety in the event of a cyberattack, account compromise, or insider threat from privileged users. At the same time, the deletion lock does not prevent restoration from a backup — it only prevents deletion and integrity changes of the backup itself.

The following data is used as an example:

- Virtual machine name: `secure-vm`
- Backup plan name: `compliance-locked-plan`
- Retention period: `3` days
- Protection mode: `Compliance`

## Preparation steps {params[number=1.1;position=prefix;anchor=data-security-prepare]}

1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud personal dashboard and make sure the Cloud Backup service is available in the project.
1. Make sure the project contains a virtual machine for which you need to configure protected backups. The `secure-vm` VM is used as an example.
1. Determine the backup retention period in days in accordance with compliance requirements or regulations (for example, Federal Law No. 152-FZ).

   <warn>

   
   The `Compliance` mode provides a strict lock: a backup cannot be deleted or its retention period shortened until the specified period expires, including via technical support. Before configuring, make sure the selected period meets your requirements.
   

   </warn>

## 1. Create a plan with a deletion lock in Compliance mode {params[number=1.2;position=prefix;anchor=data-security-step1]}

[Create](../../instructions/create-backup-plan#backup-plan-create) a backup plan for the virtual machine. Specify the following parameters:

* **Plan name**: `compliance-locked-plan`.
* **Resource type**: `Virtual machine`.
* In the list of VMs, select `secure-vm`.
* In the **Days of full backup creation** field, select the days of the week (for example, all days) and specify the time (for example, `02:00`).
* (Optional) Enable the **Enable incremental backups** option so that incremental copies are created on days without a full backup.
* In the storage approach selection block, enable the **Enable non-removable backups** option.
* Select the lock type: `Temporary protection`.
* In the retention period field, specify `3` days.
* In the protection mode selection field, select `Compliance` to enable ([a strict lock](../../concepts/blocked-backup#backup-blocked-compliance-lock)).

## 2. Verify that the lock is applied to backups {params[number=1.3;position=prefix;anchor=data-security-step2]}

1. Wait for the first scheduled backup run.
1. [Make sure](../../instructions/manage-backup-plan#backup-plan-view) the `compliance-locked-plan` plan is marked with a lock icon (![protected](../../../../assets/protected-icon.svg "inline")).
1. [View](../../instructions/manage-backup-plan#backup-plan-view) the list of backups of the `secure-vm` VM for the `compliance-locked-plan` plan.
1. For each created copy, hover over the lock icon next to the name. Make sure the following is displayed:

   - Lock type: `Compliance`.
   - Lock period: `3` days (or the remaining days until expiration).

   <info>

   
   All backups created under the plan inherit the current lock settings of the plan. The settings of already created copies do not change when the plan settings are modified.
   

   </info>

## 3. Verify that everything works {params[number=1.4;position=prefix;anchor=data-security-check]}

1. [Restore](../../instructions/restore-from-backup#backup-restore-vm) the `secure-vm` VM from a protected backup to a new instance.
1. Wait for the restoration to complete.
1. Check the restored VM:

   - Make sure the VM is created and running.
   - Verify the integrity of the data on the restored VM.

1. Make sure the protected copy cannot be deleted ahead of schedule. In the list of backups, try to select **Delete copy** for a copy with an active `Compliance` lock — the operation should be unavailable until the period expires.

## Delete unused resources {params[number=1.5;position=prefix;anchor=data-security-delete]}

The created resources are [billed](../../tariffication#backup-tariffication). If you no longer need them:

1. [Delete](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete) the `secure-vm` virtual machine if it is no longer needed.
1. [Delete](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete) the VM restored from the backup if it is no longer needed.
1. [Delete the backup plan](../../instructions/manage-backup-plan#backup-plan-activate-stop-delete) after the lock period ends if the copies are no longer needed.

   <err>

   
   When a backup plan is deleted, all backups created under this plan whose lock period has expired will be deleted.
   

   </err>