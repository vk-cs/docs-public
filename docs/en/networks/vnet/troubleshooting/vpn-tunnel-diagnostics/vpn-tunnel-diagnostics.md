# VPN tunnel diagnostics {params[number=1;position=prefix;anchor=vpn-tunnel-diagnostics]}



<info>


This article was translated with the help of artificial intelligence.

</info>

A site-to-site VPN tunnel is not established or does not pass traffic, including large packets.

Possible causes:

- special characters in the pre-shared key (PSK);
- mismatch between the IKE/IPsec parameters of the two sides;
- port blocking by security groups;
- MTU issues;
- incorrect routing.

### Solution

Run diagnostics depending on the tunnel behavior:

<details>
<summary>Tunnel is in the DOWN status and is not established even after a restart</summary>



1. Verify the connection settings: [view detailed information](../../instructions/vpn) about the VPN tunnel and its IKE and IPsec policies and compare the values with the parameters of the remote side.

   The tunnel will not be established if the IKE and IPsec parameters on the cloud side and the remote side do not match:

   - encryption and authentication algorithms;
   - Diffie-Hellman group;
   - IKE version;
   - key lifetime;
   - DPD (Dead Peer Detection) settings and behavior when peer unavailability is detected (`hold`, `clear`, `restart`);
   - initiator state (`bi-directional`, `response-only`).

   When creating policies in the management console, the following values are recommended:

   - authentication algorithm — `sha256`;
   - encryption algorithm — `aes256`;
   - IKE version — `v2`;
   - Diffie-Hellman group — `group14`.
   
1. Check the rules of the security groups assigned to the ports through which VPN traffic passes and, if necessary, [add rules](../../instructions/secgroups#vnet-secgroups-add-rule) that allow UDP ports 500 and 4500.

   For the IPsec connection to be established, incoming and outgoing traffic over UDP ports 500 and 4500 between the cloud side and the remote side must be allowed.
   
1. Check the routes and peer addresses. Make sure that:

   - The connection settings specify the correct peer addresses (Peer IP and Peer ID).
   - The VPN tunnel is connected to a [standard](../../concepts/router#vnet-router-standard) or [advanced](../../concepts/router#vnet-router-advanced) router that has Internet access and an assigned external IP address.
   - [Static routes](../../instructions/router#vnet-router-static-routs-manage) to the remote subnet via the VPN tunnel are configured on the cloud network router.
   - A route to the VK Cloud subnet is configured on the remote side.
</details>

<details>
<summary>Tunnel is established, but traffic does not pass or large packets do not pass</summary>



1. Check the rules of the security groups assigned to the ports through which VPN traffic passes and, if necessary, [add rules](../../instructions/secgroups#vnet-secgroups-add-rule) that allow UDP ports 500 and 4500.

   For the IPsec connection to be established, incoming and outgoing traffic over UDP ports 500 and 4500 between the cloud side and the remote side must be allowed.
   
1. Check the passage of packets of different sizes from a VM in the client network by specifying the packet size and prohibiting fragmentation (the `-M do` option):

   ```console
   ping -M do -s 1400 <REMOTE_HOST>
   ping -M do -s 1300 <REMOTE_HOST>
   ```

   If large packets do not pass, reduce the MTU on the interfaces involved in the tunnel to a value at which packets pass successfully.

   <!-- TODO(specify): the recommended MTU value for VK Cloud VPN tunnels is not described in the documentation -->
   
1. Check the routes and peer addresses. Make sure that:

   - The connection settings specify the correct peer addresses (Peer IP and Peer ID).
   - The VPN tunnel is connected to a [standard](../../concepts/router#vnet-router-standard) or [advanced](../../concepts/router#vnet-router-advanced) router that has Internet access and an assigned external IP address.
   - [Static routes](../../instructions/router#vnet-router-static-routs-manage) to the remote subnet via the VPN tunnel are configured on the cloud network router.
   - A route to the VK Cloud subnet is configured on the remote side.
</details>

<info>



[Get](../../instructions/vpn) the current tunnel status and its parameters in the management console or using OpenStack CLI.

</info>

If the problem persists, contact [technical support](mailto:support@mcs.mail.ru). Attach the VPN tunnel ID, its status, and the results of the diagnostic commands to your request.
