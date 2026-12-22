You can create a Kubernetes cluster not only with Terraform but also [via the VK Cloud management console](/en/kubernetes/k8s/instructions/create-cluster/create-webui).

Ready-to-use examples of configuration files to create different clusters are listed in the [Terraform](/en/tools-for-using-services/terraform/how-to-guides/k8s/create) section.

<warn>



When installing the cluster, VK Cloud creates a [service load balancer](/en/networks/balancing/concepts/about#balancing-load-balancer-types). When you select [add-on](/en/kubernetes/k8s/concepts/addons-and-settings/addons) NGINX Ingress Controller, VK Cloud also creates a [standard load balancer](/en/networks/balancing/concepts/about#balancing-load-balancer-types) for it.

Usage of this load balancer is [charged](/en/networks/vnet/tariffication).

</warn>

## Before creating cluster {params[anchor=k8s-create-terraform-prepare]}

1. Check out the available resources and [quotas](/en/tools-for-using-services/account/concepts/quotasandlimits) for the [region](/en/tools-for-using-services/account/concepts/regions) in which you plan to create the cluster. Different quotas may be configured for different regions.

   [Increase](/en/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) quotas if necessary.

1. Read about [Terraform features](/en/kubernetes/k8s/instructions/helpers/terraform-howto) in the container service.

1. [Install Terraform and configure the environment](/en/tools-for-using-services/terraform/quick-start) if it is not already done.

1. [Install the OpenStack CLI](/en/tools-for-using-services/cli/openstack-cli) and [authorize](/en/tools-for-using-services/cli/openstack-cli), if not already done.

1. Create a Terraform configuration file.

   <info>

   

   The following steps list only the basic Terraform resource parameters you need to specify in this file. For a complete list of parameters, see [Terraform provider documentation](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs) for [Kubernetes cluster](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_cluster.md).

   

   </info>

## 1. Prepare the necessary data sources {params[anchor=k8s-create-terraform-prepare-data-sources]}

1. Determine what type of virtual machine to use for the cluster master nodes:

   1. Run the command:

      ```console
      openstack flavor list
      ```

      The available virtual machine types are displayed.

   1. Select the required virtual machine type and write its name from the **Name** column.

1. Determine the version of Kubernetes you want to create the cluster with:

   1. Add the following lines to the configuration file:

      ```hcl
      data "vkcs_kubernetes_clustertemplates" "k8s-template-list" {}

      output "k8s-version-list" {
          value = data.vkcs_kubernetes_clustertemplates.k8s-template-list.cluster_templates.*.version
      }
      ```

   1. Run the command:

      ```console
      terraform refresh
      ```

   1. Run the command:

      ```hcl
      terraform output k8s-version-list
      ```

      A list of available Kubernetes versions is displayed.

   1. Select the necessary Kubernetes version and write down its version number.

1. Add data sources to the configuration file:

   1. [Virtual machine template](/en/kubernetes/k8s/concepts/flavors#configuration_templates) for master nodes. Example:

      ```hcl
      data "vkcs_compute_flavor" "k8s-master-flavor" {
          name = "STD3-2-6"
      }
      ```

      As the name of the template, specify the name obtained earlier.

   1. Cluster template. Example:

      ```hcl
      data "vkcs_kubernetes_clustertemplate" "k8s-template" {
          version = "<VERSION_OF_KUBERNETES>"
      }
      ```

      As a version, specify the version number obtained earlier.

## 2. Describe the cluster configuration {params[anchor=k8s-create-terraform-describe-conf]}

Add the cluster resource to the configuration file:

```hcl
resource "vkcs_kubernetes_cluster" "k8s-cluster" {
  name                = "k8s-cluster"
  cluster_type        = "<CLUSTER_TYPE>"
  cluster_template_id = data.vkcs_kubernetes_clustertemplate.k8s-template.id
  master_flavor       = data.vkcs_compute_flavor.k8s-master-flavor.id
  master_count        = <NUMBER_OF_MASTER_NODES>
  labels = {
    cluster_node_volume_type = "<VOLUME_TYPE>"
  }
  network_id          = "<NETWORK_ID>"
  subnet_id           = "<SUBNET_ID>"
  availability_zone   = "<AVAILABILITY_ZONE"
  floating_ip_enabled = true
}
```

Here:

- `cluster_type` — cluster type:

  - `standard` (default) — all cluster master nodes are located in one [availability zone](/en/intro/start/concepts/architecture#architecture-az). Fault tolerance is provided at the zone level.
  - `regional` — cluster master nodes are located in each of the three availability zones, which allows maintaining control even if one of the zones fails. The total number of master nodes is 3 or more.

- `master_count` — the number of master nodes. Must be an odd number. For a standard cluster, the number of master nodes must be `1`, `3`, or `5`. For a regional cluster, the number must be `3` or `5`. For more information, see the [Service architecture](/en/kubernetes/k8s/concepts/architecture) section.
- `labels.cluster_node_volume_type` — the volume type for the [storage](/en/kubernetes/k8s/concepts/storage#storage_types) of master nodes. The selected volume type affects the cluster performance. Available values: `ceph-ssd` (default) and `high-iops`.
- `availability_zone` — cluster availability zone. Use this parameter if the cluster type is standard. For the `Moscow` region, specify one of three availability zones: `GZ1`, `ME1`, or `PA2`.

   <info>

   

   You can only select the `PA2` availability zone for the projects that use the [Sprut SDN](/en/networks/vnet/concepts/architecture#sdns_used).

   

   </info>

- `availability_zones` — cluster availability zones. Use this parameter if the cluster type is regional. For the `Moscow` region, specify three availability zones: `["GZ1", "ME1", "PA2"]`. If the cluster is regional and the `availability_zones` parameter is not specified, availability zones are set up automatically.
- `network_id` and `subnet_id` are the network and subnet identifiers, respectively. They can be specified in different ways:

  <tabs>
  <tablist>
  <tab>Setting IDs explicitly</tab>
  <tab>Using data sources</tab>
  <tab>Using created resources</tab>
  </tablist>
  <tabpanel>
  
  
    
  If the required network and subnet already exist and you know their identifiers, specify the identifiers explicitly.

  Example:

  ```hcl
  resource "vkcs_kubernetes_cluster" "k8s-cluster" {
    name                = "k8s-cluster"
    ...
    network_id          = "sample-id-4212-a090-9f30519275e5"
    subnet_id           = "sample-id-4bd6-bda4-f66dc7fbaa4f"
    ...
  }
  ```
  
  
  </tabpanel>
  <tabpanel>
  
  
  
  If the required networks and subnets already exist, but you do not know their identifiers, specify the appropriate data sources and get the identifiers.

  Example:

  ```hcl
  ...
  data "vkcs_networking_network" "k8s-network" {
      name = "default"
  }
  data "vkcs_networking_subnet" "k8s-subnet" {
      name = "default_subnet"
      network_id = data.vkcs_networking_network.k8s-network.id
  }
  ...
  resource "vkcs_kubernetes_cluster" "k8s-cluster" {
    name                = "k8s-cluster"
    ...
    network_id          = data.vkcs_networking_network.k8s-network.id
    subnet_id           = data.vkcs_networking_subnet.k8s-subnet.id
    ...
  }
  ```
  
  
  </tabpanel>
  <tabpanel>
  
  
  
  If the required network and subnet do not already exist, create them and get the IDs:

  ```hcl
  ...
  resource "vkcs_networking_network" "k8s-network" {
  name           = "default"
  admin_state_up = "true"
  }
  resource "vkcs_networking_subnet" "k8s-subnet" {
      name       = "default_subnet"
      network_id = vkcs_networking_network.k8s-network.id
      cidr       = "<Subnet address in the 192.168.0.0/24 format>"
  }
  ...
  resource "vkcs_kubernetes_cluster" "k8s-cluster" {
    name                = "k8s-cluster"
    ...
    network_id          = vkcs_networking_network.k8s-network.id
    subnet_id           = vkcs_networking_subnet.k8s-subnet.id
    ...
  }
  ```
  
  
  </tabpanel>
  </tabs>


    <info>

    

    To create a cluster without internet access, specify a network with a connected [Shadow port](/en/networks/vnet/concepts/ips-and-inet#shadow_port).

    

    </info>

- `floating_ip_enabled` — assign a public IP address to the API cluster:

  - `true` — when the cluster is created, a [floating IP address](/en/networks/vnet/concepts/ips-and-inet#floating-ip) is assigned to access the cluster from the Internet. To assign such an IP address, the cluster subnet with the identifier `subnet_id` must be [connected](/en/networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-internet-access) to a router with access to the external network.
  - `false` — the cluster is not assigned a floating IP address.

To install add-ons in the cluster via Terraform, [get the list of availible add-ons](/en/kubernetes/k8s/instructions/addons/manage-addons#348-tabpanel-1) and [install that you need](/en/kubernetes/k8s/instructions/addons/advanced-installation).

## 3. Describe the configuration of one or more worker node groups {params[anchor=k8s-create-terraform-describe-workers]}

<info>



This is an optional step.
You can use Terraform to create a cluster of master nodes only, and add worker node groups later.

</info>

This operation is described in detail in [Worker node group management](/en/kubernetes/k8s/instructions/manage-node-group).

## 4. Run the cluster creation procedure {params[anchor=k8s-create-terraform-apply]}

1. Check the Terraform configuration file for correctness:

   ```console
   terraform validate
   ```

1. Familiarize yourself with the planned changes:

   ```console
   terraform plan
   ```

1. Apply the planned changes:

   ```console
   terraform apply
   ```

   This starts creating the Kubernetes cluster. This process can take a long time, depending on the size of the cluster.

## What's next? {params[anchor=k8s-create-terraform-what-next]}

- [Set up the environment](/en/kubernetes/k8s/connect) on the host from which you plan to connect to the cluster.
- [Familiarize yourself with the usage scenarios](/en/kubernetes/k8s/how-to-guides) of the cluster.
- [Familiarize yourself with the concepts](/en/kubernetes/k8s/concepts) of the container service.
