# Tariffication {params[number=1;position=prefix;anchor=bare-metal-tariffication]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Tariffication when using the Bare Metal service depends on the cost of the selected configuration, as well as the cost of additional services, if they are used.



Prices are listed in the [project settings](https://msk.cloud.vk.ru/app/project/prices) in accordance with the [price list](https://cloud.vk.ru/pricelist) or current terms of the contract. For information on how the tools related to VK Cloud service billing work, see the [Billing](/en/intro/billing#billing) section.


## Paid resources {params[number=1.1;position=prefix;anchor=bare-metal-tariffication-paid-resources]}

- Bare Metal server: every hour, based on the monthly cost of the selected configuration.
    
  If the balance is insufficient to pay for the next hour of rent, the server operation is suspended.

- [Virtual machine](../../../computing/iaas/tariffication#iaas-tariffication): as an intermediate host (if used).
- [Public IP address](../../../networks/vnet/tariffication#vnet-tariffication): for the intermediate host (if used).

## Non-paid resources {params[number=1.2;position=prefix;anchor=bare-metal-non-tariffication-resources]}

- Incoming and outgoing traffic.
- Bare Metal images from VK Cloud that do not require an additional license.

## Example of rent cost calculation {params[number=1.3;position=prefix;anchor=bare-metal-billing-example]}

Starting from the moment the server is leased, the rent cost for each hour of use is debited from the management console, based on 720 hours per month.

For example, a server costing 199919 ₽ per month is leased. The fee for each hour will be `199919 ÷ 720 = 277.66`.

If the lease is terminated, for example, after 360 hours, access to the server is terminated and debiting stops. The total cost will be `277.66 × 360 = 99957.6`.