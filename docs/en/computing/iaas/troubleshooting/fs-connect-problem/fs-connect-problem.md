# NFS file storage does not connect to a VM {params[number=1;position=prefix;anchor=iaas-fs-connect-problem]}



<info>


This article was translated with the help of artificial intelligence.

</info>

When connecting file storage (NFS) to a virtual machine, the error `mount.nfs: No route to host` occurs. The file storage and the virtual machine are in the same network.

This problem can occur if DHCP is disabled in the network.

### Solution {params[anchor=iaas-fs-connect-problem-decision]}

1. Make sure that DHCP is enabled in the subnet where the file storage and the virtual machine are located. To do this, [open](../../../../networks/vnet/instructions/net#vnet-net-subnet-edit) the subnet editing page.
1. If DHCP is disabled, enable it and save the changes.
1. Try connecting the file storage to the virtual machine again. If the error persists, contact [technical support](/en/contacts).