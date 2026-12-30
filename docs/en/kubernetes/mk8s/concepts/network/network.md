## Intra-cluster DNS server {params[anchor=mk8s-network-dns-server]}

The [CoreDNS](https://coredns.io/) intra-cluster server is used as a replacement for `kube-dns`. This server provides [discovery of services](https://coredns.io/plugins/kubernetes/) in the cluster and allows them to be addressed by their DNS names.

CoreDNS also [exports metrics](https://coredns.io/plugins/metrics/) to Prometheus, which allows you to monitor its performance through cluster monitoring tools.

<warn>


Configuring domain zones in CoreDNS is not supported. If you need to change the configuration, contact [technical support](/en/contacts).

</warn>

## Working with Container Network Interface (CNI) {params[anchor=supported-cni]}

To organize intra-cluster networks, Managed Containers supports two CNIs:

- [Calico](https://projectcalico.docs.tigera.io/about/about-calico) implements network routing at the L3 level using standard network protocols and iptables. Calico scales well and provides optimal performance for medium and large clusters.
- [Cilium](https://docs.cilium.io/en/stable/index.html ) uses eBPF (Linux eXpress Data Path) to implement network policies and routing directly in the OS kernel, bypassing iptables. Cilium supports traffic filtering at the L3, L4, and L7 levels (for example, by HTTP headers), and provides advanced monitoring capabilities (for example, through the built-in Hubble tool). Cilium is best suited for very large and high-load clusters, as well as microservice architectures.

Both CNIs communicate with the VK Cloud platform using its own [software-defined network](/en/networks/vnet/concepts/architecture#sdns_used), Sprut. To get access to the Sprut SDN, contact [technical support](mailto:support@mcs.mail.ru).

## Integration with load balancers {params[anchor=mk8s-network-loadbalancer-integration]}

Kubernetes clusters in the Managed Containers service integrates with the load balancers of the VK Cloud platform. This applies to both regular Kubernetes load balancers (`LoadBalancer`) and Ingress controllers (`IngressController`): both will have a dedicated VK Cloud TCP balancer attached to them both when created. This also applies to the Ingress controller, which is installed as an [add-on](/en/kubernetes/mk8s/concepts/addons-and-settings/addons).

If necessary, you can use the HTTP load balancer. See [example for Ingress controller](/en/kubernetes/mk8s/how-to-guides/ingress/ingress-http) for details.

The VK Cloud platform load balancer is based on [OpenStack Octavia](https://docs.openstack.org/octavia/latest/), which has [HAProxy](http://www.haproxy.org/) at its core and supports:

- proxying and balancing HTTP and TCP connections (the latter including proxy-protocol support);
- proxying and balancing HTTP/2 connections in addition to HTTP/1.1;
- termination of SSL connections at the balancer.

For high availability, two instances of the balancer are deployed, one in active mode and one in standby mode. State synchronization and traffic switching between these balancers takes place using the [VRRP](https://www.rfc-editor.org/rfc/rfc5798) protocol. The cluster treats such a high-available configuration as a single load balancer.

### Regional load balancers {params[anchor=mk8s-network-regional-loadbalancer]}

<warn>


Regional load balancers work only in [Sprut SDN](/en/networks/vnet/concepts/sdn#vnet-sdn-sprut).

</warn>

Regional load balancers serve a `LoadBalancer` service in several [availability zones](/en/start/concepts/architecture#architecture-az) at once. To receive traffic, they use an [anycast IP address](/en/networks/vnet/concepts/ips-and-inet#anycast-ip): the same IP address is available in each of the selected zones. Traffic goes to the nearest or least loaded zone based on [BGP](https://www.rfc-editor.org/rfc/rfc4271) metrics. If one of the zones is unavailable, traffic is automatically redirected to the other zones, so the application remains available.

Billing and resource management for a regional load balancer work as follows.

- The anycast IP address is not billed, but each load balancer instance is. For example, if you specify two zones, you will be billed for the two load balancers that are created. One [floating IP address](/en/networks/vnet/concepts/ips-and-inet#floating-ip) from the `floatingip` [quota](/en/tools-for-using-services/account/concepts/quotasandlimits#nets) of the project is also used, and the anycast IP address counts towards the `anycastip` quota.
- The anycast IP address is not deleted together with the cluster. Delete it manually, otherwise it keeps using the `anycastip` quota.
- If you change the annotation, a new load balancer is created, and the existing one is kept. If you remove the annotation from a regional load balancer, its resources are not deleted.

For details on how to work with a regional load balancer, see [Using load balancers](/en/kubernetes/mk8s/how-to-guides/load-balancer).

## Ingress controller and real user IP address detection {params[anchor=mk8s-network-ingress-real-ip]}

Sometimes when using the Ingress controller, the pod in the cluster needs to see the real IP address of the user who sent the original request to the balancer, not the IP address of the balancer itself. This can be important for some kinds of network applications.

To allow a pod that is placed behind the Ingress controller to see the user's real IP address, use one of the options:

- [Ingress controller with proxy protocol support](/en/kubernetes/mk8s/how-to-guides/ingress/ingress-tcp).

  If you plan to handle HTTPS traffic, configure SSL connection termination on this Ingress controller because the TCP balancer that will be created for the controller cannot terminate SSL connections itself.

- [Separate HTTP(S) balancer with additional settings](/en/kubernetes/mk8s/how-to-guides/ingress/ingress-http):

  - If you plan to handle HTTPS traffic, configure SSL connection termination on this balancer.
  - Activate the `ExternalTrafficPolicy: Local` policy on the Ingress controller.

  In this case only HTTP traffic will flow to the Ingress controller, which will show all headers, including the sender's IP address (if any).

## Default network objects {params[anchor=mk8s-network-default-objects]}

When a Kubernetes cluster is created, several network objects are created for it.

### Load balancer for Kubernetes API {params[anchor=mk8s-network-api-loadbalancer]}

A dedicated TCP load balancer is created for each cluster, which handles incoming requests to the Kubernetes API for all master nodes. This load balancer is used to connect to and manage the cluster.

### Security group rules {params[anchor=mk8s-network-sg-rules]}

Two groups of rules are created for each cluster:

- `<CLUSTER_NAME>-master`: allow communication with the master nodes.
- `<CLUSTER_NAME>-minion`: provide communication between groups of worker nodes.

<warn>


Changing the `<CLUSTER_NAME>-master` and `<CLUSTER_NAME>-minion` rule groups may render the cluster inoperable.

</warn>

For the worker node groups deployed on virtual machines, you can assign [custom security groups](#mk8s-network-sg-node-groups).

### Security groups for worker node groups {params[anchor=mk8s-network-sg-node-groups]}

To manage network access rules flexibly for worker node groups deployed on virtual machines, you can [assign](/en/kubernetes/mk8s/instructions/manage-node-group#mk8s-manage-node-group-security-groups-assign) custom [security groups](/en/networks/vnet/instructions/secgroups) from your project. This way, you can set separate access rules for each node group.

By default, every worker node group, whether new or created earlier, uses the `<CLUSTER_NAME>-minion` group which allows all traffic. When you assign a custom security group, Managed Containers automatically replaces it with a service security group. The service group is located in a [service project](/en/kubernetes/mk8s/concepts/cluster-generations#service-projects), so you cannot view or edit it in the list of security groups in your project.

The service group allows only incoming IPv4 TCP traffic to port 10250 from the security group of the master nodes. This enables the master nodes to access kubelet on the worker nodes. Security groups work on the [principle](/en/networks/vnet/concepts/traffic-limiting#secgroups) of "everything that is not allowed is prohibited". After the replacement, only the traffic that the service group or your custom groups allow is permitted. As the `<CLUSTER_NAME>-minion` group allows all traffic, once you assign a custom group, your application traffic might get blocked. Before you assign a custom group, [add](/en/networks/vnet/instructions/secgroups#vnet-secgroups-add-rule) the [recommended access rules](#mk8s-network-sg-recommended-rules) that your applications need to this group.

If you [unassign](/en/kubernetes/mk8s/instructions/manage-node-group#mk8s-manage-node-group-security-groups-unassign) the last custom security group from a node group, the service group is automatically replaced with the `<CLUSTER_NAME>-minion` group.

### Recommended access rules for security groups {params[anchor=mk8s-network-sg-recommended-rules]}

To keep the nodes operational after the service group replaces the `<CLUSTER_NAME>-minion` group, add the rules from the table below to your custom security group. The set of rules may change.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 28.5714%;">
<col style="width: 42.8572%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Direction</th>
<th class="tableblock halign-left valign-top"> Protocol and ports</th>
<th class="tableblock halign-left valign-top"> Source or destination</th>
<th class="tableblock halign-left valign-top"> Purpose</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Incoming</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Any, all ports</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Cluster pod network</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Pod-to-pod communication</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Incoming</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Any, all ports</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> This security group itself</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Communication between the nodes of the group</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Incoming</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> TCP, all ports</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> System pod network (`172.31.250.0/22`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Incoming TCP traffic from the system pods of the master nodes</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Incoming</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ICMP</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> System pod network (`172.31.250.0/22`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Path MTU Discovery (PMTUD) for incoming connections</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Incoming</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ICMP</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Cluster subnet</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Path MTU Discovery (PMTUD) for incoming connections</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Outgoing</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Any, all ports</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Cluster pod network</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Pod-to-pod communication</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Outgoing</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Any, all ports</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> System pod network (`172.31.250.0/22`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Communication with system pods</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Outgoing</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Any, all ports</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Cluster subnet</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Access to the cluster nodes</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Outgoing</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> TCP, 5010</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Any address (`0.0.0.0/0`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Access to the internal image registry</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Incoming</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> TCP, UDP, 30000–32767</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Load balancer subnet</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> NodePort services and load balancer health checks. Add these rules only if you use NodePort services.</p></td>
</tr>
</tbody>
</table>

## See also {params[anchor=mk8s-network-see-also]}

- [Container service overview](/en/kubernetes/mk8s/concepts/about).
- [Container service architecture](/en/kubernetes/mk8s/concepts/architecture).
- [Storage in a cluster](/en/kubernetes/mk8s/concepts/storage).
