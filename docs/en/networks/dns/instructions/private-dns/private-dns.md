# Private DNS {params[number=1;position=prefix;anchor=dns-private-dns]}



<info>


This article was translated with the help of artificial intelligence.

</info>


Private DNS in VK Cloud is DNS server functionality that operates in VK Cloud project networks. It allows you to access instances by DNS names.

The service supports configuring a private zone and the names of virtual machine ports. The DNS server responds at the same addresses as the DHCP ports in the network. For private DNS to work, the DHCP server must be enabled in the network.


<warn>


In [SDN Sprut](../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut), subnets with private DNS enabled have a limit on the number of DNS requests — no more than 200 queries per second (QPS). All requests exceeding this limit will be rejected.

</warn>

## Editing the zone name for a network {params[number=1.1;position=prefix;anchor=dns-private-dns-zone]}

1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. Select a project.
1. Go to the **Virtual Networks** → **Networks** section.
1. Open the network card by clicking its name in the list.
1. Go to the **Network settings** tab.
1. Enter the zone name in the **Zone** field.
1. Click the **Save changes** button.

<warn>


The maximum zone name length is 253 characters. It consists of blocks in the form `[a-z0-9-]+\\.`. The maximum block length is 63 characters. A block cannot start or end with `-`.

</warn>

## Configuring a DNS name {params[number=1.2;position=prefix;anchor=dns-private-dns-name]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



There are several ways to configure a DNS name:

Via a VM:

1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. Select a project.
1. Start [creating a new virtual machine](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create). At the **Network settings** step, specify the name in the **DNS name** field.

Via port settings:

1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. Select a project.
1. Go to the **Virtual Networks** → **Networks** section.
1. Open the network card by clicking its name in the list.
1. Open the subnet card by clicking its name in the list.
1. Go to the **Ports** tab.
1. Click ![ ](../../../../assets/more-icon.svg "inline") for the required port and select **Edit port**.
1. Specify the name in the **DNS name** field.
1. Click the **Save changes** button.

</tabpanel>
<tabpanel>



1. Make sure the OpenStack client is [installed](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), and [authenticate](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.

1. Get the list of instance ports by running the command:

   ```console
   openstack port list --server <SERVER_ID>
   ```

1. Run the command:

   ```console
   openstack port set --dns-name <DNS_NAME> <PORT_ID>
   ```

</tabpanel>
</tabs>

<warn>


The maximum name length is 63 characters. Only digits, lowercase Latin letters, and the hyphen `-` are allowed.

</warn>
