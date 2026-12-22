## Before you begin {params[anchor=prep]}


1. Review the [system requirements](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) of the add-on to make sure you have enough resources to install it.
1. (Optional) Perform [manual scaling](/en/kubernetes/mk8s/instructions/scale#scale_worker_nodes) of worker node groups or set up [automatic scaling](/en/kubernetes/mk8s/instructions/scale#autoscale_worker_nodes).

## Installing add-on {params[anchor=installing_addon]}

The [GPU Operator](/en/kubernetes/k8s/concepts/addons-and-settings/addons#k8s-addons-gpu-operator) addon works on worker nodes with GPU, so only [installation on dedicated nodes](/en/kubernetes/k8s/concepts/addons-and-settings/addons#k8s-addons-install-features) is available for it. To be able to add worker nodes with GPU to the cluster, [connect](https://cloud.vk.com/cloud-gpu/) the Cloud GPU service.

1. Prepare a dedicated group of worker nodes for installing the add-on, if not done so already:

   <tabs>
   <tablist>
   <tab>Management console</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
   1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
   1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
   1. Click the name of the cluster.
   1. Make sure that the cluster has a dedicated group of worker nodes with GPUs on which addons are hosted. 
   
      If there is no such group, [add it](/en/kubernetes/k8s/instructions/manage-node-group#add_group).

   1. (Optional) If nodes with GPUs should only run processes that require GPU resources, [set](/en/kubernetes/k8s/instructions/manage-node-group#labels_taints) a taint for this node group:

      - effect `NoSchedule`
      - key `nvidia.com`
      - value `gpu`

   
   
   </tabpanel>
   </tabs>

1. Install the add-on:

   <tabs>
   <tablist>
   <tab>Management console</tab>
   <tab>Terraform</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
   1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
   1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
   1. Click the name of the cluster.
   1. Go to the **Addons** tab.
   1. Click the **Install** button on the `gpu-operator` add-on card, then click **Install addon**.
   1. (Optional) Edit the following:

      - the selected version
      - the application name
      - the namespace where to install the add-on
      - the [add-on settings code](#editing_addon_code)

      <warn>

      

      Incorrect configuration of the add-on code might lead to issues during the installation process or render the add-on inoperable.

      

      </warn>
      
   1. Click the **Install addon** button.

      The installation of the add-on in the cluster begins. This process can take a long time.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. [Install Terraform and configure the environment](/en/tools-for-using-services/terraform/quick-start), if it is not already done.
   1. Add to your Terraform configuration files that describe the cluster:

      - the [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md) resource
      - the [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) data source
      - the [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md) data source

      If necessary, adapt the given examples of the resource and the data sources usage to your task and Terraform configuration.

   1. Make sure the configuration files are correct and contain the necessary changes:

      ```console
      terraform validate && terraform plan
      ```

   1. Apply the changes:

      ```console
      terraform apply
      ```

   
   
   </tabpanel>
   </tabs>

1. (Optional) [Read](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html) the official NVIDIA documentation about working with the add-on.

## Editing add-on settings code during installation {params[anchor=editing_addon_code]}

You can find the full add-on settings code along with the description of the fields on [GitHub](https://github.com/NVIDIA/k8s-device-plugin?tab=readme-ov-file#nvidia-device-plugin-for-kubernetes).

<err>



Do not delete the `"mcs.mail.ru/gpu-exists"` parameter and its `true` value.

The parameter is responsible for installing the nfd-worker plugin only on nodes with a GPU. If you delete the parameter and value, nfd-worker and its accompanying plugins are installed on all cluster nodes, which leads to increased resource consumption.

</err>

Once done with editing the add-on code, continue with the installation process.
