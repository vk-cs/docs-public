# Working with snapshots {params[number=1;position=prefix;anchor=iaas-volumes-snapshots]}



<info>


This article was translated with the help of artificial intelligence.

</info>

A disk snapshot is a file that stores a copy of the disk taken at a specific point in time. A snapshot can be used to create a new virtual machine or a new disk.

Snapshot creation is [billed](../../../tariffication#iaas-tariffication).

## Creating a snapshot {params[number=1.1;position=prefix;anchor=iaas-volumes-snapshots-create]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Open the page with the required list of disks.

   - All disks: go to the **Cloud Computing** → **Disks** section.
   - Disks of a specific virtual machine:

     1. Go to the **Cloud Computing** → **Virtual Machines** section.
     1. In the list of virtual machines, click the name of the VM whose disk snapshot you plan to create.
     1. On the VM page, go to the **Disks** tab.

1. Use one of the following methods to open the disk snapshot creation window.

   - Via the disk context menu:

     1. In the list of disks, click ![ ](../../../../../assets/more-icon.svg "inline") for the desired disk.
     1. Select **Create Snapshot**.

   - On the disk page:

     1. Click the name of the disk for which you need to create a snapshot.
     1. On the disk page, go to the **Disk Snapshots** tab.
     1. Above the list of snapshots, click the **Create Snapshot** button.

1. In the window that opens, specify the parameters:

   - **Disk snapshot name**.
   - **Source disk**.


1. Click **Create Snapshot**.

</tabpanel>
<tabpanel>



1. Make sure that the OpenStack client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. Get the list of disks:

   ```console
   openstack volume list
   ```

1. Copy the ID of the desired disk.
1. Create a disk snapshot.

   - If the disk is detached from the VM (`Status`: `available`):

     ```console
     openstack volume snapshot create --volume <DISK_ID> <NAME>
     ```

   - If the disk is attached to a VM (`Status`: `in-use`):

     ```console
     openstack volume snapshot create --force --volume <DISK_ID> <NAME>
     ```

</tabpanel>
</tabs>

## Creating a VM from a snapshot {params[number=1.2;position=prefix;anchor=iaas-volumes-snapshots-vm-create]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Open the page with the required list of disks.

   - All disks: go to the **Cloud Computing** → **Disks** section.
   - Disks of a specific virtual machine:

     1. Go to the **Cloud Computing** → **Virtual Machines** section.
     1. In the list of virtual machines, click the name of the VM.
     1. On the VM page, go to the **Disks** tab.

1. Open the page with the list of snapshots using one of the following methods:

   - Via the disk context menu:

     1. In the list of disks, click ![ ](../../../../../assets/more-icon.svg "inline") for the desired disk.
     1. Click **Snapshot List**.

   - On the disk page:

     1. Click the name of the disk whose snapshots you need to view.
     1. On the disk page, go to the **Disk Snapshots** tab, or on the **General Information** tab, click the **More** button and select **Snapshot List**.

1. Click ![ ](../../../../../assets/more-icon.svg "inline") for the snapshot and select the **Create VM Instance** option.


1. Set the VM parameters in the **Configuration** block:
   
   - **Operating system**: select the [operating system version](../../../../../computing/iaas/concepts/oper-system#iaas-oper-system) or an image that you previously [created](../../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-create) or [imported](../../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-import) to VK Cloud.
   - **Virtual machine category**: select a [category](../../../../../computing/iaas/concepts/vm/flavor#iaas-flavor-vm-categories) of predefined VM configurations.
     
   - **Virtual machine type**: select a predefined VM configuration.
     
     To create a VM with a graphics accelerator, you need a [Cloud GPU configuration template](../../../../../computing/gpu/concepts/about#gpu-about). If the required template is not in the list, [request](../../../../../computing/gpu/connect#gpu-connect) it.
   - **Preemptible VM**: enable the option to create a [preemptible VM](/en/computing/iaas/concepts/vm/flavor#iaas-flavor-preemptible) at a lower cost. Such VMs can be stopped by VK Cloud at any moment without notification.
     
   


   - **Availability zone**: select the [availability zone](../../../../../computing/iaas/concepts/avail-zone#iaas-avail-zone) where the VM will be launched.
   - **Number of machines in the configuration**: specify the required number of VMs.
   
1. Fill in the **General information** block:

   - **Virtual machine name**: use only Latin letters, numbers, or special characters `-`, `_`, and `.`.
     
     
   - **Tags**: if necessary, [specify a tag](../../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-tags) for the VM or create a new one.
     
   - **Configure scripts on VM launch**: enable the option to add a bash script or a [cloud-config](https://cloudinit.readthedocs.io/en/latest/reference/examples.html) script that will be executed on the first VM launch. 
   
1. Specify the disk parameters in the **Disk size and speed** block.
   
    - **Disk size**: specify the required VM disk size in gigabytes.
      The maximum disk size is [limited](../../../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-vm-no-quotas-limits). To create a VM with a larger disk, use the [OpenStack CLI](../../../../../tools-for-using-services/cli/openstack-cli#tools-cli-openstack).
      
    - **Disk type**: select the [disk type](../../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types).

   
1. Configure the network settings in the **Network and firewall settings** block.
   
   - **Network**: select an existing network or create a new one. When creating a new network, additional fields will appear:

     - **SDN**: select the [virtual network management system](../../../../../networks/vnet/concepts/sdn#vnet-sdn). For new accounts, the option is unavailable and [Sprut](../../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut) is used by default.

       <info>

       
       Networks created in different SDNs are not accessible to each other, but you can connect them using [Floating IP addresses](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip).
       

       </info>
       
          
     - **Subnet address**: specify the CIDR in the format `XXX.XXX.XXX.XXX/XX`, for example, `10.0.0.0/24`.
     
   - **Use configuration drive**: enable the option if you need to configure the network on the virtual machine when there is no DHCP server in the network. The option is enabled automatically if an [external network](../../../../../networks/vnet/concepts/net-types#vnet-net-types-external-net) or a network with disabled [DHCP](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-network-addressing) is selected.
   - **DNS name**: specify the domain name for [private DNS](../../../../../networks/dns/instructions/private-dns#dns-private-dns). It can be used to access instances within the internal network.
     
   - **Virtual machine key**: select a key for SSH connection or create a new one.

     When you select `Create new key`, after the VM is created, the private key file `*.pem` will be automatically downloaded. Save it, it will be needed later for SSH connection to the server.

     The public part of the key will be automatically added to the server.

   - **Firewall settings**: select the required security groups.
     
     To connect via SSH, add the `ssh` or `ssh+www` group. For more information about configuring network access rules, see the [Security groups](../../../../../networks/vnet/instructions/secgroups#vnet-secgroups) section.

   - (Optional) **Assign external IP**: enable the option to assign a new or existing [Floating IP address](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip) to the VM. The option is available if internet access is enabled for the [network](../../../../../networks/vnet/concepts/net-types#vnet-net-types-standard-net).

     The option is always enabled if an [external network](../../../../../networks/vnet/concepts/net-types#vnet-net-types-external-net) was previously selected for the VM.

      <info>

      
      A VM with a [vGPU configuration template](/en/computing/gpu/concepts/vgpu#flavors) must have an internet connection to verify [licensing](/en/computing/gpu/concepts/vgpu#licensing). 
      

      </info>
     
   - (Optional) **Bind domain to external IP**: enable the option and specify a domain to bind the FQDN to the external IP address. An [A record](../../../../../networks/dns/instructions/publicdns/records#dns-records) for the selected IP address will be added to the DNS zone. The option is available if the **Assign external IP** option is enabled.

     <warn>

     
     You cannot bind an external IP address to a domain that matches a CNAME record of the DNS zone. In this case, the VM will be created, but the A record will not be added.
     

     </warn>
     

   - **Enable monitoring**: enable to install an agent for sending metrics to the [monitoring service](../../../../../monitoring-services/monitoring/concepts#monitoring-concepts).
     
     
1. Specify the required parameters in the **Backup** block.

   By default, backup is enabled with recommended settings, but you can change them:

    - **Plan name**: specify an arbitrary name for the backup plan.
    - **Enable full backup retention strategy (GFS)**: enable to automatically delete backups after the retention period expires.

        - **Keep weekly full backups**: specify how many weeks to keep the backup.
        - **Keep monthly full backups**: specify how many months to keep the backup.
        - **Keep yearly full backups**: specify how many years to keep the backup.

      <info>

      
      If the **Enable full backup retention strategy (GFS)** option is disabled, only the most recent backups will be kept, their number is specified in the **Max. number of full backups** field. When the specified limit is reached, older backups will be automatically deleted.
      

      </info>

    - **Enable incremental backups**: enable the option to create a full backup once a week. On all other days of the week, incremental backups will be created.
    - **Backup schedule**: select the days of the week and the backup start time. The time is specified in the GMT+03:00 time zone.
      
    - **Enable immutable backups**: enable the option to protect backups from deletion using [object lock](../../../../../storage/s3/concepts/objects-lock#s3-concepts-object-lock). Two types of lock are available:
      
      - `Temporary protection`: protects copies from deletion and overwriting for a specified number of days. Has two modes:

        - `Compliance`: strict lock. Cannot be removed or changed during the specified retention period.
        - `Governance`: flexible lock that can be removed by the project administrator.

      - `Indefinite protection`: protects the copy from deletion until the lock is removed.
      

1. Click the **Create** button.
1. Wait for the VM to be created. This process may take some time. When the creation is completed, the page with the VM characteristics and connection instructions will open.

</tabpanel>
</tabs>

## Creating a disk from a snapshot {params[number=1.3;position=prefix;anchor=iaas-volumes-snapshots-disk-create]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Open the page with the required list of disks.

   - All disks: go to the **Cloud Computing** → **Disks** section.
   - Disks of a specific virtual machine:

     1. Go to the **Cloud Computing** → **Virtual Machines** section.
     1. In the list of virtual machines, click the name of the VM.
     1. On the VM page, go to the **Disks** tab.

1. Open the page with the list of snapshots using one of the following methods:

   - Via the disk context menu:

     1. In the list of disks, click ![ ](../../../../../assets/more-icon.svg "inline") for the desired disk.
     1. Click **Snapshot List**.

   - On the disk page:

     1. Click the name of the disk whose snapshots you need to view.
     1. On the disk page, go to the **Disk Snapshots** tab, or on the **General Information** tab, click the **More** button and select **Snapshot List**.

1. Click ![ ](../../../../../assets/more-icon.svg "inline") for the snapshot and select the **Create Disk** option.


1. Specify the disk parameters:

   - **Disk name**: required field. If necessary, click **Add description** and enter text in the field that appears.
   
   - **Disk size**: specify the disk size in gigabytes.
     
   - **Bootable disk**: enable the option if you need to make the disk bootable.

     <info>

     
     A bootable disk can be used as the root disk of a ВМ or attached to a ВМ as an additional disk from which the operating system can be booted.
     

     </info>
   


   - **Attach disk to instance**: if you need to attach the disk to a virtual machine immediately after creation, enable this option and select the required ВМ in the **Select instance** field.
   
     

1. Click the **Create Disk** button.

</tabpanel>
<tabpanel>



1. Make sure that the OpenStack client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. Create a disk from the snapshot:

   ```console
   openstack volume create --snapshot --volume <SNAPSHOT_NAME> <DISK_NAME>
   ```

</tabpanel>
</tabs>

## Deleting a snapshot {params[number=1.4;position=prefix;anchor=iaas-volumes-snapshots-delete]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Open the page with the required list of disks.

    - All disks: go to the **Cloud Computing** → **Disks** section.
    - Disks of a specific virtual machine:

      1. Go to the **Cloud Computing** → **Virtual Machines** section.
      1. In the list of virtual machines, click the name of the VM.
      1. On the VM page, go to the **Disks** tab.

1. Open the page with the list of snapshots using one of the following methods:

    - Via the disk context menu:

      1. In the list of disks, click ![ ](../../../../../assets/more-icon.svg "inline") for the desired disk.
      1. Click **Snapshot List**.

    - On the disk page:

      1. Click the name of the disk whose snapshots you need to view.
      1. On the disk page, go to the **Disk Snapshots** tab, or on the **General Information** tab, click the **More** button and select **Snapshot List**.

1. Click ![ ](../../../../../assets/more-icon.svg "inline") for the snapshot and select the **Delete Snapshot** option.

   <info>

   
   To delete multiple snapshots, select the snapshots with checkboxes and click the **Delete Snapshot** button.
   

   </info>

</tabpanel>
<tabpanel>



1. Make sure that the OpenStack client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. Delete the disk snapshot:

   ```console
   openstack volume snapshot delete <SNAPSHOT_ID>
   ```

</tabpanel>
</tabs>