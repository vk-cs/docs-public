# Migrating a VM to another availability zone {params[number=1;position=prefix;anchor=iaas-vm-az-migration]}



<info>


This article was translated with the help of artificial intelligence.

</info>

All virtual machines that use the [availability zone](../../../../intro/start/concepts/architecture#architecture-az) `GZ1` must be migrated to another availability zone (for example, `PA2`), since `GZ1` is being decommissioned.

<warn>


The `PA2` availability zone uses only SDN Sprut. If your project uses SDN Neutron, first perform a [migration to SDN Sprut](../../../../cases/sprut-migration#cases-sprut-migration).

</warn>

This guide will help you migrate your virtual machines to a new availability zone. You will perform the following steps:

1. Create disk snapshots of the virtual machine you want to migrate.
1. Create disks from the snapshots in the new availability zone.
1. Create a virtual machine from the disk in the new availability zone.
1. Start the VM and attach additional disks to it, if any.
1. (Optional) Synchronize the Terraform State with the actual infrastructure.

## Preparatory steps {params[number=1.1;position=prefix;anchor=iaas-vm-az-migration-prepare]}

1. Determine which virtual machine needs to be migrated to the new availability zone.
1. [Stop](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) this virtual machine to ensure data integrity in its disk snapshots.
1. If a Floating IP address is attached to the virtual machine, [detach](../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-disassociate) it.

## 1. Create VM disk snapshots {params[number=1.2;position=prefix;anchor=iaas-vm-az-migration-vol-snapshot]}

1. [Create](../../../../computing/iaas/instructions/volumes#iaas-volumes-snapshots-create) snapshots of the VM boot disk.
1. (Optional) [Create](../../../../computing/iaas/instructions/volumes#iaas-volumes-snapshots-create) snapshots of the additional VM disks, if any.

## 2. Create new disks from snapshots {params[number=1.3;position=prefix;anchor=iaas-vm-az-migration-new-vol]}

1. From the VM boot disk snapshot, [create](../../../../computing/iaas/instructions/volumes#iaas-volumes-snapshots-use) a boot disk in the new availability zone.
1. (Optional) From the additional VM disk snapshots, [create](../../../../computing/iaas/instructions/volumes#iaas-volumes-snapshots-use) disks in the new availability zone.

## 3. Create a VM from the new disk {params[number=1.4;position=prefix;anchor=iaas-vm-az-migration-new-vm]}

1. Go to the **Cloud Computing** → **Disks** section.
1. In the list of disks, click ![ ](../../../../assets/more-icon.svg "inline") for the new boot disk and select the **Create VM instance** option.


1. Set the VM parameters in the **Configuration** block:
   
   - **Virtual machine category**: select a [category](../../concepts/about#vm_categories) of predefined VM configurations.
     
   - **Virtual machine type**: select a predefined VM configuration.
     
   

   - **Availability zone**: the value corresponds to the availability zone of the disk from which the VM is created.
   
1. Fill in the **General information** block:

   - **Virtual machine name**: use only Latin letters, numbers, or special characters `-`, `_`, and `.`.
     
     
   - **Tags**: if necessary, [specify a tag](../../instructions/vm/vm-manage#iaas-vm-manage-tags) for the VM or create a new one.
     
   - **Configure scripts on VM launch**: enable the option to add a bash script or a [cloud-config](https://cloudinit.readthedocs.io/en/latest/reference/examples.html) script that will be executed on the first VM launch. 
   
1. Configure the network settings in the **Network and firewall settings** block.
   
   - **Network**: select an existing network or create a new one. When creating a new network, additional fields will appear:

     - **SDN**: select the [virtual network management system](../../../../networks/vnet/concepts/sdn#vnet-sdn). For new accounts, the option is unavailable and [Sprut](../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut) is used by default.

       <info>

       
       Networks created in different SDNs are not accessible to each other, but you can connect them using [Floating IP addresses](../../../../networks/vnet/concepts/ips-and-inet#floating-ip).
       

       </info>
       

     - **Subnet address**: specify the CIDR in the format `XXX.XXX.XXX.XXX/XX`, for example, `10.0.0.0/24`.
     
   - **Use configuration drive**: enable the option if you need to configure the network on the virtual machine when there is no DHCP server in the network. The option is enabled automatically if an [external network](../../../../networks/vnet/concepts/net-types#external_net) or a network with disabled [DHCP](../../../../networks/vnet/concepts/ips-and-inet#network_addressing) is selected.
   - **DNS name**: specify the domain name for [private DNS](../../../../networks/dns/private-dns). It can be used to access instances within the internal network.
     
   - **Virtual machine key**: select a key for SSH connection or create a new one.

     When you select `Create new key`, after the VM is created, the private key file `*.pem` will be automatically downloaded. Save it, it will be needed later for SSH connection to the server.

     The public part of the key will be automatically added to the server.

   - **Firewall settings**: select the required security groups.
     
     To connect via SSH, add the `ssh` or `ssh+www` group. For more information about configuring network access rules, see the [Security groups](../../../../networks/vnet/instructions/secgroups) section.

   - (Optional) **Assign external IP**: enable the option to assign a new or existing [Floating IP address](../../../../networks/vnet/concepts/ips-and-inet#floating-ip) to the VM. The option is available if internet access is enabled for the [network](../../../../networks/vnet/concepts/net-types#standard_network).

     <info>

     
     The option is always enabled if an [external network](../../../../networks/vnet/concepts/net-types#external_net) was previously selected for the VM.
     

     </info>
     
   - (Optional) **Bind domain to external IP**: enable the option and specify a domain to bind the FQDN to the external IP address. An [A record](../../../../networks/dns/publicdns) for the selected IP address will be added to the DNS zone. The option is available if the **Assign external IP** option is enabled.

     <warn>

     
     You cannot bind an external IP address to a domain that matches a CNAME record of the DNS zone. In this case, the VM will be created, but the A record will not be added.
     

     </warn>
     

   - **Enable monitoring**: enable to install an agent for sending metrics to the [monitoring service](../../../../monitoring-services/monitoring/concepts).
     
     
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
      
    - **Enable immutable backups**: enable the option to protect backups from deletion using [object lock](../../../../storage/s3/concepts/objects-lock). Two types of lock are available:
      
      - `Temporary protection`: protects copies from deletion and overwriting for a specified number of days. Has two modes:

        - `Compliance`: strict lock. Cannot be removed or changed during the specified retention period.
        - `Governance`: flexible lock that can be removed by the project administrator.

      - `Indefinite protection`: protects the copy from deletion until the lock is removed.
      

1. Click the **Create** button.
1. Wait for the VM to be created. This process may take some time. When the creation is completed, the page with the VM characteristics and connection instructions will open.

<warn>


The new virtual machine will have a new IP address.

</warn>

## 4. Start the VM and attach additional disks {params[number=1.5;position=prefix;anchor=iaas-vm-az-migration-vm-start]}

1. [Start](../../instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) the new virtual machine.
1. (Optional) [Attach](../../instructions/volumes#mount_disk) additional disks to the virtual machine.

## 5. (Optional) Synchronize Terraform State {params[number=1.6;position=prefix;anchor=iaas-vm-az-migration-terraform]}

If you manage VK Cloud resources via Terraform, after migrating the VM, synchronize the Terraform State with the actual infrastructure:

1. Bind the new VM to the `vkcs_compute_instance` resource:

   ```console
   terraform import vkcs_compute_instance.<RESOURCE_NAME> <VM_ID>
   ```

1. Bind the new disks to the `vkcs_blockstorage_volume` resource:

   ```console
   terraform import vkcs_blockstorage_volume.<RESOURCE_NAME> <DISK_ID>
   ```
   
1. Bind the Floating IP address to the `vkcs_networking_floatingip` resource:

   ```console
   terraform import vkcs_networking_floatingip.<RESOURCE_NAME> <FLOATING-IP_ID>
   ```
   
1. Bind the disk attachment to the `vkcs_compute_volume_attach` resource:

   ```console
   terraform import vkcs_compute_volume_attach.<RESOURCE_NAME> <VM_ID>/<DISK_ID>
   ```

1. Bind the Floating IP address association to the `vkcs_networking_floatingip_associate` resource:

   ```console
   terraform import vkcs_networking_floatingip_associate.<RESOURCE_NAME> <FLOATING-IP_ID>
   ```

1. View the parameters of the new resources:

   ```console
   terraform state show <RESOURCE>.<RESOURCE_NAME>
   ```

1. Add the obtained fields to the Terraform configuration file.

1. Generate a changes file and make sure it is empty:

   ```console
   terraform plan
   ```

## Delete unused resources {params[number=1.7;position=prefix;anchor=iaas-vm-az-migration-delete]}

A running virtual machine, its disks, and their snapshots are billed. If you no longer need the source VM, [delete](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete) it. Its disks and their snapshots will be deleted along with it.