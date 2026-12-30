# Security groups {params[number=1;position=prefix;anchor=vnet-secgroups]}



<info>


This article was translated with the help of artificial intelligence.

</info>

A security group is a set of custom traffic rules that can be assigned to instances ports.

## Viewing list of security groups and information about them {params[number=1.1;position=prefix;anchor=vnet-secgroups-view]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to **Virtual networks** → **Firewall settings**.

A list of security groups will be displayed.

1. Click on the security group name.

A page with detailed information about it will open.

</tabpanel>
<tabpanel>



1. Make sure OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli). Also check that you can sign in the OpenStack CLI.

1. To view the list of security groups, run the command:

```console
open stack security group list
```

1. To view detailed information about a security group, run the command:

```console
openstack security group show <security group ID>
```

1. To view security group rules:

```console
openstack security group rule list --long <security group ID>
```

</tabpanel>
</tabs>

## Creating security group {params[number=1.2;position=prefix;anchor=vnet-secgroups-add]}

<warn>



A security group ID is displayed in not all platform services. Create groups with unique names to make it easy to identify them later.

</warn>

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to **Virtual networks** → **Firewall settings**.
1. Click the **Add** button.
1. Enter a name for the security group.
1. Add a description.
1. Click **Create Group**.

</tabpanel>
<tabpanel>



1. Make sure OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli). Also check that you can sign in the OpenStack CLI.

1. View the security groups in the project:

```console
open stack security group list
```

1. Get information about the security group:

```console
openstack security group show <group ID>
```

1. Create a security group:

```console
openstack security group create --description <group description> <new group name>
```

</tabpanel>
</tabs>

## Editing name and description of security group {params[number=1.3;position=prefix;anchor=vnet-secgroups-edit]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to **Virtual networks** → **Firewall settings**.
1. Click on the security group name.

A page with detailed information about it will open.

1. Click the pencil icon next to the security group name.

Edit the name and (if necessary) the description of the security group.

1. Click the **Save** button.

</tabpanel>
<tabpanel>



1. Make sure OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli). Also check that you can sign in the OpenStack CLI.

1. To change the description and name of a security group, run the command:

```console
openstack security group set --description <description> --name <name> <group ID>
```

</tabpanel>
</tabs>

## Adding rule {params[number=1.4;position=prefix;anchor=vnet-secgroups-add-rule]}

A security group rule is a set of parameters that define the conditions for traffic to pass through. Rules are combined into groups, which in turn apply to instance ports.

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to **Virtual networks** → **Firewall settings**.
1. Click on the security group name.
1. In the **Incoming traffic** and **Outgoing traffic** section , click **+ Add rule**.
1. Select the type of traffic (SSH, HTTP, HTTPS, etc.). When you select some types, the remaining rule parameters will be pre-configured or unavailable.
1. Select the required protocol.
1. Specify the port through which traffic will be allowed.
1. In the **Remote address** section, specify the address for which the selected type of traffic will be allowed:

   <tabs>
   <tablist>
   <tab>All IP addresses</tab>
   <tab>IP-address range</tab>
   <tab>Security group</tab>
   </tablist>
   <tabpanel>
   
   
   
   The rule will allow traffic for all IP addresses.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
      
   The rule will allow traffic only for the specified IP address:

      1. In the box that appears, enter the IP address of the node or subnet with a mask in the `0.0.0.0/0` format.
      1. (Optional) To allow traffic for your device, click **Use my IP**.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
      
   The rule will allow traffic exchange with nodes that have the specified security group assigned.

   In the box that appears, select the security group.

   
   
   </tabpanel>
   </tabs>
   
1. (Optional) Click **Add description** and in the box that appears, describe the new rule.
1. Click **Save rule**.

</tabpanel>
<tabpanel>



1. Make sure OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli). Also check that you can sign in the OpenStack CLI.

1. View the list of group rules:

```console
openstack security group rule list --long <group ID>
```

1. Create a rule:

```console
openstack security group rule create <arguments> <security group ID>
```

Available arguments for the rule creation command:

- `--remote-ip` - specifies the address from which connections can be made (in CIDR format).
- `--remote-group` - specifies a group whose instances can be a source of traffic.
- `--dst-port` - destination port, required for TCP and UDP protocols.
- `--protocol` - protocol, it is possible to specify the name, number or permission of all protocols (any).
- `--description` is an arbitrary description.
- `--icmp-type` — ICMP type.
- `--icmp-code` — ICMP code.
- `--ingress` - apply the rule for incoming traffic.
- `--egress` - apply the rule for outgoing traffic.
- `--ethertype` - EtherType value (IPv4, IPv6).

</tabpanel>
</tabs>

## Deleting rule {params[number=1.5;position=prefix;anchor=vnet-secgroups-delete-rule]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to **Virtual networks** → **Firewall settings**.
1. Click on the security group name.
1. Click the trash icon in the line with the required rule.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the rule you want to delete and select **Delete** button.
1. Press the **Confirm** button.

</tabpanel>
<tabpanel>



1. Make sure OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli). Also check that you can sign in the OpenStack CLI.

1. To view detailed information for a rule, run the command:

```console
openstack security group rule show <rule ID>
```

1. To delete a rule, run the command:

```console
openstack security group rule delete <rule ID>
```

</tabpanel>
</tabs>

## Assigning rule group to instance {params[number=1.6;position=prefix;anchor=vnet-secgroups-instance-add-sg]}

To apply a rule set to a virtual machine, the security group that contains the rule set must be applied to the virtual machine.

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to **Virtual networks** → **Firewall settings**.
1. Click on the security group name.
1. In the **Virtual machines with rule group** section , click **Add virtual machine**.
1. Select the instances to which the group will be added.
1. Click **Add Rule Group**.

</tabpanel>
<tabpanel>



1. Make sure OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli). Also check that you can sign in the OpenStack CLI.

1. Run the command:

```console
openstack server add security group <instance ID> <security group ID>
```

</tabpanel>
</tabs>

## Assigning a security group to a port {params[number=1.7;position=prefix;anchor=vnet-secgroups-port-set-sg]}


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


## Detaching group from instance {params[number=1.8;position=prefix;anchor=vnet-secgroups-instance-remove-sg]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to **Virtual networks** → **Firewall settings**.
1. Click on the security group name.
1. In the **Virtual Machines with Rule Group** section , hover your mouse over the instance row.
1. Click the trash can icon.
1. Press the **Confirm** button.

</tabpanel>
<tabpanel>



1. Make sure OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli). Also check that you can sign in the OpenStack CLI.

1. Run the command:

```console
openstack server remove security group <instance ID> <security group ID>
```

</tabpanel>
</tabs>

## Unassigning a security group from a port {params[number=1.9;position=prefix;anchor=vnet-secgroups-port-unset-sg]}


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


## Deleting security group {params[number=1.10;position=prefix;anchor=vnet-secgroups-delete]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



<warn>



A group cannot be removed as long as there are ports that use this group. Also, the `default` security group and other preset groups cannot be removed.

</warn>

This is a group operation: if necessary, you can delete several security groups at once by selecting them using the checkboxes.

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. Select a project.
1. Go to **Virtual networks** → **Firewall settings**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the security group you want to delete and select **Delete** button.

</tabpanel>
<tabpanel>



1. Make sure OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli). Also check that you can sign in the OpenStack CLI.

1. Run the command:

```console
openstack security group delete <security group ID>
```

</tabpanel>
</tabs>
