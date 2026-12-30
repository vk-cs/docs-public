Managed Containers provides environment for working with Kubernetes clusters on the VK Cloud platform. With its architecture based on [OpenStack](https://www.openstack.org/), Managed Containers offers extensive capabilities, fault tolerance, scalability, and integration with other platform services.

<details>
<summary>How Managed Containers interacts with other VK Cloud services</summary>


Managed Containers ensures the proper functioning of Kubernetes clusters, while:

- [Cloud Servers](/en/computing/iaas) manages VMs on the nodes of the cluster.
- [Cloud Networks](/en/networks/vnet) manages the network of the cluster.

<img src="/en/kubernetes/mk8s/assets/k8s_arch.png" alt="Service architecture" class="pp-img--align-left pp-img-noBorder" width="50%" />
</details>

## Cluster topologies

A Kubernetes cluster in Managed Containers consists of two types of nodes, master nodes and worker nodes:

- _Master nodes_ store cluster-wide state information and manage workload distribution across worker nodes. Users cannot manage cluster nodes, as they are managed by the VK Cloud platform.

  When you [create](/en/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2) a Kubernetes cluster in Managed Containers, it automatically selects the minimum appropriate [configuration template](/en/kubernetes/mk8s/concepts/flavors#configuration_templates) for its master nodes. By default, it is a VM with an Intel Cascade Lake processor, 2 CPUs, and 6 GB RAM. The default [disk type](/en/kubernetes/mk8s/concepts/storage#storage_types) for master nodes is a 20 GB High-IOPS SSD.

  [Automatic scaling](/en/kubernetes/mk8s/concepts/scale#autoscaling) is enabled for all master nodes by default. When the workload of the cluster changes, the amount of the resources used by master nodes changes respectively.

- _Worker nodes_ manage the [workload](https://kubernetes.io/docs/concepts/workloads/). Worker nodes can be organized into groups. It is best to place such groups in different [availability zones](/en/intro/start/concepts/architecture#architecture-az) to improve fault tolerance. Worker nodes are also managed by the VK Cloud platform, but have network connectivity with the users' projects.

High availability of a cluster depends on its number of master nodes and their distribution across availability zones. Possible configurations are:

- Cluster with one master node.

  Such clusters are not highly available: even if there are several worker nodes, and they are organized into groups, once the single master node fails, the whole cluster becomes inoperable.

  <details>
  <summary>Node interaction scheme for a cluster with one master node</summary>

  <img src="/en/kubernetes/mk8s/assets/cluster_types_1.png" alt="Cluster with one master node" class="pp-img--align-left pp-img-noBorder" width="80%" />
  
  </details>

- Standard cluster with 3 or 5 master nodes.

  Such clusters are highly available at the availability zone level. If the availability zone remains stable and some of the master nodes are lost, it will remain operational as long as more than half of the master nodes are operating. When there is only one master node left, the cluster stops working.

  <details>
  <summary>Node interaction scheme for a standard cluster with 3 or 5 master node</summary>

  <img src="/en/kubernetes/mk8s/assets/cluster_types_2.png" alt="Standard cluster with 3 or 5 master nodes" class="pp-img--align-left pp-img-noBorder" width="80%" />
  
  </details>   

- Fault-tolerant cluster with 3 or 5 master nodes.

  Master nodes of fault-tolerant clusters are distributed across all availability zones of a region. Such clusters are as highly available as possible: if one availability zone fails, the workload will be distributed among the master nodes located in other availability zones. However, as in standard clusters, fault-tolerant clusters remain operational while more than half of the master nodes are working, and stop working when only one master node remains.

  <details>
  <summary>Node interaction scheme for a fault-tolerant cluster with 3 or 5 master node</summary>

  <img src="/en/kubernetes/mk8s/assets/cluster_types_3.png" alt="Fault-tolerant cluster with 3 or 5 master nodes" class="pp-img--align-left pp-img-noBorder" width="80%" />
  
  </details>

Regardless of the cluster topology chosen, the master nodes use distributed key-value storage [etcd](https://etcd.io/) to store information about the state of the cluster:

- A cluster with one master node has one instance of `etcd`.
- Clusters with multiple master nodes have multiple instances of `etcd` running in cluster mode for high availability.
- Each `etcd` instance has a dedicated high-performance SSD disk (High-IOPS). This allows for the fastest possible interaction with the cluster API endpoint with minimal latency.

When you create virtual machines for a Kubernetes cluster, the Managed Containers service applies the `soft-anti-affinity` policy: the platform places the VMs of the same cluster on different physical servers whenever possible. The policy applies to master and worker nodes, including worker nodes of the same group.

The policy does not guarantee this placement: if there are not enough free resources, several VMs of the cluster may end up on the same physical server.

For high availability at the worker node level, it is recommended to create several groups of worker nodes in different availability zones and place application replicas on these nodes so that the replicas are also in different availability zones.

## Cluster environment

Master and worker nodes use the AlmaLinux OS (starting with Kubernetes 1.31).

The cluster runs containers via Kubernetes [Container Runtime Interface](https://kubernetes.io/docs/concepts/architecture/cri/) (CRI) with CRI-O.

See [Available Kubernetes versions and version support policy](/en/kubernetes/mk8s/concepts/versions) for details.

## Integration with the Kubernetes API {params[anchor=kubernetes-api-integration]}

All interaction with the cluster is through the [Kubernetes API](https://kubernetes.io/ru/docs/concepts/overview/kubernetes-api/).

The cluster API endpoint in the Managed Containers service is placed behind [dedicated load balancer](/en/kubernetes/mk8s/concepts/network), so the cluster API can be accessed via the same IP address regardless of the number of master nodes.

## Integration with VK Cloud platform

Integration with the VK Cloud platform is achieved through standard Kubernetes interfaces:

- [Container Storage Interface](https://kubernetes-csi.github.io/docs/) (CSI): integration with storage services.

  Allows to use VK Object Storage in clusters as [persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/).
  Persistent Volume Claim (PVC) is available.

  Integration is achieved using OpenStack Cinder API. See [Storage in cluster](/en/kubernetes/mk8s/concepts/storage) for details.

- [Container Network Interface](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/) (CNI): integration with network services.

  Every Kubernetes cluster that you create in Managed Containers has plugins that support this interface: [Calico](https://projectcalico.docs.tigera.io/about/about-calico) and [Cilium](https://docs.cilium.io/en/stable/index.html).

  These plugins provide:

  - Network connectivity between containers, [pods](/en/kubernetes/mk8s/reference/pods), and cluster nodes
  - Application and enforcement of Kubernetes [network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

  Calico and Cilium integrate with the VK Cloud platform using SDN Sprut. See [Network in cluster](/en/kubernetes/mk8s/concepts/network) for details.

## Built-in support for the Open Policy Agent

[Pods](https://kubernetes.io/docs/concepts/workloads/pods/) can access various information and components of a Kubernetes cluster. With certain settings, pods themselves and the Kubernetes cluster in which they run can be vulnerable to attacks.

[Open Policy Agent Gatekeeper](/en/kubernetes/mk8s/reference/gatekeeper) is built into the cluster to increase the cluster's resistance to attacks. It allows you to apply constraints, which help to increase the security of deployed workload.

## Cluster scaling options

Managed Containers has built-in [scaling capabilities for master nodes and worker nodes](/en/kubernetes/mk8s/concepts/scale) that automatically adjusts the number of nodes depending on the workload requirements:

- For master nodes, automatic scaling is enabled by default, and you cannot disable it. 
- For worker nodes, automatic scaling is performed via [Cluster Autoscaler](/en/kubernetes/mk8s/concepts/cluster-autoscaler), and you need to manually enable it for each worker node group when [configuring its settings](/en/kubernetes/mk8s/instructions/helpers/node-group-settings).
