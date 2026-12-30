# Balancing between distributed sites {params[number=1;position=prefix;anchor=dns-global-balancer]}



<info>


This article was translated with the help of artificial intelligence.

</info>

VK Cloud lets you create fault-tolerant applications through a geographically distributed architecture using multiple backend servers hosted in different data centers ([availability zones](../../../../start/concepts/architecture#architecture-az)). In the event of a failure in one of the availability zones, the infrastructure automatically redirects traffic to healthy servers in other data centers, minimizing downtime.

To implement this model, a DNS-level load balancing mechanism is used, which performs regular health checks of the servers and redirects requests to backup servers.

In this example, three VMs in different availability zones will be combined using load balancing groups of the DNS service.

## Preparation steps {params[number=1.1;position=prefix;anchor=dns-global-balancer-prep]}

1. Get access to [DNS balancing](../../../../networks/dns/concepts/global-balancer#dns-global-balancer) by contacting [technical support](/en/contacts), if this has not been done earlier.
1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.
1. Select or [create](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create) three VMs with Internet access in different [availability zones](../../../../start/concepts/architecture#architecture-az).
1. Write down the external IP addresses of these VMs. In this example:

   - `83.166.234.101`;
   - `109.120.188.102`;
   - `217.16.23.103`.

1. For the created VMs, [allow](../../../../networks/vnet/instructions/secgroups#vnet-secgroups) incoming traffic from the IP address `169.254.169.100/32` to the specified port. This is the VK Cloud technical address used to check service availability. If a security group rule restricts access to the VM port from this address, DNS balancing will mark the VM as unavailable and will not send traffic to it.
1. [Create](../../../../networks/dns/instructions/publicdns/dns-zone#dns-dns-zone-add) a DNS zone. In this example, `example.dns.com`.
1. Register your domain with a domain registrar and delegate it to the VK Cloud NS servers, if this has not been done yet. Wait for the DNS records to update: this usually takes 10–30 minutes.
1. Install the `dig` utility on your computer to check DNS balancing:

   <tabs>
   <tablist>
   <tab>Ubuntu, Debian</tab>
   <tab>Red Hat, CentOS, Fedora</tab>
   <tab>macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   $ sudo apt update && sudo apt install dnsutils
   ```
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   ```console
   $ sudo yum install bind-utils
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   The `dig` utility is built into the system and available via Terminal.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   Use the built-in `nslookup` utility or install BIND Tools:

   ```console
   choco install bind-toolsonly
   ```

   
   
   </tabpanel>
   </tabs>

   <info>

   
   You can use alternatives to the `dig` utility to check DNS balancing. The verification commands will differ in that case.
   

   </info>

## 1. Add A records to the DNS zone {params[number=1.2;position=prefix;anchor=dns-global-balancer-a-records]}

In the DNS zone, [create](../../../../networks/dns/instructions/publicdns/records#dns-records-add) A records corresponding to the external IP address of each added VM.

## 2. Create a load balancing group {params[number=1.3;position=prefix;anchor=dns-global-balancer-group]}

1. For the DNS zone, [create](../../../../networks/dns/instructions/publicdns/global-balancer#dns-global-balancer-add) a load balancing group with the `Round Robin` balancing type.
1. Add all A records available in the DNS zone to the load balancing group:

   - for each record, select the `ICMP` monitoring type;
   - leave the other parameters at their defaults.

## 3. Verify DNS balancing {params[number=1.4;position=prefix;anchor=dns-global-balancer-check]}

1. On your computer, run the command:

   <tabs>
   <tablist>
   <tab>dig</tab>
   <tab>nslookup</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   for i in {1..100}; do dig www.example.dns.com  A @ns4.msc.mail.ru +short; done | sort | uniq -c
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   for i in {1..100}; do 
       nslookup -type=A www.example.dns.com ns4.msc.mail.ru | grep -A1 "Name:" | tail -1
   done | sort | uniq -c
   ```

   
   
   </tabpanel>
   </tabs>

   Expected response:

   ```bash
   33 83.166.234.101
   34 109.120.188.102
   33 217.16.23.103
   ```

   Here, the beginning of each line shows the number of requests that DNS balancing sent to each server. The response shows that balancing is working and distributes requests roughly evenly among all available servers (availability zones).

1. In the management console, [stop](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) two of the three VMs. This simulates a server failure or data center unavailability.
1. On your computer, repeat the command:

   <tabs>
   <tablist>
   <tab>dig</tab>
   <tab>nslookup</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   for i in {1..100}; do dig www.example.dns.com  A @ns4.msc.mail.ru +short; done | sort | uniq -c
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   for i in {1..100}; do 
       nslookup -type=A www.example.dns.com ns4.msc.mail.ru | grep -A1 "Name:" | tail -1
   done | sort | uniq -c
   ```

   
   
   </tabpanel>
   </tabs>

   Expected response:

   ```bash
   100 217.16.23.103
   ```

   Here, the response shows that DNS balancing sends all requests to one server (availability zone) because the other two servers are unavailable.

## Delete unused resources {params[number=1.5;position=prefix;anchor=dns-global-balancer-delete-source]}

If you no longer need the added resources, delete them:

1. [Delete](../../../../networks/dns/instructions/publicdns/global-balancer#dns-global-balancer-delete) the load balancing group.
1. [Delete](../../../../networks/dns/instructions/publicdns/dns-zone#dns-dns-zone-delete) the DNS zone.
1. [Delete](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) the VMs.