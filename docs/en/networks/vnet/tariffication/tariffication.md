## About tariffication {params[anchor=vnet-tariffication-about]}

Tariffication is based on the "pay as you go" principle: you are charged only for the resources you consume to the nearest second.

The cost of network services is given in [price list](https://cloud.vk.com/pricelist). You can use [calculator](https://cloud.vk.com/pricing) to calculate the total cost of other platform services that use network services. See [Billing](/en/intro/billing) for how the tools related to paying for platform services work.

## What is charged {params[anchor=vnet-tariffication-charged]}

The cost of these resources is displayed in your personal VK Cloud account as part of the total cost of the services that use them.

Charged:

- Public IP addresses:
  - The public IP address assigned to the port if the port is connected to the `ext-net` or `internet` network.
  - Existing floating public IP addresses (even if not assigned to any port).

- [Standard and service](../../balancing/concepts/about#balancing-load-balancer-types) load balancers.

## What is not charged {params[anchor=vnet-tariffication-not-charged]}

- The public IP address assigned to the router when you select the **External network connection** option.

  This allows, for example, virtual machines to access the Internet without having to purchase floating IP addresses.
  However, you cannot use such an IP address to access virtual machines from the Internet. A floating IP address will be required.

- Incoming and outgoing traffic.
- Using a VPN.
