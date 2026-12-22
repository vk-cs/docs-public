# VM interface is not configured {params[number=1;position=prefix;anchor=iaas-restored-vm-no-interface]}



<info>


This article was translated with the help of artificial intelligence.

</info>

A VM restored from a backup has no configured interfaces.

### Solution {params[anchor=iaas-restored-vm-no-interface-decision]}

After restoring from a backup, [check and, if necessary, adjust](../../../../computing/iaas/troubleshooting/linux-vm-network#iaas-linux-vm-network-settings-check) the interface settings in the VM operating system. The settings of the VM's internal and external addresses must match the settings in the [management console](https://msk.cloud.vk.ru/app/).

<info>


Use [Floating IP addresses](../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip) for connecting all VMs that must have an external IP. If a VM is deleted or needs to be recreated, the Floating IP address will remain in the project and can be assigned to the restored VM.

</info>