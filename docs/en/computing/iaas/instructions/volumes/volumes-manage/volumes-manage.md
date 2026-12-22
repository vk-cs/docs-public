# Volume management {params[number=1;position=prefix;anchor=iaas-volumes-manage]}



<info>


This article was translated with the help of artificial intelligence.

</info>



## Increasing volume size with VM reboot {params[number=1.1;position=prefix;anchor=iaas-volumes-manage-disk-size]}

<warn>


- The volume size cannot be reduced.
- Volumes of the High IOPS SSD and Low Latency NVMe types that have snapshots cannot be resized.

</warn>


<tabs>
<tablist>
<tab>Personal account</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Open the page with the desired list of volumes.

   - All volumes: go to the **Cloud Computing** → **Volumes** section.
   - Volumes of a specific virtual machine:

     1. Go to the **Cloud Computing** → **Virtual Machines** section.
     1. In the list of virtual machines, click the name of the VM whose volume size you need to increase.
     1. On the VM page, go to the **Volumes** tab.

1. Use one of the following methods to open the volume resizing window.

   - Via the volume context menu:

     1. In the list of volumes, click ![ ](../../../../../assets/more-icon.svg "inline") for the desired volume.
     1. Select **Resize volume**.

   - On the volume page:

     1. Click the name of the volume whose size you want to change.
     1. On the volume page, go to the **General Information** tab.
     1. Above the table with volume parameters, click the **Resize volume** button.

1. In the window that opens, specify the **Volume size**.
1. Click **Save**.
1. [Reboot](../../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) the VM.

</tabpanel>
<tabpanel>



1. Make sure that the OpenStack client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. Output the list of volumes:

   ```console
   openstack volume list
   ```

1. Check the volume status in the `Status` column. Successful expansion is guaranteed only for volumes with the `available` or `in-use` status.
1. Copy the volume ID.


1. Increase the volume size by specifying the new size in gigabytes.

   - If the volume is detached from the VM (`Status`: `available`):

     ```console
     openstack volume set --size <SIZE> <VOLUME_ID>
     ```

   - If the volume is attached to the VM (`Status`: `in-use`):

     ```console
     cinder extend <VOLUME_ID> <SIZE>
     ```
   

1. [Reboot](../../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) the VM.

</tabpanel>
</tabs>


## Increasing volume size without VM reboot {params[number=1.2;position=prefix;anchor=iaas-volumes-manage-disk-size-not-restart]}

<warn>


- The volume size cannot be reduced.
- Volumes of the High IOPS SSD and Low Latency NVMe types that have snapshots cannot be resized.

</warn>

1. [Increase](#iaas-volumes-manage-disk-size) the size of the virtual volume in the VK Cloud management console or via OpenStack CLI, but do not reboot the VM. This will change the volume size, but will not change the size of the volume partitions in the OS.
1. Increase the size of the volume partitions in the VM operating system:

   <tabs>
   <tablist>
   <tab>Windows</tab>
   <tab>Linux</tab>
   </tablist>
   <tabpanel>
   
   

   1. Connect to the VM via [RDP](../../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-win#iaas-vm-connect-win) or through the [console](../../../../../computing/iaas/instructions/vm/vm-console#iaas-vm-console).
   1. Open the Disk Management tool (`diskmgmt.msc`) with administrator rights.
   1. In the context menu of the desired partition, select **Extend Volume**.
   1. [Increase the disk size](https://learn.microsoft.com/en-us/windows-server/storage/disk-management/extend-a-basic-volume).

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Connect to the VM via [SSH](../../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix) or through the [console](../../../../../computing/iaas/instructions/vm/vm-console#iaas-vm-console).
   1. Find out which volume partitions exist on the VM and what file systems they use. To do this, run the command:

      ```console
      df -Th
      ```

      In the output, find the partition whose size needs to be changed and check its file system in the **Type** column. As a rule, you need to change the size of `/dev/vda1`.

   1. Increase the partition size.

      Example command:

      ```console
      growpart /dev/vda 1 # a space is required before 1
      ```

   1. Increase the file system size to the partition size. Depending on the file system of the directory, use the command:

      <tabs>
      <tablist>
      <tab>Ext1, Ext2, Ext3, Ext4</tab>
      <tab>XFS</tab>
      </tablist>
      <tabpanel>
      
      

      ```console
      sudo resize2fs /dev/vda1 # there must be no space before 1
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      sudo xfs_growfs -d /dev/vda1
      ```

      
      
      </tabpanel>
      </tabs>

   1. Use the `df -Th` command to verify that the partition size has changed.
   
   </tabpanel>
   </tabs>

## Volume cloning {params[number=1.3;position=prefix;anchor=iaas-volumes-manage-clone-volume]}

<tabs>
<tablist>
<tab>Personal account</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Open the page with the desired list of volumes.

   - All volumes: go to the **Cloud Computing** → **Volumes** section.
   - Volumes of a specific virtual machine:

     1. Go to the **Cloud Computing** → **Virtual Machines** section.
     1. In the list of virtual machines, click the name of the VM for which you need to clone the volume.
     1. On the VM page, go to the **Volumes** tab.

1. Use one of the following methods to open the volume cloning window.

   - Via the volume context menu:

     1. In the list of volumes, click ![ ](../../../../../assets/more-icon.svg "inline") for the desired volume.
     1. Select **Clone volume**.

   - On the volume page:

     1. Click the name of the volume you want to clone.
     1. On the volume page, go to the **General Information** tab.
     1. Above the table with volume parameters, click **More** and select the **Clone volume** option.

1. On the page that opens, specify the parameters of the new volume.
1. Click the **Create volume** button.

</tabpanel>
<tabpanel>



1. Make sure that the OpenStack client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. [Determine](../../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types-list):

   - the desired volume type;
   - its name in the API;
   - the availability zone suitable for placement.

1. Review the available volume types and copy the ID of the type corresponding to the name in the API.

   ```console
   openstack volume type list
   ```

1. Review the availability zones and copy the name of the desired zone:

   ```console
   openstack availability zone list --volume
   ```

1. Clone the volume based on an existing one:

   ```console
   openstack volume create --type <VOLUME_TYPE_ID> --size <SIZE> --availability-zone <AVAILABILITY_ZONE> --source <VOLUME_ID> <NAME>
   ```

</tabpanel>
</tabs>


## Changing the volume type {params[number=1.4;position=prefix;anchor=iaas-volumes-manage-chance-disk-type]}

To change the volume type to Low Latency NVMe, contact [technical support](/en/contacts) and request access to [high-performance configurations](../../../../../computing/iaas/concepts/vm/cpu-generation#iaas-cpu-generation) and volumes. The other [volume types](../../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types-list) are available by default in all configurations.

<tabs>
<tablist>
<tab>Personal account</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Open the page with the desired list of volumes.

   - All volumes: go to the **Cloud Computing** → **Volumes** section.
   - Volumes of a specific virtual machine:

     1. Go to the **Cloud Computing** → **Virtual Machines** section.
     1. In the list of virtual machines, click the name of the VM whose volume type needs to be changed.
     1. On the VM page, go to the **Volumes** tab.

1. Use one of the following methods to open the volume type change window.

   - Via the volume context menu:

     1. In the list of volumes, click ![ ](../../../../../assets/more-icon.svg "inline") for the desired volume.
     1. Select **Change volume type**.

   - On the volume page:

     1. Click the name of the volume whose type you want to change.
     1. On the volume page, go to the **General Information** tab.
     1. Above the table with volume parameters, click the **Change volume type** button.

   <info>

   
   If the **Change volume type** option is inactive, [detach the volume](../../../../../computing/iaas/instructions/volumes/volumes-connect#iaas-volumes-connect-dismount-disk) from the VM.
   

   </info>

1. In the window that opens, select the **Volume type** and click the **Confirm** button.

</tabpanel>
<tabpanel>



1. Make sure that the OpenStack client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. [Choose](../../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types-list) the new volume type and determine its name in the API.
1. Review the list of available volume types and copy the ID of the type corresponding to the name in the API.

   ```console
   openstack volume type list
   ```

1. Review the list of volumes and copy the ID of the volume whose type needs to be changed:

   ```console
   openstack volume list --long
   ```

1. Change the volume type:

   ```console
   openstack volume set --type <VOLUME_TYPE_ID> --retype-policy on-demand <VOLUME_ID>
   ```

</tabpanel>
</tabs>

## Changing the "bootable" attribute {params[number=1.5;position=prefix;anchor=iaas-volumes-manage-changing-bootable-attribute]}

A [bootable volume](../../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types-root-boot) must contain the components and system files required to start and run the VM operating system.

<tabs>
<tablist>
<tab>Personal account</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Open the page with the desired list of volumes.

   - All volumes: go to the **Cloud Computing** → **Volumes** section.
   - Volumes of a specific virtual machine:

     1. Go to the **Cloud Computing** → **Virtual Machines** section.
     1. In the list of virtual machines, click the name of the VM.
     1. On the VM page, go to the **Volumes** tab.

1. Change the "bootable" attribute using one of the following methods.

   - Via the volume context menu:

     1. In the list of volumes, click ![ ](../../../../../assets/more-icon.svg "inline") for the desired volume.
     1. Select **Make volume bootable** (**Make volume non-bootable**).

   - On the volume page:

     1. Click the name of the volume.
     1. On the volume page, go to the **General Information** tab.
     1. Above the table with volume parameters, click the **More** button and select **Make volume bootable** (**Make volume non-bootable**).

1. In the window that opens, click the **Confirm** button.

</tabpanel>
<tabpanel>



1. Make sure that the OpenStack client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. Run the required command.

   - Make the volume bootable:

     ```console
     openstack volume set --bootable <VOLUME_ID>
     ```

   - Make the volume non-bootable:

     ```console
     openstack volume set --non-bootable <VOLUME_ID>
     ```

1. Verify the result:

   ```console
   openstack volume show <VOLUME_ID>
   ```

</tabpanel>
</tabs>

## Setting billing labels {params[number=1.6;position=prefix;anchor=iaas-volumes-manage-labels]}


[Billing labels](/en/intro/billing/concepts/balance#billing-details-labels) are key/value pairs that help you analyze expenses by VK Cloud resources and split them into logical groups. The key provides the category by which you group expenses (for example, a project or environment), and the value provides for the indicator within this category. Labels are displayed in the [granular report](/en/intro/billing/concepts/balance#consumption-report) on resource consumption.

You can only set labels for existing resources. A resource can have more than one label.



<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. Go to **Cloud Computing** → **Volumes**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required volume and select **Add billing labels**.
1. Assign a billing label to the volume in one of the following ways:

   
   
   - Add a new label: specify the label key and value and click the ![ ](/en/assets/plus-icon.svg "inline") icon.
   - Use an existing label: enable the **Show created labels** option and select the labels you need.
   
   

1. Click the **Add** button.

   The added label will be displayed in the **Billing labels** column in the volume row.

</tabpanel>
</tabs>

## Deleting a volume {params[number=1.7;position=prefix;anchor=iaas-volumes-manage-delete]}

<err>


When a volume is deleted, all its snapshots will be deleted as well.

</err>

<tabs>
<tablist>
<tab>Personal account</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Detach the volume](../../../../../computing/iaas/instructions/volumes/volumes-connect#iaas-volumes-connect-dismount-disk) from the VM.
1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Open the page with the desired list of volumes.

   - All volumes: go to the **Cloud Computing** → **Volumes** section.
   - Volumes of a specific virtual machine:

     1. Go to the **Cloud Computing** → **Virtual Machines** section.
     1. In the list of virtual machines, click the name of the VM whose volume needs to be deleted.
     1. On the VM page, go to the **Volumes** tab.

1. Delete the volume using one of the following methods.

   - Using group operations — for multiple volumes:

     1. Select the volumes to be deleted using the checkboxes.
     1. Above the list of volumes, click the **Delete volume** button.

   - Via the volume context menu:

     1. In the list of volumes, click ![ ](../../../../../assets/more-icon.svg "inline") for the desired volume.
     1. Select **Delete volume**.

   - On the volume page:

     1. Click the name of the volume you want to delete.
     1. On the volume page, go to the **General Information** tab.
     1. To the right, above the table with volume parameters, click the trash can icon.

1. In the window that opens, verify the volume name and click the **Confirm** button.

</tabpanel>
<tabpanel>



1. [Detach the volume](../../../../../computing/iaas/instructions/volumes/volumes-connect#iaas-volumes-connect-dismount-disk) from the VM.
1. Make sure that the OpenStack client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. Output the list of volumes using the `openstack volume list` command and check its status: if the volume is attached to a VM (`Status`: `in-use`), [detach it](../../../../../computing/iaas/instructions/volumes/volumes-connect#iaas-volumes-connect-dismount-disk).
1. Copy the volume ID.
1. Delete the volume.

   ```console
   openstack volume delete <VOLUME_ID>
   ```

</tabpanel>
</tabs>