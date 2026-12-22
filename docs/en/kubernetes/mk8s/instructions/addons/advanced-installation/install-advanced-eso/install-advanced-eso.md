## Before you begin {params[anchor=prep]}


1. Review the [system requirements](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) of the add-on to make sure you have enough resources to install it.
1. (Optional) Perform [manual scaling](/en/kubernetes/mk8s/instructions/scale#scale_worker_nodes) of worker node groups or set up [automatic scaling](/en/kubernetes/mk8s/instructions/scale#autoscale_worker_nodes).

## Installing add-on {params[anchor=installing_addon]}

[Several installation options](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-install-features) are available for the [External Secrets Operator](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-eso) add-on.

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
   </tablist>
   <tabpanel>
   
   

    1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
    1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
    1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
    1. Click the name of the required cluster.
    1. Go to the **Addons** tab.
    1. Click the **Install** button on the `external-secrets-operator` add-on card, then click **Install addon**.
    1. (Optional) Edit:
   
       - the selected version
       - the application name
       - the namespace where to install the add-on
       - the [add-on settings code](#editing_addon_settings_code_during_installation)

         <warn>

         
         Incorrect configuration of the add-on code might lead to issues during the installation process or render the add-on inoperable.
         

         </warn>

    1. Click the **Install addon** button.

       The installation of the add-on in the cluster begins. This process can take a long time.

   
   
   </tabpanel>
   </tabs>

1. (Optional) Learn more about External Secrets Operator in its [official documentation](https://external-secrets.io/v2.5.0/guides/introduction/).
1. (Optional) Review the [Using External Secrets Operator](/en/kubernetes/mk8s/how-to-guides/external-secrets-operator) section for the details on working with the add-on.

</tabpanel>
<tabpanel>



1. Prepare a dedicated group of worker nodes to install the add-on, if it has not already been done:

   <tabs>
   <tablist>
   <tab>Management console</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
    1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
    1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
    1. Find the cluster you need in the list.

    1. Make sure that the cluster has a dedicated group of worker nodes that host add-ons.

       If there is no such group — [add it](/en/kubernetes/mk8s/instructions/manage-node-group#add_group).

    1. [Customise](/en/kubernetes/mk8s/instructions/manage-node-group#labels_taints) for this node group, if it hasn't already been done:

        - Kubernetes labels: key `addonNodes`, value `dedicated`.
        - Node taints: effect `NoSchedule`, key `addonNodes`, value `dedicated`.

   
   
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
    1. Click the **Install** button on the `external-secrets-operator` add-on card, then click **Install addon**.
    1. (Optional) Edit:

       - the selected version
       - the application name
       - the namespace where to install the add-on
       - the [add-on settings code](#editing_addon_settings_code_during_installation)

    1. Set the necessary tolerations and nodeSelector in the add-on settings code:

       <tabs>
       <tablist>
       <tab>Tolerations</tab>
       <tab>nodeSelector</tab>
       </tablist>
       <tabpanel>
       
       

       ```yaml
       tolerations:
         - key: "addonNodes"
           operator: "Equal"
           value: "dedicated"
           effect: "NoSchedule"
       ```

       Set this exception for the `tolerations` field.

       
       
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

       
       Incorrect configuration of the add-on code might lead to issues during the installation process or render the add-on inoperable.
       

       </warn>

    1. Click the **Install addon** button.

       The installation of the add-on in the cluster begins. This process can take a long time.

   
   
   </tabpanel>
   </tabs>

1. (Optional) Learn more about External Secrets Operator in its [official documentation](https://external-secrets.io/v2.5.0/guides/introduction/).
1. (Optional) Review the [Using External Secrets Operator](/en/kubernetes/mk8s/how-to-guides/external-secrets-operator) section for the details on working with the add-on.

</tabpanel>
<tabpanel>



<info>



When installing the add-on this way, its code cannot be edited.

If this does not suit you, perform a **standard installation** or **installation on dedicated worker nodes**.

</info>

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
    1. Click the **Install** button on the `external-secrets-operator` add-on card, then click **Install addon**.
    1. (Optional) Edit:

       - the selected version
       - the application name
       - the namespace where to install the add-on

    1. Click the **Install addon** button.

       The installation of the add-on in the cluster begins. This process can take a long time.

   
   
   </tabpanel>
   </tabs>

1. (Optional) Learn more about External Secrets Operator in its [official documentation](https://external-secrets.io/v2.5.0/guides/introduction/).
1. (Optional) Review the [Using External Secrets Operator](/en/kubernetes/mk8s/how-to-guides/external-secrets-operator) section for the details on working with the add-on.

</tabpanel>
</tabs>

## Editing add-on settings code during installation {params[anchor=editing_addon_settings_code_during_installation]}

Editing the add-on code is applicable for standard installation and installation on dedicated worker nodes.

You can find the full add-on settings code along with the description of the fields on [GitHub](https://github.com/external-secrets/external-secrets/blob/v2.5.0/deploy/charts/external-secrets/values.yaml).

Once done with editing the add-on code, continue with the installation process.