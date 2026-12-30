<details>
<summary>How do I make a VM backup?</summary>


You can create a VM backup [manually](../instructions/create-backup-copy) or [using a backup plan](../instructions/create-backup-plan).
</details>

<details>
<summary>How many backups can be stored?</summary>


The maximum number of stored automatic backups is 200. When the storage limit is reached, old backups will be automatically deleted.
</details>

<details>
<summary>How much does a manually created disk backup cost?</summary>


The cost of a manual backup is the fee for the temporary disk snapshot created for copying plus the fee for storing the backup in object storage. The price of storing 1 GB doesn't depend on the disk type or the backup settings. The backup is stored and billed until you delete it.

Manual backups are always full: they contain all disk data. The backup size is shown in the **Volume** column on the backup page. It can be smaller than the disk size due to compression.

Current prices are available in the [price list](https://cloud.vk.com/pricelist). For details on what is charged, refer to [Tariffication](../tariffication#backup-tariffication).
</details>

<details>
<summary>Can the backups be lost?</summary>


Backups are stored in secure object storage, which is automatically replicated to preserve data integrity.

Backups are not deleted in case of hardware or service failures.
</details>

<details>
<summary>How long does it take to create a backup?</summary>


The time it takes to create a VM backup depends on the following factors:

- the amount of information on the disks connected to the VM that are backed up;
- the [performance](/en/computing/iaas/concepts/data-storage/volume-sla) of these disks.

The time it takes to back up a database depends on its size.

For backups [created automatically](../instructions/create-backup-plan) according to a pre-configured plan, the creation time can be calculated as the difference between the end time and the start time of the backup. This data can be found in the **Cloud Backup → Backup** section in the [list of backup copies of the plan](../instructions/manage-backup-plan#backup-plan-view-copies-list).
</details>

<details>
<summary>How do I delete a backup?</summary>


You can delete a backup in the **Cloud Backup → Backup** section, see more in [Managing backups](../instructions/manage-backup-copy#delete_backup_copy).
</details>

<details>
<summary>What happens if the backup plan limit of copies is exceeded?</summary>


To create new copies, VK Cloud deletes old ones according to the backup plan [policy](../concepts/retention-policy).
</details>

<details>
<summary>Unable to perform backup of a VM</summary>


For example, the corresponding menu item is missing or the VM is not in the list. The problem may occur if there is no QEMU guest agent in the VM operating system (`qemu guest-agent`). If this is the case, [install it](https://pve.proxmox.com/wiki/Qemu-guest-agent).

After installation, you will need to register additional metadata on the VM. For this, [contact the technical support](mailto:support@mcs.mail.ru). In some cases, you may also need to restart the VM.
</details>

<details>
<summary>How to view the list of VMs that do not have a backup plan?</summary>


[Use](/en/computing/iaas/instructions/vm/vm-filter) the **Backup** filter to find such VMs.
</details>

<details>
<summary>Can I download a backup and deploy it outside the platform?</summary>


Yes, you can download a VM disk backup and deploy it outside VK Cloud. For more information, see [Migrating VM disk backups outside VK Cloud](/en/storage/backups/concepts/download-features).
</details>
