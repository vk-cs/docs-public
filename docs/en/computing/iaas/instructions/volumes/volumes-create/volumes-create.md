# Creating a disk {params[number=1;position=prefix;anchor=iaas-volumes-create]}



<info>


This article was translated with the help of artificial intelligence.

</info>

To create a Low Latency NVMe disk, contact [technical support](/en/contacts) and request access to [high-performance configurations](../../../../../computing/iaas/concepts/vm/cpu-generation#iaas-cpu-generation) and disks. Creating other [disk types](../../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types-list) is available by default in all configurations.

<info>


Creating a disk for a specific VM is described in the section [Managing VMs](../../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-mount-disk).

</info>

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Cloud Computing** → **Disks** section.
1. Above the list of disks, click the **Create disk** button.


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
   


   - **Attach disk to instance**: if you need to attach the disk to a virtual machine immediately after creation, enable this option and select the required ВМ in the **Select instance** field.
   
     

1. Click the **Create disk** button.

</tabpanel>
<tabpanel>



1. Make sure that the OpenStack client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. [Select](../../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types-list) a disk type, determine its API name, and the availability zone suitable for placement.
1. View the available disk types and copy the identifier of the type corresponding to the API name.

   ```console
   openstack volume type list
   ```

1. View the availability zones and copy the name of the selected zone:

   ```console
   openstack availability zone list --volume
   ```

1. Create a disk of a specific type and size in the selected availability zone:

   ```console
   openstack volume create --type <DISK_TYPE_ID> --size <SIZE> --availability-zone <AVAILABILITY_ZONE> <NAME>
   ```

   The maximum size is limited. For more information, see the section [Quotas and limits](../../../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-images-volumes-no-quotas-limits).
   

   Additional command parameters:

   - `--image <IMAGE_ID>` — the identifier of the image from which the disk will be created;
   - `--snapshot <SNAPSHOT_ID>` — the identifier of the snapshot from which the disk will be created;
   - `--description <DESCRIPTION>` — an arbitrary description of the disk;
   - `--property <KEY>=<VALUE>` — custom properties of the disk;
   - `--bootable` — create a bootable disk.

</tabpanel>
</tabs>