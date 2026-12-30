# Connecting to the service {params[number=1;position=prefix;anchor=directconnect-connect]}



<info>


This article was translated with the help of artificial intelligence.

</info>

To connect the Cloud Direct Connect service, you need to arrange a communication channel.

There are two options for arranging the communication channel:

- You arrange the communication channel yourself.
- The communication channel is arranged by the VK Cloud team.

<tabs>
<tablist>
<tab>Self-arranged connection</tab>
<tab>Arranged by the VK Cloud team</tab>
</tablist>
<tabpanel>



1. Review the technical requirements and limitations:

    
    - Points of presence in data centers: You can request the current list of presence points from [technical support](mailto:support@mcs.mail.ru) or your personal manager via email at [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).
    - Fiber type: Single-Mode (SM) only.
    - Transceiver type: Duplex with LC connectors (connection requires two fibers in one communication channel).
    - The VK Cloud switch port must receive exclusively tagged traffic (802.1Q Trunk Mode).
    - MLAG/VPC technology is not supported on VK Cloud switches.
    - LACP aggregation is only available within a single switch.
    - A Layer 2 (L2) communication channel is connected to the cloud project.
    

1. Choose the communication channel parameters:

    
    - One or more points of presence in your infrastructure (address, hall, or rack).
    - One or more points of presence in the VK Cloud infrastructure. You can clarify available addresses, hall, and rack by contacting [technical support](/en/contacts). To create a fault-tolerant connection, it is recommended to use two points of presence.
    
      You can request the current list of presence points from [technical support](mailto:support@mcs.mail.ru) or your personal manager via email at [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).
    
    - Technology used: dark fiber or carrier VPN service.
    - Connection speed: 1 Gbps or 10 Gbps.
    

1. Contact your telecom partner and arrange an L2 communication channel to VK Cloud using the required technology. The channel is built including cross-connects to the data center racks.

1. [Create a request](https://cloud.vk.ru/direct-connect) for a Direct Connect connection.
1. After the service is connected, [configure L3 Static / BGP routing](../how-to-guides/dc-advanced-router#directconnect-dc-advanced-router) in your VK Cloud project.

</tabpanel>
<tabpanel>



<warn>


Communication channel arrangement works involve third parties and are performed on a paid basis.

</warn>

1. Review the technical requirements and limitations:

    
    - Points of presence in data centers: You can request the current list of presence points from [technical support](mailto:support@mcs.mail.ru) or your personal manager via email at [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).
    - Fiber type: Single-Mode (SM) only.
    - Transceiver type: Duplex with LC connectors (connection requires two fibers in one communication channel).
    - The VK Cloud switch port must receive exclusively tagged traffic (802.1Q Trunk Mode).
    - MLAG/VPC technology is not supported on VK Cloud switches.
    - LACP aggregation is only available within a single switch.
    - A Layer 2 (L2) communication channel is connected to the cloud project.
    

1. Choose the communication channel parameters:

    
    - One or more points of presence in your infrastructure (address, hall, or rack).
    - One or more points of presence in the VK Cloud infrastructure. You can clarify available addresses, hall, and rack by contacting [technical support](/en/contacts). To create a fault-tolerant connection, it is recommended to use two points of presence.
    
      You can request the current list of presence points from [technical support](mailto:support@mcs.mail.ru) or your personal manager via email at [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).
    
    - Technology used: dark fiber or carrier VPN service.
    - Connection speed: 1 Gbps or 10 Gbps.
    

1. [Create a request](https://cloud.vk.ru/direct-connect/) for a Direct Connect connection and provide information about the exact coordinates of the points of presence of your infrastructure (where the connection is built), as well as the connection type and speed.
1. Wait until a VK Cloud representative contacts you to agree on the project and the connection cost.
1. Wait until a VK Cloud representative notifies you that the communication channels in the VK Cloud infrastructure have been connected.
1. [Configure](../how-to-guides/dc-advanced-router#directconnect-dc-advanced-router) L3 Static / BGP routing in your VK Cloud project.

</tabpanel>
</tabs>