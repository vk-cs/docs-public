# Redis {params[number=1;position=prefix;anchor=dbaas-redis]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Starting, restarting and stopping a DB instance {params[number=1.1;position=prefix;anchor=dbaas-redis-start-restart]}

<info>


A DB instance in the **Cluster** configuration cannot be started, restarted or stopped.

</info>

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Perform the desired operation:

   <tabs>
   <tablist>
   <tab>Start an instance</tab>
   <tab>Restart an instance</tab>
   <tab>Stop an instance</tab>
   </tablist>
   <tabpanel>
   
   
      
   Perform one of the following actions:

   - Select one or more DB instances using the checkboxes, then click **Start**.
   - Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host and select **Start**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   Perform one of the following actions:

   - Select one or more DB instances using the checkboxes, then click **Restart**.
   - Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host and select **Restart**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   Perform one of the following actions:

   - Select one or more DB instances using the checkboxes, then click **Stop**.
   - Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host and select **Stop**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Getting information about a DB instance and its hosts {params[number=1.2;position=prefix;anchor=dbaas-redis-get-info]}

Different information is available for an active and a stopped DB instance.

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Perform the desired operation:

   - To view information about a DB instance, click its name.

   - To view information about an individual host of a DB instance, click the host name.

   A page with the information will open.

</tabpanel>
</tabs>

## Creating a backup {params[number=1.3;position=prefix;anchor=dbaas-redis-create-backup]}

The operation is described in detail in the section [Manually creating a backup](../../../../../storage/backups/instructions/create-backup-copy#backup-copy-create).

## Vertical scaling {params[number=1.4;position=prefix;anchor=dbaas-redis-vertical-scaling]}

In the **Single** configuration, you can change the virtual machine type used by the DB instance host.

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host and select **Vertical scaling**.
1. Select the desired virtual machine category and type.
1. Click **Save size**.

</tabpanel>
</tabs>

## Increasing the disk size {params[number=1.5;position=prefix;anchor=dbaas-redis-increase-disk]}

<info>


The disk size cannot be reduced.

</info>

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Increase the size of the disk where the data is stored:
   
   <tabs>
   <tablist>
   <tab>Single configuration</tab>
   <tab>Cluster configuration</tab>
   </tablist>
   <tabpanel>
   
   
   
      
   1. Perform one of the following actions:

      - Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Change disk size**.
      - Click ![](../../../../../assets/more-icon.svg "inline") for the host of the desired DB instance and select **Change disk size**.

   1. Specify the new disk size.
   1. Click **Save**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   <info>

   
   In this configuration, the disk size is changed for all hosts in the shard.
   

   </info>

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired shard of the DB instance and select **Change disk size**.
   1. Specify the new disk size.
   1. Click **Confirm**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Setting up disk size autoscaling {params[number=1.6;position=prefix;anchor=dbaas-redis-disk-autoscaling]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Configure autoscaling for the disk where the data is stored:

   <tabs>
   <tablist>
   <tab>Single configuration</tab>
   </tablist>
   <tabpanel>
   
   
   

   1. Perform one of the following actions:

      - Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Change disk autoscaling**.
      - Click ![](../../../../../assets/more-icon.svg "inline") for the host of the desired DB instance and select **Change disk autoscaling**.

   1. Enable or disable the disk autoscaling option.
   1. If the autoscaling option is enabled, set the maximum disk size.
   1. Click **Confirm**.

   
   
   </tabpanel>
   </tabs>
   

</tabpanel>
</tabs>

## Deleting a DB instance {params[number=1.7;position=prefix;anchor=dbaas-redis-delete-instance]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. To delete a DB instance:

   <tabs>
   <tablist>
   <tab>Single configuration</tab>
   <tab>Cluster configuration</tab>
   </tablist>
   <tabpanel>
   
   
   

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Delete**.
   1. Click **Confirm**.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Delete cluster**.
   1. Click **Confirm**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>