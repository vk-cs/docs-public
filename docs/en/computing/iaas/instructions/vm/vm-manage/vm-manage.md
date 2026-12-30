# Managing VMs {params[number=1;position=prefix;anchor=iaas-vm-manage]}



<info>


This article was translated with the help of artificial intelligence.

</info>

You can change the parameters and status of a virtual machine on the VK Cloud platform in [management console](https://msk.cloud.vk.com/app/en) or using the OpenStack command line interface.

## Getting a virtual machine ID {params[number=1.1;position=prefix;anchor=iaas-vm-manage-id-get]}

To manage a VM using the OpenStack CLI, you need a vm ID.

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
2. Go to **Cloud Servers → Virtual machines**.
3. In the list of VMs, click on the name of the VM whose ID you want to find out.
4. On the VM page, go to the **General information** tab.
5. Find the row **ID of the virtual machine** in the table.

</tabpanel>
<tabpanel>



1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.

2. Do one of the following.

   - If you know the VM name, get information about the VM and find the string with the `id`:

      ```console
      openstack server show <VM name>
      ```

   - If the exact name of the VM is unknown, output a list of virtual machines and find the necessary one in it:

      ```console
      openstack server list
      ```

</tabpanel>
</tabs>

## Starting, stopping, reboot the VM {params[number=1.2;position=prefix;anchor=iaas-vm-manage-start-stop-restart]}

<info>


When a [preemptible VM](../../../../../computing/iaas/concepts/vm/flavor#iaas-flavor-preemptible) is stopped, it is unloaded from the host, so a repeated start is not guaranteed: if there are no free resources, the start will fail. If the VM was stopped by the cloud, it is displayed with the `Stopped by cloud` status. Start such a VM manually.

</info>

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
2. Go to **Cloud Servers → Virtual machines**.
3. Change the VM state in one of the ways.

    - Using group operations — for multiple VMs:

        1. In the list of virtual machines, select the VMs whose state you want to change.
        2. Above the list of VMs, click the button with the required action.
        3. Confirm the action.

    - Through the context menu — for one VM:

        1. Click ![ ](/en/assets/more-icon.svg "inline") for the VM whose state you want to change.
        2. Select and confirm the action.

    - On the virtual machine page:

        1. In the list of virtual machines, click on the name of the VM whose state you want to change.
        2. On the VM page, go to the **General information** tab.
        3. To the right above the table with VM parameters, click on the icon of the required action.
        4. Confirm the action.

</tabpanel>
<tabpanel>



1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.

2. Run the appropriate command.

   - Start VM:

      ```console
      openstack server start <virtual machine ID>
      ```

   - Stop VM:

      ```console
      openstack server stop <virtual machine ID>
      ```

   - Restart VM:

      ```console
      openstack server reboot <virtual machine ID>
      ```

</tabpanel>
</tabs>

## Forced VM reboot {params[number=1.3;position=prefix;anchor=iaas-vm-manage-restart]}

If the VM is not responding, use a forced reboot.

<info>



The forced restart of the VM corresponds to the power off and on (power cycling).<br/>The reboot assumes the correct shutdown of the VM operating system (graceful shutdown).

</info>

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
2. Go to **Cloud Servers → Virtual machines**.
3. Force a VM restart in one of the ways.

    - Through the context menu:

        1. Click ![ ](/en/assets/more-icon.svg "inline") for the required VM.
        2. Select **Force reboot** and confirm the action.

    - On the virtual machine page:

        1. In the list of virtual machines, click on the name of the VM whose state you want to change.
        2. On the VM page, go to the **General information** tab.
        3. Above the table with VM parameters, click **More**.
        4. Click **Force reboot** and confirm the action.

</tabpanel>
<tabpanel>



1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.

2. Force a VM reboot:

   ```console
   openstack server reboot --hard <virtual machine ID>
   ```

</tabpanel>
</tabs>

## VM block and unblock {params[number=1.4;position=prefix;anchor=iaas-vm-manage-block_unblock]}

Block the VM if you need to prohibit changing its state and parameters.

A blocked virtual machine cannot be started or stopped, nor can it be restarted. It is not possible to replace disks and change the network interface settings of a blocked VM.

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
2. Go to **Cloud Servers → Virtual machines**.
3. Block or unblock the VM in one of the ways.

    - Through the context menu:

        1. Click ![ ](/en/assets/more-icon.svg "inline") for the required VM.
        2. Select and confirm the action.

    - On the virtual machine page:

        1. In the list of virtual machines, click on the name of the VM whose state you want to change.
        2. On the VM page, go to the **General information** tab.
        3. Above the table with VM parameters, click **More**.
        4. Select and confirm the action.

</tabpanel>
</tabs>

## Deleting a VM {params[number=1.5;position=prefix;anchor=iaas-vm-manage-delete]}

On the VK Cloud platform, the virtual machine is deleted by default along with the main disk (root disk). Deleting additional disks depends on the settings of the corresponding policy.

<err>



The deletion operation is irreversible! Save the necessary data before deleting the VM.

</err>

1. Prepare the VM for deletion.

   - If you need to save the main disk, clone it or [replace it with an unnecessary one](../../volumes#replacing_root_disk).

   - [Disconnect from the VM](../../volumes#disconnecting_disk_from_vm) additional disks that need to be saved.

      Additional disks for which the `delete_on_termination`: `False` property is set in the deletion policy can not be disconnected from the VM.

      <details>
      <summary>Check the disk deletion policy — OpenStack CLI</summary>


      1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.

      2. Run the command:

         ```console
         openstack server show <virtual machine ID> --os-compute-api-version 2.42
         ```

         Find the string `volumes_attached`. It lists the disk IDs and specifies their deletion policy — property `delete_on_termination` (`True` or `False`).

      
      </details>

2. After saving the necessary data, delete the VM.

   <tabs>
   <tablist>
   <tab>Management console</tab>
   <tab>OpenStack CLI</tab>
   </tablist>
   <tabpanel>
   
   
   
   1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
   2. Go to **Cloud Servers → Virtual machines**.
   3. Delete the VM in one of the ways.

      - Using group operations — for multiple VMs:

         1. In the list of virtual machines, select the VMs that you want to delete.
         2. In the menu above the VM list, click **Delete**.
         3. Confirm the action.

      - Through the context menu — for one VM:

         1. Click ![ ](/en/assets/more-icon.svg "inline") for the VM that you want to delete.
         1. Select **Delete** and confirm the action.

      - On the virtual machine page:

         1. In the list of virtual machines, click on the name of the VM that you want to delete.
         2. On the VM page, go to the **General information** tab.
         3. To the right above the table with VM parameters, click on the trash icon.
         4. Confirm the action.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.
   2. Delete the VM:

      ```console
      openstack server delete <virtual machine ID>
      ```

   
   
   </tabpanel>
   </tabs>

## Renaming and changing the VM type {params[number=1.6;position=prefix;anchor=iaas-vm-manage-rename]}

On the VK Cloud platform, you can rename a virtual machine, as well as change the type of VM — the number of processors (vCPU) and the amount of RAM.

<info>



If the VM type changes, the VM will be rebooted.

</info>

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
2. Go to **Cloud Servers → Virtual machines**.
3. Change the VM name or type in one of the ways.

   - Through the context menu:

      1. Click ![ ](/en/assets/more-icon.svg "inline") for the required VM.
      1. Select an action.
      1. Fill in the input field and click **Save**.

   - On the virtual machine page:

      1. In the list of virtual machines, click on the name of the VM whose state you want to change.
      2. On the VM page, go to the **General information** tab.
      3. Above the table with VM parameters, click **More**.
      4. Select an action.
      5. Fill in the input field and click **Save**.

</tabpanel>
<tabpanel>



1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.

2. Perform the required action.

   - Rename VM:

      ```console
      openstack server set --name <new name> <virtual machine ID>
      ```

   - Change VM type:

      1. Get a list of available configuration templates and copy the template ID:

         ```console
         openstack flavor list --all
         ```

      2. Start changing the VM type and wait for the process to finish:

         ```console
         openstack server resize --flavor <flavor ID> <virtual machine ID>
         ```

</tabpanel>
</tabs>

## Setting billing labels {params[number=1.7;position=prefix;anchor=iaas-vm-manage-labels]}


[Billing labels](/en/intro/billing/concepts/balance#billing-details-labels) are key/value pairs that help you analyze expenses by VK Cloud resources and split them into logical groups. The key provides the category by which you group expenses (for example, a project or environment), and the value provides for the indicator within this category. Labels are displayed in the [granular report](/en/intro/billing/concepts/balance#consumption-report) on resource consumption.

You can only set labels for existing resources. A resource can have more than one label.



<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. Go to **Cloud Computing → Virtual machines**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required VM and select **Add billing labels**.
1. Assign a billing label to the VM in one of the following ways:

   
   
   - Add a new label: specify the label key and value and click the ![ ](/en/assets/plus-icon.svg "inline") icon.
   - Use an existing label: enable the **Show created labels** option and select the labels you need.
   
   

1. Enable the **Add labels to all related services of the resource** option so that this label is inherited by all resources related to this VM (networks, disks, and other infrastructure components). This way, the label will be displayed in the granular report not only in the row with this VM, but also in the rows with all resources related to it.
1. Click the **Add** button.

   The added label will be displayed in the **Billing labels** column in the VM row.

</tabpanel>
</tabs>

## Assigning tags {params[number=1.8;position=prefix;anchor=iaas-vm-manage-tags]}

Tags allow you to filter the list of virtual machines and find the right VM faster. Use existing tags or create a new one. The tag name and color must match the [requirements](../../../concepts/vm/tags).

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
2. Go to **Cloud Servers → Virtual machines**.
3. Click ![ ](/en/assets/more-icon.svg "inline") for the required VM and select **Manage tags**.
4. Check the tags or click **Create tag**.
5. To add a new tag, enter its name, select a color, and click **Add tag**.
6. Save the changes.

</tabpanel>
<tabpanel>



1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.

2. Run the appropriate command.

   - Output a list of VM tags:

      ```console
      openstack server show -c tags <virtual machine ID>
      ```

   - Assign a VM tag:

      ```console
      openstack server set --tag <tag> <virtual machine ID>
      ```

   - Delete a tag from a VM:

      ```console
      openstack server unset --tag <tag> <virtual machine ID>
      ```

   - Delete all tags from a VM:

      ```console
      openstack server unset --all-tags <virtual machine ID>
      ```

</tabpanel>
</tabs>

## Managing VM metadata {params[number=1.9;position=prefix;anchor=iaas-vm-manage-metadata]}

You can add metadata in the `key=value` format to a VM.

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
2. Go to **Cloud Servers → Virtual machines**.
3. Click the name of the VM.
4. Open the **Metadata** tab.
5. Perform the required action:

   - Add VM metadata:

     1. Click the **Add** button.

        If there are no created metadata in VK Cloud, the button name is **Add metadata**.

     2. Fill in the metadata name and value.
     3. Click the **Add metadata** button.

   - Change the metadata value:

     1. Click ![ ](/en/assets/more-icon.svg "inline") for the metadata you need.
     2. Enter the new value and click the **Save changes** button.

   - Delete the metadata:

     1. Select the metadata with checkboxes.
     2. Click the **Delete** button.
     3. Confirm the action.

</tabpanel>
<tabpanel>



1. [Install](/en/tools-for-using-services/cli/openstack-cli) the OpenStack client and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project if you haven't done so already.
2. Add the VM metadata:

   ```console
   openstack server set --property <KEY>=<VALUE> <VM_ID>
   ```

</tabpanel>
</tabs>

## Setting and changing a password {params[number=1.10;position=prefix;anchor=iaas-vm-manage-password]}

You need to set the [default account](../../../concepts/about#default_account) password by yourself during your first authorization in the OS. The set password can be changed.

Conditions for setting a password:

- the virtual machine is running and the OS boot process has finished;
- the QEMU guest agent is installed and running (state — `running`).

<info>



In virtual machines created from the VK Cloud image, the QEMU guest agent is available by default.

</info>

Command to check the status of the QEMU guest agent:

<tabs>
<tablist>
<tab>Windows</tab>
<tab>Linux</tab>
</tablist>
<tabpanel>



```console
sc query qemu-ga
```

</tabpanel>
<tabpanel>



```console
systemctl status qemu-guest-agent
```

</tabpanel>
</tabs>

To set the password:

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
2. Go to **Cloud Servers → Virtual machines**.
3. Use one of the ways:

    - Through the context menu:

        1. Click ![ ](/en/assets/more-icon.svg "inline") for the required VM.
        1. Select **Set password**.
        1. Enter a new password or click **Generate**.
        1. Click **Set password**.

    - On the virtual machine page:

        1. In the list of virtual machines, click on the name of the VM whose state you want to change.
        2. On the VM page, go to the **General information** tab or to the **Console**.
        3. Above the table with VM parameters or above the console window, click **Set password**.
        4. Enter a new password or click **Generate**.
        5. Click **Set password**.

</tabpanel>
<tabpanel>



1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.

2. Run the command:

   ```console
   openstack server set --root-password <virtual machine ID>
   ```

</tabpanel>
</tabs>

<info>



The password must be at least 8 characters long and contain letters of the Latin alphabet, numbers, and characters `!`, `"`, `#`, `$`, `%`, `&`, `(`, `)`, `*`, `+`, `,`, `-`, `.`, `:`, `;`, `<`, `=`, `>`, `?`, `@`, `[`, `]`, `^`, `_`, `` ` ``, `{`, `}`, `~`.

</info>

## Restoring VM access by key {params[number=1.11;position=prefix;anchor=iaas-vm-manage-recovery-access-key]}

To restore access to a Linux virtual machine via SSH using a key pair, you need to know the password of the OS user.

1. Get a public key.

   - If the public key file is lost, go to the directory with the private key file and run the command:

      ```console
      ssh-keygen -y -f <filename with the private key> > <filename with the public key>
      ```

   - If the private key file is lost, [create a new key pair](/en/tools-for-using-services/vk-cloud-account/instructions/account-manage/keypairs).

2. Create a link to the file with the public key.

   1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
   2. Go to **Object storage → Buckets**.
   3. Use an existing package or [create a new one](/en/storage/s3/instructions/buckets/create-bucket).
   4. [Add file](/en/storage/s3/instructions/objects/upload-object) with a public key in the bucket.
   5. [Enable access](/en/storage/s3/instructions/objects/manage-object) by the link to this file.
   6. Copy the link to the file with the public key.

3. Upload the public key to the VM.

   1. Go to **Cloud Servers → Virtual machines**.
   2. In the list of virtual machines, click on the name of the VM you need.
   3. On the VM page, go to the tab **Console**.
   4. Use the default username and password to sign in to the VM OS.
   5. Download the file with the public key:

      ```console
      wget <link to a file with a public key>
      ```

   6. Copy the public key to the file `authorized_keys`:

      ```console
      cat <file with a public key> >> ~/.ssh/authorized_keys
      ```

4. Check the possibility of key access.

   1. Go to the terminal of the computer where the private key is stored.
   2. Connect to the VM via SSH:

      ```console
      ssh -i <the path to the file with the private key> <login>@<external IP address of the VM>
      ```

## Viewing the event log {params[number=1.12;position=prefix;anchor=iaas-vm-manage-view-logs]}

The event log contains information about changes in the VM state and user actions.

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.

2. Run the appropriate command.

   - View the event log (extended format):

      ```console
      openstack server event list --long <virtual machine ID>
      ```

   - View the event log (short format):

      ```console
      openstack server event list <virtual machine ID>
      ```

   - Use the event ID from the **Request ID** column to display detailed information about the event:

      ```console
      openstack server event show <virtual machine ID> <event ID>
      ```

Examples of events:

- `start` / `stop` — starting / stopping a VM;
- `resize` / `confirmResize` — starting VM type change / confirmation;
- `extend_volume` — increasing the disk size;
- `create` — creating a VM;
- `live-migration` — VM migration.

</tabpanel>
</tabs>

## Connecting disk to VM {params[number=1.13;position=prefix;anchor=iaas-vm-manage-mount-disk]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Go to the **Cloud Servers → Virtual machines** section.
1. Click on the name of the VM to which you want to connect the disk.
1. Go to the **Disks** tab.
1. Connect the disk to the VM:

    <tabs>
    <tablist>
    <tab>Existing disk</tab>
    <tab>New disk</tab>
    </tablist>
    <tabpanel>
    
    
        
    1. Click the **Connect disk** button.
    1. In the window that opens, select the disk you want to connect to the VM and click the **Connect disk** button.

    
    
    </tabpanel>
    <tabpanel>
    
    
    
    1. Click the **Create disk** button.

    
    1. Specify the disk parameters:
    
       - **Disk name**: required field. If necessary, click **Add description** and enter text in the field that appears.
       
       - **Source**: select the appropriate option for the parameter:
    
         - **Empty disk**: fill in the **Disk type** and **Availability zone** parameters.
         - **Disk snapshot**: in the **Snapshot list** field, select the snapshot from which you want to create the disk, fill in the **Availability zone** parameter.
         - **Disk image**: fill in the **Disk type**, **Availability zone**, and **Disk image** parameters.
         - **Disk**: in the **Disk to clone** field, select the required disk.
       
       - **Disk size**: specify the disk size in gigabytes.
         
       
    
         The maximum disk size is [limited](/ru/tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-vm-no-quotas-limits). To create a ВМ with a larger disk, use [OpenStack CLI](/ru/tools-for-using-services/cli/openstack-cli).
    
       
         
       - **Bootable disk**: enable the option if you need to make the disk bootable.
    
         <info>

         
         A bootable disk can be used as the root disk of a ВМ or attached to a ВМ as an additional disk from which the operating system can be booted.
         

         </info>
       
    
    
         
       - Enable the **Attach disk to instance** option and select the required ВМ in the **Select instance** field.
       

    1. Click the **Create disk** button.

    
    
    </tabpanel>
    </tabs>

</tabpanel>
<tabpanel>



1. Make sure that the OpenStack client is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.

1. [Create a disk](/en/computing/iaas/instructions/volumes#create_disk), if it has not been created yet. Save its ID.

1. [Connect the disk](/en/computing/iaas/instructions/volumes#mount_disk) to the VM.

</tabpanel>
</tabs>

<info>



Creating a disk without connecting a VM is described in the [Disks](/en/computing/iaas/instructions/volumes) section.

</info>

## Transferring a VM to another project {params[number=1.14;position=prefix;anchor=iaas-vm-manage-transfer]}

Transferring a virtual machine between projects is performed by creating a copy of its disk and launching a new VM from this copy.

1. [Create](/en/computing/iaas/instructions/images/images-manage#iaas-images-manage-create) a copy of the VM disk as an image.
1. [Export](/en/computing/iaas/instructions/images/images-manage#iaas-images-manage-export) the created image for further use.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) to which you want to transfer the VM.
1. [Import](/en/computing/iaas/instructions/images/images-manage#iaas-images-manage-import) the image into the desired project.
1. [Deploy](/en/computing/iaas/instructions/vm/vm-create) a new VM from the image.
