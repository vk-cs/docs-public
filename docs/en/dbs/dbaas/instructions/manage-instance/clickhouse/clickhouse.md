# ClickHouse {params[number=1;position=prefix;anchor=dbaas-clickhouse]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Starting, restarting, and stopping a DB instance {params[number=1.1;position=prefix;anchor=dbaas-clickhouse-start-restart]}

<info>


A DB instance in the **Cluster** configuration cannot be started, restarted, or stopped.

</info>

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. Go to[Перейдите](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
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

## Getting information about a DB instance and its hosts {params[number=1.2;position=prefix;anchor=dbaas-clickhouse-get-info]}

Different information is available for an active and a stopped DB instance.

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. Go to[Перейдите](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Perform the desired operation:

   - To view information about a DB instance, click its name.

   - To view information about an individual host of a DB instance, click the host name.

   A page with the information will open.

</tabpanel>
</tabs>


## Managing an external IP address {params[number=1.3;position=prefix;anchor=dbaas-clickhouse-ip-management]}

You can assign an external IP address or unbind it at the level of an individual host that is part of a DB instance:

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. Go to the VK Cloud [management console](https://msk.cloud.vk.ru/app/)[Перейдите].
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Perform the desired operation:

   <tabs>
   <tablist>
   <tab>Assign an external IP address to a host</tab>
   <tab>Unbind an external IP address from a host</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired host.
   1. Select **Assign external IP**.
   1. Select an existing IP address or the **Add new IP** option from the drop-down list.
   1. Click **Confirm**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired host.
   1. Select **Unbind external IP**.
   1. Click **Confirm**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Creating a backup {params[number=1.4;position=prefix;anchor=dbaas-clickhouse-create-backup]}

The operation is described in detail in the section [Manually creating a backup](../../../../../storage/backups/instructions/create-backup-copy#backup-copy-create).

## Vertical scaling {params[number=1.5;position=prefix;anchor=dbaas-clickhouse-vertical-autoscaling]}

You can change the virtual machine type used by a host (in the **Single** configuration) or a shard (in the **Cluster** configuration):

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. Go to[Перейдите](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. To perform vertical scaling:

   <tabs>
   <tablist>
   <tab>Single configuration</tab>
   <tab>Cluster configuration</tab>
   </tablist>
   <tabpanel>
   
   

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host and select **Vertical scaling**.
   1. Select the desired virtual machine category and type.
   1. Click **Save size**.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance shard and select **Vertical scaling**.
   1. Select the desired virtual machine category and type.
   1. Click **Confirm**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Increasing disk size {params[number=1.6;position=prefix;anchor=dbaas-clickhouse-increase-disk]}

<info>


The disk size cannot be reduced.

</info>

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. Go to[Перейдите](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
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

   
   In this configuration, the disk size is changed for all hosts that are part of the shard.
   

   </info>

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance shard and select **Change disk size**.
   1. Specify the new disk size.
   1. Click **Confirm**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Configuring disk size auto-scaling {params[number=1.7;position=prefix;anchor=dbaas-clickhouse-disk-autoscaling]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. Go to[Перейдите](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Configure auto-scaling of the disk where the data is stored:

   <tabs>
   <tablist>
   <tab>Single configuration</tab>
   <tab>Cluster configuration</tab>
   </tablist>
   <tabpanel>
   
   

   1. Perform one of the following actions:

      - Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Change disk auto-scaling**.
      - Click ![](../../../../../assets/more-icon.svg "inline") for the host of the desired DB instance and select **Change disk auto-scaling**.

   1. Enable or disable the disk auto-scaling option.
   1. If auto-scaling is enabled, set the maximum disk size.
   1. Click **Confirm**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   <info>

   
   In this configuration, the disk auto-scaling settings are changed for all hosts that are part of the shard.
   

   </info>

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance shard and select **Change disk auto-scaling**.
   1. Enable or disable the disk auto-scaling option.
   1. If auto-scaling is enabled, set the maximum disk size.
   1. Click **Confirm**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Deleting a DB instance {params[number=1.8;position=prefix;anchor=dbaas-clickhouse-delete-instance]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. Go to[Перейдите](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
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