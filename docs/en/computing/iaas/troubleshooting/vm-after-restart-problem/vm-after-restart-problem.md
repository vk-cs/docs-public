# Network lost after VM restart {params[number=1;position=prefix;anchor=iaas-vm-after-restart-problem]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Network access was lost after restarting the virtual machine.

The error can be caused by various reasons.

### Solution {params[anchor=iaas-vm-after-restart-problem-decision]}

[Check](../../../../computing/iaas/how-to-guides/interface-settings-check#iaas-interface-settings-check-access) the network interface settings inside the OS (`netplan` or `ifcfg` configuration files). The interface may not be receiving an IP address via DHCP or the interface name may have changed.

In emergency situations and when there is no network connection to the virtual machine, use the [VNC console](../../../../computing/iaas/instructions/vm/vm-console#iaas-vm-console).