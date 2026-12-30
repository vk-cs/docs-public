# Frequently asked questions {params[number=1;position=prefix;anchor=vnet-faq]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Networks, subnets, and ports {params[number=1.1;position=prefix;anchor=vnet-faq-nets-ports]}

<details>
<summary>What are the subnets in my cloud used for and which availability zones do they belong to?</summary>


To analyze subnets, contact [technical support](mailto:support@mcs.mail.ru).
In your request, specify:

- [project PID](../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view);
- [subnet IDs](../../../networks/vnet/instructions/net#vnet-net-view).
</details>

<details>
<summary>Will the gateway IP address be available from another project?</summary>


It will, if you use [shared networks](../../../networks/vnet/concepts/net-types#vnet-net-types-shared-net). To set up network connectivity in the target project, [grant access to the required network](../../../networks/vnet/instructions/shared-nets#vnet-shared-nets), and then [configure routing](../../../networks/vnet/instructions/router#vnet-router-static-routs-manage) in both projects.
</details>

<details>
<summary>How do I move a port from one VM to another?</summary>


To move a port from one VM to another:
</details>

<details>
<summary>Can I manage an advanced router via OpenStack CLI?</summary>


No, managing the [advanced router](../concepts/router#vnet-router-advanced) with OpenStack CLI commands is not supported, as it is a specialized VK Cloud service. To manage an advanced router, use the [management console](../instructions/advanced-router#vnet-advanced-router) or API.
</details>

<details>
<summary>How do I ensure connectivity between virtual machines in different subnets?</summary>


The router forwards traffic between the subnets connected to it. For VMs in different subnets to exchange traffic, [connect](../instructions/router#vnet-router-interfaces-manage) both subnets to the same router.

Also make sure that the [security groups](../concepts/traffic-limiting#vnet-traffic-limiting-secgroups) on the VM ports allow the required traffic.

For connectivity between different projects, [use](../instructions/shared-nets#vnet-shared-nets) shared networks.
</details>

## IP addresses and internet access {params[number=1.2;position=prefix;anchor=vnet-faq-ip]}

<details>
<summary>What record types can be added to a public DNS zone?</summary>


VK Cloud supports the following resource record types: `A`, `AAAA`, `CNAME`, `MX`, `SRV`, `TXT`, `NS`, `SOA`, `PTR`.

An `SOA` record is created when a DNS zone is created. To manage `PTR` records, contact [technical support](mailto:support@mcs.mail.ru).
</details>

<details>
<summary>How do I manage PTR records for an IP address?</summary>


To configure a reverse DNS lookup with a PTR record, contact [technical support](mailto:support@mcs.mail.ru).
In your request, specify the IP address and the domain name that corresponds to it.
</details>

<details>
<summary>How do I change the floating IP address of a VM?</summary>


1. [Unbind](../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-disassociate) the current floating IP address from the port.
1. [Get](../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-add) a new floating IP address.
</details>

<details>
<summary>How do I bind multiple floating IP addresses to a VM?</summary>


Create additional ports in the subnet, attach them to the VM, and bind a separate floating IP address to each port.
</details>

<details>
<summary>Is it possible to choose a specific IP address range if there is no way to allow multiple IP zones at once?</summary>


Selecting a specific range or subnet for a public IP (Floating IP) is not provided in the interface. The address is assigned randomly from the available pool. To implement allowlists on your side, it is recommended to use a VPN tunnel or a dedicated connection to interact via a stable internal IP
</details>

<details>
<summary>Can the advanced router be managed via OpenStack CLI?</summary>


By default, a project has no available external IP address quotas, and they cannot be increased via [technical support](mailto:support@mcs.mail.ru).

To remove this restriction, contact your manager at [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru). Once the details are agreed upon, the manager will create a request to increase the external IP address quota. Later you will be able to [increase](../../../tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) quotas on your own.
</details>

<details>
<summary>How do I get an IP address from the approved list of the Ministry of Digital Development?</summary>


VK Cloud does not provide IP addresses from the approved list of the Ministry of Digital Development and does not add new IP addresses to it.

If you need to make your web service available to users, consider an alternative option — running the service as a mini-app in MAX. The VK Cloud infrastructure can be used to host mini-apps.

For more information about creating and connecting mini-apps, see the [MAX documentation](https://dev.max.ru/docs/webapps/introduction).
</details>

<details>
<summary>Are there any restrictions on accessing public resources from VK Cloud IP addresses?</summary>


VK Cloud provides standard internet access without blocking public resources.

You can check this by [creating](../../../networks/vnet/quick-start#vnet-quick-start) a VM with internet access.
</details>

<details>
<summary>Does VK Cloud have a cloud firewall for virtual machines?</summary>


No, [security groups](../concepts/traffic-limiting#vnet-traffic-limiting-secgroups) are used in VK Cloud to manage restrictions on incoming and outgoing network traffic of virtual machines. By default, all traffic is denied, and the rules define exceptions that allow traffic based on the selected parameters. To configure security groups, use the [instructions](../instructions/secgroups#vnet-secgroups).

Security groups do not replace the firewall inside the guest OS of a virtual machine. When diagnosing access issues, [check](../../../computing/iaas/troubleshooting/linux-vm-network#iaas-linux-vm-network-flavor-check) both the security groups and the firewall rules on the VM itself.
</details>

<details>
<summary>What should I do if an external resource is unavailable from the VK Cloud network?</summary>


VK Cloud does not restrict access to public resources. However, for IP addresses from the territory of the Russian Federation, some services may restrict access, for example, to APIs or mirrors. In this case, getting an external IP address is not enough.

For some scenarios, VK Cloud may offer alternative options for organizing network connectivity. The possibility of using them depends on the architecture of your solution and the required resources.

To choose a suitable option for your scenario, contact your manager at [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).
</details>

<details>
<summary>The service runs stably on a VM in one availability zone, but the number of 5XX errors periodically grows on a VM in another zone. What should I do?</summary>


Contact [technical support](mailto:support@mcs.mail.ru) to diagnose network problems. Be sure to attach the results of a traceroute (MTR) taken at the time the problem occurred (at least 1000 packets) and the exact timestamps of the incidents.
</details>

## VPN {params[number=1.3;position=prefix;anchor=vnet-faq-vpn]}

<details>
<summary>What are the specifics of configuring VPN on Windows Server?</summary>


For VPN (IPsec/IKEv2) to work on Windows Server, configure the allow rules:

1. In VK Cloud security groups.
   
   [Add](../../../networks/vnet/instructions/secgroups#vnet-secgroups-add-rule) a rule for incoming traffic over the UDP protocol on ports 500 and 4500. Specify the IP address or range of VPN client addresses as the source.

1. In Windows Firewall on the virtual machine.
   
   Create rules that allow incoming UDP connections to ports 500 and 4500.
</details>
