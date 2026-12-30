# Creating backup plans {params[number=1;position=prefix;anchor=backup-plan-create]}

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

## Creating backup plan for virtual machine {params[number=1.1;position=prefix;anchor=backup-plan-create-vm]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. Go to **Cloud Backup → Backup**.
1. Go to the **Automatic** tab.
1. Click **Add**.
1. Enter the backup **Plan name**.
1. Select the resource type: `Virtual machine`.

   Below on the plan creation page are default settings that comply with VK Cloud best practices:

   - **Backup type**: `Full`.
   - **Days of creating a full backup**: all days of the week are selected, the start time is selected between 09:00 and 18:00.
   - **Full backup retention strategy (GFS)**: the option is enabled.
   - **Keep weekly backups**: the period of `4` weeks is specified.
   - **Keep monthly backups**: the option is enabled, the period of `12` months is specified.
   - **Keep yearly backups**: the option is enabled, the period of `3` years is specified.
   - **Backup lock**: the option is disabled.

1. If these settings are not suitable for your plan, change them:

   
   
   1. Select the **Backup type**: **Full** or **Incremental**.
   
      - If you want to create only full backups, select **Full**. Then select one or more weekdays in the **Days of creating a full backup** field and specify the **Time**.
      - If you want to create both full and incremental backups, select **Incremental**, select the day for creating a full backup, and specify the time. On other weekdays, incremental backups will be created.
   
         <info>

         
   
         The **Incremental** type allows you to speed up the creation of backup copies, reduce their size and storage costs, but the time to restore a VM from such a copy will be longer.
   
         

         </info>
   
   1. Select one of the [approaches to storing](/en/storage/backups/concepts/retention-policy) full backups: GFS strategy or limiting the number of backups. To use the GFS strategy, enable **Full backup retention strategy (GFS)**. To limit the number of backups, disable this option and use **Max. number of full copies**.
   1. Specify parameters for the selected approach.
   
      - For the [GFS strategy](/en/storage/backups/concepts/retention-policy/gfs-backup):
         1. Specify how many weeks to **Keep weekly backups**.
         1. (Optional) Enable the **Keep monthly backups** option and specify the number of months.
         1. (Optional) Enable the **Keep yearly backups** option and specify the number of years.
   
      - For the [approach with limiting the number of backup copies](/en/storage/backups/concepts/retention-policy/forward-incremental), set the maximum number of full backups. When this limit is reached, the oldest backups will be deleted automatically.
   
   1. (Optional) To protect backups from deletion, enable **Backup lock**. For details, see [Tamper-proof backups](/en/storage/backups/concepts/blocked-backup).
   
   
   
   
   
   
   




1. In the **Backup** field, select which VMs to back up:

   - **For all virtual machines**. To add all new VMs of the project to the plan automatically, select the **All new VMs in the project will be added to this plan automatically** checkbox.
   - **Choose**. Click **Select from the list** and select the required VMs.

1. (Optional) To select the disks connected to the VMs that you want to save in their backups, enable **Configure disks for selected virtual machines**. By default, all disks will be saved.

   <warn>

   

   If a backup does not contain a boot disk, it will impossible to restore the VM from such a copy.

   

   </warn>

   For details on restoring a VM from a backup where not all disks connected to it are saved, see the [Restoring from backups](/en/storage/backups/instructions/restore-from-backup#restore_instance_from_backup) section.

1. Click **Create a plan** or **Save plan**.





The created backup plan will appear in the list.

</tabpanel>
</tabs>

## Creating backup plan for database instance {params[number=1.2;position=prefix;anchor=backup-plan-create-db]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. Go to **Cloud Backup → Backup**.
1. Go to the **Automatic** tab.
1. Click **Add**.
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

## Creating backup plan for analytical database instance {params[number=1.3;position=prefix;anchor=backup-plan-create-analytic-db]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. Go to **Cloud Backup → Backup**.
1. Go to the **Automatic** tab.
1. Click **Add**.
1. Enter the backup **Plan name**.
1. Select the resource type: `Analytical database`.







1. Select one or more weekdays in the **Days of creating a full backup** field and specify the time.
1. In the **Max. number of full copies** field, specify the [limiting number](/en/storage/backups/concepts/retention-policy/forward-incremental) of full backups. When this limit is reached, the oldest backups will be deleted automatically.
1. Select the required instances in the **Apply to the following analytical databases** field.
1. Click **Create a plan** or **Save plan**.


The created backup plan will appear in the list.

</tabpanel>
</tabs>
