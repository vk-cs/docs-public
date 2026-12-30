# VM is not created {params[number=1;position=prefix;anchor=iaas-vm-create-problem]}



<info>


This article was translated with the help of artificial intelligence.

</info>

An error occurs during the virtual machine creation process in the management console.

### Solution {params[anchor=iaas-vm-create-problem-decision]}

When creating a VM, pay attention to the pop-up window in the upper right corner of the VK Cloud management console. It displays an error message. Analyze the error description.

<details>
<summary>Internet connection issue</summary>


1. Clear the browser cache.
1. Disable VPN and extensions (ad blockers).
1. Try using incognito mode. If the error persists, contact [technical support](/en/contacts).
</details>

<details>
<summary>The VM creation button is inactive or unresponsive</summary>


1. Try clearing the browser cache or using incognito mode.
1. Make sure the selected parameters (VM category, disk type) match the available project quotas.
</details>

<details>
<summary>Hypervisor connection issue with the data storage system</summary>


This is an infrastructure failure.

1. Force [restart](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-restart) the VM after some time.
2. If the error persists, contact [technical support](/en/contacts).
</details>

<details>
<summary>Network packets do not reach the server</summary>


1. [Check](../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-view) whether a Floating IP address is assigned to the VM.
1. [Check](../../../../networks/vnet/instructions/secgroups#vnet-secgroups-view) whether incoming traffic on port `22` is allowed in the security groups.
1. [Check](../../../../computing/iaas/troubleshooting/linux-vm-network#iaas-linux-vm-network-flavor-check) whether the connection is blocked by a local firewall or provider.
   
</details>

If the error cannot be fixed or the message does not appear although the creation wizard reports an error, contact [technical support](/en/contacts).