# Quick start {params[number=1;position=prefix;anchor=backup-quick-start]}

This quick start shows how to start working with Cloud Backup. You need a virtual machine (VM) to follow it, for example, one from the [Cloud Servers quick start](/en/computing/iaas/quick-start).

In this quick start, you will:

1. Create a VM backup manually.
1. Restore a new test VM from the backup.
1. Check that the test file is on the restored VM.

<warn>


You pay for [backups](/en/storage/backups/tariffication) and for running VMs, because a running VM uses computing resources.

When you finish, [delete](#backup-quick-start-delete-resources) the test VM and the backup if you no longer need them.

</warn>

## Preparatory steps {params[number=1.1;position=prefix;anchor=backup-quick-start-preparatory-steps]}

1. [Register](../../../intro/onboarding/account/create-account#onboarding-create-account) with VK Cloud.
1. Make sure that the payment account balance is positive and that your [quotas](../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) allow you to create one more VM. You will use it to check the restoration.
1. In the VK Cloud management console, go to **Cloud Servers → Virtual machines** and make sure that the project has a test VM for this quick start. Use a separate test VM, not a production one.

   The test VM must meet these requirements:

   - The status is `Active`.
   - The operating system is Linux with systemd.
   - The VM has an external IP address.
   - The network settings allow SSH (TCP port `22`), for example, through the `ssh` security group.

   You need SSH access to check the restored VM at the end of this quick start.

   If you don't have a suitable VM, create one yourself, for example, by following the [Cloud Servers quick start](/en/computing/iaas/quick-start).
1. [Connect](../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix) to the VM via SSH or the console and make sure that the QEMU guest agent (the `qemu-guest-agent` package) is installed and running:

   ```console
   systemctl status qemu-guest-agent
   ```

   The service status must be `active (running)`. If the agent is not installed or not running, you may not be able to back up the VM. In this case, follow the instructions in [VM backup does not work](../troubleshooting/vm-backup-unavailable#backup-vm-backup-unavailable).

1. Create a test file on the VM. After the restoration, you will check that the file is still there:

   ```console
   echo "backup test" > ~/backup-test.txt
   ```

1. In the VK Cloud management console, go to **Object Storage → Buckets** and make sure that you have at least one bucket. The service needs it to create the bucket for backups correctly.

   If you have no buckets, [create](/en/storage/s3/instructions/buckets/create-bucket) one.

1. Make sure that all the disks you want to back up are attached to the VM:

   1. Go to **Cloud Servers → Virtual machines**.
   1. Click the VM name and go to the **Disks** tab.
   1. Make sure that all the required disks are in the list. If a disk is missing, [attach](../../../computing/iaas/instructions/volumes/volumes-connect#iaas-volumes-connect-mount-disk) it.

   Without the boot disk, you cannot restore a VM from a backup.

## 1. Create a VM backup manually {params[number=1.2;position=prefix;anchor=backup-quick-start-create-copy]}

The backup saves the state of the VM and its disks at the time of creation. You can restore the VM from it later.

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. Select the project that contains the VM.
1. Go to **Cloud Backup → Backup**.
1. Go to the **Manual** tab.
1. Click **Create backup** if the project has no backups yet. Otherwise, click **Add**.
1. In the window that opens, specify the backup parameters:

   1. Select the resource type: `Virtual machine`.
   1. Select the VM from the list.

      If the VM is not in the list or is grayed out, follow the instructions in [VM backup does not work](../troubleshooting/vm-backup-unavailable#backup-vm-backup-unavailable).

   1. In the **Disks** field, leave the default value, **All disks**. This saves all the disks attached to the VM.

      <warn>

      
      Without the boot disk in the backup, you cannot restore the VM from it.
      

      </warn>

   1. Add a comment, for example, `Test backup for the quick start`.

1. Click **Create backup**.
1. Wait until the backup is created. The time depends on the disk size and the current load.
1. Run the backup consistency check:

   1. Click the link in the **Restore points** column for your VM.
   1. In the **Consistency** column, click **Verify** for the backup.
   1. Wait for the verification result:

      - `Verified` — the consistency check passed.
      - `Not verified` — the check found an error. Create a new backup.

## 2. Restore the VM to a new instance {params[number=1.3;position=prefix;anchor=backup-quick-start-restore]}

Restoring to a new instance doesn't affect the original VM.

1. Go to **Cloud Backup → Backup**.
1. Go to the **Manual** tab.
1. Find the VM in the list and click the link in the **Restore points** column.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the backup you created and select **Restore from backup**.
1. On the **Restoring instance from backup** page, in the **Restoring type** field, select `To a new instance`.
1. Specify the parameters of the new VM:

   - **Virtual machine name**: for example, `test-restore-vm`.
   - **Network**: select the network of the original VM.
   - **Virtual machine key**: select the key you use to connect to the original VM.

   Leave the default values for the other parameters.

1. Click **Restore instance**.

The new VM appears in **Cloud Servers → Virtual machines**. Wait until it gets the `Active` status.

## 3. Check that the test file is restored {params[number=1.4;position=prefix;anchor=backup-quick-start-check]}

1. Find the IP address of the restored VM. In the VK Cloud management console, go to **Cloud Servers → Virtual machines** and find `test-restore-vm` in the list. The new VM has its own IP address.
1. [Connect](../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix) to the restored VM via SSH or the management console. Use the same operating system user that you used to create the test file.
1. Print the content of the test file:

   ```console
   cat ~/backup-test.txt
   ```

If the command prints `backup test`, the restoration worked. Before you use backups for production tasks, repeat this test with your own data and applications.

If the restoration failed or the test file is missing, contact [technical support](mailto:support@mcs.mail.ru).

## Delete unused resources {params[number=1.5;position=prefix;anchor=backup-quick-start-delete-resources]}

A running VM uses computing resources, and the backup takes up storage space. If you no longer need the created resources, delete them:

- [Delete](../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete) the `test-restore-vm` test VM.
- [Delete](../instructions/manage-backup-copy#delete_backup_copy) the backup you created.

## What's next? {params[number=1.6;position=prefix;anchor=backup-quick-start-what-next]}

- Learn [how Cloud Backup works](/en/storage/backups/concepts/about).
- [Create a backup plan](/en/storage/backups/instructions/create-backup-plan) to run backups automatically on a schedule.
- Read the [best practices](../concepts/best-practices#backup-best-practices) to choose the right backup settings.
- Protect backups from accidental deletion with [backup lock](../concepts/blocked-backup#backup-blocked).
- Try other scenarios: restore a [single VM disk](/en/storage/backups/instructions/restore-from-backup) or restore [PostgreSQL to a point in time](/en/storage/backups/instructions/point-in-time-recovery-pitr) (PITR).
