# DRA Driver for NVIDIA GPUs {params[number=1;position=prefix;anchor=mk8s-install-advanced-dra]}



<info>


This article was translated with the help of artificial intelligence.

</info>

<warn>


The add-on requires Kubernetes [version 1.34](../../../../concepts/versions/version-support#mk8s-version-support) or higher.

</warn>

## Preparation steps {params[number=1.1;position=prefix;anchor=mk8s-install-advanced-dra-prep]}


1. Review the [system requirements](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) of the add-on to make sure you have enough resources to install it.
1. (Optional) Perform [manual scaling](/en/kubernetes/mk8s/instructions/scale#scale_worker_nodes) of worker node groups or set up [automatic scaling](/en/kubernetes/mk8s/instructions/scale#autoscale_worker_nodes).

## Installing the add-on {params[number=1.2;position=prefix;anchor=mk8s-install-advanced-dra-install]}

The [DRA Driver for NVIDIA GPUs](../../../../concepts/addons-and-settings/addons#mk8s-addons-dra) add-on runs on [worker nodes with GPUs](../../../../concepts/flavors#mk8s-flavors-gpu), so only [installation on dedicated nodes](../../../../concepts/addons-and-settings/addons#mk8s-addons-install-features) is available for it. To add worker nodes with GPUs to the cluster, first [connect](../../../../../../computing/gpu/connect#gpu-connect) the Cloud GPU service.

1. Prepare a dedicated worker node group for the add-on installation, if not done yet:

   <tabs>
   <tablist>
   <tab>Management console</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Navigate](https://msk.cloud.vk.ru/app/) to the VK Cloud management console.
    1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired cluster is located.
    1. Go to the **Kubernetes Clusters → Kubernetes Clusters** section.
    1. Find the desired cluster in the list.

    1. Make sure the cluster has a dedicated worker node group with GPUs where the add-ons will be deployed.

       If there is no such group, [add one](../../../manage-node-group#mk8s-manage-node-group-add-group).

    1. (Optional) If only processes that require GPU resources should run on the nodes with GPUs, [apply](../../../manage-node-group#mk8s-manage-node-group-labels-taints) a taint to this node group:

        - the `NoSchedule` effect;
        - the `nvidia.com/gpu` key;
        - the `gpu` value.

   
   
   </tabpanel>
   </tabs>

1. Install the add-on:

   <tabs>
   <tablist>
   <tab>Management console</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Navigate](https://msk.cloud.vk.ru/app/) to the VK Cloud management console.
    1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired cluster is located.
    1. Go to the **Kubernetes Clusters → Kubernetes Clusters** section.
    1. Click the name of the desired cluster.
    1. Go to the **Add-ons** tab.
    1. Click the **Install** button on the `dra-driver-nvidia-gpu` add-on card and click the **Install add-on** button.
    1. (Optional) Edit:

        - the selected version;
        - the application name;
        - the name of the namespace where the add-on will be installed;
        - the [add-on configuration code](#mk8s-install-advanced-dra-edit-code).
       
          <warn>

          
          An incorrectly specified configuration code may cause errors during installation or make the add-on inoperable.
          

          </warn>

    1. Click the **Install add-on** button.

       The add-on installation in the cluster will start. This process may take a long time.

   
   
   </tabpanel>
   </tabs>

1. (Optional) [Review the official documentation on working with the DRA driver for GPUs](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/).

## Editing the add-on configuration code during installation {params[number=1.3;position=prefix;anchor=mk8s-install-advanced-dra-edit-code]}

The full add-on configuration code along with field descriptions is available on [GitHub](https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/blob/v0.5.0/deployments/helm/dra-driver-nvidia-gpu/values.yaml). 

<err>


Do not delete the `"mcs.mail.ru/gpu-exists"` field or its `true` value.

This field is responsible for installing the nfd-worker plugin only on nodes with GPUs. If the field and value are deleted, nfd-worker will be installed on all cluster nodes, which will lead to increased resource consumption.

</err>

After editing the code, continue the add-on installation.