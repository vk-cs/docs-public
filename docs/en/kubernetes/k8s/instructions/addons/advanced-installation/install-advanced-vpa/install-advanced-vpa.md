# Vertical Pod Autoscaler {params[number=1;position=prefix;anchor=k8s-install-advanced-vpa]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Preparatory steps {params[number=1.1;position=prefix;anchor=k8s-install-advanced-vpa-prep]}


1. Review the [system requirements](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) of the add-on to make sure you have enough resources to install it.
1. (Optional) Perform [manual scaling](/en/kubernetes/mk8s/instructions/scale#scale_worker_nodes) of worker node groups or set up [automatic scaling](/en/kubernetes/mk8s/instructions/scale#autoscale_worker_nodes).

## Installing the add-on {params[number=1.2;position=prefix;anchor=k8s-install-advanced-vpa-install]}

Several [installation options](../../../../concepts/addons-and-settings/addons#k8s-addons-install-features) are available for the add-on.

<tabs>
<tablist>
<tab>Standard installation</tab>
<tab>Installation on dedicated worker nodes</tab>
<tab>Quick installation</tab>
</tablist>
<tabpanel>



1. Install the add-on:

   <tabs>
   <tablist>
   <tab>Management console</tab>
   <tab>Terraform</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
    1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired cluster is located.
    1. Go to the **Kubernetes Clusters → Kubernetes Clusters** section.
    1. Click the name of the desired cluster.
    1. Go to the **Add-ons** tab.
    1. Click **Install** on the `vpa` add-on card and click **Install add-on**.
    1. (Optional) Edit:

        - the selected version;
        - the application name;
        - the name of the namespace where the add-on will be installed;
        - [the add-on configuration code](#k8s-install-advanced-vpa-edit-code).

          <warn>

          
          An incorrectly specified configuration code may cause errors during installation or make the add-on inoperable.
          

          </warn>

    1. Click **Install add-on**.

       The add-on installation in the cluster will begin. This process may take a long time.

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. [Install Terraform and configure the environment](../../../../../../tools-for-using-services/terraform/quick-start) if this has not been done yet.
    1. Add to your Terraform configuration files that describe the cluster:

        - the [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md) resource;
        - the [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) data source;
        - the [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md) data source.

       If necessary, adapt the resource and data source usage examples provided at the links to your task and Terraform configuration. For example, you can edit the add-on configuration code by changing the `vkcs_kubernetes_addon` resource.

       <warn>

       
       An incorrectly specified configuration code may cause errors during installation or make the add-on inoperable.
       

       </warn>

    1. Make sure that the configuration files are correct and contain the necessary changes:

       ```console
       terraform validate && terraform plan
       ```

    1. Apply the changes:

       ```console
       terraform apply
       ```

   
   
   </tabpanel>
   </tabs>

1. (Optional) [Review the official VPA documentation on working with the add-on](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler#readme).

</tabpanel>
<tabpanel>



1. Prepare a dedicated worker node group for installing the add-on, if this has not been done yet:

   <tabs>
   <tablist>
   <tab>Management console</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
    1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired cluster is located.
    1. Go to the **Kubernetes Clusters → Kubernetes Clusters** section.
    1. Find the desired cluster in the list.

    1. Make sure that the cluster has a dedicated worker node group where the add-ons will be placed.

       If there is no such group, [add it](../../../manage-node-group#k8s-manage-node-group-add-group).

    1. [Set](../../../manage-node-group#k8s-manage-node-group-labels-taints) for this node group, if this has not been done yet:

        - **Label**: key `addonNodes`, value `dedicated`.
        - **Taint**: effect `NoSchedule`, key `addonNodes`, value `dedicated`.

   
   
   </tabpanel>
   </tabs>

1. Install the add-on:

   <tabs>
   <tablist>
   <tab>Management console</tab>
   <tab>Terraform</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
    1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired cluster is located.
    1. Go to the **Kubernetes Clusters → Kubernetes Clusters** section.
    1. Click the name of the desired cluster.
    1. Go to the **Add-ons** tab.
    1. Click **Install** on the `vpa` add-on card and click **Install add-on**.
    1. (Optional) Edit:

        - the selected version;
        - the application name;
        - the name of the namespace where the add-on will be installed;
        - [the add-on configuration code](#k8s-install-advanced-vpa-edit-code).

    1. Set the required tolerations and node selectors in the add-on configuration code:

       <tabs>
       <tablist>
       <tab>Tolerations</tab>
       <tab>Node selectors</tab>
       </tablist>
       <tabpanel>
       
       

       ```yaml
       tolerations:
         - key: "addonNodes"
           operator: "Equal"
           value: "dedicated"
           effect: "NoSchedule"
       ```

       Set this toleration for the `tolerations` field.

       
       
       </tabpanel>
       <tabpanel>
       
       

       ```yaml
       nodeSelector:
         addonNodes: dedicated
       ```

       Set this selector for the `nodeSelector` field.

       
       
       </tabpanel>
       </tabs>

       <warn>

       
       An incorrectly specified configuration code may cause errors during installation or make the add-on inoperable.
       

       </warn>

    1. Click **Install add-on**.

       The add-on installation in the cluster will begin. This process may take a long time.

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. [Install Terraform and configure the environment](../../../../../../tools-for-using-services/terraform/quick-start) if this has not been done yet.
    1. Add to your Terraform configuration files that describe the cluster:

        - the [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md) resource;
        - the [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) data source;
        - the [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md) data source.

       If necessary, adapt the resource and data source usage examples provided at the links to your task and Terraform configuration.

    1. Make sure that the configuration files are correct and contain the necessary changes:

       ```console
       terraform validate && terraform plan
       ```

    1. Apply the changes:

       ```console
       terraform apply
       ```

   
   
   </tabpanel>
   </tabs>

1. (Optional) [Review the official VPA documentation on working with the add-on](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler#readme).

</tabpanel>
<tabpanel>



<info>


During quick installation, the add-on configuration code is not edited.

If this does not suit you, perform a **standard installation** or an **installation on dedicated worker nodes**.

</info>

1. Install the add-on:

   <tabs>
   <tablist>
   <tab>Management console</tab>
   <tab>Terraform</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
    1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired cluster is located.
    1. Go to the **Kubernetes Clusters → Kubernetes Clusters** section.
    1. Click the name of the desired cluster.
    1. Go to the **Add-ons** tab.
    1. Click **Install** on the `vpa` add-on card and click **Install add-on**.
    1. (Optional) Edit:

        - the selected version;
        - the application name;
        - the name of the namespace where the add-on will be installed.

    1. Click **Install add-on**.

       The add-on installation in the cluster will begin. This process may take a long time.

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. [Install Terraform and configure the environment](../../../../../../tools-for-using-services/terraform/quick-start) if this has not been done yet.
    1. Add to your Terraform configuration files that describe the cluster:

        - the [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md) resource;
        - the [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) data source;
        - the [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md) data source.

       If necessary, adapt the resource and data source usage examples provided at the links to your task and Terraform configuration.

    1. Make sure that the configuration files are correct and contain the necessary changes:

       ```console
       terraform validate && terraform plan
       ```

    1. Apply the changes:

       ```console
       terraform apply
       ```

   
   
   </tabpanel>
   </tabs>

1. (Optional) [Review the official VPA documentation on working with the add-on](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler#readme).

</tabpanel>
</tabs>

## Editing the add-on configuration code during installation {params[number=1.3;position=prefix;anchor=k8s-install-advanced-vpa-edit-code]}

Editing the add-on code is applicable for the standard installation and the installation on dedicated worker nodes.

The full add-on configuration code along with the field descriptions is available on [GitHub](https://github.com/kubernetes/autoscaler/blob/master/vertical-pod-autoscaler/docs/flags.md).

After editing the code, [continue installing the add-on](#k8s-install-advanced-vpa-install).