# Checking a backup for data consistency {params[number=1;position=prefix;anchor=backup-consistency]}



<info>


This article was translated with the help of artificial intelligence.

</info>

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Cloud Backup → Backup** section.
1. Open the desired backup list.

   <tabs>
   <tablist>
   <tab>Created automatically</tab>
   <tab>Created manually</tab>
   </tablist>
   <tabpanel>
   
   

    1. Go to the **Automatic** tab.
    1. Click on the name of the desired plan or click ![ ](../../../../assets/more-icon.svg "inline") for the desired plan and select **View backups**.
    1. For the desired instance, click on its name or on the ![ ](../../../../assets/right-arrow-icon.svg "inline") icon.

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. Go to the **Manual** tab.
    1. Find the desired instance in the list.
    1. Click on the link in the **Recovery points** column for the desired instance.

   
   
   </tabpanel>
   </tabs>

1. Find the desired backup in the list and click **Verify** for it in the **Integrity** column.
1. Wait for the verification result:

   - `Verified` — the backup contains no errors and can be safely [restored](../restore-from-backup#backup-restore).
   - `Not verified` — errors or inconsistent data were found in the backup. Create a new backup — [automatically](../create-backup-plan#backup-plan-create) or [manually](../create-backup-copy#backup-copy-create).