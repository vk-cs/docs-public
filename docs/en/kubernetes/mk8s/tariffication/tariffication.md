Tariffication is based on the “pay as you go” principle: you are charged only for the resources you consume to the minute.

You can see the cost of services in the [price list](https://cloud.vk.com/pricelist). To calculate the total price for the services, you can use the [calculator](https://cloud.vk.com/pricing). For more details, refer to the [Billing](/en/intro/billing) section.

The cost details are displayed separately for master and worker nodes.

Tariffication specifics:

- The tariffication process for a new cluster begins when it switches to the `ready` status.
- When the cluster is started, the tariffication of each individual node begins when that node switches to `ready`.
- When the cluster is stopped, the tariffication process for each node ceases once the node is stopped.
- The tariffication for a cluster ends when its deletion process begins.

## What is charged {params[anchor=mk8s-tariffication-yes]}

- CPU (vCPU) — for each core. 1 vCPU corresponds to 1 physical core of the virtualization server.
- Random access memory (RAM) — for each 1 GB of RAM.
- Disks — for each 1 GB of disk space, the price depends on the type of disk (SSD, HDD, High-IOPS, Low Latency NVMe).
- [Persistent volumes (PVs)](/en/kubernetes/mk8s/concepts/storage#pv-disks).
- [Service load balancers](/en/networks/balancing/concepts/about#balancing-load-balancer-types).
- [Floating IP addresses](/en/networks/vnet/concepts/ips-and-inet#floating-ip).

## What is not charged {params[anchor=mk8s-tariffication-no]}

- Incoming and outgoing traffic.
- Monitoring.