# Ports {params[number=1;position=prefix;anchor=vnet-ports]}



<info>


This article was translated with the help of artificial intelligence.

</info>

You can manage OpenStack ports: view ports, add, edit and delete them.

<warn>



- All of the following operations are not available on the external network.
- You cannot manage `SNAT` device ports.

</warn>

## Viewing a list of ports and port information {params[number=1.1;position=prefix;anchor=vnet-ports-view]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to **Virtual networks** → **Networks**.
1. Click the name of the necessary network, then the name of the necessary subnet.
1. Navigate to the **Ports** tab.

   A list of ports will be displayed.

1. Click the name of the necessary port.

   Its information will be displayed.

</tabpanel>
<tabpanel>



1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. To see a list of all ports, run the command:

   ```console
   openstack port list
   ```

1. To see a list of all ports on a subnet:

   1. Run the command to get subnet IDs and names:

      ```console
      openstack subnet list
      ```

   1. Run the command:

      ```console
      openstack port list --fixed-ip subnet=<name or ID of the subnet>
      ```

1. To see detailed port information, run the command with the port ID or name obtained earlier:

   ```console
   openstack port show <name or ID of the port>
   ```

Use one of the commands to get detailed information about the supported parameters:

```console
openstack port list --help
```

```console
openstack subnet list --help
```

```console
openstack port show --help
```

</tabpanel>
</tabs>

## Adding a port {params[number=1.2;position=prefix;anchor=vnet-ports-add]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to **Virtual networks** → **Networks**.
1. Click the name of the necessary network, then the name of the necessary subnet.
1. Navigate to the **Ports** tab.
1. Click the **Add port** button.
1. Set the port parameters:

   - port name,
   - (optional) DNS name of the port,
   - IP address of the port.

1. Click the **Create port** button.

</tabpanel>
<tabpanel>



1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. Run the command:

   ```console
   openstack port create <port name> --network <network name or ID> --fixed-ip subnet=<network name or ID>,ip-address=<port IP address>
   ```

For detailed information on supported parameters, run the command:

```console
openstack port create --help
```

</tabpanel>
</tabs>

## Enabling and disabling a port {params[number=1.3;position=prefix;anchor=vnet-ports-on-off]}

### Enabling a port {params[number=1.3.1;position=prefix;anchor=vnet-ports-on]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



This is a group operation: you can enable multiple disabled ports at once, if necessary, by selecting them using the checkboxes.

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to **Virtual networks** → **Networks**.
1. Click the name of the necessary network, then the name of the necessary subnet.
1. Navigate to the **Ports** tab.
1. Enable the port in one of the following ways:

   - Using the checkboxes:

     1. Select the necessary port using the checkbox.
     1. Click the **Enable port** button.
     1. Confirm the operation.

   - Using the menu:

     1. Click ![ ](/en/assets/more-icon.svg "inline") for the required port and select **Enable port**.
     1. Confirm the operation.

</tabpanel>
<tabpanel>



1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. [Get the name or ID](#vnet-ports-view) of the necessary port.

1. Run the command:

   ```console
   openstack port set <name or ID  of the port> --enable
   ```

For detailed information on supported parameters, run the command:

```console
openstack port set --help
```

</tabpanel>
</tabs>

### Disabling a port {params[number=1.3.2;position=prefix;anchor=vnet-ports-off]}

A disabled port does not allow any traffic to pass through.

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



This is a group operation: you can disable multiple enabled ports at once, if necessary, by selecting them using the checkboxes.

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to **Virtual networks** → **Networks**.
1. Click the name of the necessary network, then the name of the necessary subnet.
1. Navigate to the **Ports** tab.
1. Disable the port in one of the following ways:

   - Using the checkboxes:

     1. Select the necessary port using the checkbox.
     1. Click the **Disable port** button.
     1. Confirm the operation.

   - Using the menu:

     1. Click ![ ](/en/assets/more-icon.svg "inline") for the required port and select **Disable port**.
     1. Confirm the operation.

</tabpanel>
<tabpanel>



1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. [Get the name or ID](#vnet-ports-view) of the necessary port.

1. Run the command:

   ```console
   openstack port set <name or ID of the port> --disable
   ```

For detailed information on supported parameters, run the command:

```console
openstack port set --help
```

</tabpanel>
</tabs>

## Editing a port {params[number=1.4;position=prefix;anchor=vnet-ports-edit]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to **Virtual networks** → **Networks**.
1. Click the name of the necessary network, then the name of the necessary subnet.
1. Navigate to the **Ports** tab.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required port and select **Edit**.
1. Set the parameters of the port:

   - port name,
   - DNS name of the port,
   - IP address of the port.

1. Click the **Save changes** button.

</tabpanel>
<tabpanel>



1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. [Get the name or ID](#vnet-ports-view) of the necessary port.

1. Change the parameters of the port:

   - Port name:

     ```console
     openstack port set <name or ID of the port> --name <new name>
     ```

   - DNS name of the port:

     ```console
     openstack port set <name or ID of the port> --dns-name <new domain name>
     ```

   - IP address of the port:

     ```console
     openstack port set <name or ID of the port> --no-fixed-ip --fixed-ip subnet=<name or ID of the subnet>,ip-address=<new port IP address>
     ```

For detailed information on supported parameters, run the command:

```console
openstack port set --help
```

</tabpanel>
</tabs>

## Configuring security groups for a port {params[number=1.5;position=prefix;anchor=vnet-ports-sg-manage]}

### Assigning a security group to a port {params[number=1.5.1;position=prefix;anchor=vnet-ports-sg-set]}


<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Make sure the OpenStack client [is installed](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), and [authenticate](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. [Get the name or ID](../../../../networks/vnet/instructions/ports#vnet-ports-view) of the desired port.
1. [Get the name or ID](../../../../networks/vnet/instructions/secgroups#vnet-secgroups-view) of the desired security group.
1. Assign the security group to the port:

   ```console
   openstack port set --security-group <GROUP_NAME_OR_ID> <PORT_NAME_OR_ID>
   ```

</tabpanel>
</tabs>


### Unassigning a security group from a port {params[number=1.5.2;position=prefix;anchor=vnet-ports-sg-unset]}


<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Make sure the OpenStack client [is installed](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), and [authenticate](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. [Get the name or ID](../../../../networks/vnet/instructions/ports#vnet-ports-view) of the desired port.
1. [Get the name or ID](../../../../networks/vnet/instructions/secgroups#vnet-secgroups-view) of the desired security group.
1. Detach from the port:

   <tabs>
   <tablist>
   <tab>One security group</tab>
   <tab>All security groups</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack port unset --security-group <GROUP_NAME_OR_ID> <PORT_NAME_OR_ID>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack port set --no-security-group <PORT_NAME_OR_ID>
   ```

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>


## Configuring IP Source Guard for a port {params[number=1.6;position=prefix;anchor=vnet-ports-ip-source-guard-manage]}

This mechanism allows only traffic for which the source IP address is in the `allowed-address` list to be allowed to leave the port.

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. [Get the name or ID](#vnet-ports-view) of the necessary port.

1. To add a single source IP address, run the command:

   ```console
   openstack port set <name or ID of the port> --allowed-address ip-address=<IP-address>
   ```

   If you need to add more IP addresses, repeat this command for each of them.

1. To remove a single source IP address, run the command:

   ```console
   openstack port unset <name or ID of the port> --allowed-address ip-address=<IP address>,mac-address=<mac-address>
   ```

   If you need to remove more than one IP address, repeat this command for each of them.

For detailed information on supported parameters, run one of the commands:

```console
openstack port set --help
```

```console
openstack port unset --help
```

</tabpanel>
</tabs>

## Deleting a port {params[number=1.7;position=prefix;anchor=vnet-ports-delete]}

<info>



It is not possible to delete a port if it is in use by the router.

</info>

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



This is a group operation: you can delete multiple ports at once, if necessary, by selecting them using the checkboxes.

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to **Virtual networks** → **Networks**.
1. Click the name of the necessary network, then the name of the necessary subnet.
1. Navigate to the **Ports** tab.
1. Delete the port in one of the following ways:

   - Using the checkboxes:

     1. Select the necessary port using the checkbox.
     1. Click the **Delete port** button.
     1. Confirm the operation.

   - Using the menu:

     1. Click ![ ](/en/assets/more-icon.svg "inline") for the required port and select **Delete port**.
     1. Confirm the operation.

</tabpanel>
<tabpanel>



1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. [Get the name or ID](#vnet-ports-view) of the necessary port.

1. Run the command:

   ```console
   openstack port delete <name or ID of the port>
   ```

For detailed information on supported parameters, run the command:

```console
openstack port delete --help
```

</tabpanel>
</tabs>
