# About the service {params[number=1;position=prefix;anchor=dns-about]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The VK Cloud DNS service provides tools for managing domain zones and records in public and private networks. It is integrated with the VK Cloud cloud services ecosystem and allows you to configure traffic routing, ensure resource availability, and secure interaction between infrastructure components.

## Private DNS {params[number=1.1;position=prefix;anchor=dns-about-private]}

*Private DNS* is a DNS server functionality operating in VK Cloud project networks. It allows you to access instances by DNS names.
The service supports configuring a private zone and virtual machine port names. The DNS server responds at the same addresses as the DHCP ports in the network. For private DNS to work, a DHCP server must be enabled in the network.


<warn>


Private DNS forwarding servers are `8.8.8.8`, `8.8.4.4`. Changing these addresses is not supported.

</warn>


## Public DNS {params[number=1.2;position=prefix;anchor=dns-about-public]}

*Public DNS* manages DNS zones that are visible on the internet.

Main functions of public DNS:

* Configuring A, AAAA, CNAME, MX, TXT, SRV and other records.
* Load balancing in the infrastructure of a fault-tolerant geographically distributed application.
* Automatic updating of records when the IP addresses of resources (e.g., load balancers) change.

To work with public DNS, configure [roles](../../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions) for users of the [management console](https://msk.cloud.vk.ru/app/) VK Cloud:

- To view DNS zones and resource records — Observer.

- To edit DNS zones and resource records:

    - Project owner,
    - Network administrator,
    - Superadministrator.

The following quotas and limits apply to public DNS:

- Maximum number of DNS zones within a project — 100.
- Maximum number of type A resource records for a single DNS zone — 750.
- Maximum number of resource records of each type for a single DNS zone — 500.