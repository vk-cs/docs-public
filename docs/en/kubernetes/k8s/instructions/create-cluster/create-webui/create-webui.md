You can create a Kubernetes cluster not only via the management console but also [with Terraform](/en/kubernetes/k8s/instructions/create-cluster/create-terraform).

Creating [first-generation](/en/kubernetes/k8s/concepts/cluster-generations) clusters from the management console is disabled for new users and is only available on request via [technical support](mailto:support@mcs.mail.ru). By default, only second-generation clusters are [available](/en/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2): they feature improved performance and stability.


<warn>


When installing a cluster, VK Cloud creates a [service load balancer](/en/networks/balancing/concepts/about#balancing-load-balancer-types). Usage of this load balancer is [charged](/en/networks/vnet/tariffication).

</warn>

## Before you create a cluster {params[anchor=k8s-create-webui-prepare]}

1. Review the available resources and [quotas](/en/tools-for-using-services/account/concepts/quotasandlimits#k8s) for the [region](/en/tools-for-using-services/account/concepts/regions) where you want to create the cluster. Different quotas may be configured for different regions.

   [Increase](/en/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) quotas if necessary.

1. Run the cluster creation wizard:

   1. Go to [VK Cloud management console](https://msk.cloud.vk.com/app/).
   1. Select the [project](/en/tools-for-using-services/account/concepts/projects) to place the cluster in.
   1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
   1. Click the **Add** button or **Create cluster** button, if there are no clusters in the selected project.
   1. Select the **Previous generation** option and click the **Continue** button.

## Configure the cluster {params[anchor=k8s-create-webui-config]}

1. In the **Configuration** block, select one of the [supported Kubernetes versions](/en/kubernetes/k8s/concepts/versions/version-support).

1. In the **Master nodes** block, click the **Set up** button and specify the basic cluster settings:

   - **Cluster name**: must start with a letter. It can only contain lowercase Latin letters, numbers, and hyphens `-` as a separator.

   - **Cluster type**:

     - **Standard**: all cluster master nodes are located in one [availability zone](/en/intro/start/concepts/architecture#architecture-az). High availability is provided at the zone level.
     - **Fault-tolerant**: cluster master nodes are located in each of the three availability zones, which allows maintaining control even if one of the zones fails. The total number of master nodes is 3 or 5.
     
   - **Number of Master nodes**: select `1`, `3`, or `5` depending on how highly available you want the cluster to be. We recommend creating clusters with 3 or 5 master nodes, as one master node does not provide cluster high availability at the master node level. The number of master nodes for fault-tolerant clusters is automatically set to `3`, but you can change it to `5`.

      For more information about cluster topologies and possible configurations, see [Service architecture](/en/kubernetes/k8s/concepts/architecture#k8s-architecture-topology).

   - **Availability zone**: select the [availability zone(s)](/en/intro/start/concepts/architecture#architecture-az) for nodes. All three availability zones are automatically selected for fault-tolerant clusters and cannot be changed.

     <info>

     

     You can only select the `PA2` availability zone for the projects that use the [Sprut SDN](/en/networks/vnet/concepts/architecture#sdns_used).

     

     </info>

  - **Category of virtual machine**: select the [VM category](/en/computing/iaas/concepts/about#flavors).

  - **Virtual machine type - Master**: select the [VM configuration template](/en/kubernetes/k8s/concepts/flavors#configuration_templates) for master nodes.

     Templates with high-performance CPUs are available upon request to technical support. See [Available computing resources](/en/kubernetes/k8s/concepts/flavors#configuration_templates) for details.

  - **Master disk type**: [storage type](/en/kubernetes/k8s/concepts/storage#storage_types) that nodes use. The disk type you select affects the performance of the cluster.

  - **Disk size on Master node**: the larger the disk size, the better its performance in some disk operations.

1. In the **Network and settings** block, click the **Set up** button and specify the network settings:

   - **Network**: select the network and subnet that host the cluster master and worker nodes. If the required network and subnet are not in the list, [create](/en/networks/vnet/instructions/net#vnet-net-add) them.

      <info>

      

      To create a cluster without internet access, select the network with the connected [Shadow port](/en/networks/vnet/concepts/ips-and-inet#shadow_port) from the list.

      

      </info>

   - **Use load balancer network**: enable this option to use a separate subnet in the selected network for load balancers created by the cluster. If the required subnet is not in the list, [create](/en/networks/vnet/instructions/net#vnet-net-add) it. 
     
      By default, the option is disabled and the load balancers use the same subnet as the cluster nodes.

   - **Use pod subnet**: enable this option to specify the subnet that the pods use to communicate with each other.

      By default, the pods use the `10.100.0.0./16` subnet for communication. If such a subnet already exists in the cluster network, specify a different subnet that is not part of the cluster network to be used by the pods. This is necessary so that the address spaces do not overlap.

   - **Assign external IP**: enable this option so that external IP addresses are assigned to the cluster API endpoint and the pre-installed Ingress controller (if selected in the previous step). Otherwise, IP addresses are assigned from the cluster subnet.

      By default, the option is enabled, which allows access to the cluster and the Ingress controller from the Internet.

   - **Trusted Docker Registry**: add the address of a trusted Docker registry to download and run container images without having to verify the authenticity of the HTTPS connection. This can be useful if the image registry uses a self-signed certificate or a certificate from a private root certificate authority that cannot be validated by the cluster.

     Possible address formats:

       - `<DOCKER_REGISTRY_IP_ADDRESS>`. For example, `172.24.4.3`.
       - `<DOCKER_REGISTRY_IP_ADDRESS>:<DOCKER_REGISTRY_PORT>`. For example, `172.24.4.3:5000`.
       - An arbitrary domain. For example, `example.com`.

     The address you add is set for all nodes of the cluster, including those that you add after it is created. For more details on disabling the validation, refer to the [official Docker documentation](http://docs.docker.com/reference/cli/dockerd/#insecure-registries).

     <warn>

     
     Do not add addresses of the registries that you are unsure of, as it can reduce the security of your connection.
     

     </warn>

   - **Enable monitoring**: enable this option to install a metrics collection agent in the cluster.

      By default, the option is enabled and allows you to monitor the state of the cluster [using the Cloud Monitoring service](/en/monitoring-services/monitoring/instructions/mon-setup-new).

1. In the **Node group** block, click the **Set up** button and specify the [settings](/en/kubernetes/k8s/instructions/helpers/node-group-settings) for the worker node group.

   1. (Optionally) Add one or more worker-node groups by clicking the **Add node group** button, and [configure](/en/kubernetes/k8s/instructions/helpers/node-group-settings) them.

   1. (Optionally) Delete a node group you no longer need by clicking the **Delete node group** button in the respective group.

1. Click the **Create** button.

   This starts the process of creating the Kubernetes cluster. This process might take a long time depending on the size of the cluster.

   Once the cluster is created, its [configuration file](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/) (kubeconfig) is automatically downloaded to your machine with the name in the following format: `<CLUSTER NAME>_kubeconfig.yaml`. You need this file to [connect](/en/kubernetes/k8s/connect) to the cluster.

## What's next? {params[anchor=k8s-create-webui-what-next]}

- [Set up the environment](/en/kubernetes/k8s/connect) on the host from which you plan to connect to the cluster.
- [Familiarize yourself with the usage scenarios](/en/kubernetes/k8s/how-to-guides) of the cluster.
- [Familiarize yourself with the concepts](/en/kubernetes/k8s/concepts) of the container service.
