# VM Disk Rebuilding {params[number=1;position=prefix;anchor=iaas-volumes-rebuild]}



<info>


This article was translated with the help of artificial intelligence.

</info>


<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
   
1. Go to the **Backup** section in one of the following ways:

   - Via the side menu: **Cloud Backup → Backup**.

   - Via the virtual machine context menu:

     1. Go to the **Cloud Computing → Virtual Machines** section.
     1. Click ![ ](../../../../../assets/more-icon.svg "inline") for the desired VM and select **Restore from backup**.
        

1. Open the required list of backups.

   <tabs>
   <tablist>
   <tab>Created automatically</tab>
   <tab>Created manually</tab>
   </tablist>
   <tabpanel>
   
   

   1. Go to the **Automatic** tab.
   1. Click the name of the required plan, or click ![ ](../../../../../assets/more-icon.svg "inline") for the required plan and select **View backups**.
      

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Go to the **Manual** tab.
   1. In the instance list, click the link in the **Recovery points** column for the required VM.

   
   
   </tabpanel>
   </tabs>

1. Decide which backup to use for recovery.
1. Make sure the data in the backup is not corrupted:

   1. Click **Verify** in the **Integrity** column for the required copy.
   1. Wait for the verification result:

      - `Confirmed` — the copy has no errors and can be safely [restored](../restore-from-backup#backup-restore).
      - `Not confirmed` — errors or inconsistent data were found in the copy. Create a new backup — [automatically](../create-backup-plan#backup-plan-create) or [manually](../create-backup-copy#backup-copy-create).

1. Click ![ ](../../../../../assets/more-icon.svg "inline") for the required copy and select **Restore disk**.
   
1. Select the backup that will be used to restore the disk.
1. Click the **Restore disk from backup** button.
1. Specify the parameters on the **Disk restore** page:

   - **Instance**: select the VM whose backup the disk will be restored from.
   - **Disk to restore**: select the disk to restore for the specified VM. A new disk will be created.
   - **Disk name**: if needed, specify the name of the new disk.
   - **Availability zone**: select the data center where the disk will be deployed.
   - **Disk type**: select one of the [disk types](../../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types) — `HDD`, `SSD` or `High-IOPS SSD`.
     
   - **Attach disk to a virtual machine**: enable this option if you want to attach the disk to an existing VM from the **Virtual machine** list.

1. Click the **Restore disk** button.

</tabpanel>
</tabs>

As a result of the restore, a new disk will be created. The disk will be attached to the VM if the corresponding option was selected. The old disk will not be deleted.

<warn>


If the old disk is no longer needed, [delete the disk](../../../../../computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage-delete) manually to save resources.

</warn>
