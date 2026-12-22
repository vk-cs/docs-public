In addition to the cloud network, you can create subnets. By default, one network with several subnets is already created in the project. Once a network and subnets are created, they become available to all virtual machines in the project at once.

<warn>



[Shared networks](../../concepts/net-types#shared_net) can be managed only from the owner project.

</warn>

## Viewing list of networks and subnets and information about them {params[anchor=vnet-net-view]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), where the net is located.
1. Go to **Virtual networks** → **Networks**.

   A list of networks will be displayed.

1. Click on the name of the necessary network.

   A page with detailed information about the network will open. This will include a list of subnets on that network.

1. Tap on the name of the required subnet.

   A page detailing the network information will be displayed.

</tabpanel>
<tabpanel>



1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.

1. To see a list of networks and their identifiers, run the command:

   ```console
   openstack network list
   ```

1. To see detailed information about the network, run the command:

   ```console
   openstack network show <NETWORK_ID>
   ```

1. To see a list of all subnets and their identifiers, run the command:

   ```console
   openstack subnet list
   ```

1. To see a list of all subnets belonging to a particular network and their IDs, run the command:

   ```console
   openstack subnet list --network <NETWORK_ID>
   ```

1. To see detailed information about a subnet, execute the command:

   ```console
   openstack subnet show <SUBNET_ID>
   ```

</tabpanel>
</tabs>

## Creating network {params[anchor=vnet-net-add]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), where the IP is located.
1. Go to **Virtual networks** → **Networks**.
1. Click the **Create** button.
1. Set the network name.
1. Select SDN: `Sprut` (default) or `Neutron`. The choice is available for projects where both SDN types are enabled.

    <info>

    
   
    SDN Neutron in VK Cloud is being deprecated and cannot be enabled for new projects. Also, SDN Neutron is not used in the [availability zone](/en/intro/start/concepts/architecture#architecture-az) `PA2`.
   
    

    </info>

1. (Optional) Enable the **Internet access** option to access the VM in the network from the Internet. Internet access is required for VPN, SNAT.
1. (Optional) Enable the **Access to VK Cloud services** option to connect [Shadow port](../../concepts/ips-and-inet#shadow_port) to the network. This option allows you to locate Kubernetes clusters in private networks without internet access. This option is available if the Shadow port is added to the project and internet access is disabled for the network.

   <info>

   

   To connect the Shadow port to your project, contact [technical support](mailto:support@mcs.mail.ru).

   

   </info>

1. Select the [router](../../concepts/router) from the list. If the **Internet access** option is enabled, only routers connected to the [external network](../../concepts/net-types#external_net) will be listed.
1. Specify the [zone](../../../dns/private-dns) for private DNS.
1. By default, the subnet is already created, but you can add more. If you need to add subnets later, skip this step.
8. Click the **Add network** button.

Once a network is created, it will appear in the list of networks.

</tabpanel>
<tabpanel>



1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.

1. Run the command:

   ```console
   openstack network create <NETWORK_NAME>
   ```

</tabpanel>
</tabs>

## Editing network {params[anchor=vnet-net-edit]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), where the net is located.
1. Go to **Virtual networks** → **Networks**.
1. Click on the name of the cloud network.
1. Go to **Network settings**.
1. Make any changes you want.
1. Click the **Save changes** button.

</tabpanel>
<tabpanel>



1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.

1. [Get ID](#vnet-net-view) of the network you want to edit.

1. Familiarize yourself with the command's help.

   ```console
   openstack network set --help
   ```

   Below are just the basic arguments of the command.

1. To apply the necessary settings to the network, run the command:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   
      
   ```console
   openstack network set <NETWORK_ID> \
     --name <NEW_NETWORK_NAME> \
     --dns-domain <NEW_DNS_DOMAIN>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   ```console
   openstack network set <NETWORK_ID> `
     --name <NEW_NETWORK_NAME> `
     --dns-domain <NEW_DNS_DOMAIN>
   ```

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Deleting network {params[anchor=vnet-net-delete]}

<warn>



All the network subnets and ports will be deleted along with the network.

</warn>

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>




1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), where the net is located.
1. Go to **Cloud Networks → Networks**.
1. Delete the net with one of the following ways:

   - Click ![more-icon](/en/assets/more-icon.svg "inline") for the net and select ![trash-icon](/en/assets/trash-icon.svg "inline") **Delete network**.
   - Set the checkbox for the required net, then click ![trash-icon](/en/assets/trash-icon.svg "inline") **Delete** above the table.

1. Confirm the deletion.

</tabpanel>
<tabpanel>



1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.

1. [Get ID](#vnet-net-view) of the network you want to delete.

1. Run the command:

   ```console
   openstack network delete <NETWORK_ID>
   ```

</tabpanel>
</tabs>

## Creating subnet {params[anchor=vnet-net-subnet-add]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), where the net is located.
1. Go to **Virtual networks** → **Networks**.
1. Click on the name of the cloud network.
1. Click the **Add subnet** button.
1. Specify the name of the subnet.
1. Enter the IP address and gateway of the subnet.
1. (Optional) DHCP is enabled by default. The addresses issued by the DHCP server will remain constant. Disabling DHCP will cause the IP addresses issued by the DHCP service to stop being served. This can cause virtual machines to become unavailable. If necessary, disable it.
1. Specify a pool of DHCP IP addresses.
1. (Optional) By default, **Private DNS** is enabled. If it is disabled, specify DNS servers.

   <info>

   
   After creating a subnet, you can change the [private DNS](../../../dns/private-dns) server addresses only by creating a new subnet.

   You can [edit](#vnet-net-view) the addresses of manually specified DNS servers using the OpenStack CLI.
   

   </info>

1. (Optional) Enable **Show Static route field** to specify static routes.
1. Click the **Create** button.

</tabpanel>
<tabpanel>



1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.

1. [Get ID](#vnet-net-view) of the network in which you want to create a subnet.

1. Familiarize yourself with the command's help.

   ```console
   openstack subnet create --help
   ```

   Below are just the basic arguments of the command.

1. Run the command:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   
      
   ```console
   openstack subnet create <SUBNET_NAME> \
     --subnet-range <SUBNET_ADDRESS> \
     --network <NETWORK_ID> \
     --dns-nameserver <DNS_SERVER_ADDRESS> \
     --gateway <GATEWAY_ADDRESS>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   ```console
   openstack subnet create <SUBNET_NAME> `
     --subnet-range <SUBNET_ADDRESS> `
     --network <NETWORK_ID> `
     --dns-nameserver <DNS_SERVER_ADDRESS> `
     --gateway <GATEWAY_ADDRESS>
   ```

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Editing subnet {params[anchor=vnet-net-subnet-edit]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), where the net is located.
1. Go to **Virtual networks** → **Networks**.
1. Click on the name of the cloud network where the subnet is located.
3. Click ![ ](/en/assets/more-icon.svg "inline") for the subnet you want to change and select **Edit subnet**.
4. Make the necessary changes.
5. Click the **Save** button.

</tabpanel>
<tabpanel>



1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.

1. [Get ID](#vnet-net-view) of the subnet you want to edit.

1. To apply (`set`) the necessary settings to a subnet or to cancel them (`unset`):

   1. Familiarize yourself with the commands' help.

      ```console
      openstack subnet set --help
      ```

      ```console
      openstack subnet unset --help
      ```

      Below is an example of editing subnet by changing DHCP pool, DNS server and static route.

      <warn>

      
      Changing DNS settings may cause issues with PaaS services.
      

      </warn>

   1. Run the command:

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      
            
      ```console
      openstack subnet <SET_OR_UNSET> <SUBNET_ID> \
        --allocation-pool start=<INITIAL_IP_ADDRESS_FOR_DHCP>,end=<END_IP_ADDRESS_FOR_DHCP> \
        --dns-nameserver <DNS_SERVER_ADDRESS> \
        --host-route destination=<ROUTE_DESTINATION_NETWORK_ADDRESS>,gateway=<ROUTE_GATEWAY_ADDRESS>
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      
      
      ```console
      openstack subnet <SET_OR_UNSET> <SUBNET_ID> `
        --allocation-pool start=<INITIAL_IP_ADDRESS_FOR_DHCP>,end=<END_IP_ADDRESS_FOR_DHCP> `
        --dns-nameserver <DNS_SERVER_ADDRESS> `
        --host-route destination=<ROUTE_DESTINATION_NETWORK_ADDRESS>,gateway=<ROUTE_GATEWAY_ADDRESS>
      ```

      
      
      </tabpanel>
      </tabs>

      Here:

      - `<SET_OR_UNSET>` — command to apply (`set`) or cancel (`unset`) settings.
      - `<SUBNET_ID>` — ID of the subnet that you want to edit.
      - `<INITIAL_IP_ADDRESS_FOR_DHCP>` — initial IP address of a DHCP pool.
      - `<END_IP_ADDRESS_FOR_DHCP>` — end IP address of a DHCP pool.
      - `<DNS_SERVER_ADDRESS>` — address of a DNS server used by subnet.
      - `<ROUTE_DESTINATION_NETWORK_ADDRESS>` — destination network address in a static route.
      - `<ROUTE_GATEWAY_ADDRESS>` — gateway address in a static route.

</tabpanel>
</tabs>

## Deleting subnet {params[anchor=vnet-net-subnet-delete]}

<warn>



There must be at least one subnet on the cloud network.
Once a subnet is deleted, it cannot be restored.

</warn>

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), where the net is located.
1. Go to **Virtual networks** → **Networks**.
1. Click on the name of the cloud network where the subnet is located.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the subnet you want to delete and select **Delete Subnet**.
1. In the window that opens, click the **Confirm** button.

</tabpanel>
<tabpanel>



1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.

1. [Get ID](#vnet-net-view) of the subnet you want to delete.

1. Run the command:

   ```console
   openstack subnet delete <SUBNET_ID>
   ```

</tabpanel>
</tabs>
