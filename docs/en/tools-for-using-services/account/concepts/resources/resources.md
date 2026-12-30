# Resources {params[number=1;position=prefix;anchor=tools-account-concepts-resources]}

A resource is an object that you create and use in the VK Cloud services. For example, for the Cloud Servers service these are virtual machines and disks, for the VK Object Storage service — buckets, and for the Managed Containers service — Kubernetes clusters.

Each resource is part of one of the services and belongs to the [project](/en/tools-for-using-services/account/concepts/projects) in which it is created. The number of resources is limited by [quotas and limits](/en/tools-for-using-services/account/concepts/quotasandlimits). Quotas are applied per project and are not inherited.

## Resources by service {params[number=1.1;position=prefix;anchor=tools-account-concepts-resources-list]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Service</th>
<th class="tableblock halign-left valign-top"> Resources</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud Servers](/en/computing/iaas/concepts/about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Virtual machines (vCPU High Frequency and Standard), memory (RAM), disks (High-IOPS SSD, SSD, Low Latency NVMe, HDD), disk snapshots, OS images, file storage (NFS), server groups</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud GPU](/en/computing/gpu/concepts/about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Virtual machines with GPU accelerators (vGPU, GPU instances), GPU instance disks, GPU disk snapshots</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Bare Metal](/en/computing/bare-metal/concepts/about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Dedicated physical servers, connection ports, local storage</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud Networks](/en/networks/vnet/concepts/about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Networks, subnets, ports (virtual network interfaces), virtual routers, Floating IP addresses, NAT gateways, security groups, static routes, firewalls</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [DNS](/en/networks/dns/concepts/about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Public DNS zones, private DNS zones, DNS resource records</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud Direct Connect](/en/networks/directconnect)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Dedicated network channels, network connection ports</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [VPN](/en/networks/vnet/concepts/vpn)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> VPN gateways (IPsec VPN)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Load Balancing](/en/networks/balancing/concepts/about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Load balancer instances, pools, listeners, health checks, TLS certificates</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [VK Object Storage](/en/storage/s3/concepts/about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Buckets, stored data volume depending on storage class, outgoing internet traffic</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Managed Containers](/en/kubernetes/mk8s/concepts/about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Kubernetes clusters, master nodes (vCPU, RAM, master disks), worker node groups, persistent volumes (PV, PVC on SSD and NVMe), service load balancers</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud Databases](/en/dbs/dbaas/concepts/about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Database instances and clusters (PostgreSQL, MySQL, Redis, MongoDB, OpenSearch), compute nodes (vCPU, RAM), persistent database disks, cluster service load balancers</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Arenadata DB as a Service](/en/dbs/adb/concepts/about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Coordinator and segment compute nodes (vCPU, RAM), segment disk storage, backups</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud ML Platform](/en/ml/mlplatform/concepts/about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> JupyterHub instances, model training and inference environments, compute resources with GPU and CPU, objects created during audio transcription and synthesis</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Cloud Backup](/en/storage/backups/concepts/about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Backup plans, backup agent licenses, stored volume of restore points (backup repository)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [WAF and AntiDDoS](/en/security/firewall-and-protection-ddos)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Protected domains, L7 traffic filtering profiles (WAF), bandwidth for cleaning incoming traffic from DDoS attacks, filtering rules, security certificates</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [VM licenses](/en/computing/vm-licenses) (Marketplace and OS)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Operating system licenses (Windows Server per Core), DBMS licenses (MS SQL per Core, SAL), server software licenses (MS RDS, 1C:Enterprise, Astra Linux)</p></td>
</tr>
</tbody>
</table>

## Resource consumption {params[number=1.2;position=prefix;anchor=tools-account-concepts-resources-bil]}

Each resource has an identifier (ID). In the [resource consumption report](/en/intro/billing/concepts/balance#consumption-report), you can see which resource the expenses relate to.

Expenses for paid resources are debited from the project [balance](/en/intro/billing/concepts/balance). The full list of paid resources is provided in the [price list](https://cloud.vk.ru/pricelist/).

## Access to resources {params[number=1.3;position=prefix;anchor=tools-account-concepts-resources-access]}

Access to project resources is defined by [roles and permissions](/en/access/iam/concepts/rolesandpermissions). The project owner assigns roles to users. A role is a set of permissions for performing operations on resources.

Applications can also manage resources on behalf of [service accounts](/en/access/iam/concepts/service-accounts). Company employees access resources under corporate accounts using [identity federation](/en/access/iam/concepts/idp-federation).
