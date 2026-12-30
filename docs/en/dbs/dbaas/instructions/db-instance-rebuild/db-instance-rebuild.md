# Rebuilding a DB instance {params[number=1;position=prefix;anchor=dbaas-db-instance-rebuild]}



<info>


This article was translated with the help of artificial intelligence.

</info>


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
   1. Click the name of the required plan, or click ![ ](../../../../assets/more-icon.svg "inline") for the required plan and select **View backups**.
   1. For the required instance, click its name or the ![ ](../../../../assets/right-arrow-icon.svg "inline") icon.
      

   
   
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

1. Click ![ ](../../../../assets/more-icon.svg "inline") for the required backup and select **Restore instance** or **Restore from backup**.
   

1. Configure the parameters of the DB instance to be [created](../../../../dbs/dbaas/instructions/create#dbaas-create).

   <warn>

   
   The created instance may require more disk space than the backup size, since the Cloud Backup service uses data compression.

   Specify a disk size equal to the size of the original instance for which the backup was made. If it is unknown, specify a disk size 2–3 times larger than the backup size.
   

   </warn>

1. Click the **Next step** button.

The process of creating a new DB instance will start.

