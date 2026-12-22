# Network interface does not appear after port transfer {params[number=1;position=prefix;anchor=vnet-port-transfer-problem]}



<info>


This article was translated with the help of artificial intelligence.

</info>

After the port transfer, the operating system inside the VM does not see the new network interface.

### Solution {params[anchor=vnet-port-transfer-problem-resolve]}

1. Try to renew the DHCP lease.
   ```console
   dhclient -v
   ```

1. [Reboot](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) the virtual machine.