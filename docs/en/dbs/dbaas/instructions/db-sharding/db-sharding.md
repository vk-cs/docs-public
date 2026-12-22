# DB instance sharding {params[number=1;position=prefix;anchor=dbaas-db-sharding]}



<info>


This article was translated with the help of artificial intelligence.

</info>

<warn>


Shard management is available only in the **Cluster** [configuration](../../concepts/work-configs#dbaas-work-configs) for ClickHouse and MongoDB DBMSs.

</warn>

## Adding a shard {params[number=1.1;position=prefix;anchor=dbaas-db-sharding-add]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Click ![](../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Add shard**.
1. Set for the shard being added:

   - the shard name;
   - the number of replicas in the shard;
   - the virtual machine type;
   - the availability zone;
   - the disk type;
   - the disk size.

1. If necessary:

   - For ClickHouse only: enable monitoring.
   - Enable and configure disk autoscaling.

1. Click **Expand cluster**.

</tabpanel>
</tabs>

## Scaling a shard {params[number=1.2;position=prefix;anchor=dbaas-db-sharding-scaling]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Click ![](../../../../assets/more-icon.svg "inline") for the desired shard of the DB instance and select **Scale shard**.
1. Set the number of hosts in the shard in the **Number of nodes** parameter.
1. Click **Confirm**.

</tabpanel>
</tabs>

## Deleting a host from a shard {params[number=1.3;position=prefix;anchor=dbaas-db-sharding-delete-host]}

The operation is available only for ClickHouse.

<info>


The only host of a shard cannot be deleted.

</info>

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Click ![](../../../../assets/more-icon.svg "inline") for the desired host of the DB instance shard and select **Delete instance**.
1. Click **Confirm**.

</tabpanel>
</tabs>

## Deleting a shard {params[number=1.4;position=prefix;anchor=dbaas-db-sharding-delete-shard]}

The operation is available only for ClickHouse.

<warn>


The shard will be deleted together with all the hosts included in it.

</warn>

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Click ![](../../../../assets/more-icon.svg "inline") for the desired shard of the DB instance and select **Delete shard**.
1. Click **Confirm**.

</tabpanel>
</tabs>