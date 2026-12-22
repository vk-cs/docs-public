## Before you begin {params[anchor=prep]}


1. Review the [system requirements](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) of the add-on to make sure you have enough resources to install it.
1. (Optional) Perform [manual scaling](/en/kubernetes/mk8s/instructions/scale#scale_worker_nodes) of worker node groups or set up [automatic scaling](/en/kubernetes/mk8s/instructions/scale#autoscale_worker_nodes).
1. [Create](/ru/storage/s3/instructions/access-management/access-keys#s3-instructions-access-keys-new-account-access-key "change-lang") a VK Object Storage account and save the **Access Key ID** and **Secret Key** values on your device. Use these values when installing the addon so that it has access to the required VK Object Storage.

   If you want to use another S3-compatible storage, get this authorization data from your vendor.

## Installing add-on {params[anchor=installing_addon]}

[Several installation options](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-install-features) are available for the [S3-CSI](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-s3) add-on.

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
    1. Click the **Install** button on the `s3-csi` add-on card, then click **Install addon**.

    
    1. Edit if necessary:
    
       - the selected version
       - the application name
       - the namespace where to install the add-on
    
    1. Configure the addon code to work with the S3-compatible storage. To do this, add the required values to the `secret` block:
    
       ```console
       secret:
        ...
        # S3 Access Key ID
        accessKey: "<ACCESS_KEY_ID>"
        # S3 Secret Key
        secretKey: "<SECRET_KEY>"
        # The endpoint of the S3 service to be used. You can provide a custom S3 endpoint address.
        # Defaults to the VK Object Storage URL.
        endpoint: "{{ <STORAGE_URL> }}"
        # The S3 service region to be used.
        region: "<REGION>"
       ```
       Here:
    
        - `<ACCESS_KEY_ID>` ans `<SECRET_KEY>` are the values you copied when creating the VK Object Storage account.
        - `<STORAGE_URL>` is the endpoint of the S3-compatible storage API. If you are using VK Object Storage, you do not need to specify this parameter, it is set by default.
        - `<REGION>` is the region of the object storage. If you are using VK Object Storage, you do not need to specify this parameter. For other object storages, refer to the official documentation of your vendor to learn whether this parameter is required.
    
    1. If necessary, add other changes to the [add-on settings code](#edit-code).
    
       <warn>

       
       Incorrect configuration of the add-on code might lead to issues during the installation process or render the add-on inoperable.
       

       </warn>

    1. Click the **Install addon** button.

       The installation of the add-on in the cluster begins. This process can take a long time.

   
   
   </tabpanel>
   </tabs>

1. (Optional) Learn more about S3-CSI in its [official documentation](https://github.com/yandex-cloud/k8s-csi-s3/blob/master/README.md).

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
    1. Click the **Install** button on the `s3-csi` add-on card, then click **Install addon**.

   
   1. Edit if necessary:
   
      - the selected version
      - the application name
      - the namespace where to install the add-on
   
   1. Configure the addon code to work with the S3-compatible storage. To do this, add the required values to the `secret` block:
   
      ```console
      secret:
       ...
       # S3 Access Key ID
       accessKey: "<ACCESS_KEY_ID>"
       # S3 Secret Key
       secretKey: "<SECRET_KEY>"
       # The endpoint of the S3 service to be used. You can provide a custom S3 endpoint address.
       # Defaults to the VK Object Storage URL.
       endpoint: "{{ <STORAGE_URL> }}"
       # The S3 service region to be used.
       region: "<REGION>"
      ```
      Here:
   
       - `<ACCESS_KEY_ID>` ans `<SECRET_KEY>` are the values you copied when creating the VK Object Storage account.
       - `<STORAGE_URL>` is the endpoint of the S3-compatible storage API. If you are using VK Object Storage, you do not need to specify this parameter, it is set by default.
       - `<REGION>` is the region of the object storage. If you are using VK Object Storage, you do not need to specify this parameter. For other object storages, refer to the official documentation of your vendor to learn whether this parameter is required.
   
   1. If necessary, add other changes to the [add-on settings code](#edit-code).
   
      <warn>

      
      Incorrect configuration of the add-on code might lead to issues during the installation process or render the add-on inoperable.
      

      </warn>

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

    1. Click the **Install addon** button.

       The installation of the add-on in the cluster begins. This process can take a long time.

   
   
   </tabpanel>
   </tabs>

1. (Optional) Learn more about S3-CSI in its [official documentation](https://github.com/yandex-cloud/k8s-csi-s3/blob/master/README.md).

</tabpanel>
<tabpanel>



<info>



When installing the add-on this way, its code cannot be edited.

If this does not suit you, perform a standard installation or installation on dedicated worker nodes.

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
    1. Click the **Install** button on the `s3-csi` add-on card, then click **Install addon**.
    1. (Optional) Edit:

       - the selected version
       - the application name
       - the namespace where to install the add-on

    1. Click the **Install addon** button.

       The installation of the add-on in the cluster begins. This process can take a long time.

   
   
   </tabpanel>
   </tabs>

1. (Optional) Learn more about S3-CSI in its [official documentation](https://github.com/yandex-cloud/k8s-csi-s3/blob/master/README.md).

</tabpanel>
</tabs>

## Editing add-on settings code during installation {params[anchor=edit-code]}

Editing the add-on code is applicable for standard installation and installation on dedicated worker nodes.

You can find the full add-on settings code along with the description of the fields on [GitHub](https://github.com/yandex-cloud/k8s-csi-s3/blob/master/deploy/helm/csi-s3/values.yaml).

Once done with editing the add-on code, continue with the installation process.
