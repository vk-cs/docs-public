# Port binding error {params[number=1;position=prefix;anchor=vnet-port-still-in-use]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The `Port is still in use` error means that the port is still bound to a deleted VM or another resource.

### Solution {params[anchor=vnet-port-still-in-use-resolve]}

1. [Delete](../../../../networks/vnet/instructions/ports#vnet-ports-delete) the port manually.
1. If the port cannot be deleted, it may be used by a Floating IP address. [Disassociate](../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-disassociate) it before deleting the port.

If the problem persists, contact [technical support](/en/contacts).