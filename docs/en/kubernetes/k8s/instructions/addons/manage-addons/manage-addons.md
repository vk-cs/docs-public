In Managed Containers, you can install [add-ons](/en/kubernetes/k8s/concepts/addons-and-settings/addons) in Kubernetes clusters both when [creating a cluster using Terraform](/en/kubernetes/k8s/instructions/create-cluster/create-terraform) and into an existing cluster. You can then view and delete installed add-ons.

## Viewing add-ons {params[anchor=viewing_addons]}

### Add-ons available for installation {params[anchor=addons_available_for_installation]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>Terraform</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. Select the [project](/en/tools-for-using-services/account/concepts/projects) where the cluster is located.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Click the name of the required cluster.
1. Go to the **Addons** tab.

   If there are no add-ons installed in the cluster yet, the cards of available add-ons are shown on this tab in the **Available addons** block.
   If there are already installed add-ons in the cluster, click on the **Add addon** button and look at the cards of available add-ons.

1. Click to the icon ![Information](/en/kubernetes/k8s/instructions/addons/manage-addons/assets/info_icon.svg "inline") on the add-on card to view detailed information about it.

</tabpanel>
<tabpanel>



1. [Install Terraform and configure the environment](/en/tools-for-using-services/terraform/quick-start) if it is not already done.
1. Create a Terraform configuration file by specifying the cluster ID in the [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md) block.
1. Apply the configuration for the `vcs_kubernetes_addons` data source using the command:

   ```console
   terraform apply -target="data.vkcs_kubernetes_addons.<the name of the cluster resource in the Terraform configuration file>"
   ```

1. Run the command:

   ```console
   terraform state show data.vkcs_kubernetes_addons.<the name of the cluster resource in the Terraform configuration file>
   ```

1. See the available information in the output of the command.

</tabpanel>
</tabs>

### Installed add-ons {params[anchor=installed_addons]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>Terraform</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. Select the [project](/en/tools-for-using-services/account/concepts/projects) where the cluster is located.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Click the name of the required cluster.
1. Go to the **Addons** tab.

   The installed add-ons are listed in the table. The table also shows:

   - add-on status information: `Installing`, `Installed`, `Error`, `Deleting`.
   - Additional information about the add-on.

</tabpanel>
<tabpanel>



1. [Install Terraform and configure the environment](/en/tools-for-using-services/terraform/quick-start) if it is not already done.
1. Create a Terraform configuration file by specifying the cluster ID in the [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) block.
1. Apply the configuration for the `vcs_kubernetes_addon` data source using the command:

   ```console
   terraform apply -target="data.vkcs_kubernetes_addon.<the name of the cluster resource in the Terraform configuration file>"
   ```

1. Run the command:

   ```console
   terraform state show data.vkcs_kubernetes_addon.<the name of the cluster resource in the Terraform configuration file>
   ```

1. See the available information in the output of the command.

</tabpanel>
</tabs>

## Installing add-on {params[anchor=installing_addon]}

<warn>



When installing the Docker Registry and Ingress NGINX add-ons, [standard load balancers](/en/networks/balancing/concepts/about#balancing-load-balancer-types) are created for them.

Usage of this load balancer is [charged](/en/networks/vnet/tariffication).

</warn>

The procedure for installing add-ons is discussed in the [relevant section](/en/kubernetes/k8s/instructions/addons/advanced-installation).

## Editing add-on code {params[anchor=editing_addon_code]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. Select the [project](/en/tools-for-using-services/account/concepts/projects) where the cluster is located.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Click the name of the required cluster.
1. Go to the **Addons** tab.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required add-on and select **Edit**.
1. Make the necessary changes to the add-on setup code.
1. Click the **Change settings** button.
1. In the window that opens, confirm the operation.

</tabpanel>
</tabs>

If the edit failed with an error:

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. In the general list of [installed add-ons](#installed_addons), click the **Retry edit** button.
1. Select one of the troubleshooting options:

   - **Restore**: make changes to the latest add-on settings.
   - **Reset**: reset the add-on parameters to the last working state.

1. In the window that opens, make the necessary changes to the add-on settings.
1. Click the **Change settings** button.
1. In the window that opens, confirm the operation.

</tabpanel>
</tabs>

## Updating add-on version {params[anchor=updating_addon_version]}

Only an increase in the add-on version is available.

<warn>



To update some add-ons, you first need to uninstall the previous version.

</warn>

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. Select the [project](/en/tools-for-using-services/account/concepts/projects) where the cluster is located.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Click the name of the required cluster.
1. Go to the **Addons** tab.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required add-on and select **Update**.
1. In the window that opens, review the changes.
1. (Optional) [Update](/en/kubernetes/k8s/instructions/update) the cluster version for compatibility with the add-on.
1. Make the necessary changes to the add-on settings.
1. Click the **Update** button.

</tabpanel>
</tabs>

If the update failed with an error:

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. In the general list of [installed add-ons](#installed_addons), click the **Retry update** button.
1. Select one of the troubleshooting options:

   - **Restore**: make changes to the latest add-on update settings.
   - **Reset**: reset the add-on update settings to the last working state.

1. In the window that opens, make the necessary changes to the add-on settings.
1. Click the **Update** button.

</tabpanel>
</tabs>

## Removing add-on {params[anchor=removing_addon]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>Terraform</tab>
</tablist>
<tabpanel>



This is a group operation: if necessary, you can delete several add-ons at once by selecting them using the checkboxes.

To remove the add-on:

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. Select the [project](/en/tools-for-using-services/account/concepts/projects) where the cluster is located.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Click the name of the required cluster.
1. Go to the **Addons** tab.
1. If you want to remove the External Secrets Operator addon, perform additional steps in advance:

   1. [Verify](/en/kubernetes/k8s/connect/kubectl) you can connect to the cluster via `kubectl`.
   1. Remove all created instances of resources related to the Custom Resource Definitions (CRDs) of the add-on from all namespaces:

      ```console
      kubectl -n <NAMESPACE> delete <RESOURCE_TYPE> <INSTANCE_NAME>
      ```

      Here:

      - `<NAMESPACE>` is the namespace where the created resource instance is located.
      - `<RESOURCE_TYPE>` is the type of the resource created for the add-on. Examples: `ExternalSecret`, `SecretStore`, `ClusterSecretStore`.
      - `<INSTANCE_NAME>` is the name of the instance you want to remove.

      For more details on this process, refer to the [official documentation](https://external-secrets.io/v2.5.0/introduction/getting-started/#uninstalling) of the add-on.

1. Perform one of the actions for the required add-on:

   - Select the add-on using the checkbox, then click **Delete**.
   - Click ![ ](/en/assets/more-icon.svg "inline") for the required add-on and select **Remove addon**.

1. Confirm the action.

</tabpanel>
<tabpanel>



1. [Install Terraform and configure the environment](/en/tools-for-using-services/terraform/quick-start) if it is not already done.
1. In the Terraform configuration file, delete or comment out the block with the add-ons to be deleted.
1. Check out the planned changes:

   ```console
   terraform plan
   ```

1. Apply the changes:

   ```console
   terraform apply
   ```

</tabpanel>
</tabs>

<warn>


Persistent volumes (PVs) created for add-ons are not removed automatically, as they can still contain important data. If necessary, remove them yourself using a [reclaim policy](/en/kubernetes/k8s/concepts/storage#k8s-storage-reclaim-policies).

</warn>

