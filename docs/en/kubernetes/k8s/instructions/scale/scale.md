In Managed Containers, you can [scale](/en/kubernetes/k8s/concepts/scale) a Kubernetes cluster manually or set up automatic scaling to adapt the cluster to the changing needs of [workloads](https://kubernetes.io/docs/concepts/workloads/).

## Vertical scaling {params[anchor=k8s-instructions-scale-vertical]}

This type of scaling is applicable for master nodes and groups of worker nodes. During the scaling process, [virtual machine templates](/en/kubernetes/k8s/concepts/flavors) are changed for cluster nodes, the number of nodes remains the same. If you need to change the number of worker nodes in a group, [perform horizontal scaling](#k8s-instructions-scale-horizontal)

### Scaling of master nodes {params[anchor=scale_master_nodes]}

1. [Learn how the vertical scaling mechanism works](/en/kubernetes/k8s/concepts/scale).

1. [Make sure](/en/tools-for-using-services/account/instructions/project-settings/quotas#project-view-quotas) that there are enough quotas for scaling.

1. Perform the scaling.

   <warn>

   

   During the scaling process, the virtual machines hosting the master nodes are restarted sequentially.

   If the cluster [contains one master node](/en/kubernetes/k8s/concepts/architecture#k8s-architecture-topology), then the Kubernetes API is unavailable during scaling.

   

   </warn>

   <tabs>
   <tablist>
   <tab>Management console</tab>
   <tab>Terraform</tab>
   </tablist>
   <tabpanel>
   
   

   1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
   1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
   1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
   1. [Make sure](/en/kubernetes/k8s/instructions/manage-cluster) that cluster needed is running.
   1. Click ![ ](/en/assets/more-icon.svg "inline") for the required cluster and select **Change type of master virtual machine**.
   1. Select the VM category to filter the list of available configuration templates.
      
      <info>

      

      Templates with high-performance CPUs are available upon request to [technical support](mailto:support@mcs.mail.ru). To use these templates, select the **High frequency CPU** option.

      See [Available computing resources](/en/kubernetes/k8s/concepts/flavors#configuration_templates) for details.

      

      </info>
   1. Select the required VM template.
   1. Click the **Save** button.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.

   1. [Install Terraform and configure the environment](/en/tools-for-using-services/terraform/quick-start) if it is not already done.

   1. [Make sure](/en/kubernetes/k8s/instructions/manage-cluster) that cluster needed is running.

   1. Determine a new virtual machine type to be used for the cluster master nodes:

      1. Run the command:

         ```console
         openstack flavor list
         ```

         The available virtual machine types are displayed.

      1. Select the required virtual machine type and write its name from the **Name** column.

   1. Change the [vkcs_compute_flavor](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/compute_flavor.md) data source in the Terraform configuration file:

      ```hcl
      # Already existing data source with virtual machine type for the cluster
      data "vkcs_compute_flavor" "k8s-master-flavor" {
         name = "<name of the new virtual machine type>"
      }

      # Already described cluster configuration
      resource "vkcs_kubernetes_cluster" "k8s-cluster" {
         name                = "k8s-cluster"
         master_flavor       = data.vkcs_compute_flavor.k8s-master-flavor.id
        ...

      }
      ```

   1. Check correctness of the Terraform configuration file:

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

   
   
   </tabpanel>
   </tabs>

### Scaling groups of worker nodes {params[anchor=scale_worker_nodes]}

1. [Learn how the vertical scaling mechanism works](/en/kubernetes/k8s/concepts/scale).

1. Prepare to scale:

   1. [Make sure](/en/tools-for-using-services/account/instructions/project-settings/quotas#project-view-quotas) that there are enough quotas for scaling.
   1. If you plan to reduce the amount of computing resources, then make sure that the total amount of resources in the worker node group is enough to accommodate the workload.
   1. Make sure that replication is configured for the workload and replicas are distributed across multiple worker nodes from the node group.

      If there is only one worker node in the node group, [increase the number of nodes in the group](#k8s-instructions-scale-horizontal) and configure replication if possible.

1. Perform the scaling.

   <warn>

   

   During the scaling process, the virtual machines hosting the worker nodes are restarted sequentially.

   Workloads for which replication has not been configured are not available during scaling.

   

   </warn>

   <tabs>
   <tablist>
   <tab>Management console</tab>
   <tab>Terraform</tab>
   </tablist>
   <tabpanel>
   
   

   1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
   1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
   1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
   1. [Make sure](/en/kubernetes/k8s/instructions/manage-cluster) that cluster needed is running.
   1. Locate the required cluster and node group.
   1. Click ![ ](/en/assets/more-icon.svg "inline") for the required node group and select **Change type of master virtual machine**.
   1. Select the VM category to filter the list of available configuration templates.
      
      <info>

      

      Templates with high-performance CPUs are available upon request to [technical support](mailto:support@mcs.mail.ru). To use these templates, select the **High frequency CPU** option.

      See [Available computing resources](/en/kubernetes/k8s/concepts/flavors#configuration_templates) for details.

      

      </info>
   1. Select the required VM template.
   1. Click the **Save** button.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.

   1. [Install Terraform and configure the environment](/en/tools-for-using-services/terraform/quick-start) if it is not already done.

   1. [Make sure](/en/kubernetes/k8s/instructions/manage-cluster) that cluster needed is running.

   1. Define a new type of VM to be used for worker nodes in the cluster node group:

      1. Run the command:

         ```console
         openstack flavor list
         ```

         The available virtual machine types are displayed.

      1. Select the required virtual machine type and write its name from the **Name** column.

   1. Change the [vkcs_compute_flavor](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/compute_flavor.md) data source in the Terraform configuration file:

      ```hcl
      # An existing data source with a VM type for a group of worker nodes
      data "vkcs_compute_flavor" "k8s-node-group-flavor" {
         name = "<the name of the new VM type>"
      }

      # The configuration already described for the node group
      resource "vkcs_kubernetes_node_group" "k8s-node-group" {
        name = "k8s-node-group"
        cluster_id = vkcs_kubernetes_cluster.k8s-cluster.id
        flavor_id = data.vkcs_compute_flavor.k8s-node-group-flavor.id
        ...

      }
      ```

   1. Check correctness of the Terraform configuration file:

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

   
   
   </tabpanel>
   </tabs>

## Horizontal scaling {params[anchor=k8s-instructions-scale-horizontal]}

This type of scaling is applicable for groups of worker nodes. During the scaling process, the number of worker nodes in the group changes, [virtual machine templates](/en/kubernetes/k8s/concepts/flavors) for worker nodes remain the same. If you need to change these templates for master nodes or worker nodes, [perform vertical scaling](#k8s-instructions-scale-vertical).

### Scaling groups of worker nodes {params[anchor=k8s-instructions-scale-horizontal-worker-nodes]}

1. [Learn how the horizontal scaling mechanism works](/en/kubernetes/k8s/concepts/scale).

1. [Make sure](/en/tools-for-using-services/account/instructions/project-settings/quotas#project-view-quotas) that there are enough quotas for scaling.

1. Perform the scaling.

   <tabs>
   <tablist>
   <tab>Management console</tab>
   <tab>Terraform</tab>
   </tablist>
   <tabpanel>
   
   

   1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
   1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
   1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
   1. [Make sure](/en/kubernetes/k8s/instructions/manage-cluster) that cluster needed is running.
   1. Find the appropriate node group in this cluster.
   1. Click ![ ](/en/assets/more-icon.svg "inline") for the required node group and select **Scaling settings**.
   1. In the window that appears:

      1. Make sure that the **Enable autoscaling** option is disabled.
      1. Set the required number of nodes. It can be changed both up and down.
      1. Click the **Save changes** button.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. [Install Terraform and configure the environment](/en/tools-for-using-services/terraform/quick-start) if it is not already done.

   1. [Make sure](/en/kubernetes/k8s/instructions/manage-cluster) that cluster needed is running.

   1. Change the [vkcs_kubernetes_node_group](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_node_group.md) data source in the Terraform configuration file:

      ```hcl
      ...

      # The configuration already described for the node group
      resource "vkcs_kubernetes_node_group" "k8s-node-group" {
        name = "k8s-node-group"

        ...

        # Make sure that the autoscaling option is disabled (false).
        autoscaling_enabled = false

        node_count = <the required number of nodes>

        ...

      }
      ...
      ```

   1. Check correctness of the Terraform configuration file:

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

   
   
   </tabpanel>
   </tabs>

### Configuring automatic scaling for worker node groups {params[anchor=autoscale_worker_nodes]}

1. [Learn how the horizontal scaling mechanism works](/en/kubernetes/k8s/concepts/scale).

1. [Make sure](/en/tools-for-using-services/account/instructions/project-settings/quotas#project-view-quotas) that there are enough quotas for scaling.

1. Set up automatic scaling:

   <tabs>
   <tablist>
   <tab>Management console</tab>
   <tab>Terraform</tab>
   </tablist>
   <tabpanel>
   
   

   1. Go to [VK Cloud management console](https://msk.cloud.vk.com/app/en).
   1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
   1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
   1. [Make sure](/en/kubernetes/k8s/instructions/manage-cluster) that cluster needed is running.
   1. Find the appropriate node group in this cluster.
   1. Click ![ ](/en/assets/more-icon.svg "inline") for the required node group and select **Scaling settings**.
   1. In the dialog window:

      1. Make sure that the **Enable autoscaling** option is enabled.
      1. Set the necessary number of nodes. It can be changed both upward and downward.
      1. Click the **Save changes** button.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. [Install Terraform and configure the environment](/en/tools-for-using-services/terraform/quick-start) if it is not already done.

   1. [Make sure](/en/kubernetes/k8s/instructions/manage-cluster) that cluster needed is running.

   1. Change the [vkcs_kubernetes_node_group](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_node_group.md) data source in the Terraform configuration file:

      ```hcl
      ...

      # The configuration already described for the node group
      resource "vkcs_kubernetes_node_group" "k8s-node-group" {
        name = "k8s-node-group"

        ...

        # Make sure that the autoscaling option is enabled (true)
        autoscaling_enabled = true

        # Set the number of nodes within which the scaling will be performed
        min_nodes = <minimum number of nodes>
        max_nodes = <maximum number of nodes>

        ...

      }
      ...
      ```

   1. Check correctness of the Terraform configuration file:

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

   
   
   </tabpanel>
   </tabs>
