A backup plan is used to regularly create automatic backups of a virtual machine or database.

The backup plan includes:

- the type and name of the object to be backed up
- settings for the backup storage and deletion strategy
- a schedule for backup runs

You can create a backup plan:

- automatically, by enabling the backup option when creating a VM or DB instance
- manually in your VK Cloud management console or using the [Cloud Backup API](/en/tools-for-using-services/api/api-spec/backup-api)

<info>



Each VM or DB instance can have only one backup plan.

</info>

## Creating backup plan for virtual machine {params[anchor=create_vm_backup_plan]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. Go to **Cloud Backup**.
1. Click **Create schedule**.
1. Enter the backup **Plan name**.
1. Select the resource type: `Virtual machine`.

   Below on the plan creation page are default settings that comply with VK Cloud best practices:

   - **Enable incremental backups**: the option is disabled.
   - **Days of creating a full backup**: all days of the week are selected, the start time is selected between 09:00 and 18:00.
   - **Enable full copy storage strategy (GFS)**: the option is enabled.
   - **Keep weekly complete copies**: the period of `4` weeks is specified.
   - **Keep monthly complete copies**: the option is enabled, the period of `12` months is specified.
   - **Keep yearly complete copies**: the option is enabled, the period of `3` years is specified.

1. If these settings are not suitable for your plan, change them:

   
   
   1. Specify what kind of backups to create: full only or full and incremental.
   
      - If you want to create only full backups, select one or more weekdays in the **Days of creating a full backup** field and specify the time.
      - If you want to create both full and incremental backups, enable the **Enable incremental backups** option, select **Full backup create day** and specify the time. On other weekdays, incremental backups will be created.
   
         <info>

         
   
         The **Enable incremental backups** option allows you to speed up the creation of backup copies, reduce their size and storage costs, but the time to restore a VM from such a copy will be longer.
   
         

         </info>
   
   1. Select one of the [approaches to storing](/en/storage/backups/concepts/retention-policy) full backups: GFS strategy or limiting the number of backups. Use the appropriate option: **Enable full copy storage strategy (GFS)** or **Max. number of full copies**.
   1. Specify parameters for the selected approach.
   
      - For the [GFS strategy](/en/storage/backups/concepts/retention-policy/gfs-backup):
         1. Specify how many weeks to **Keep weekly complete copies**.
         1. (Optional) Enable the **Keep monthly complete copies** option and specify the number of months.
         1. (Optional) Enable the **Keep yearly complete copies** option and specify the number of years.
   
      - For the [approach with limiting the number of backup copies](/en/storage/backups/concepts/retention-policy/forward-incremental), set the maximum number of full backups. When this limit is reached, the oldest backups will be deleted automatically.
   
   
   
   
   
   
   




1. In the **Virtual machines** block, select the required VM from the list.
1. (Optional) Select the disks connected to the VM that you want to save in its backup. By default, all disks will be saved.

   <warn>

   

   If a backup does not contain a boot disk, it will impossible to restore the VM from such a copy.

   

   </warn>

   For details on restoring a VM from a backup where not all disks connected to it are saved, see the [Restoring from backups](/en/storage/backups/instructions/restore-from-backup#restore_instance_from_backup) section.

1. (Optional) Add one more VM to the backup using the **Add virtual machine** button.
1. Once all the required VMs are added, click the **Create a plan** or **Save plan** button.





The created backup plan will appear in the list.

</tabpanel>
</tabs>

## Creating backup plan for database instance {params[anchor=create_db_backup_plan]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. Go to **Cloud Backup**.
1. Click **Create schedule**.
1. Enter the backup **Plan name**.
1. Select the resource type: `Database`.






1. From the **Backup schedule** list, select how often to run backups:

   - If you select **Every 3 hours** or **Every 12 hours**, the first backup will start in the specified number of hours after the plan is created.
   - For the **Once a day** option, select one or more weekdays in the **Days of creating a full backup** field and specify the time.

1. Select one of the [approaches to storing](/en/storage/backups/concepts/retention-policy) full backups: **Enable full copy storage strategy (GFS)** or **Max. number of full copies**.
1. Specify parameters for storing full backups.

   - For the [GFS strategy](/en/storage/backups/concepts/retention-policy/gfs-backup):
      1. Specify how many weeks to **Keep weekly complete copies**.
      1. (Optional) Enable the **Keep monthly complete copies** option and specify the number of months.
      1. (Optional) Enable the **Keep yearly complete copies** option and specify the number of years.

   - For the [approach with limiting the number of backup copies](/en/storage/backups/concepts/retention-policy/forward-incremental), set the maximum number of full backups. When this limit is reached, the oldest backups will be deleted automatically.

1. Select the required instances in the **Apply to the following databases** field.
1. Click **Create a plan** or **Save plan**.



The created backup plan will appear in the list.

</tabpanel>
</tabs>

## Creating backup plan for analytical database instance

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. Go to **Cloud Backup**.
1. Click **Create schedule**.
1. Enter the backup **Plan name**.
1. Select the resource type: `Analytical database`.







1. Select one or more weekdays in the **Days of creating a full backup** field and specify the time.
1. In the **Max. number of full copies** field, specify the [limiting number](/en/storage/backups/concepts/retention-policy/forward-incremental) of full backups. When this limit is reached, the oldest backups will be deleted automatically.
1. Select the required instances in the **Apply to the following analytical databases** field.
1. Click **Create a plan** or **Save plan**.


The created backup plan will appear in the list.

</tabpanel>
</tabs>
