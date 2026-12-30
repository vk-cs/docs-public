# Cert-operator {params[number=1;position=prefix;anchor=mk8s-install-advanced-cert-operator]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Before you start {params[number=1.1;position=prefix;anchor=mk8s-install-advanced-cert-operator-prep]}


1. Review the [system requirements](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) of the add-on to make sure you have enough resources to install it.
1. (Optional) Perform [manual scaling](/en/kubernetes/mk8s/instructions/scale#scale_worker_nodes) of worker node groups or set up [automatic scaling](/en/kubernetes/mk8s/instructions/scale#autoscale_worker_nodes).

## Installing the add-on {params[number=1.2;position=prefix;anchor=mk8s-install-advanced-cert-operator-install]}

The [cert-operator](../../../../concepts/addons-and-settings/addons#mk8s-addons-cert-operator) add-on runs one pod on each worker node of the cluster. The pods synchronize CA certificates on the nodes. [Standard and quick installation](../../../../concepts/addons-and-settings/addons#mk8s-addons-install-features) are available.

<tabs>
<tablist>
<tab>Standard installation</tab>
<tab>Quick installation</tab>
</tablist>
<tabpanel>



1. Install the add-on:

   <tabs>
   <tablist>
   <tab>Management console</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Navigate](https://msk.cloud.vk.ru/app/) to the VK Cloud management console.
    1. Select the project where the required cluster is located.
    1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
    1. Click the name of the required cluster.
    1. Go to the **Add-ons** tab.
    1. Click the **Install** button on the `cert-operator` add-on card, then click the **Install add-on** button.
    1. (Optional) Edit:

        - the selected version
        - the application name
        - the name of the namespace where the add-on will be installed (`cert-operator` by default)
        - the [add-on configuration code](#mk8s-install-advanced-cert-operator-edit-code)

          <warn>

          
          An incorrectly specified configuration code may cause errors during installation or make the add-on inoperable.
          

          </warn>

    1. Click the **Install add-on** button.

       The add-on installation in the cluster will start. This process may take a long time.

   
   
   </tabpanel>
   </tabs>

1. (Optional) [Review the how-to guide on using cert-operator](../../../../how-to-guides/cert-operator#mk8s-cert-operator).

</tabpanel>
<tabpanel>



<info>


The add-on configuration code cannot be edited during quick installation.

</info>

1. Install the add-on:

   <tabs>
   <tablist>
   <tab>Management console</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Navigate](https://msk.cloud.vk.ru/app/) to the VK Cloud management console.
    1. Select the project where the required cluster is located.
    1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
    1. Click the name of the required cluster.
    1. Go to the **Add-ons** tab.
    1. Click the **Install** button on the `cert-operator` add-on card, then click the **Install add-on** button.
    1. (Optional) Edit:

        - the selected version
        - the application name
        - the name of the namespace where the add-on will be installed (`cert-operator` by default)

    1. Click the **Install add-on** button.

       The add-on installation in the cluster will start. This process may take a long time.

   
   
   </tabpanel>
   </tabs>

1. (Optional) [Review the how-to guide on using cert-operator](../../../../how-to-guides/cert-operator#mk8s-cert-operator).

</tabpanel>
</tabs>

## Editing the add-on configuration code during installation {params[number=1.3;position=prefix;anchor=mk8s-install-advanced-cert-operator-edit-code]}

You can edit the add-on code only during standard installation.

In the code, you can change the `reconcileInterval` parameter. It sets the interval at which the add-on synchronizes CA certificates on the worker nodes of the cluster. The default value is `30s`.

You set other parameters of the add-on pods (`tolerations`, `nodeSelector`, `affinity`, `priorityClassName`, and others) in the same way as for other Kubernetes resources. To limit the nodes on which the add-on synchronizes CA certificates, use `nodeSelector`, `affinity`, or `tolerations`.

After editing the code, continue the add-on installation.
