# MySQL {params[number=1;position=prefix;anchor=dbaas-mysql]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Starting, restarting, and stopping a DB instance or its hosts {params[number=1.1;position=prefix;anchor=dbaas-mysql-start-restart]}

<info>


A DB instance in the **Cluster** configuration cannot be started, restarted, or stopped.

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
   
   
      
   - To start a DB instance entirely, with all of its hosts, perform one of the following actions:

     - Select one or more DB instances using the checkboxes, then click **Start**.
     - Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host with the `Master` role and select **Start**.

   - To start a separate replica of a DB instance, click ![](../../../../../assets/more-icon.svg "inline") for the desired host with the `Replica` role and select **Start**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   - To restart a DB instance entirely, with all of its hosts, perform one of the following actions:

     - Select one or more DB instances using the checkboxes, then click **Restart**.
     - Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host with the `Master` role and select **Restart**.

   - To restart a separate replica of a DB instance, click ![](../../../../../assets/more-icon.svg "inline") for the desired host with the `Replica` role and select **Restart**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   - To stop a DB instance entirely, with all of its hosts, perform one of the following actions:

     - Select one or more DB instances using the checkboxes, then click **Stop**.
     - Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host with the `Master` role and select **Stop**.

   - To stop a separate replica of a DB instance, click ![](../../../../../assets/more-icon.svg "inline") for the desired host with the `Replica` role and select **Stop**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Getting information about a DB instance and its hosts {params[number=1.2;position=prefix;anchor=dbaas-mysql-get-info]}

Different information is available for active and stopped DB instances.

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

## Managing an external IP address {params[number=1.3;position=prefix;anchor=dbaas-mysql-ip-management]}

You can assign an external IP address or unbind it at the level of an individual host that is part of a DB instance:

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
   <tab>Assign an external IP address to a host</tab>
   <tab>Unbind an external IP address from a host</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired host and select **Assign external IP**.
   1. Select an existing IP address or the **Add new IP** option from the drop-down list.
   1. Click **Confirm**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired host and select **Unbind external IP**.
   1. Click **Confirm**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Creating a backup {params[number=1.4;position=prefix;anchor=dbaas-mysql-create-backup]}

The operation is described in detail in the section [Manually creating a backup](../../../../../storage/backups/instructions/create-backup-copy#backup-copy-create).

## Expanding a DB instance {params[number=1.5;position=prefix;anchor=dbaas-mysql-scaling]}

<tabs>
<tablist>
<tab>Single configuration</tab>
<tab>Master-Replica configuration</tab>
<tab>Cluster configuration</tab>
</tablist>
<tabpanel>



To expand an instance, add a replica to it. The operation is described in detail in the section [Replication](../../../instructions/replication#dbaas-replication).

</tabpanel>
<tabpanel>



To expand an instance, add a replica to it. The operation is described in detail in the section [Replication](../../../instructions/replication#dbaas-replication).

</tabpanel>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Expand cluster**.
1. Set for the replica being added:

   - the availability zone;
   - the disk type.

1. If necessary, enable the **Monitoring** option.
1. Click **Add**.

</tabpanel>
</tabs>

## Vertical scaling {params[number=1.6;position=prefix;anchor=dbaas-mysql-vertical-scaling]}

You can change the virtual machine type used by the hosts of a DB instance:

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. To perform vertical scaling:

   <tabs>
   <tablist>
   <tab>Single configuration</tab>
   <tab>Master-Replica configuration</tab>
   <tab>Cluster configuration</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host with the `Master` role and select **Vertical scaling**.
   1. Select the desired virtual machine category and type.
   1. Click **Save size**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   <info>

   
   In this configuration, hosts are scaled independently of each other.
   

   </info>

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance host with the `Master` or `Replica` role that 
      needs to be scaled, and select **Vertical scaling**.
   1. Select the desired virtual machine category and type.
   1. Click **Save size**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   <info>

   
   In this configuration, scaling is performed for all hosts in the cluster.
   

   </info>

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Vertical scaling**.
   1. Select the desired virtual machine category and type.
   1. Click **Save size**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Promoting a replica to master {params[number=1.7;position=prefix;anchor=dbaas-mysql-replica-to-master]}

For DB instances in the **Master-Replica** configuration, a replica can be separated into a standalone DB instance.

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance host with the `Replica` role and select **Promote to master**.
1. Read the warning and click **Confirm**.

</tabpanel>
</tabs>

## Switching the master {params[number=1.8;position=prefix;anchor=dbaas-mysql-switch-master]}

For DB instances in the **Cluster** configuration, you can switch the `Master` role from the current host to a host with the `Sync replica` role:

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host with the `Sync replica` role and select **Assign as master**.
1. Read the warning and click **Assign**.

</tabpanel>
</tabs>

## Configuring disk size autoscaling {params[number=1.9;position=prefix;anchor=dbaas-mysql-disk-autoscaling]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Configure autoscaling for the disk where data is stored:

   <tabs>
   <tablist>
   <tab>Single configuration</tab>
   <tab>Master-Replica configuration</tab>
   <tab>Cluster configuration</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. Perform one of the following actions:

      - Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Change disk autoscaling**.
      - Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host with the `Master` role and select **Change disk autoscaling**.

   1. Enable or disable the disk autoscaling option.
   1. If the autoscaling option is enabled, set the maximum disk size.
   1. Click **Confirm**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   <info>

   
   In this configuration, disk autoscaling settings are changed for each host individually. You can change the settings for a host with the `Master` or `Replica` role.

   Autoscaling will be performed sequentially on each host.
   

   </info>

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host with the `Master` or `Replica` role for which you need to change the disk autoscaling settings, and select **Change disk autoscaling**.

      If you select **Change disk autoscaling** in the DB instance menu, the settings for the host with the `Master` role will be changed.

   1. Enable or disable the disk autoscaling option.
   1. If the autoscaling option is enabled, set the maximum disk size.
   1. Click **Confirm**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   <info>

   
   In this configuration, autoscaling settings are changed at once for all hosts in the cluster.

   Autoscaling will be performed synchronously on all hosts.
   

   </info>

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Change disk autoscaling**.
   1. Enable or disable the disk autoscaling option.
   1. If the autoscaling option is enabled, set the maximum disk size.
   1. Click **Confirm**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Deleting a DB instance or its hosts {params[number=1.10;position=prefix;anchor=dbaas-mysql-delete-instance]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Depending on the configuration, you can delete either the entire instance or its individual replicas:

   <tabs>
   <tablist>
   <tab>Single configuration</tab>
   <tab>Master-Replica configuration</tab>
   <tab>Cluster configuration</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Delete**.
   1. Click **Confirm**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   <warn>

   
   In this configuration, you can delete either an individual host with the `Replica` role or the entire DB instance.
   

   </warn>

   - To delete an individual replica:

     1. Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host with the `Replica` role that you want to delete, and select **Delete instance**.
     1. Click **Confirm**.

   - To delete the entire DB instance:

     1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Delete**.
     1. Click **Confirm**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   <warn>

   
   In this configuration, only the entire DB instance, with all of its hosts, can be deleted.
   

   </warn>

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Delete cluster**.
   1. Click **Confirm**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>