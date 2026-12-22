# Cannot bind a floating IP address to a port {params[number=1;position=prefix;anchor=vnet-floating-ip-associate-problem]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The floating IP address is added to the project, but it cannot be bound to an instance port.

Floating IP addresses belong to [external networks](../../concepts/net-types#external_net), for example, `ext-net` or `internet`. To bind a floating IP address to a port, the port must be located in a subnet that is connected to a [router](../../concepts/router#vnet-router-standard), and the router must be connected to the same external network to which the floating IP address belongs.

If the router to which the subnets are connected has no access to an external network, floating IP addresses cannot be bound to objects in these subnets.

## Solution {params[number=1.1;position=prefix;anchor=vnet-floating-ip-associate-problem-resolve]}

1. [Make sure](../../instructions/ports#vnet-ports-view) that the port is located in a subnet connected to the router.
1. [Make sure](../../instructions/router#vnet-router-view) that this router is connected to the external network to which the required floating IP address belongs. If the router has no access to an external network, [edit](../../instructions/router#vnet-router-edit) the router.
