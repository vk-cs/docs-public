# {heading(Resources)[id=tools-account-concepts-resources]}

A resource is an object that you create and use in the {var(cloud)} services. For example, for the Cloud Servers service these are virtual machines and disks, for the {var(s3)} service — buckets, and for the Managed Containers service — Kubernetes clusters.

Each resource is part of one of the services and belongs to the [project](/en/tools-for-using-services/account/concepts/projects) in which it is created. The number of resources is limited by [quotas and limits](/en/tools-for-using-services/account/concepts/quotasandlimits). Quotas are applied per project and are not inherited.

## {heading(Resources by service)[id=tools-account-concepts-resources-list]}

[cols="1,3", options="header"]
|===
| Service
| Resources

| [Cloud Servers](/en/computing/iaas/concepts/about)
| Virtual machines (vCPU High Frequency and Standard), memory (RAM), disks (High-IOPS SSD, SSD, Low Latency NVMe, HDD), disk snapshots, OS images, file storage (NFS), server groups

| [Cloud GPU](/en/computing/gpu/concepts/about)
| Virtual machines with GPU accelerators (vGPU, GPU instances), GPU instance disks, GPU disk snapshots

| [Bare Metal](/en/computing/bare-metal/concepts/about)
| Dedicated physical servers, connection ports, local storage

| [Cloud Networks](/en/networks/vnet/concepts/about)
| Networks, subnets, ports (virtual network interfaces), virtual routers, Floating IP addresses, NAT gateways, security groups, static routes, firewalls

| [DNS](/en/networks/dns/concepts/about)
| Public DNS zones, private DNS zones, DNS resource records

| [Cloud Direct Connect](/en/networks/directconnect)
| Dedicated network channels, network connection ports

| [VPN](/en/networks/vnet/concepts/vpn)
| VPN gateways (IPsec VPN)

| [Load Balancing](/en/networks/balancing/concepts/about)
| Load balancer instances, pools, listeners, health checks, TLS certificates

| [{var(s3)}](/en/storage/s3/concepts/about)
| Buckets, stored data volume depending on storage class, outgoing internet traffic

| [Managed Containers](/en/kubernetes/mk8s/concepts/about)
| Kubernetes clusters, master nodes (vCPU, RAM, master disks), worker node groups, persistent volumes (PV, PVC on SSD and NVMe), service load balancers

| [Cloud Databases](/en/dbs/dbaas/concepts/about)
| Database instances and clusters (PostgreSQL, MySQL, Redis, MongoDB, OpenSearch), compute nodes (vCPU, RAM), persistent database disks, cluster service load balancers

| [Arenadata DB as a Service](/en/dbs/adb/concepts/about)
| Coordinator and segment compute nodes (vCPU, RAM), segment disk storage, backups

| [Cloud ML Platform](/en/ml/mlplatform/concepts/about)
| JupyterHub instances, model training and inference environments, compute resources with GPU and CPU, objects created during audio transcription and synthesis

| [Cloud Backup](/en/storage/backups/concepts/about)
| Backup plans, backup agent licenses, stored volume of restore points (backup repository)

| [WAF and AntiDDoS](/en/security/firewall-and-protection-ddos)
| Protected domains, L7 traffic filtering profiles (WAF), bandwidth for cleaning incoming traffic from DDoS attacks, filtering rules, security certificates

| [VM licenses](/en/computing/vm-licenses) (Marketplace and OS)
| Operating system licenses (Windows Server per Core), DBMS licenses (MS SQL per Core, SAL), server software licenses (MS RDS, 1C:Enterprise, Astra Linux)
|===

## {heading(Resource consumption)[id=tools-account-concepts-resources-bil]}

Each resource has an identifier (ID). In the [resource consumption report](/en/intro/billing/concepts/balance#consumption-report), you can see which resource the expenses relate to.

Expenses for paid resources are debited from the project [balance](/en/intro/billing/concepts/balance). The full list of paid resources is provided in the [price list](https://cloud.vk.ru/pricelist/).

## {heading(Access to resources)[id=tools-account-concepts-resources-access]}

Access to project resources is defined by [roles and permissions](/en/access/iam/concepts/rolesandpermissions). The project owner assigns roles to users. A role is a set of permissions for performing operations on resources.

Applications can also manage resources on behalf of [service accounts](/en/access/iam/concepts/service-accounts). Company employees access resources under corporate accounts using [identity federation](/en/access/iam/concepts/idp-federation).
