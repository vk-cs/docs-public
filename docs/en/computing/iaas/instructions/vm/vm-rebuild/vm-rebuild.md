# VM Restoration {params[number=1;position=prefix;anchor=iaas-vm-rebuild]}



<info>


This article was translated with the help of artificial intelligence.

</info>

When restoring a virtual machine from a backup, a new virtual machine with a new IP address is created. If this option is not convenient, you can use a previously [created](../../../instructions/volumes/volumes-snapshots#iaas-volumes-snapshots-create) snapshot of the VM root disk. This will allow you to restore the previous VM state without changing its IP address.

## Restoring a VM from a Backup {params[number=1.1;position=prefix;anchor=iaas-vm-rebuild-from-backup]}


1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
   
1. Go to the **Cloud Backup → Backup** section.
1. Open the required list of backups.

   <tabs>
   <tablist>
   <tab>Created automatically</tab>
   <tab>Created manually</tab>
   </tablist>
   <tabpanel>
   
   

   1. Go to the **Automatic** tab.
   1. Click the name of the required plan, or click ![ ](../../../../../assets/more-icon.svg "inline") for the required plan and select **View backups**.
   1. For the required instance, click its name or the ![ ](../../../../../assets/right-arrow-icon.svg "inline") icon.
      

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. Go to the **Manual** tab.
    1. Find the required instance in the list.
    1. Click the link in the **Restore points** column for the required instance.

   
   
   </tabpanel>
   </tabs>

1. Decide which backup to use for restoration.
1. (Optional) Run the backup consistency check:

   1. For the required backup, click **Verify** in the **Consistency** column.
   1. Wait for the verification result:

      - `Verified` — the consistency check passed.
      - `Not verified` — the check found an error. Create a new backup — [automatically](/en/storage/backups/instructions/create-backup-plan) or [manually](/en/storage/backups/instructions/create-backup-copy).

1. Click ![ ](../../../../../assets/more-icon.svg "inline") for the required backup and select **Restore instance** or **Restore from backup**.
   
   <warn>

   
   VM restoration is available only if the backup has preserved its configuration, i.e., the boot disk has been preserved.
   

   </warn>

1. On the **Restore instance from backup** page, select the **Restoration type**: `To the original instance` or `To a new instance`.

   <tabs>
   <tablist>
   <tab>To the original instance</tab>
   <tab>To a new instance</tab>
   </tablist>
   <tabpanel>
   
   

   No parameters need to be specified to restore to the original VM. The cost shown on the page is the cost of the original VM.

   Features of restoring the VM and its attached disks to the original instance:
   
   - New disks will be created from the disk copies saved in the VM backup. They will be attached to the original VM. The old disks will be detached from the VM and remain in the project. They are still billed, like the new disks. [Delete](../../../../../computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage-delete) them if they are no longer needed.
   - Disks attached to the VM that were not saved in its backup will not change their state.
   - After restoring the VM from a backup created as part of a backup plan, the plan will automatically update and the disk selection for the VM will change to `All disks`. If necessary, [adjust](../../../../../storage/backups/instructions/manage-backup-plan#backup-plan-edit) the plan settings after restoring the VM.
   
   The restored VM will be rebooted.

   
   
   </tabpanel>
   <tabpanel>
   
   

   To restore to a new instance, specify the required parameters. The remaining parameters will be restored from the backup.

   <warn>

   
   Virtual machines created on a private network will not work if restored to the `ext-net` external network.
   

   </warn>

   
   
   </tabpanel>
   </tabs>

1. Click the **Restore instance** button.
   




## Restoring a VM from a Snapshot of Its Root Disk {params[number=1.2;position=prefix;anchor=iaas-vm-rebuild-from-snapshot]}

1. [Create](../../volumes/volumes-snapshots#iaas-volumes-snapshots-disk-create) a disk from the snapshot.

1. [Stop](../vm-manage#iaas-vm-manage-start-stop-restart) the virtual machine.

1. [Replace](../vm-root-replace#iaas-vm-root-replace) the VM root disk with the disk previously created from the snapshot.

1. [Start](../vm-manage#iaas-vm-manage-start-stop-restart) the virtual machine.