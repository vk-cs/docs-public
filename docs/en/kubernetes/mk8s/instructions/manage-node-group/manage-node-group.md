<warn>



Before performing any operation on a cluster from Terraform, read the information in [Using Terraform](/en/kubernetes/mk8s/instructions/helpers/terraform-howto#features_of_using_terraform_to_manage_the_container_service).

</warn>

## Add worker node group {params[anchor=add_group]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required cluster and select **Add node group**.
1. Set [settings](/en/kubernetes/mk8s/instructions/helpers/node-group-settings) for the node group.
1. Click the **Add node group** button.

</tabpanel>
</tabs>

## Customize scaling options {params[anchor=scaling_options]}

You can change the size of a group of worker nodes manually or configure automatic scaling. You can also change the configuration template of VMs for an already existing group of worker nodes.

These operations are described in detail in [Scaling cluster nodes](/en/kubernetes/mk8s/instructions/scale) section.

## Customise labels and taints {params[anchor=labels_taints]}


<warn>



Configure taints with caution if the node already hosts a workload.

Re-configuring taints can cause pods to be evicted to other nodes. If they do not have enough resources to host the pods, it can lead to partial or complete inaccessibility of applications that use the pods.

</warn>

Labels and taints can be set both with the interfaces supported by the VK Cloud platform (management console and Terraform) and with `kubectl`. When assigning labels and taints, keep in mind that labels and taints set via the platform interfaces are periodically synchronized with the Kubernetes cluster (in one direction only). During synchronization, labels and taints set with the platform overwrite labels and taints that were set with `kubectl` if their keys match. Other labels and taints that were set with `kubectl` and were not overwritten by values from the platform are valid in the cluster, but are not displayed, e.g. in the Terraform state or management console.

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Locate the required cluster and node group.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required node group and select **Labels and Taints**.
1. Do the necessary actions.

   - Manage labels:
     - Add a new label as a key/value pair.
     - Change the key or value of the existing label.
     - Delete existing label.

   - Manage taints:
     - Add a new taint by specifying its effect and label as a key/value pair.
     - Modify existing taint.
     - Delete existing taint.

</tabpanel>
</tabs>

See [Labels and taints](/en/kubernetes/mk8s/reference/labels-and-taints) for details.

## Configure security groups {params[anchor=mk8s-manage-node-group-security-groups]}

For a worker node group on virtual machines, you can assign custom [security groups](/en/networks/vnet/instructions/secgroups#vnet-secgroups) from your project. For details, see [Network in cluster](/en/kubernetes/mk8s/concepts/network#mk8s-network-sg-node-groups).

### Assign security group to node group {params[anchor=mk8s-manage-node-group-security-groups-assign]}

<warn>


After you assign the first custom security group to a node group, the `<CLUSTER_NAME>-minion` group is replaced with a service group. Traffic that the `<CLUSTER_NAME>-minion` group allowed might get blocked. Before you assign a group, make sure that your custom security groups include the [access rules](/en/kubernetes/mk8s/concepts/network#mk8s-network-sg-recommended-rules) for your traffic.

For details, refer to [Network in cluster](/en/kubernetes/mk8s/concepts/network#mk8s-network-sg-node-groups).

</warn>

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Locate the required cluster and node group.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required node group and select **Firewall settings**.

   The page with the list of project security groups opens. If the required security group is not in the list:

   1. [Create it](/en/networks/vnet/instructions/secgroups#vnet-secgroups-add) and [add rules](/en/networks/vnet/instructions/secgroups#vnet-secgroups-add-rule) in **Virtual networks** → **Firewall settings**.
   1. Return to the **Firewall settings** page for the node group.

1. Click ![ ](/en/assets/more-icon.svg "inline") for the required security group and select **Apply**.
1. Confirm the action.

</tabpanel>
</tabs>

### Unassign security group from node group {params[anchor=mk8s-manage-node-group-security-groups-unassign]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Locate the required cluster and node group.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required node group and select **Firewall settings**.

   The page with the list of project security groups opens.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the assigned security group and select **Disable for instance**.
1. Confirm the action.

   <info>

   
   If you unassign the last custom security group, the service group is automatically replaced with the `<CLUSTER_NAME>-minion` group, which allows all traffic. This restores the default state.
   

   </info>

</tabpanel>
</tabs>

## Configure update settings {params[anchor=configure_node_update]}

To increase update speed, the container service updates multiple nodes in a group at once. To keep your applications and services available during the update process, specify the maximum percentage of unavailable nodes for the node group before [updating the cluster](/en/kubernetes/mk8s/instructions/update).

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Locate the cluster with the node group that you want to change the update settings for.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required node group and select **Node update**.
1. Change the percentage of unavailable nodes as necessary.
1. Click the **Save settings** button.

</tabpanel>
</tabs>

For more details on the update process, refer to [Cluster version update](/en/kubernetes/mk8s/concepts/update).

## Delete node group {params[anchor=delete_node_group]}

This operation can only be performed when the cluster is running.

The single cluster node group cannot be deleted from the management console. However, you can do it with Terraform.

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Locate the required cluster and node group.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required node group and select **Delete**.
1. Click the **Confirm** button.

</tabpanel>
</tabs>
