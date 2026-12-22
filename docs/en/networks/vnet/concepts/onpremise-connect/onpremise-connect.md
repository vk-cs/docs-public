# Remote infrastructure connection options {params[number=1;position=prefix;anchor=vnet-onpremise-connect]}



<info>


This article was translated with the help of artificial intelligence.

</info>

VK Cloud allows you to configure different options for connecting to remote infrastructure using a VPN tunnel. The choice of connection option depends on the following factors:

- the project's [SDN type](../../../../networks/vnet/concepts/sdn#vnet-sdn);
- the availability of internet access from the remote infrastructure;
- the fault tolerance requirements for the connection.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 50%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Connection</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Limitations</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Via a standard router](../../../../networks/vnet/how-to-guides/onpremise-connect/vpn-tunnel#vnet-vpn-tunnel)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The remote infrastructure connects to VK Cloud via a VPN tunnel based on a [standard router](../../../../networks/vnet/concepts/router#vnet-router-standard). This option is suitable for simple scenarios: connectivity between the cloud and a small remote network</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 
* Only in SDN Neutron.
* No support for BGP routing and Direct Connect</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Via Cloud Direct Connect](../../../../networks/vnet/how-to-guides/onpremise-connect/dc-advanced-router#vnet-dc-advanced-router)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The remote infrastructure connects to VK Cloud through the Cloud Direct Connect network using the BGP protocol. The VPN tunnel is created based on an [advanced router](../../../../networks/vnet/concepts/router#vnet-router-advanced) to which the network with the project's cloud infrastructure is connected. The remote infrastructure may not have internet access.

This option is used for hosting in the cloud an application that does not require fault-tolerant network connectivity, as well as for internet access from an On-premises closed infrastructure</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 
* Only in SDN Sprut.
* Does not provide access to Floating IP addresses and PaaS services from the remote network</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Via Cloud Direct Connect and a standard router](../../../../networks/directconnect/how-to-guides/dc-standard-router#directconnect-dc-standard-router)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The remote infrastructure connects to VK Cloud through the Cloud Direct Connect network using the BGP protocol. The VPN tunnel is created based on an advanced router. The project's cloud infrastructure is located in a network connected to a standard router, which is linked to the advanced router via static routes. The remote infrastructure may not have internet access.

This option allows you to connect On-premises infrastructure to an existing VK Cloud project, as well as to projects with Floating IP addresses and PaaS services</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Only in SDN Sprut</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Fault-tolerant connection via two Direct Connect channels](../../../../networks/directconnect/how-to-guides/dc-two-channels#directconnect-dc-two-channels)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The remote infrastructure connects to VK Cloud using the BGP protocol via two independent Cloud Direct Connect communication channels laid to two different availability zones. The advanced router is connected to both channels and to the standard router, which routes traffic to objects inside the project in VK Cloud. The remote infrastructure may not have internet access.

This option provides fault-tolerant network connectivity between the remote infrastructure and the project in VK Cloud with minimal downtime when switching between communication channels</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Only in SDN Sprut</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Fault-tolerant connection via two Direct Connect channels and VRRP](../../../directconnect/how-to-guides/dc-vrrp#directconnect-dc-vrrp)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The remote infrastructure connects to VK Cloud using the BGP protocol via two independent Cloud Direct Connect communication channels laid to two different availability zones. Separate advanced routers are connected to each of the communication channels, linked to the project's standard router via VRRP (a virtual IP address). The remote infrastructure may not have internet access.

This option provides seamless fault-tolerant network connectivity between the remote infrastructure and the project in VK Cloud</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Only in SDN Sprut</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Via IPsec and an advanced router](../../how-to-guides/onpremise-connect/site-to-site-vpn#vnet-site-to-site-vpn)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The remote infrastructure connects to VK Cloud via VPN using the IPsec protocol. The VPN tunnel is created based on an advanced router to which the network with the project's cloud infrastructure is connected. The remote infrastructure must have internet access.

This option provides secure access from On-premises infrastructure to VK Cloud without the Cloud Direct Connect technology.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
* Only in SDN Sprut.
* Cannot be used to connect to Floating IP addresses and PaaS services.
* Internet access from the On-premises infrastructure is required</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Via IPsec, an advanced router and a standard router**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The remote infrastructure connects to VK Cloud via VPN using the IPsec protocol. The VPN tunnel is created based on an advanced router. The project's cloud infrastructure is located in a network connected to a standard router, which is linked to the advanced router via static routes. The remote infrastructure must have internet access.

This option allows you to connect On-premises infrastructure to an existing VK Cloud project, as well as to projects with Floating IP addresses and PaaS services, without the Cloud Direct Connect technology</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
* Only in SDN Sprut.
* Internet access from the On-premises infrastructure is required</p></td>
</tr>
</tbody>
</table>