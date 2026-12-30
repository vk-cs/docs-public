<warn>


You cannot manage [VK Data Platform](/en/data-platform) clusters via the Managed Containers service. To do that, use the VK Data Platform section of the VK Cloud management console.

</warn>

## Start or stop cluster

### Start cluster {params[anchor=start]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



This is a group operation: if necessary, you can start several stopped clusters at once by selecting them with checkboxes.

To start a cluster:

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Use the checkbox to select the required cluster.
1. Click the **Launch** button.
1. Confirm the operation.

</tabpanel>
</tabs>

### Stop cluster {params[anchor=stop]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



This is a group operation: if necessary, you can stop several started clusters at once by selecting them with checkboxes.

To stop a cluster:

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Use the checkbox to select the required cluster.
1. Click the **Stop** button.
1. Confirm the operation.

</tabpanel>
</tabs>

## Get cluster information

Different information is available for running and stopped clusters. Terraform allows you to get only part of the information about the cluster.

<tabs>
<tablist>
<tab>Management console</tab>
<tab>Terraform</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Click on the name of the required cluster. A page with information opens.

</tabpanel>
<tabpanel>




1. Make sure that the Terraform configuration file is valid.

   If the parameters of the cluster that is managed using Terraform have been changed via the management console account, the configuration file will not reflect these changes. When these changes are applied, they may be overwritten or cause the cluster to malfunction. To check whether the configuration has been changed:

   1. Run the command:

      ```console
      terraform apply -refresh-only
      ```
   1. Confirm the changes if satisfied with them.

   For more details, refer to the [Using Terraform](/en/kubernetes/k8s/instructions/helpers/terraform-howto) section.
1. Run the command:

   ```console
   terraform state show vkcs_kubernetes_cluster.<RESOURCE_NAME>
   ```
   Here, `<RESOURCE_NAME>` is the cluster resource name in the Terraform configuration file.

1. Examine the available information in the output of the command.

</tabpanel>
</tabs>

## Get props for connecting to the cluster

Available props:

- `kubectl` configuration file;
- Kubernetes Dashboard secret (it can only be obtained when the cluster is running).

The operations to get these props are described in detail in [Connecting](/en/kubernetes/k8s/connect) section.

## Change virtual machine type for master nodes

This operation is described in detail in [Cluster node scaling](/en/kubernetes/k8s/instructions/scale). You can only perform it when the cluster is running.

## Delete cluster {params[anchor=k8s-manage-cluster-delete]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



This is a group operation: if necessary, you can delete multiple clusters at once by selecting them using the checkboxes.

To delete a cluster:

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Perform one of the actions for the required cluster:
   - Select the cluster using the checkbox, then click **Delete**.
   - Click ![ ](/en/assets/more-icon.svg "inline") for the cluster and select **Delete Cluster**.
1. In the window that appears:
   1. Select the option if you want to delete the cluster along with its disks.
   1. Click the **Delete cluster** button.

</tabpanel>
</tabs>
