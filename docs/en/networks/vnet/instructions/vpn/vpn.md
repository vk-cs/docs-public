You can manage VPN tunnels: view, add or remove them from the project, as well as edit and restart tunnels.

VPN service is available in the Neutron and Sprut [SDN](../../concepts/architecture#sdns_used). Service management tools depend on SDN used:

- Sprut SDN: management console interface, API, Terraform.
- Neutron SDN: management console interface, API, [Terraform](/en/tools-for-using-services/terraform/how-to-guides/vnet/vpn), [OpenStack CLI](/en/tools-for-using-services/cli/openstack-cli).

## Viewing a list of VPN tunnels and information about them {params[anchor=vnet-vpn-view]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) you need.
1. Go to **Virtual networks** → **VPN**.

   A list of VPN tunnels will appear.

1. Click the name of a VPN tunnel.

    A page with detailed information about it will open. Navigate between the page tabs to view information about IKE and IPsec settings, endpoint groups, and the tunnel. You can also edit the VPN tunnel settings on this page.

</tabpanel>
<tabpanel>



1. Make sure that:

   1. OpenStack CLI [is installed](/en/tools-for-using-services/cli/openstack-cli).
   1. You can [authorize](/en/tools-for-using-services/cli/openstack-cli) in the OpenStack CLI.

1. To view a list of VPN tunnels, run the command:

   ```console
   openstack vpn ipsec site connection list
   ```

1. To view detailed information about the VPN tunnel, run the command:

    ```console
    openstack vpn ipsec site connection show <VPN tunnel ID from the list obtained earlier>
    ```

   General information about the tunnel and identifiers will be displayed:

   - `IKE Policy` — the identifier of the IKE policy. To view detailed information about the policy, run the command:

     ```console
      openstack vpn ike policy show <IKE policy id>
     ```

   - `IPSec Policy` — the identifier of the IPsec policy. To view detailed information about the policy, run the command:

      ```console
      openstack vpn ipsec policy show <ipsec policy id>
      ```

   - `Local Endpoint Group ID` — the identifier of the local endpoint group. To view detailed information about the group, run the command:

      ```console
      openstack vpn endpoint group show <local endpoint group id>
      ```

   - `Peer Endpoint Group ID` — the identifier of the remote (peer) endpoint group. To view detailed information about the group, run the command:

      ```console
      openstack vpn endpoint group show <remote endpoint group id>
      ```

   - `VPN Service` — the identifier of the VPN service that this VPN tunnel serves. To view detailed information about the service, run the command:

      ```console
      openstack vpn service show <VPN service id>
      ```

</tabpanel>
</tabs>

## Adding a VPN Tunnel {params[anchor=vnet-vpn-add]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) you need.
1. Go to **Virtual networks** → **VPN**.
1. Click the **Add VPN** or **Add** button. The New VPN Tunnel Wizard opens.
1. Select the SDN in which the VPN will be created:

   - **SDN Neutron**: VPN can only be connected to a [standard router](../../concepts/router#vnet-router-standard)) of Sprut or Neutron.
   - **SDN Sprut**: VPN can only be connected to an [advanced router](../../concepts/router#vnet-router-advanced)).

1. Set up IKE:

   1. **IKE Policy** — select an IKE policy from the dropdown list. If the required policy does not exist, create a new one:

       1. Select `New IKE Policy` from the drop-down list.
       1. Set the policy settings:

          - **Policy name**.
          - **Key lifetime** (in seconds).
          - **Authorization Algorithm** — `sha256` is recommended.
          - **Encryption algorithm** — `aes256` is recommended.
          - **IKE version** — `v2` is recommended.
          - **Diffie-Hellman group** — `group14` is recommended.

   1. Press the **Next Step** button.

1. Configure IPsec:

    1. **IPsec policy** — select an IPsec policy from the drop-down list. If the required policy does not exist, create a new one:

       1. Select `New IPsec Policy` from the drop-down list.
       1. Set the policy settings:

          - **Policy name**.
          - **Key lifetime** (in seconds).
          - **Authorization Algorithm** — it is recommended to select `sha256`.
          - **Encryption algorithm** — `aes256` is recommended.
          - **Diffie-Hellman group** — it is recommended to select the `group14` group.

    1. Press the **Next Step** button.

1. Set up endpoint groups:

   1. **Router** — select the router whose subnets should be accessible through the VPN tunnel. The available options depend on the selected SDN, and only include routers that are connected to an external network and have an assigned external IP address.

       <warn>

       

       It is recommended to create no more than 500 connections for one router. With more connections, errors may occur.

       

       </warn>

1. Select `New endpoint group` from the drop-down list.

    1. Set the group settings:

         <tabs>
         <tablist>
         <tab>Neutron</tab>
         <tab>Sprut</tab>
         </tablist>
         <tabpanel>
         
         
                  
         - **Name** — the name of a local endpoint group.
         - **Subnets** — select one or more subnets connected to the previously selected router. These subnets will be accessible through the VPN tunnel.

         
         
         </tabpanel>
         <tabpanel>
         
         
         
         - **Name** — the name of a local endpoint group.
         - **Subnet address** — specify the IP address (CIDR) of the subnet connected to the previously selected router. This subnet will be accessible through the VPN tunnel.
         - (Optional) To connect an additional subnet, click **Add another CIDR** and specify the IP address of the subnet that should be accessible through the VPN tunnel.

         
         
         </tabpanel>
         </tabs>

    1. **Remote Endpoint** — select a remote endpoint group from the dropdown list. If the required group does not exist, create a new one:

       1. Select `New endpoint group` from the drop-down list.
       1. Set the group settings:

          - **Group name**.
          - **Subnet address** — address of the remote subnet that will be accessible through the VPN tunnel.

            If you need to add more subnets, click the **Add subnet** link.

    1. Press the **Next Step** button.

1. Set up a VPN tunnel:

    1. Specify basic settings:

       - **Tunnel name**.
       - **Public IPv4 address of the peer (Peer IP)**.
       - **Pre-shared Key (PSK)**.

         If necessary, generate a key by clicking the corresponding button.

         <info>

         

          Valid characters:
         - uppercase and lowercase letters of the Latin alphabet
         - numbers
         - special characters `-`, `+`, `&`, `!`, `@`, `#`, `$`, `%`, `^`, `*`, `(`, `)`, `,`, `.`, `:`, `;`, `_`, `=`, `<`, `>`, `{`, `}`, `/`

         The key must contain at least one letter or number.

         

         </info>

    1. (Optional) Specify advanced settings:

       - **Peer Router ID for Authentication (Peer ID)** — by default matches the peer address.
       - (For VPN in Sprut SDN only) **Traffic flow selector**:

         - **Combine** — do not split traffic selectors, that is, wrap all address prefixes in one data transmission tunnel.
         - **Split** — split traffic selectors, that is, create a separate data transmission tunnel for each pair of address prefixes.

       - **Initiator State** — behavior when establishing an IPsec connection:

         - `bi-directional` (default) — the VK Cloud platform will attempt to establish a connection with a remote peer.
         - `response-only` — the platform expects a VPN connection to be initiated by a remote peer and does not attempt to establish one on its own.

       - Settings for detecting the unavailability of a remote peer (Dead Peer Detection, DPD):

         - **When a peer is unavailable** — determines the behavior of the VK Cloud platform if a remote peer is unavailable:

           - `hold` (default) — When an unreachable IPsec connection is detected, the connection is terminated. The connection can only be re-established by a remote peer.
           - `clear` — When an unreachable IPsec connection is detected, the connection is terminated. The connection will not be re-established even if the remote peer attempts to do so.
           - `restart` — When an unreachable IPsec connection is detected, the connection is terminated. The VK Cloud platform will try to re-establish a connection with the remote peer.

         - **Peer Downtime Detection Interval** — at what interval (in seconds) to send test DPD messages.

         - **Time to detect peer unavailable** — if after this time-out (in seconds) no DPD check messages were received from a remote peer, then it is considered unavailable (dead).

           The default value for this setting is four times the **Peer Downtime Detection Interval**.

1. Click the **Create VPN Tunnel** button.

</tabpanel>
<tabpanel>



1. Make sure that:

    1. OpenStack CLI [is installed](/en/tools-for-using-services/cli/openstack-cli).
    1. You can [authorize](/en/tools-for-using-services/cli/openstack-cli) in the OpenStack CLI.

1. Set up IKE:

   1. Get a list of IKE policies and view policy details:

       ```console
       openstack vpn ike policy list
       ```

       ```console
       openstack vpn ike policy show <policy id>
       ```

      Save the policy ID (`id`) that will be used by the VPN tunnel.

   1. If a suitable IKE policy was not found in the previous step, create it:

       <tabs>
       <tablist>
       <tab>Linux/macOS (bash, zsh)</tab>
       <tab>Windows (PowerShell)</tab>
       </tablist>
       <tabpanel>
       
       
              
       ```console
       openstack vpn ike policy create <policy name> \
         --lifetime units=<units, seconds by default>,value=<key lifetime, default 3600> \
         --auth-algorithm <Authorization algorithm: sha1, sha256> \
         --encryption-algorithm <Encryption algorithm: 3des, aes-128, aes-192, aes-256> \
         --ike-version <IKE version: v1, v2> \
         --pfs <Diffie-Hellman group: group5, group2, group14>
       ```

       
       
       </tabpanel>
       <tabpanel>
       
       
      
      ```console
       openstack vpn ike policy create <policy name> `
         --lifetime units=<units, seconds by default>,value=<key lifetime, default 3600> `
         --auth-algorithm <Authorization algorithm: sha1, sha256> `
         --encryption-algorithm <Encryption algorithm: 3des, aes-128, aes-192, aes-256> `
         --ike-version <IKE version: v1, v2> `
         --pfs <Diffie-Hellman group: group5, group2, group14>
       ```

       
       
       </tabpanel>
       </tabs>

      After creation, information about the created object will be displayed, including its identifier. Save the policy ID (`id`) that will be used by the VPN tunnel.

1. Set up IPsec:

   1. Get a list of IPsec policies and view policy details:

       ```console
       openstack vpn ipsec policy list
       ```

       ```console
       openstack vpn ipsec policy show <policy id>
       ```

       Make a note of the policy ID that will be used by the VPN tunnel.

   1. If a suitable IPsec policy was not found in the previous step, create it:

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      
              
       ```console
       openstack vpn ipsec policy create <policy name> \
         --lifetime units=<units, seconds by default>,value=<key lifetime, default 3600> \
         --auth-algorithm <Authorization algorithm: sha1, sha256> \
         --encryption-algorithm <Encryption algorithm: 3des, aes-128, aes-192, aes-256> \
         --pfs <Diffie-Hellman group: group5, group2, group14>
       ```

      
      
      </tabpanel>
      <tabpanel>
      
      
      
      ```console
      openstack vpn ipsec policy create <policy name> `
        --lifetime units=<units, seconds by default>,value=<key lifetime, default 3600> `
        --auth-algorithm <Authorization algorithm: sha1, sha256> `
        --encryption-algorithm <Encryption algorithm: 3des, aes-128, aes-192, aes-256> `
        --pfs <Diffie-Hellman group: group5, group2, group14>
      ```

      
      
      </tabpanel>
      </tabs>

      After creation, information about the created object will be displayed, including its identifier. Make a note of the policy ID that will be used by the VPN tunnel.

1. Create a VPN service that will serve the VPN tunnel:

   1. Get a list of routers and view detailed information about them:

       ```console
       open stack router list
       ```

       ```console
       openstack router show <router id>
       ```

       Write down the ID of the router whose subnets you want to make available through the VPN tunnel.

       Such a router must have access to the Internet and an external IP address associated with it.

   1. Create a VPN service using this router:

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      
            
      ```console
      openstack vpn service create <VPN service name> \
        --router <router ID obtained in the previous step> \
        --enable
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      
      
      ```console
      openstack vpn service create <VPN service name> `
        --router <router ID obtained in the previous step> `
        --enable
      ```

      
      
      </tabpanel>
      </tabs>

      After creation, information about the created object will be displayed, including its identifier. Make a note of the VPN service ID that will be used by the VPN tunnel.

1. Set up endpoint groups:

   1. Get a list of endpoint groups and view detailed information about them:

       ```console
       openstack vpn endpoint group list
       ```

       ```console
       openstack vpn endpoint group show <group id>
       ```

       Write down:
       - ID of the group that will be used by the VPN tunnel as the local endpoint group. Such a group must be of type `subnet`.

         The subnets belonging to the group must be connected to the router that was specified in the previous step in the VPN service settings.

       - ID of the group that will be used by the VPN tunnel as the remote endpoint group. Such a group must be of type `cidr`.

   1. If there is no suitable local endpoint group, create it:

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      
            
      ```console
       openstack vpn endpoint group create <local endpoint group name> \
         --type subnet \
         --value <identifier of the subnet connected to the router, which should be accessible through the VPN tunnel> \
         ...
         --value <additional subnet ID>
       ```

      
      
      </tabpanel>
      <tabpanel>
      
      
      
      ```console
       openstack vpn endpoint group create <local endpoint group name> `
         --type subnet `
         --value <identifier of the subnet connected to the router, which should be accessible through the VPN tunnel> `
         ...
         --value <additional subnet ID>
       ```

      
      
      </tabpanel>
      </tabs>

      After creation, information about the created object will be displayed, including its identifier. Write down the ID of the local endpoint group that will be used by the VPN tunnel.

   1. If there is no suitable remote endpoint group, create it:

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      
            
      ```console
       openstack vpn endpoint group create <remote endpoint group name> \
         --type cidr \
         --value "<remote subnet in the format 10.0.0.0/24 that should be accessible through the VPN tunnel>" \
         ...
         --value "<optional remote subnet>"
       ```

      
      
      </tabpanel>
      <tabpanel>
      
      
      
      ```console
       openstack vpn endpoint group create <remote endpoint group name> `
         --type cidr `
         --value "<remote subnet in the format 10.0.0.0/24 that should be accessible through the VPN tunnel>" `
         ...
         --value "<optional remote subnet>"
       ```

      
      
      </tabpanel>
      </tabs>

      After creation, information about the created object will be displayed, including its identifier. Write down the ID of the remote endpoint group that will be used by the VPN tunnel.

1. Create a VPN tunnel:

    <tabs>
    <tablist>
    <tab>Linux/macOS (bash, zsh)</tab>
    <tab>Windows (PowerShell)</tab>
    </tablist>
    <tabpanel>
    
    
      
    ```console
     openstack vpn ipsec site connection create <VPN tunnel name> \
       --dpd action=<action when peer is unavailable>,interval=<check interval>,timeout <check time-out> \
       --initiator <behavior when establishing an IPsec connection: bi-directional, response-only> \
       --peer-address "<VPN peer address>" \
       --peer-id "<VPN peer ID>" \
       --ikepolicy <IKE policy ID> \
       --ipsecpolicy <ipsec policy ID> \
       --vpnservice <VPN Service ID> \
       --local-endpoint-group <local endpoint-group ID> \
       --peer-endpoint-group <remote endpoint-group ID> \
       --psk "<pre-shared key>" \
       --enable
    ```

    
    
    </tabpanel>
    <tabpanel>
    
    

    ```console
     openstack vpn ipsec site connection create <VPN tunnel name> `
       --dpd action=<action when peer is unavailable>,interval=<check interval>,timeout <check time-out> `
       --initiator <behavior when establishing an IPsec connection: bi-directional, response-only> `
       --peer-address "<VPN peer address>" `
       --peer-id "<VPN peer ID>" `
       --ikepolicy <IKE policy ID> `
       --ipsecpolicy <ipsec policy ID> `
       --vpnservice <VPN service ID> `
       --local-endpoint-group <local endpoint-group ID> `
       --peer-endpoint-group <remote endpoint-group ID> `
       --psk "<pre-shared key>" `
       --enable
   ```

    
    
    </tabpanel>
    </tabs>

    Valid characters for use in the pre-shared key:

    - uppercase and lowercase letters of the Latin alphabet
    - numbers
    - special characters `-`, `+`, `&`, `!`, `@`, `#`, `$`, `%`, `^`, `*`, `(`, `)`, `,`, `.`, `:`, `;`, `_`, `=`, `<`,  `>`, `{`, `}`, `/`

    The key must contain at least one letter or number.

    <warn>

    

    Some special characters, such as `#` or `{`, can be interpreted by the operating system. In this case, the key will be invalid and the VPN tunnel will not work. Don't forget to escape the PSK using the `""` characters.

    Example:

    ```console
    --psk "k7@Jm4Px&9Lq#Wn2!v5*Cz8$Ys3%Ft6^Rg1=Hd0+Bl9}Qw7{Ko5&Np3@Xr1*Mj4"
    ```

    

    </warn>

</tabpanel>
</tabs>

## Editing a VPN Tunnel {params[anchor=vnet-vpn-edit]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) you need.
1. Go to **Virtual networks** → **VPN**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required VPN tunnel and select **Edit VPN**.
1. If necessary, edit the local or remote endpoint group:

   1. **Local Endpoint** — select a local endpoint group from the drop-down list. If the required group does not exist, create a new one:

       1. Select `New endpoint group` from the drop-down list.
       1. Set the group settings:

         <tabs>
         <tablist>
         <tab>Neutron</tab>
         <tab>Sprut</tab>
         </tablist>
         <tabpanel>
         
         
                  
         - **Name** — the name of a local endpoint group.
         - **Subnets** — select one or more subnets connected to the previously selected router. These subnets will be accessible through the VPN tunnel.

         
         
         </tabpanel>
         <tabpanel>
         
         
         
         - **Name** — the name of a local endpoint group.
         - **Subnet address** — specify the IP address (CIDR) of the subnet connected to the previously selected router. This subnet will be accessible through the VPN tunnel.
         - (Optional) To connect an additional subnet, click **Add another CIDR** and specify the IP address of the subnet that should be accessible through the VPN tunnel.

         
         
         </tabpanel>
         </tabs>

   1. **Remote Endpoint** — select a remote endpoint group from the dropdown list. If the required group does not exist, create a new one:

       1. Select `New endpoint group` from the drop-down list.
       1. Set the group settings:

          - **Group name**.
          - **Subnet address** — address of the remote subnet that will be accessible through the VPN tunnel.

            If you need to add more subnets, click the **Add subnet** link.

1. Press the **Next Step** button.
1. Edit the VPN tunnel settings:

   1. Basic settings:

       - **Tunnel name**.
       - **Public IPv4 address of the peer (Peer IP)**.
       - **Pre-shared Key (PSK)**.

         If necessary, generate a key by clicking the corresponding button.

         <info>

         

         Valid characters:
         - uppercase and lowercase letters of the Latin alphabet
         - numbers
         - special characters `-`, `+`, `&`, `!`, `@`, `#`, `$`, `%`, `^`, `*`, `(`, `)`, `,`, `.`, `:`, `;`, `_`, `=`, `<`, `>`, `{`, `}`, `/`

         The key must contain at least one letter or number.

         

         </info>

   1. (Optional) Advanced settings:

      - **Peer Router ID for Authentication (Peer ID)** — by default matches the peer address.
      - (For VPN in Sprut SDN only) **Traffic flow selector**:

         - **Combine** — do not split traffic selectors, that is, wrap all address prefixes in one data transmission tunnel.
         - **Split** — split traffic selectors, that is, create a separate data transmission tunnel for each pair of address prefixes.

      - **Initiator State** — behavior when establishing an IPsec connection:

         - `bi-directional` (default) — the VK Cloud platform will attempt to establish a connection with a remote peer.
         - `response-only` — the platform expects a VPN connection to be initiated by a remote peer and does not attempt to establish one on its own.

      - Settings for detecting the unavailability of a remote peer (Dead Peer Detection, DPD):

         - **When a peer is unavailable** — determines the behavior of the VK Cloud platform if a remote peer is unavailable:

           - `hold` (default) — when an unreachable IPsec connection is detected, the connection is terminated. The connection can only be re-established by a remote peer.
           - `clear` — when an unreachable IPsec connection is detected, the connection is terminated. The connection will not be re-established even if the remote peer attempts to do so.
           - `restart` — when an unreachable IPsec connection is detected, the connection is terminated. The VK Cloud platform will try to re-establish the connection with the remote peer.

         - **Peer Downtime Detection Interval** — the interval (in seconds) at which to send DPD test messages.

         - **Time to detect peer unavailable** — if during this interval (in seconds) no DPD test messages were received from a remote peer, then it is considered unavailable (dead).

           The default value for this setting is four times the **Peer Downtime Detection Interval**.

1. Click the **Save** button.

</tabpanel>
<tabpanel>



1. Make sure that:

    1. OpenStack CLI [is installed](/en/tools-for-using-services/cli/openstack-cli).
    1. You can [authorize](/en/tools-for-using-services/cli/openstack-cli) in the OpenStack CLI.

1. View detailed information about the VPN tunnel you want to edit.

1. (If necessary) select other endpoint groups or create new ones:

   1. Get a list of endpoint groups and view detailed information about them:

      ```console
      openstack vpn endpoint group list
      ```

      ```console
      openstack vpn endpoint group show <group id>
      ```

      Write down:

      - ID of the group that will be used by the VPN tunnel as the local endpoint group. Such a group must be of type `subnet`.

         The subnets belonging to the group must be connected to the router that was specified in the previous step in the VPN service settings.

      - ID of the group that will be used by the VPN tunnel as the remote endpoint group. Such a group must be of type `cidr`.

   1. If there is no suitable local endpoint group, create it:

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      
            
      ```console
      openstack vpn endpoint group create <local endpoint group name> \
      --type subnet \
      --value <subnet ID of the VK Cloud platform connected to the router, which should be accessible through the VPN tunnel> \
      ...
      --value <additional subnet ID>
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      
      
      ```console
       openstack vpn endpoint group create <local endpoint group name> `
         --type subnet `
         --value <subnet ID of the VK Cloud platform connected to the router, which should be accessible through the VPN tunnel> `
         ...
         --value <additional subnet ID>
      ```

      
      
      </tabpanel>
      </tabs>

      After creation, information about the created object will be displayed, including its identifier. Write down the ID of the local endpoint group that will be used by the VPN tunnel.

   1. If there is no suitable remote endpoint group, create it:

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      
            
      ```console
       openstack vpn endpoint group create <remote endpoint group name> \
         --type cidr \
         --value "<remote subnet in the format 10.0.0.0/24 that should be accessible through the VPN tunnel>" \
         ...
         --value "<optional remote subnet>"
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      
      
      ```console
       openstack vpn endpoint group create <remote endpoint group name> `
         --type cidr `
         --value "<remote subnet in the format 10.0.0.0/24 that should be accessible through the VPN tunnel>" `
         ...
         --value "<optional remote subnet>"
      ```

      
      
      </tabpanel>
      </tabs>

      After creation, information about the created object will be displayed, including its identifier. Write down the ID of the remote endpoint group that will be used by the VPN tunnel.

1. Edit the VPN tunnel settings:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   
      
   ```console
    openstack vpn ipsec site connection set <VPN tunnel ID> \
      --name <new VPN tunnel name> \
      --dpd action=<action when peer is unavailable>,interval=<check interval>,timeout <check time-out> \
      --initiator <behavior when establishing an IPsec connection: bi-directional, response-only> \
      --peer-address "<VPN peer address>" \
      --peer-id "<VPN peer ID>" \
      --local-endpoint-group <local endpoint-group ID> \
      --peer-endpoint-group <remote endpoint-group ID> \
      --psk "<pre-shared key>" \
      --enable
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   ```console
    openstack vpn ipsec site connection set <VPN tunnel ID> `
      --name <new VPN tunnel name> `
      --dpd action=<action when peer is unavailable>,interval=<check interval>,timeout <check time-out> `
      --initiator <behavior when establishing an IPsec connection: bi-directional, response-only> `
      --peer-address "<VPN peer address>" `
      --peer-id "<VPN peer ID>" `
      --local-endpoint-group <local endpoint-group ID> `
      --peer-endpoint-group <remote endpoint-group ID> `
      --psk "<pre-shared key>" `
      --enable
   ```

   
   
   </tabpanel>
   </tabs>

    Valid characters for use in the pre-shared key:

    - uppercase and lowercase letters of the Latin alphabet
    - numbers
    - special characters `-`, `+`, `&`, `!`, `@`, `#`, `$`, `%`, `^`, `*`, `(`, `)`, `,`, `.`, `:`, `;`, `_`, `=`, `<`,  `>`, `{`, `}`, `/`

    The key must contain at least one letter or number.

    <warn>

    

    Some special characters, such as `#` or `{`, can be interpreted by the operating system. In this case, the key will be invalid and the VPN tunnel will not work. Don't forget to escape the PSK using the `""` characters.

    Example:

    ```console
    --psk "k7@Jm4Px&9Lq#Wn2!v5*Cz8$Ys3%Ft6^Rg1=Hd0+Bl9}Qw7{Ko5&Np3@Xr1*Mj4"
    ```
    

    </warn>

</tabpanel>
</tabs>

## Restarting a VPN tunnel {params[anchor=vnet-vpn-restart]}

<info>



Restarting the VPN tunnel is only available for VPNs in SDN Neutron. In SDN Sprut, all tunnel changes are applied automatically, no restart is required.

</info>

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) you need.
1. Go to **Virtual networks** → **VPN**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required VPN tunnel and select **Restart VPN**.
1. Read the warning.
1. Press the **Restart** button.

</tabpanel>
<tabpanel>



1. Make sure that:

    1. OpenStack CLI [is installed](/en/tools-for-using-services/cli/openstack-cli).
    1. You can [authorize](/en/tools-for-using-services/cli/openstack-cli) in the OpenStack CLI.

1. View detailed information about the VPN tunnel that needs to be restarted.

1. Run the command:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   
      
   ```console
    openstack vpn service set <VPN service ID> --disable && openstack vpn service set <VPN service ID> --enable
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   ```console
    openstack vpn service set <VPN service id> --disable; openstack vpn service set <VPN service id> --enable
   ```

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Removing a VPN tunnel {params[anchor=vnet-vpn-delete]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) you need.
1. Go to **Virtual networks** → **VPN**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required VPN tunnel and select **Remove VPN**.
1. Review the list of objects to be deleted.

   When deleting a VPN tunnel, the objects associated with it will also be deleted (if they are not used by other VPN tunnels):

    - VPN service serving the tunnel;
    - IKE policy and IPsec policy;
    - local and remote endpoint groups.

1. Click the **Confirm** button.

</tabpanel>
<tabpanel>



1. Make sure that:

    1. OpenStack CLI [is installed](/en/tools-for-using-services/cli/openstack-cli).
    1. You can [authorize](/en/tools-for-using-services/cli/openstack-cli) in the OpenStack CLI.

1. Look at the list of VPN tunnels and find the ID of the tunnel you want to remove.

1. View detailed information about the tunnel you want to delete.

   Write down the following IDs:

   - `IKE Policy` — the identifier of the IKE policy.
   - `IPSec Policy` — the identifier of the IPsec policy.
   - `Local Endpoint Group ID` — the identifier of the local endpoint group.
   - `Peer Endpoint Group ID` — the identifier of the remote (peer) endpoint group.
   - `VPN Service` — the identifier of the VPN service that this VPN tunnel serves.

1. To remove only the VPN tunnel, run the command:

   ```console
    openstack vpn ipsec site connection delete <VPN tunnel id>
   ```

1. To remove the VPN tunnel and all objects associated with it, run the commands:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   
      
   ```console
   openstack vpn ipsec site connection delete <VPN tunnel id>
   openstack vpn ike policy delete <IKE policy id>
   openstack vpn ipsec policy delete <ipsec policy id>
   openstack vpn endpoint group delete <local endpoint group id>
   openstack vpn endpoint group delete <ID of remote (peer) endpoint group>
   openstack vpn service delete <identifier of the VPN service that is serving this VPN tunnel
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   ```console
   openstack vpn ipsec site connection delete <VPN tunnel ID>; `
   openstack vpn ike policy delete <IKE policy identifier>; `
   openstack vpn ipsec policy delete <ipsec policy id>; `
   openstack vpn endpoint group delete <local endpoint group id>; `
   openstack vpn endpoint group delete <ID of the remote (peer) endpoint group>; `
   openstack vpn service delete <identifier of the VPN service that is serving this VPN tunnel>
   ```

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>
