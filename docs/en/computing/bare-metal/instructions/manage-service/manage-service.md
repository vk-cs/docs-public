# Server lease {params[number=1;position=prefix;anchor=bare-metal-manage-service]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Ordering a server {params[number=1.1;position=prefix;anchor=bare-metal-manage-service-order]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Make sure your account has sufficient funds to order the desired configuration.

   Prices for Bare Metal server configurations are available in the [price list](https://cloud.vk.ru/pricelist/).

1. [Create](../../../../networks/vnet/instructions/net#vnet-net-subnet-add) a network with a private subnet if this has not been done earlier.
1. Go to the **Cloud Computing** → **Bare Metal** section.
1. Click **Lease**.
1. Select a [availability zone](../../../../start/concepts/architecture#architecture-az) and click the desired server configuration.

    To search by specified characteristics, use the **Filters** menu.

1. In the **Server configuration** block, set:

    - **Number of servers**: specify how many servers you need to lease.
    - **Operating system**: select the OS installation method:

        <tabs>
        <tablist>
        <tab>Automatic</tab>
        <tab>Manual</tab>
        <tab>Do not install an OS</tab>
        </tablist>
        <tabpanel>
        
        

        Select the **Select OS** option. A choice of OS family, as well as its version and disk partitioning scheme, will open. After the order is placed, automatic installation from the VK Cloud image will start.

        Automatic installation is performed on one or two SSD disks, depending on the selected partitioning:

        - `RAID1`: two SSD disks will be combined into a software RAID array with mirroring. Data will be written to both disks simultaneously, but the available capacity will equal the capacity of one disk.
        - `System disk`: the system will be installed on only one SSD disk. No changes will be made to the file system on the second SSD disk.

        
        
        </tabpanel>
        <tabpanel>
        
        

        Select the **ISO image** option. A dropdown list of available images will open. If the desired image is not available, [upload](../../../../computing/bare-metal/instructions/manage-image#bare-metal-image-upload) it to the image storage.

        After placing the order, [use](../../connect/console#bare-metal-console) the VNC console to complete the OS installation. The server will boot from the selected ISO image as soon as it reaches the `Active` status.

        
        
        </tabpanel>
        <tabpanel>
        
        

        Select the **Without OS** option if you want to [install the OS](../../../../computing/bare-metal/instructions/os-setup#bare-metal-os-setup) later.

        
        
        </tabpanel>
        </tabs>

    - **Use custom scripts**: enable the option to add a bash script or a [cloud-config](https://cloudinit.readthedocs.io/en/latest/reference/examples.html) scenario that will be executed at the first server startup.
    - **Tags**: set a new tag for the server or select an existing one.   

1. In the **Network** block:

   1. In the **Virtual machine key** field, select an existing key for SSH connection or create a new one.

        If you create a new key, the private key file `*.pem` will be downloaded automatically after the order is placed. Save it; you will need it later to connect to the server via SSH.

        The public part of the key will be automatically added to the server.

    1. Click the **Configure network interfaces** button and in the **Private subnet** field, specify which private subnet the server will be connected to.

1. Click the **Lease** button.

   After the order is completed, a server with the `Pending` status will appear in the list.

1. Wait until the server status in the list changes to `Active`.

</tabpanel>
</tabs>

## Canceling a server lease {params[number=1.2;position=prefix;anchor=bare-metal-manage-service-delete]}

<warn>


When deleted, the Bare Metal server will be removed from the project, and the data on it will be deleted.

</warn>

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>


    
1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Cloud Computing** → **Bare Metal** section.
1. Delete the server using one of the following methods.

   - From the server list:

     1. In the list of Bare Metal servers, click ![ ](../../../../assets/more-icon.svg "inline") for the desired server.
     1. Select **Delete** and confirm the action.

   - On the server page:

     1. In the list of Bare Metal servers, click the name of the desired server.
     1. On the server page, click ![ ](../../../../assets/more-icon.svg "inline").
     1. Select **Delete** and confirm the action.

</tabpanel>
</tabs>