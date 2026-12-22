# Load balancer {params[number=1;position=prefix;anchor=balancing-load-balancer]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The load balancer in the Load Balancing service distributes incoming traffic across multiple virtual backend servers, thereby providing high availability for the services provided by these servers. If one or more servers fail, traffic will be redirected to the remaining servers. A [separate type](#balancing-load-balancer-types) of balancer is also used to ensure the operation of other VK Cloud services.

<warn>


It is recommended to use load balancers from VK Cloud in projects. The operability of third-party solutions is not guaranteed. In particular, Windows Server Network Load Balancer (NLB) and Software Load Balancer (SLB) are not supported.

</warn>

The VK Cloud load balancer is built on top of [OpenStack Octavia](https://docs.openstack.org/octavia/latest/), which is based on [HAProxy](http://www.haproxy.org/). OpenStack Octavia provides the balancer with the following capabilities:

- Proxying and balancing of HTTP, HTTPS, UDP, and TCP connections (the latter — including with proxy protocol support).

  The [proxy protocol](https://www.haproxy.org/download/1.8/doc/proxy-protocol.txt) when using the TCP protocol allows transmitting connection information to the server (for example, the client's IP address). For the server to process such information, it must itself support this protocol. The proxy protocol is supported by NGINX, Apache, Envoy, and [other products](https://www.haproxy.com/blog/use-the-proxy-protocol-to-preserve-a-clients-ip-address/#proxy-protocol-support).

- Proxying and balancing of HTTP/2 connections in addition to HTTP/1.1.
- SSL connection termination on the balancer.
- Fine-tuning of time-outs.
- Various balancing methods.
- Setting weights for backends.

For fault tolerance, two balancer instances are supported, one of which operates in `active` mode and the other in `standby` mode. State synchronization and traffic switching between these balancers occur using the VRRP protocol. From the user's point of view, such a fault-tolerant configuration looks like a single balancer.

To ensure maximum balancer performance:

- Provide connections to backends using the HTTP/1.1 protocol with [keep-alive](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Keep-Alive) support.
- Use the standard Ethernet MTU of 1500 bytes for traffic incoming to the balancer.

Under these conditions, the balancer can demonstrate peak performance, handling from 1 to 1.5 gigabits of traffic per second and about 10,000 requests per second.

## Types of load balancers {params[number=1.1;position=prefix;anchor=balancing-load-balancer-types]}

VK Cloud has two types of balancers. The balancer type can be [viewed](../../../../networks/balancing/instructions/manage-lb#balancing-manage-lb-list) in the management console.

Different types of balancers are billed differently.

<tabs>
<tablist>
<tab>Standard balancer</tab>
<tab>Service balancer</tab>
</tablist>
<tabpanel>



Such a balancer is created by the user and can be used to provide fault tolerance and flexible scaling of applications:

- When working with the [Cloud Servers service](/en/computing/iaas) to distribute incoming traffic between virtual servers.
- When working with the [Managed Containers service](/en/kubernetes), for example, when using [Ingress controllers](/en/kubernetes/k8s/how-to-guides/ingress) (including the [pre-installed one](../../../../kubernetes/k8s/concepts/addons-and-settings/addons#k8s-addons-ingress-controller-nginx)) or [Load Balancer](/en/kubernetes/k8s/how-to-guides/load-balancer) type services.

</tabpanel>
<tabpanel>



Such a balancer is created automatically to ensure the operation of services and is used:

- In the [Managed Containers service](/en/kubernetes) for each Kubernetes cluster to provide access to the Kubernetes API.
- In the [Cloud Databases service](/en/dbs/dbaas) for DB instances in a clustered configuration to balance the load between instance nodes. This is applicable for instances:

  - MySQL;
  - PostgreSQL.

</tabpanel>
</tabs>

## Balancing methods {params[number=1.2;position=prefix;anchor=balancing-load-balancer-methods]}


VK Cloud supports three balancing methods:

- `LEAST_CONNECTIONS` — the backend with the fewest established connections is used.
- `ROUND_ROBIN` — all backends are iterated through sequentially.
- `SOURCE_IP` — a backend is selected randomly and assigned to the session for a specific client IP address.

The balancing method is selected when [adding a balancing rule](../../../../networks/balancing/instructions/manage-rules#balancing-manage-rules) in the management console.


## Load balancer objects {params[number=1.3;position=prefix;anchor=balancing-load-balancer-objects]}

To accept incoming traffic and distribute it across servers, you need to configure four types of load balancer objects:

- Listener — accepts incoming connections on the specified protocol and port and passes them to a pool.
- Balancing pool (pool) — a group of backends between which traffic is distributed. For a pool, you set the destination protocol, the balancing method, and, if necessary, session persistence.
- Pool member (backend, member) — a server, for example a virtual machine, that is located behind the load balancer and receives requests. A backend is defined by an IP address and a port. All backends of one pool must use the same port. Each backend has a weight: the higher the weight, the larger the share of traffic directed to this backend.
- Health monitor (healthmonitor) — periodically checks whether the pool backends respond. A backend that fails the check does not receive traffic, and after it recovers, it is automatically returned to service.

The state of pools and backends is displayed in [statuses](../lb-statuses#balancing-lb-statuses).

You can [manage](../../../../networks/balancing/instructions/manage-listeners#balancing-manage-listeners) listeners, as well as [pools, backends, and health monitors](../../../../networks/balancing/instructions/manage-pools#balancing-manage-pools), using the OpenStack CLI.
