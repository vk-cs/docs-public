# PostgreSQL {params[number=1;position=prefix;anchor=dbaas-postgresql]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Starting, restarting, and stopping a DB instance or its hosts {params[number=1.1;position=prefix;anchor=dbaas-postgresql-start-restart]}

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
   
   
      
   - To start a DB instance as a whole with all of its hosts, perform one of the following actions:

     - Select one or more DB instances using the checkboxes, then click **Start**.
     - Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host with the `Master` role and select **Start**.

   - To start a separate replica of a DB instance, click ![](../../../../../assets/more-icon.svg "inline") for the desired host with the `Replica` role and select **Start**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   - To restart a DB instance as a whole with all of its hosts, perform one of the following actions:

     - Select one or more DB instances using the checkboxes, then click **Restart**.
     - Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host with the `Master` role and select **Restart**.

   - To restart a separate replica of a DB instance, click ![](../../../../../assets/more-icon.svg "inline") for the desired host with the `Replica` role and select **Restart**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   - To stop a DB instance as a whole with all of its hosts, perform one of the following actions:

     - Select one or more DB instances using the checkboxes, then click **Stop**.
     - Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host with the `Master` role and select **Stop**.

   - To stop a separate replica of a DB instance, click ![](../../../../../assets/more-icon.svg "inline") for the desired host with the `Replica` role and select **Stop**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Getting information about a DB instance {params[number=1.2;position=prefix;anchor=dbaas-postgresql-get-info]}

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

   - To view information about a separate host of a DB instance, click the host name.

   A page with the information will open.

</tabpanel>
</tabs>


## Managing an external IP address {params[number=1.3;position=prefix;anchor=dbaas-postgresql-ip-management]}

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
   1. Select an existing IP address or the **Add a new IP** option from the drop-down list.
   1. Click **Confirm**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired host and select **Unbind external IP**.
   1. Click **Confirm**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Creating a backup {params[number=1.4;position=prefix;anchor=dbaas-postgresql-create-backup]}

The operation is described in detail in the section [Creating a backup manually](../../../../../storage/backups/instructions/create-backup-copy#backup-copy-create).

## Expanding a DB instance {params[number=1.5;position=prefix;anchor=dbaas-postgresql-scaling]}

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
1. Specify for the replica being added:

   - the availability zone;
   - the disk type.
1. If necessary, enable the **Monitoring** option.
1. Click **Add**.

</tabpanel>
</tabs>

## Vertical scaling {params[number=1.6;position=prefix;anchor=dbaas-postgresql-vertical-scaling]}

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

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host with the `Master` or `Replica` role that needs to be scaled, and select **Vertical scaling**.
   1. Select the desired virtual machine category and type.
   1. Click **Save size**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   <info>

   
   In this configuration, scaling is performed for all hosts that are part of the cluster.
   

   </info>

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Vertical scaling**.
   1. Select the desired virtual machine category and type.
   1. Click **Save size**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>


## Updating a DB instance {params[number=1.7;position=prefix;anchor=dbaas-postgresql-update-instance]}

To update a DB instance to a newer PostgreSQL version, create a new instance from a Cloud Backup backup.

<warn>


The [replication](https://www.postgresql.org/docs/current/runtime-config-replication.html) mechanism is not supported. Before starting the update, it is recommended to stop writing to the databases of the instance to avoid losing data added after the backup was created.

</warn>

1. [Create](../../../../../storage/backups/instructions/create-backup-copy#backup-copy-create) a backup.
1. Prepare a new DB instance with the version you need to upgrade to using [restoration](../../instructions/db-instance-rebuild#dbaas-db-instance-rebuild) from the previously created Cloud Backup backup.
1. [Install](../../instructions/managing-extensions#dbaas-managing-extensions-install) the same extensions as on the original DB instance.
1. Switch services and applications to the new DB instance. Make sure that the former DB instance is no longer used.
1. Perform a test shutdown of the former instance. To do this, [unbind](#dbaas-postgresql-ip-management) the external Floating IP address from the former DB instance.

   If the test shutdown fails, [assign](#dbaas-postgresql-ip-management) the same Floating IP address again and re-check that all necessary services and applications work with the new DB instance.

1. [Delete](#dbaas-postgresql-disk-delete) the former DB instance.

## Promoting a replica to master {params[number=1.8;position=prefix;anchor=dbaas-postgresql-replica-to-master]}

For DB instances in the **Master-Replica** configuration, you can promote a replica to a separate DB instance.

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

## Switching the master {params[number=1.9;position=prefix;anchor=dbaas-postgresql-switch-master]}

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

## Increasing the WAL disk size {params[number=1.10;position=prefix;anchor=dbaas-postgresql-wal-increase]}

<info>


The disk size cannot be reduced.

</info>

A WAL disk is a disk where the write-ahead log (WAL) is stored. To increase its size:

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Increase the WAL disk size:

   <tabs>
   <tablist>
   <tab>Single configuration</tab>
   <tab>Master-Replica configuration</tab>
   <tab>Cluster configuration</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. Perform one of the following actions:

      - Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Change WAL disk size**.
      - Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host with the `Master` role and select **Change WAL disk size**.

   1. Specify the new disk size.
   1. Click **Save**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   <info>

   
   In this configuration, the disk size is changed for each host individually. You can change the disk size of a host with the `Master` or `Replica` role.
   

   </info>

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host with the `Master` or `Replica` role whose disk size needs to be changed, and select **Change WAL disk size**.

      If you select **Change WAL disk size** in the DB instance menu, the disk size will be changed for the host with the `Master` role.

   1. Specify the new disk size.
   1. Click **Save**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   <info>

   
   In this configuration, the disk size is changed for all hosts that are part of the cluster.
   

   </info>

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Change WAL disk sizes**.
   1. Specify the new disk size.
   1. Click **Save**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Increasing the data disk size {params[number=1.11;position=prefix;anchor=dbaas-postgresql-disk-increase]}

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
   <tab>Master-Replica configuration</tab>
   <tab>Cluster configuration</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. Perform one of the following actions:

      - Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Change disk size**.
      - Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host with the `Master` role and select **Change disk size**.

   1. Specify the new disk size.
   1. Click **Save**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   <info>

   
   In this configuration, the disk size is changed for each host individually. You can change the disk size of a host with the `Master` or `Replica` role.
   

   </info>

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host with the `Master` or `Replica` role whose disk size needs to be changed, and select **Change disk size**.

      If you select **Change disk size** in the DB instance menu, the disk size will be changed for the host with the `Master` role.

   1. Specify the new disk size.
   1. Click **Save**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   <info>

   
   In this configuration, the disk size is changed for all hosts that are part of the cluster.
   

   </info>

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Change disk size**.
   1. Specify the new disk size.
   1. Click **Save**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Disk autoscaling configuration for the disk with data {params[number=1.12;position=prefix;anchor=dbaas-postgresql-disk-autoscaling]}

<tabs>
<tablist>
<tab>Personal account</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Configure autoscaling for the disk where the data is stored:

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

   Autoscaling will proceed sequentially on each of the hosts.
   

   </info>

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host with the `Master` or `Replica` role for which you need to change the disk autoscaling settings, and select **Change disk autoscaling**.

      If you select **Change disk autoscaling** in the DB instance menu, the settings for the host with the `Master` role will be changed.

   1. Enable or disable the disk autoscaling option.
   1. If the autoscaling option is enabled, set the maximum disk size.
   1. Click **Confirm**.

   
   
   </tabpanel>
   <tabpanel>
   
   

   <info>

   
   In this configuration, autoscaling settings are changed for all hosts in the cluster at once.

   Autoscaling will proceed synchronously on all hosts.
   

   </info>

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Change disk autoscaling**.
   1. Enable or disable the disk autoscaling option.
   1. If the autoscaling option is enabled, set the maximum disk size.
   1. Click **Confirm**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Deleting a DB instance or its hosts {params[number=1.13;position=prefix;anchor=dbaas-postgresql-disk-delete]}

<tabs>
<tablist>
<tab>Personal account</tab>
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

   
   In this configuration, you can only delete the entire DB instance, with all of its hosts.
   

   </warn>

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Delete cluster**.
   1. Click **Confirm**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>