# Managing backup plans {params[number=1;position=prefix;anchor=backup-plan]}

## Viewing information about backup plans {params[number=1.1;position=prefix;anchor=backup-plan-view]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. Go to **Cloud Backup → Backup**.
1. Go to the **Automatic** tab.

    A page with a list of backup plans will open. For each plan, the list contains the following information:

    * The total volume of VM backups included in the plan. The volume of backups of DB and ADB instances is not included in this amount.
    * The plan status: `Turned on` or `Stopped`.
    * The number of successful, unsuccessful and not yet completed backup runs. By default, the last run information is displayed. To see data for a day or a week, click the **Filters** button and select the required value.
    * The date and time of the last and next scheduled runs.

1. To view additional information about a backup plan, click ![](/en/assets/info-icon.svg "inline") for the required plan.
1. To find the required plan more easily in the list:

    * Filter the list. To do this, click **Filters** and select the backup status, time interval, and backup resource type.
    * Enter partially or completely the name of the required plan in the search bar. As you type, the list will show only plans with matching names.

</tabpanel>
</tabs>

## Viewing list of backup copies created by plan {params[number=1.2;position=prefix;anchor=backup-plan-view-copies-list]}

<info>



The list of backup copies created according to a plan is grouped by the instances included in the plan.

</info>

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. Go to **Cloud Backup → Backup**.
1. Go to the **Automatic** tab.
1. To open the list of instances included in the plan, use one of the following methods:

   * Click the name of the required plan in the list.
   * In the list of plans, click ![ ](/en/assets/more-icon.svg "inline") for the required plan and select **View backups**.

1. To open the list of instance backup copies, click the instance name or the ![ ](/en/assets/right-arrow-icon.svg "inline") icon.

   For each copy in the list, the following is displayed:

   * Name.
   * Volume.
   * Type — full or incremental.
   * Date and time of backup start and end. Using this data, you can easily calculate how long it takes to create a backup.

   By estimating the duration of backups, you can set up backup plans for different instances in the project so that backup processes do not run simultaneously and do not slow down other services.

</tabpanel>
</tabs>

## Editing backup plan {params[number=1.3;position=prefix;anchor=backup-plan-edit]}

<warn>



When editing a plan, you cannot change the selection of instances for backup.

</warn>

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. Go to **Cloud Backup → Backup**.
1. Go to the **Automatic** tab.
1. Find the required plan in the list and go to the page for editing it in one of the following ways:

   * Click ![ ](/en/assets/more-icon.svg "inline") for the plan in the list and select **Edit**.
   * Set the checkbox for the plan and click **Edit** above the list of plans.

1. Change the required parameters of the plan.

   <tabs>
   <tablist>
   <tab>Virtual machine</tab>
   <tab>Database</tab>
   <tab>Analytical database</tab>
   </tablist>
   <tabpanel>
   
   

   
   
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
   
   
   
   
   
   

   
   
   </tabpanel>
   <tabpanel>
   
   

   
   
   
   
   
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
   
   
   
   

   
   
   </tabpanel>
   <tabpanel>
   
   

   
   
   
   
   
   
   1. Select one or more weekdays in the **Days of creating a full backup** field and specify the time.
   1. In the **Max. number of full copies** field, specify the [limiting number](/en/storage/backups/concepts/retention-policy/forward-incremental) of full backups. When this limit is reached, the oldest backups will be deleted automatically.
   1. Select the required instances in the **Apply to the following analytical databases** field.
   1. Click **Create a plan** or **Save plan**.
   
   
   

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Activating, stopping, and deleting backup plan {params[number=1.4;position=prefix;anchor=backup-plan-activate-stop-delete]}

<err>



Deleting a backup plan will delete all backups created according to that plan.

</err>

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Go to **Cloud Backup → Backup**.
1. Go to the **Automatic** tab.
1. To change the state of a backup plan:

   <tabs>
   <tablist>
   <tab>For several plans</tab>
   <tab>For one plan</tab>
   </tablist>
   <tabpanel>
   
   
      
      1. In the list of plans, set the checkboxes for the required plans.
      1. Above the list of plans, click the required action button.
      1. Confirm the action.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
      1. Click ![ ](/en/assets/more-icon.svg "inline") for the required plan.
      1. Select and confirm the required action.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>
