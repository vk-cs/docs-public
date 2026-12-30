# DNS zones {params[number=1;position=prefix;anchor=dns-global-balancer]}



<info>


This article was translated with the help of artificial intelligence.

</info>

<info>


To get access to [DNS load balancing](../../../../../networks/dns/concepts/global-balancer#dns-global-balancer), contact [technical support](/en/contacts).

</info>

## Viewing the list of load balancing groups {params[number=1.1;position=prefix;anchor=dns-global-balancer-list]}


1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Select a project.
1. Go to the **DNS** → **DNS zones** section.
1. Click the name of the desired DNS zone.
1. Go to the **Balancing groups** tab.


## Creating a load balancing group {params[number=1.2;position=prefix;anchor=dns-global-balancer-add]}


1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Select a project.
1. Go to the **DNS** → **DNS zones** section.
1. Click the name of the desired DNS zone.
1. Go to the **Balancing groups** tab.


1. Click the **Add group** button.
1. Click **Configure** in the **Group settings** block.
1. Specify the group name and select a [load balancing algorithm](../../../../../networks/dns/concepts/global-balancer#dns-global-balancer).
1. Click **Configure** in the **Group settings** block.
1. Click **Add A records**.
1. In the window that opens, select the desired records and click the **Done** button.
1. For each record, configure the weight and server health check parameters:

   - **Weight**: the higher the value, the more requests are sent to the server. This is only relevant for the Weighted Round Robin and Failover group algorithms.
   - **Monitoring type**: select the availability check method.
   
     <tabs>
     <tablist>
     <tab>HTTP/HTTPS</tab>
     <tab>ICMP</tab>
     <tab>TCP</tab>
     </tablist>
     <tabpanel>
     
     
      
     Availability check via HTTP/HTTPS protocols:
      
     - **Protocol**: select the check protocol **HTTP** or **HTTPS**.
     - **URL Path**: specify the full path to the desired resource, which will be appended to the host value of the A record. For example, if the host is `vkcs.cloud.ru` and `services/cdn/` is specified in **URL Path**, the request URL will be `vkcs.cloud.ru/services/cdn/`.
     - **Port**: the TCP port through which users connect to your application.
     - **Expected response code**: the response code that should be returned by the server if the check is successful.

     
     
     </tabpanel>
     <tabpanel>
     
     

     Availability check via the ICMP protocol.
   
     
     
     </tabpanel>
     <tabpanel>
     
     
      
     Availability check via the TCP protocol. Specify the **TCP port** through which users connect to your application.

     
     
     </tabpanel>
     </tabs>
      
   - **Interval between requests**: the time in seconds that must pass before the next check request is sent.
   - **Timeout**: the time in seconds during which the service will wait for a response from the server.
   - **Number of attempts**: the number of check attempts after which the server will be considered unhealthy.

1. Click the **Save** button.

## Editing a load balancing group {params[number=1.3;position=prefix;anchor=dns-global-balancer-edit]}


1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Select a project.
1. Go to the **DNS** → **DNS zones** section.
1. Click the name of the desired DNS zone.
1. Go to the **Balancing groups** tab.


1. Click ![ ](../../../../../assets/more-icon.svg "inline") for the load balancing group and select **Edit**.
1. Edit the [group or record settings](#dns-global-balancer-add).
1. Click the **Save** button.

## Deleting a load balancing group {params[number=1.4;position=prefix;anchor=dns-global-balancer-delete]}

This is a group operation: if necessary, you can delete several groups at once by selecting them using checkboxes.


1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Select a project.
1. Go to the **DNS** → **DNS zones** section.
1. Click the name of the desired DNS zone.
1. Go to the **Balancing groups** tab.


1. Delete the load balancing group in one of the following ways: 

   - Click ![ ](../../../../../assets/more-icon.svg "inline") for the group and select the **Delete** option.
   - Select the group using a checkbox, then click the **Delete** button above the table.

1. Confirm the deletion.