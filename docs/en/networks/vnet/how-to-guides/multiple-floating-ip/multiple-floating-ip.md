# Attaching multiple Floating IP addresses to a single VM {params[number=1;position=prefix;anchor=vnet-multiple-floating-ip]}



<info>


This article was translated with the help of artificial intelligence.

</info>

By default, when a VM is created, it is assigned one internal IP address. One Floating IP address can be attached to it. To attach multiple Floating IP addresses to a single VM, you need to create additional ports in the subnet, attach them to the VM, and bind a Floating IP address to each port.

## Preparation steps {params[number=1.1;position=prefix;anchor=vnet-multiple-floating-ip-prep]}

1. Make sure the OpenStack client is [installed](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), and [authenticate](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. Select or [create](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create) a virtual machine in your VK Cloud project.
1. [Connect](../../../../computing/iaas/instructions/vm/vm-add-net#iaas-vm-add-net-connect) the virtual machine to a network. Write down the network and subnet IDs.
1. [Add](../../instructions/ip/floating-ip#vnet-floating-ip-add) the required number of Floating IP addresses to the project.

## 1. Create additional ports {params[number=1.2;position=prefix;anchor=vnet-multiple-floating-ip-add-port]}

1. For each additional Floating IP address, [add a port](../../instructions/ports#vnet-ports-add) to the virtual machine subnet.

1. Make sure the ports are created:

   ```console
   openstack port list --network <NETWORK_NAME_OR_ID>
   ```

## 2. Attach the ports to the VM {params[number=1.3;position=prefix;anchor=vnet-multiple-floating-ip-connect-port]}

1. Attach the created ports to the VM:

   ```console
   openstack server add port <VM_ID> <PORT_ID>
   ```

1. Make sure the ports are successfully attached to the VM:

   ```console
   openstack port list --server <VM_ID>
   ```

## 3. Bind the Floating IP addresses to the VM ports {params[number=1.4;position=prefix;anchor=vnet-multiple-floating-ip-connect-fip]}

1. [Bind](../../instructions/ip/floating-ip#vnet-floating-ip-associate) each free Floating IP address to the corresponding VM port.

1. Make sure the Floating IP addresses are successfully bound to the ports:

   ```console
   openstack floating ip list
   ```

## 4. Configure the network interfaces on the VM {params[number=1.5;position=prefix;anchor=vnet-multiple-floating-ip-interface]}

After the ports are added, additional network interfaces will appear on the VM.

For each new port, [check and configure the network interface](../../../../computing/iaas/how-to-guides/interface-settings-check#iaas-interface-settings-check) inside the VM operating system.

## 5. Configure routing {params[number=1.6;position=prefix;anchor=vnet-multiple-floating-ip-routing]}

By default, all outgoing packets are sent through the primary VM interface. Because of this, responses to requests received through the additional interfaces go out through the primary interface, and the Floating IP addresses bound to them do not work.

To make each interface use its own route, configure routing rules (policy routing). For each interface, create a routing table and a rule that routes packets from the IP address of that interface through its gateway.

Below are examples for the `eth1` interface with the internal IP address `10.0.1.97/24` and gateway `10.0.1.1`.

<tabs>
<tablist>
<tab>Ubuntu/Debian</tab>
<tab>RHEL</tab>
<tab>Windows</tab>
</tablist>
<tabpanel>



1. Add the `routes` and `routing-policy` parameters to the `/etc/netplan/50-cloud-init.yaml` file for each additional interface.

   Example:

   ```yaml
   network:
     version: 2
     ethernets:
       eth0:
         dhcp4: true
       eth1:
         dhcp4: true
         routes:
           - to: 0.0.0.0/0
             via: 10.0.1.1
             table: 101
         routing-policy:
           - from: 10.0.1.97/32
             table: 101
   ```

   For each subsequent interface, use the next table number (102, 103, etc.) and specify the corresponding IP address and gateway.

1. Apply the settings:

   ```console
   sudo netplan apply
   ```

</tabpanel>
<tabpanel>



1. Create a `/etc/sysconfig/network-scripts/route-<INTERFACE_NAME>` file for each additional interface.

   Example:

   ```ini
   0.0.0.0/0 via 10.0.1.1 dev eth1 table 101
   ```

1. Create a `/etc/sysconfig/network-scripts/rule-<INTERFACE_NAME>` file for each additional interface:

   Example:

   ```ini
   from 10.0.1.97/32 table 101
   ```

1. Restart the network:

   ```console
   sudo systemctl restart network
   ```

</tabpanel>
<tabpanel>



1. Get the interface numbers:

   ```powershell
   Get-NetAdapter | Format-Table Name, InterfaceIndex
   ```

1. For each additional adapter, add a route specifying the gateway and the interface number:

   Example:

   ```powershell
   route add 0.0.0.0 mask 0.0.0.0 10.0.1.1 metric 101 if <INTERFACE_NUMBER>
   ```

</tabpanel>
</tabs>

## 6. Verify the availability of the Floating IP addresses {params[number=1.7;position=prefix;anchor=vnet-multiple-floating-ip-verify]}

1. Make sure each Floating IP address is accessible from the outside. Run the check from your computer:

   ```console
   ping <FLOATING_IP_1>
   ping <FLOATING_IP_2>
   ```

1. [Connect to the VM](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect).

1. Make sure each interface has an internal IP address from the subnet:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   ip addr show
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```powershell
   Get-NetIPAddress -AddressFamily IPv4 | Format-Table InterfaceAlias, IPAddress
   ```
   
   
   </tabpanel>
   </tabs>

1. Check the connectivity between the Floating IP address and the internal IP address:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   curl --interface <INTERFACE_NAME> ifconfig.me
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```powershell
   curl.exe --interface <INTERFACE_NAME> ifconfig.me
   ```
   
   
   </tabpanel>
   </tabs>

   The command will return the Floating IP address bound to that interface.

1. Make sure the routing rules are applied:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   ip rule list
   ip route show table <TABLE_NUMBER>
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```powershell
   route print
   ```
   
   
   </tabpanel>
   </tabs>