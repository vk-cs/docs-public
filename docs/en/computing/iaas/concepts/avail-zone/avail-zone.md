# Availability zones {params[number=1;position=prefix;anchor=iaas-avail-zone]}



<info>


This article was translated with the help of artificial intelligence.

</info>

An availability zone is one or more data centers (DCs) in which cloud infrastructure components can be hosted.

Each zone is isolated from failures in other availability zones. Placing virtual resources in multiple zones ensures fault tolerance and reduces the likelihood of data loss.

VK Cloud distributes the following virtual resources across [supported availability zones](../../../../start/concepts/architecture#architecture-az):

- virtual machines;
- disks: they are placed in network block storage and automatically replicated within their availability zone,
- load balancers.

There are resources that have no availability zones, for example, a VK Object Storage bucket or a virtual network. For projects in the Moscow region, these resources are global (not tied to a zone).

<info>


A network created in the QAZ and KTP availability zones cannot be merged with networks from other availability zones using standard methods, since they are located in a different [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions). In this case, network connectivity can be provided by means of [VPN](../../../../networks/vnet/how-to-guides/onpremise-connect/vpn-tunnel#vnet-vpn-tunnel).

</info>