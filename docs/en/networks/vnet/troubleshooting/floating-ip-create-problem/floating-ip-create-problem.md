# Cannot add a floating IP address to a project {params[number=1;position=prefix;anchor=vnet-floating-ip-create-problem]}



<info>


This article was translated with the help of artificial intelligence.

</info>

An error occurs when adding a floating IP address.

Possible causes:

- the project [quota](../../../../tools-for-using-services/account/concepts/quotasandlimits#nets) for the number of external IP addresses is exhausted;
- the [external network](../../concepts/net-types#external_net) from which addresses are allocated has no free addresses.

## Solution {params[number=1.1;position=prefix;anchor=vnet-floating-ip-create-problem-resolve]}

1. Check the project quotas for the number of addresses.

   If the quota is exhausted, request its increase from [technical support](mailto:support@mcs.mail.ru).

1. If the quota is not exhausted and the error persists, check whether an address is allocated from the external network pool:

   ```console
   openstack floating ip create <EXTERNAL_NETWORK_NAME_OR_ID>
   ```

   If no address is allocated, the command will terminate with an error. Contact [technical support](mailto:support@mcs.mail.ru) and provide the external network name and the error text.