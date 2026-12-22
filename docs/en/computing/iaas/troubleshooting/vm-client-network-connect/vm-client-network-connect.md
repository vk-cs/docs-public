# A VM cannot see the external network {params[number=1;position=prefix;anchor=iaas-vm-client-network-connect]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Issues with connecting a virtual machine to an external network may be related to the lack of network connectivity (VPN) between the virtual network of VK Cloud and the external network.

### Solution {params[anchor=iaas-vm-client-network-connect-decision]}

Create a VPN tunnel between the virtual network of VK Cloud and the external network.

To set up a VPN tunnel between the cloud and a small remote network, use the [instructions](../../../../networks/vnet/how-to-guides/onpremise-connect/vpn-tunnel#vnet-vpn-tunnel). Alternatively, check out other [connection options](../../../../networks/vnet/concepts/onpremise-connect#vnet-onpremise-connect) to remote infrastructure.

The choice of connection option depends on the project's SDN, Internet access from the remote infrastructure, and the fault tolerance requirements for the connection.