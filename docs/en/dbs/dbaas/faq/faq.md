<details>
<summary>How to create a database?</summary>


You can create a database using [step-by-step instructions](../instructions/create) or [quick start](../quick-start).
</details>

<details>
<summary>Which DBMS are available in the cloud?</summary>


Full [list](../concepts/types) of supported DBMS and their [configurations](../concepts/work-configs).
</details>

<details>
<summary>How do I select the required DB instance configuration?</summary>


You can select the required configuration type when [creating a DB instance](../instructions/create). After creating an instance, the configuration type cannot be changed, but you can always add a replica. For more information about configuration types, see [DB instance configurations](../concepts/work-configs).
</details>

<details>
<summary>Can I change the DB instance configuration file myself?</summary>


Direct access to the configuration file is not provided, but some parameters can be [changed](/ru/dbs/dbaas/instructions/db-config "change-lang") through the management console.

If the required parameter is not listed in the management console, please contact [technical support](mailto:support@mcs.mail.ru) to consider making configuration changes. Some parameters are critical to the operation of the database instance and cannot be changed.
</details>

<details>
<summary>What does the cost of the service depend on?</summary>


The cost of the service depends on the selected [configuration](../concepts/work-configs). Payment is calculated only for the resources used, for more information, see the article [Tariffication](../tariffication).
</details>

<details>
<summary>How do I add a database user?</summary>


Use the instructions [User management](../instructions/users).
</details>

<details>
<summary>Is backup enabled by default?</summary>


Backup is not enabled by default. You can enable it when [creating an instance](../instructions/create) or configure it in the [Backup](https://msk.cloud.vk.com/app/en/services/databases/backups) section.
</details>

<details>
<summary>Is backup enabled for my DB?</summary>


To check if backup is enabled:

1. Go to VK Cloud [management console](https://msk.cloud.vk.com/app/en).
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required DB instance is located.
1. Go to **Databases** → **Backup**.
1. Go to the **Automatic** or **Point-in-time recovery** tab.

   If there is a green indicator next to the name of the required plan, the backup works according to plan. If the indicator is red, the backup is suspended.

Backup can be enabled when [creating a DB instance](../instructions/create) or configured separately by [creating a backup plan](/en/storage/backups/instructions/create-backup-plan).
</details>

<details>
<summary>Is it possible to restore a database of a different version from a backup?</summary>


No, you can restore the database only to the version for which the backup was created.

To restore a database from a backup, use the [instructions](/en/storage/backups/instructions/restore-from-backup).
</details>

<details>
<summary>How is the database disk autoscaling?</summary>


If autoscaling is enabled, when the free space threshold is reached, the disk expands by 10 GB.
</details>

<details>
<summary>How does database scaling work?</summary>


You can change the type of VM hosting the databases or increase the disk size. When changing the VM type, the changes take effect after the VM is restarted.

You can also enable autoscaling of the database disk size. Then, as the amount of data increases, the disk size will increase automatically.

For instructions on scaling a DB instance, see [DB instance management](../instructions).
</details>

<details>
<summary>How are the master, synchronous and asynchronous replicas distributed across the data center?</summary>


The master and replicas are located in the same data center, but upon request, [technical support](mailto:support@mcs.mail.ru) engineers can distribute them to different data centers.
</details>

<details>
<summary>Is replication asynchronous or synchronous in the Master-Replica database configuration?</summary>


Asynchronous replication works for **Master-Replica** configurations. Synchronous and asynchronous replication is used for the cluster.
</details>

<details>
<summary>How do I create a database replica?</summary>


Use the instructions in the article [Replication](../instructions/replication).
</details>

<details>
<summary>How do I install monitoring extensions for the database?</summary>


Installing extensions is described in detail in the section [Managing extensions](../instructions/managing-extensions).

The monitoring service is enabled by default for PostgreSQL.
</details>

<details>
<summary>How is auto-switching between database nodes configured?</summary>


When using a database cluster, if the wizard is unavailable, switching to other nodes will be configured automatically. When using [configuration](../concepts/work-configs) **Master-Replica** switching will need to be done manually:

- MySQL;
- PostgreSQL.
</details>

<details>
<summary>What is the maximum amount of data that can be stored in a DBMS?</summary>


The volume is limited by the maximum size of the data disk for the selected disk type. The maximum sizes for different disk types are given in the section [Autoscaling parameters for different types of disks](../concepts/disks-autoscaling#dbaas-disks-autoscaling-autoscaling-params).

Redis and Tarantool are in-memory DBMSs. For them, the maximum amount of stored data is limited by the RAM size of the selected [VM flavor](../../../computing/iaas/concepts/vm/flavor#iaas-flavor).
</details>

<details>
<summary>Is it possible to create a user with read-only rights to the database through a management console?</summary>


No, this is only possible through a direct SQL query.
</details>

<details>
<summary>How is user access to PostgreSQL organized?</summary>


Users access to databases is organized according to the role model of PostgreSQL itself. The user who has maximum access to one database will have access to other databases according to the `public` scheme.
</details>

<details>
<summary>Is it possible to use tags in Terraform?</summary>


VK Cloud does not support tags in Terraform.
</details>

<details>
<summary>Is it possible to move the database to another project?</summary>


Transferring PaaS service objects between projects is not supported. The virtual machine on which the database was deployed can only be transferred to another project as a regular virtual machine. It is not possible to migrate such a virtual machine as a database instance or create a database instance with a disk transferred from another project.
</details>
