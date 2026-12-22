# Velero {params[number=1;position=prefix;anchor=mk8s-install-advanced-velero]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Preparatory steps {params[number=1.1;position=prefix;anchor=mk8s-install-advanced-velero-prep]}


1. Review the [system requirements](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) of the add-on to make sure you have enough resources to install it.
1. (Optional) Perform [manual scaling](/en/kubernetes/mk8s/instructions/scale#scale_worker_nodes) of worker node groups or set up [automatic scaling](/en/kubernetes/mk8s/instructions/scale#autoscale_worker_nodes).

1. Prepare storage in the [VK Object Storage](../../../../../../storage/s3/concepts/about#s3-concepts-about) service where the backups created by Velero will be stored. To do this:
   1. [Create a bucket](../../../../../../storage/s3/instructions/buckets/create-bucket#s3-instructions-create-bucket) with the `Hotbox` storage class.
   1. [Create an account](../../../../../../storage/s3/instructions/access-management/access-keys#s3-instructions-access-keys-new-account-access-key) in VK Object Storage and save the key ID (**Access Key ID**) and the secret key (**Secret Key**) on your device.
   
   Use these credentials when installing the add-on.

## Installing the add-on {params[number=1.2;position=prefix;anchor=mk8s-install-advanced-velero-install]}

The [Velero](../../../../concepts/addons-and-settings/addons#mk8s-addons-velero) add-on offers [several installation options](../../../../concepts/addons-and-settings/addons#mk8s-addons-install-features).

<tabs>
<tablist>
<tab>Standard installation</tab>
<tab>Installation on dedicated worker nodes</tab>
</tablist>
<tabpanel>



1. Install the add-on:

   <tabs>
   <tablist>
   <tab>Management console</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
    1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired cluster is located.
    1. Go to the **Kubernetes Clusters → Kubernetes Clusters** section.
    1. Click the name of the desired cluster.
    1. Go to the **Add-ons** tab.
    1. Click **Install** on the `velero` add-on card and click the **Install add-on** button.

   
   
   1. If needed, edit:
   
      - the selected version;
      - the application name;
      - the name of the namespace where the add-on will be installed.
          
   1. Configure the add-on code to store the created backups in VK Object Storage. To do this, add the following parameters:
   
      <table class="tableblock frame-all grid-all stretch">
      <colgroup>
      <col style="width: 50%;">
      <col style="width: 50%;">
      </colgroup>
      <thead>
      <tr>
      <th class="tableblock halign-left valign-top">Parameter</th>
      <th class="tableblock halign-left valign-top">Value
      </th>
      </tr>
      </thead>
      <tbody>
      <tr>
      <td class="tableblock halign-left valign-top"><p class="tableblock">`bucket`, in the `configuration` block</p></td>
      <td class="tableblock halign-left valign-top"><p class="tableblock">Name of the created bucket
      </p></td>
      </tr>
      <tr>
      <td class="tableblock halign-left valign-top"><p class="tableblock">`aws_access_key_id`, in the `credentials` block</p></td>
      <td class="tableblock halign-left valign-top"><p class="tableblock">Key ID (`Access Key ID`) of the VK Object Storage account
      </p></td>
      </tr>
      <tr>
      <td class="tableblock halign-left valign-top"><p class="tableblock">`aws_secret_access_key`, in the `credentials` block</p></td>
      <td class="tableblock halign-left valign-top"><p class="tableblock">Secret key (`Secret Key`) of the VK Object Storage account</p></td>
      </tr>
      </tbody>
      </table>
      
   1. If needed, [make](#k8s-install-advanced-velero-edit-code) additional changes to the add-on configuration code.
   
      <warn>

      
      Incorrectly specified configuration code may cause installation errors or make the add-on inoperable.
      

      </warn>
   
   
   
   

    1. Click the **Install add-on** button.

       The add-on installation will begin in the cluster. This process may take a long time.

   
   
   </tabpanel>
   </tabs>




1. Make sure the add-on is installed with the correct VK Object Storage storage settings:

   1. [Connect](../../../../connect/kubectl#k8s-kubectl) to the cluster using `kubectl`.
   1. Make sure the pod on which Velero is located is running, using the command:
      
      ```console
      kubectl -n velero get pods 
      ```
   
      In the command output, the pod status should be `Running`.
   
   1. Make sure the specified VK Object Storage storage is available to Velero, using the command:
      
      ```console
      kubectl -n velero get backupstoragelocations 
      ```
      
      In the command output, the configuration state displayed in the `PHASE` column should be `Available`.

1. (Optional) [Review the official Velero documentation](https://velero.io/docs/main/).
1. (Optional) [Review the how-to guides on working with Velero](../../../../how-to-guides/managed-velero#k8s-how-to-velero-managed).

</tabpanel>
<tabpanel>



1. Prepare a dedicated worker node group for the add-on installation, if this has not been done yet:

   <tabs>
   <tablist>
   <tab>Management console</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
    1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired cluster is located.
    1. Go to the **Kubernetes Clusters → Kubernetes Clusters** section.
    1. Find the desired cluster in the list.

    1. Make sure the cluster has a dedicated worker node group where the add-ons will be placed.

       If there is no such group, [add one](../../../manage-node-group#mk8s-manage-node-group-add-group).

    1. [Set](../../../manage-node-group#mk8s-manage-node-group-labels-taints) for this node group, if this has not been done yet:

        - A label: key `addonNodes`, value `dedicated`.
        - A taint: effect `NoSchedule`, key `addonNodes`, value `dedicated`.

   
   
   </tabpanel>
   </tabs>

1. Install the add-on:

   <tabs>
   <tablist>
   <tab>Management console</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
    1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired cluster is located.
    1. Go to the **Kubernetes Clusters → Kubernetes Clusters** section.
    1. Click the name of the desired cluster.
    1. Go to the **Add-ons** tab.
    1. Click **Install** on the `velero` add-on card and click the **Install add-on** button.

    
    
    1. If needed, edit:
    
       - the selected version;
       - the application name;
       - the name of the namespace where the add-on will be installed.
           
    1. Configure the add-on code to store the created backups in VK Object Storage. To do this, add the following parameters:
    
       <table class="tableblock frame-all grid-all stretch">
       <colgroup>
       <col style="width: 50%;">
       <col style="width: 50%;">
       </colgroup>
       <thead>
       <tr>
       <th class="tableblock halign-left valign-top">Parameter</th>
       <th class="tableblock halign-left valign-top">Value</th>
       </tr>
       </thead>
       <tbody>
       <tr>
       <td class="tableblock halign-left valign-top"><p class="tableblock">`bucket`, in the `configuration` block</p></td>
       <td class="tableblock halign-left valign-top"><p class="tableblock">Name of the created bucket</p></td>
       </tr>
       <tr>
       <td class="tableblock halign-left valign-top"><p class="tableblock">`aws_access_key_id`, in the `credentials` block</p></td>
       <td class="tableblock halign-left valign-top"><p class="tableblock">Key ID (`Access Key ID`) of the VK Object Storage account</p></td>
       </tr>
       <tr>
       <td class="tableblock halign-left valign-top"><p class="tableblock">`aws_secret_access_key`, in the `credentials` block</p></td>
       <td class="tableblock halign-left valign-top"><p class="tableblock">Secret key (`Secret Key`) of the VK Object Storage account</p></td>
       </tr>
       </tbody>
       </table>
       
    1. If needed, [make](#k8s-install-advanced-velero-edit-code) additional changes to the add-on configuration code.
    
       <warn>

       
       Incorrectly specified configuration code may cause installation errors or make the add-on inoperable.
       

       </warn>
    
    
    
    

    1. Specify the required tolerations and nodeSelectors in the add-on configuration code:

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

    1. Click the **Install add-on** button.

       The add-on installation will begin in the cluster. This process may take a long time.

   
   
   </tabpanel>
   </tabs>




1. Make sure the add-on is installed with the correct VK Object Storage storage settings:

   1. [Connect](../../../../connect/kubectl#k8s-kubectl) to the cluster using `kubectl`.
   1. Make sure the pod on which Velero is located is running, using the command:
      
      ```console
      kubectl -n velero get pods 
      ```
   
      In the command output, the pod status should be `Running`.
   
   1. Make sure the specified VK Object Storage storage is available to Velero, using the command:
      
      ```console
      kubectl -n velero get backupstoragelocations 
      ```
      
      In the command output, the configuration state displayed in the `PHASE` column should be `Available`.

1. (Optional) [Review the official Velero documentation](https://velero.io/docs/main/).
1. (Optional) [Review the how-to guides on working with Velero](../../../../how-to-guides/managed-velero#k8s-how-to-velero-managed).

</tabpanel>
</tabs>

## Editing the add-on configuration code during installation {params[number=1.3;position=prefix;anchor=mk8s-install-advanced-velero-edit-code]}

Editing the add-on code is applicable for standard installation and installation on dedicated worker nodes.

The full add-on configuration code along with field descriptions is available on [GitHub](https://github.com/vmware-tanzu/helm-charts/blob/velero-12.1.0/charts/velero/values.yaml).

After editing the code, continue the add-on installation.