# Cloud Network: create a virtual network and configure a security group {params[number=1;position=prefix;anchor=onboarding-create-network]}



<info>


This article was translated with the help of artificial intelligence.

</info>

[Cloud Network](/en/networks/vnet) is a group of services for managing network connectivity in VK Cloud. These services enable data exchange between resources connected to a virtual network.

Similar to physical local networks, a virtual network has its own subnets — IP address ranges. When connecting to a virtual network, each cloud resource receives its own IP address and can exchange traffic both within its subnet and between different subnets of the same network.

Start working with Cloud Network in any convenient way:

- Use the [guide](#onboarding-create-network-guide) to create your own virtual network with several virtual machines and configure traffic rules.
- Take the [free training course](#onboarding-create-network-course) to get familiar with the service capabilities.

## Create and configure a virtual network with VMs {params[number=1.1;position=prefix;anchor=onboarding-create-network-guide]}

After completing all the steps of this guide, you will:

1. [Create](#includes-create-network-network-create) a virtual network with and without internet access.
1. [Create](#includes-create-network-vms-create) virtual machines with different options for connecting to networks.
1. [Create](#includes-create-network-sg-create) a security group in which you will configure rules for managing traffic.
1. [Create](#includes-create-network-sg-assign) a security group for VMs to allow traffic transmission.
1. [Check](#includes-create-network-connection-check) network connectivity between VMs.
1. [Check](#includes-create-network-internet-check) internet access.
1. [Check](#includes-create-network-ssh-check) connection to VMs via SSH.


### 1. Create networks and subnets {params[number=1.1.1;position=prefix;anchor=includes-create-network-network-create]}

1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. Go to **Virtual networks** → **Networks**.
1. Create a network with internet access:

   1. Click the **Create** button.
   1. Set the network name: `test-network`.
   1. Select [SDN](/en/networks/vnet/concepts/sdn): `Sprut` (default). The setting is unavailable if only one SDN is connected to the project.
   1. Enable the **Internet access** option.
   1. From the **Router** list, select `Create new`.
   1. Click the **Add network** button.

1. Create a network without internet access:

   1. Click the **Create** button.
   1. Set the network name: `test-network-2`.
   1. Select [SDN](/en/networks/vnet/concepts/sdn): `Sprut` (default). The setting is unavailable if only one SDN is connected to the project.
   1. Disable the **Internet access** option.
   1. From the **Router** list, select `Create new`.
   1. Click the **Add network** button.

### 2. Create several virtual machines {params[number=1.1.2;position=prefix;anchor=includes-create-network-vms-create]}

Create one VM with internet access and three VMs without internet access.

<tabs>
<tablist>
<tab>test-vm1</tab>
<tab>test-vm2</tab>
<tab>test-vm3</tab>
<tab>test-vm4</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. Go to **Cloud Computing** → **Virtual machines**.
1. Click the **Add** button.
1. In the **Configuration** block, set the VM parameters that match your requirements.
1. Fill in the **General information** block:

   - **Virtual machine name**: `test-vm1`.
   - Leave the other parameters unchanged.

1. In the **Disk size and speed** block, select the appropriate disk type and specify its size.
1. In the **Network and firewall settings** block, set the following parameters:

   - **Network**: `External network (internet)`.
   - **Virtual machine key**: `Create a new key`.
   - **Firewall settings**: add the `default`, `ssh` security groups.
   - Leave the other settings unchanged.

1. Click the **Next step** button.
1. In the **Backup** block, disable backup.
1. Click the **Create** button.

</tabpanel>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. Go to **Cloud Computing** → **Virtual machines**.
1. Click the **Add** button.
1. In the **Configuration** block, set the VM parameters that match your requirements.
1. Fill in the **General information** block:

   - **Virtual machine name**: `test-vm2`.
   - Leave the other parameters unchanged.

1. In the **Disk size and speed** block, select the appropriate disk type and specify its size.
1. In the **Network and firewall settings** block, set the following parameters:

   - **Network**: `test-network`.
   - **Virtual machine key**: `Create a new key`.
   - **Firewall settings**: add the `default`, `ssh` security groups.
   - **Assign external IP**: enable the option.

1. Click the **Next step** button.
1. In the **Backup** block, disable backup.
1. Click the **Create** button.

</tabpanel>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. Go to **Cloud Computing** → **Virtual machines**.
1. Click the **Add** button.
1. In the **Configuration** block, set the VM parameters that match your requirements.
1. Fill in the **General information** block:

   - **Virtual machine name**: `test-vm3`.
   - Leave the other parameters unchanged.

1. In the **Disk size and speed** block, select the appropriate disk type and specify its size.
1. In the **Network and firewall settings** block, set the following parameters:

   - **Network**: `test-network`.
   - **Virtual machine key**: `Create a new key`.
   - **Firewall settings**: add the `default`, `ssh` security groups.
   - **Assign external IP**: disable the option.

1. Click the **Next step** button.
1. In the **Backup** block, disable backup.
1. Click the **Create** button.

</tabpanel>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. Go to **Cloud Computing** → **Virtual machines**.
1. Click the **Add** button.
1. In the **Configuration** block, set the VM parameters that match your requirements.
1. Fill in the **General information** block:

   - **Virtual machine name**: `test-vm2`.
   - Leave the other parameters unchanged.

1. In the **Disk size and speed** block, select the appropriate disk type and specify its size.
1. In the **Network and firewall settings** block, set the following parameters:

   - **Network**: `test-network-2`.
   - **Virtual machine key**: `Create a new key`.
   - **Firewall settings**: add the `default`, `ssh` security groups.
   - **Assign external IP**: enable the option.

1. Click the **Next step** button.
1. In the **Backup** block, disable backup.
1. Click the **Create** button.

</tabpanel>
</tabs>

Creating the virtual machines may take some time, after which they will appear in the list. The SSH keys of the virtual machines will be downloaded to your computer.

### 3. Create a security group {params[number=1.1.3;position=prefix;anchor=includes-create-network-sg-create]}

1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. Go to **Virtual networks** → **Firewall settings**.
1. Click the **Add** button.
1. Set the rule group name: `test-icmp`.
1. Select [SDN](/en/networks/vnet/concepts/sdn): `Sprut` (default). The setting is unavailable if only one SDN is connected to the project.
1. Click the **Create group** button.
1. In the **Inbound traffic** block, create rules to manage traffic:

   1. Click **Add rule**.
   1. Select type: `ICMP`.
   1. Select remote address: `All IP addresses`.

1. Click the **Save rule** button.
1. In the **Outbound traffic** block, create rules to manage traffic:

   1. Click **Add rule**.
   1. Select type: `ICMP`.
   1. Select remote address: `All IP addresses`.

1. Click the **Save rule** button.

### 4. Assign the security group {params[number=1.1.4;position=prefix;anchor=includes-create-network-sg-assign]}

To send and receive traffic, assign a security group to the VM. Apply the following settings to the previously created VMs:

1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. Go to **Cloud Computing** → **Virtual machines**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the virtual machine and select **Firewall settings**.
1. Find the previously created security group in the list.
1. Click **Apply** in the row with the security group.
1. Click the **Confirm** button.

<info>


Assigning security groups guarantees ICMP connectivity between the created VMs. Network connectivity will work even if one of the VMs in the assigned security group does not have a Floating IP address.

</info>

### 5. Check network connectivity between VMs {params[number=1.1.5;position=prefix;anchor=includes-create-network-connection-check]}

1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. Go to **Cloud Computing** → **Virtual machines**.
1. For each VM in the `internet` and `test-network` networks, perform the following actions:

   <tabs>
   <tablist>
   <tab>test-vm1</tab>
   <tab>test-vm2</tab>
   <tab>test-vm3</tab>
   </tablist>
   <tabpanel>
   
   

   1. Open the `test-vm1` VM page by clicking its name in the list.
   1. Go to the **Console** tab.
   1. Log in to the VM.
   1. Run the `ping <TEST_VM2_VM_IP_ADDRESS>` command. Make sure that the packets arrive successfully.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Open the `test-vm2` VM page by clicking its name in the list.
   1. Go to the **Console** tab.
   1. Log in to the VM.
   1. Run the `ping <TEST_VM3_VM_IP_ADDRESS>` command. Make sure that the packets arrive successfully.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Open the `test-vm3` VM page by clicking its name in the list.
   1. Go to the **Console** tab.
   1. Log in to the VM.
   1. Run the `ping <TEST_VM2_VM_IP_ADDRESS>` command. Make sure that the packets arrive successfully.

   
   
   </tabpanel>
   </tabs>

### 6. Check internet access {params[number=1.1.6;position=prefix;anchor=includes-create-network-internet-check]}

1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. Go to **Cloud Computing** → **Virtual machines**.
1. Open the `test-vm4` VM page by clicking its name in the list.
1. Go to the **Console** tab.
1. Log in to the VM.
1. Ping an external resource on the internet using the command:

   ```console
   ping cloud.vk.com
   ```

   There is no internet connection, so packet exchange does not occur.

1. Go to **Virtual networks** → **Routers**.
1. Find the router with the `test-network-2` network and click its name.
1. Click the **Edit router** button.
1. In the window that opens, enable the **External network connection** option.
1. Click the **Save** button.
1. Return to the `test-vm4` VM page.
1. Go to **Cloud Computing** → **Virtual machines**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for `test-vm4` and select **Reboot**.
1. Open the `test-vm4` VM page by clicking its name in the list.
1. Go to the **Console** tab.
1. Log in to the VM.
1. Ping an external resource on the internet using the command:

   ```console
   ping cloud.vk.com
   ```

   The internet connection works correctly, so packet exchange occurs.

### 7. Connect to the VM via SSH {params[number=1.1.7;position=prefix;anchor=includes-create-network-ssh-check]}

1. Open the terminal.
1. Go to the directory where the SSH keys for connecting to the created VMs were saved.
1. Make the key accessible only to the current user:

   ```console
   chmod 400 <PATH_TO_TEST_VM2_VM_KEY>
   ```

1. Connect to the `test-vm2` VM via the SSH protocol:

   ```console
   ssh -i <PATH_TO_KEY> <USERNAME>@<FLOATING_IP>
   ```

   Make sure there are no connection errors.

### Delete unused resources {params[number=1.1.8;position=prefix;anchor=includes-create-network-delete]}

Running VMs consume computing resources. If you no longer need them:

- [delete](/en/computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete) the created VMs;
- [delete](/en/networks/vnet/instructions/net#vnet-net-delete) the `test-network` and `test-network-2` networks.


## Training course {params[number=1.2;position=prefix;anchor=onboarding-create-network-course]}

Take the [free training course](https://cloud.vk.ru/cloud-native-courses/advanced/virtualnye-seti-i-marshrutizaciya/).

The theoretical part of the course explains how virtual networks, routers, and network access control systems work. In the practical part, you will create your own virtual network with a subnet, verify the resulting network topology in an interactive editor, and also get acquainted with routers and security groups in the VK Cloud management console.

## FAQ {params[number=1.3;position=prefix;anchor=onboarding-create-network-faq]}

<details>
<summary>Which subnet address should you choose?</summary>


Choose IP address ranges for private networks:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Range per [RFC 1918](http://www.faqs.org/rfcs/rfc1918.html)</th>
<th class="tableblock halign-left valign-top">Example subnet address</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">10.0.0.0 - 10.255.255.255 (10.0.0.0/8)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10.0.2.0/24</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">172.16.0.0 - 172.31.255.255 (172.16.0.0/12)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">172.31.0.0/16</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">192.168.0.0 - 192.168.255.255 (192.168.0.0/16)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">192.168.199.0/24</p></td>
</tr>
</tbody>
</table>

Recommendations:

- The standard choice for a new subnet: 10.0.2.0/24 or 192.168.1.0/24. The /24 mask provides 254 addresses for the subnet — this is enough for most tasks.
- Do not use reserved addresses in a subnet. The first subnet address is reserved for the gateway, and if DHCP is enabled for the subnet, two DHCP servers are placed in it, occupying the first two addresses from the [DHCP address pool](../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-network-addressing).
- Do not overlap address ranges with On-Premise infrastructure if you plan to set up a VPN connection.
</details>

<details>
<summary>How to connect multiple virtual machines to each other?</summary>


To connect one VK Cloud virtual machine to another, ensure network connectivity between their subnets.

- Virtual machines in the same subnet can exchange traffic without additional configuration.
- Virtual machines in different subnets cannot exchange traffic by default. Network connectivity needs to be configured using a [standard router](../../../../networks/vnet/concepts/router#vnet-router-standard).

In both cases, [security groups](../../../../networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-secgroups) must allow traffic between virtual machines.
</details>

<details>
<summary>How to connect a domain?</summary>


Configure the appropriate option:

- [Public DNS](/en/networks/dns/instructions/publicdns) for public domains accessible from the internet.
- [Private DNS](../../../../networks/dns/instructions/private-dns#dns-private-dns) for domains accessible only within VK Cloud.

For A records to appear in the DNS zone automatically, enable the **Bind a domain to the external IP** option when creating virtual machines.
</details>

<details>
<summary>How does network management work?</summary>


VK Cloud uses a proprietary SDN (Software-Defined Networking) — [Sprut](../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut). It is connected automatically for all new projects.

For projects created before the introduction of [Sprut](../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut), the previous generation SDN is installed — [Neutron](../../../../networks/vnet/concepts/sdn#vnet-sdn-neutron). You can [check](../../../../tools-for-using-services/account/instructions/project-settings/manage#project-sdn-view) the current SDN in the cloud project settings.
</details>

<details>
<summary>How to configure the distribution of incoming traffic between servers?</summary>


Traffic distribution is performed by [load balancers](../../../../networks/balancing/concepts/about#balancing-load-balancer). Without using them, the entire incoming data stream is directed to a single server.
</details>

<details>
<summary>How to organize a VPN connection to the VK Cloud cloud infrastructure?</summary>


You can [manage](../../../../networks/vnet/instructions/vpn#vnet-vpn) VPN tunnels via the management console or OpenStack CLI.

[More about options for connecting to remote infrastructure](../../../../networks/vnet/concepts/onpremise-connect#vnet-onpremise-connect).
</details>

<details>
<summary>What is billed in the Cloud Network service?</summary>


[Public IP addresses and load balancers are billed](../../../../networks/vnet/tariffication#vnet-tariffication). Delete these resources as soon as they are no longer needed.
</details>