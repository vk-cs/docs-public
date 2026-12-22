<warn>


The add-on requires Kubernetes of [version 1.33](/en/kubernetes/mk8s/concepts/versions/version-support) or higher.

</warn>

## Before you begin {params[anchor=prep]}


1. Review the [system requirements](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) of the add-on to make sure you have enough resources to install it.
1. (Optional) Perform [manual scaling](/en/kubernetes/mk8s/instructions/scale#scale_worker_nodes) of worker node groups or set up [automatic scaling](/en/kubernetes/mk8s/instructions/scale#autoscale_worker_nodes).

## Installing add-on {params[anchor=installing_addon]}

The [HAMi](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-hami) add-on only works on [worker nodes with GPU](/en/kubernetes/mk8s/concepts/flavors#gpu), so you can only install it on [dedicated worker nodes](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-install-features). To be able to add worker nodes with GPU to the cluster, [connect](https://cloud.vk.com/cloud-gpu/) the Cloud GPU service first.

1. Prepare a dedicated group of worker nodes for installing the add-on, if not done so already:

   <tabs>
   <tablist>
   <tab>Management console</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
    1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
    1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
    1. Find the cluster you need in the list.

    1. Make sure that the cluster has a dedicated group of worker nodes with GPUs on which add-ons are hosted.

       If there is no such group, [add it](/en/kubernetes/mk8s/instructions/manage-node-group#add_group).

    1. (Optional) If nodes with GPUs should only run processes that require GPU resources, [set](/en/kubernetes/mk8s/instructions/manage-node-group#labels_taints) a taint for this node group, specifying:

        - `NoSchedule` effect
        - `nvidia.com/gpu` key
        - `gpu` value

   
   
   </tabpanel>
   </tabs>

1. Install the add-on:

   <tabs>
   <tablist>
   <tab>Management console</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
    1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
    1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
    1. Click the name of the required cluster.
    1. Go to the **Addons** tab.
    1. Click the **Install** button on the `hami` add-on card, then click **Install addon**.
    1. (Optional) Edit:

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
   </tabs>

1. (Optional) Learn more about HAMi in its [official documentation](https://project-hami.io/docs/).

## Editing add-on settings code during installation {params[anchor=editing_addon_code]}

You can find the full add-on settings code along with the description of the fields on [GitHub](https://github.com/Project-HAMi/HAMi/blob/master/charts/hami/values.yaml).

<err>


Do not remove the `"mcs.mail.ru/gpu-exists"` field and its value `true`.

</err>

Once done with editing the add-on code, continue with the installation process.
