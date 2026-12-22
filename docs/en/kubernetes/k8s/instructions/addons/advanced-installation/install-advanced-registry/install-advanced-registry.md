## Before you begin {params[anchor=k8s-install-advanced-registry-prepare]}


1. Review the [system requirements](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) of the add-on to make sure you have enough resources to install it.
1. (Optional) Perform [manual scaling](/en/kubernetes/mk8s/instructions/scale#scale_worker_nodes) of worker node groups or set up [automatic scaling](/en/kubernetes/mk8s/instructions/scale#autoscale_worker_nodes).

1. [Create](/en/storage/s3/instructions/buckets/create-bucket) in the object storage bucket, which is used to store Docker images.

   When creating, select:

   - **Storage class:** `Hotbox`.
   - **Default ACL:** `private`.

   Write down the bucket's name.

1. Add a key to access this bucket:

   <tabs>
   <tablist>
   <tab>Management console</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
   1. Select the [project](/en/tools-for-using-services/account/concepts/projects).
   1. Go to **Object storage → Buckets**.
   1. Click on the name of the created bucket.
   1. Go to **Keys** tab.
   1. Click the **Add key** button.
   1. Specify any key name.
   1. Leave the other settings unchanged.
   1. Click the **Create** button.

   
   
   </tabpanel>
   </tabs>

   Write down the values **Access Key ID** and **Secret Key**.

1. Create an encrypted login/password pair for authorization in the Docker registry by running the command:

   ```console
   docker run --entrypoint htpasswd registry:2.7.0 -Bbn <login> <password>
   ```

   Write down the output of the command (in the format `<login>:<encrypted password>`).

1. [Add](/en/networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-add) floating IP or [find](/en/networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-add) an existing unbound floating IP address.

   Write down this IP address. It is used to access the Docker registry.

## Installing add-on {params[anchor=installing_addon]}

<warn>


When installing the add-on, [standard load balancers](/en/networks/balancing/concepts/about#balancing-load-balancer-types) are created for them. You get charged for using them according to the [tariffs](/en/networks/vnet/tariffication) of the Cloud Networks service.

</warn>

[Several installation options](/en/kubernetes/k8s/concepts/addons-and-settings/addons#k8s-addons-install-features) are available for the add-on:

- standard installation;
- installation on dedicated worker nodes.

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
   <tab>Terraform</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
   1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
   1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
   1. Click the name of the required cluster.
   1. Go to the **Addons** tab.
   1. Click the **Install** button on the `docker-registry` add-on card, then click **Install addon**.
   1. (Optional) Edit:

      - the application name
      - the namespace where to install the add-on

   1. Edit the [add-on settings code](#editing_addon_settings_code_during_installation).

      <warn>

      

      Incorrect configuration of the add-on code might lead to issues during the installation process or render the add-on inoperable.

      

      </warn>

   1. Click the **Install addon** button.

      The installation of the add-on in the cluster begins. This process can take a long time.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. [Install Terraform and configure the environment](/en/tools-for-using-services/terraform/quick-start) if it is not already done.
   1. Create a Terraform configuration file with data about the add-on being installed in the `vkcs_kubernetes_addon` block:

      - [Get](/en/kubernetes/k8s/instructions/addons/manage-addons#addons_available_for_installation) list of add-ons available for installation.
      - Get the add-on settings from the `configuration_values` parameter using the data source [vcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md).
      - (Optional) To dynamically change the add-on parameters (for example, via CI), add the add-on settings to a separate yaml file. Use the [templatefile](https://developer.hashicorp.com/terraform/language/functions/templatefile) function to add the required values.

      <details>
      <summary>Example of specifying an add-on</summary>


         ```hcl
         resource "vkcs_kubernetes_addon" "docker-registry" {
            cluster_id = vkcs_kubernetes_cluster.k8s-cluster.id
            addon_id = data.vkcs_kubernetes_addon.docker-registry.id
            namespace = "kube-system"
            configuration_values = templatefile("./docker-registry-all.yaml",{htpasswd = "<htpasswd password>", accessKey = "<access key for S3 account>", secretKey = "<secret key for S3 account>", loadBalancerIP = "<floating IP>"})

            depends_on = [
               vkcs_kubernetes_node_group.default_ng
            ]
         }
         ```

      
      </details>

   1. Check the Terraform configuration file for correctness:

      ```console
      terraform validate
      ```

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

1. [Get the data to access the registry](#k8s-install-advanced-registry-connect).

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

      If there is no such group — [add it](/en/kubernetes/k8s/instructions/manage-node-group#add_group).

   1. [Customise](/en/kubernetes/k8s/instructions/manage-node-group#labels_taints) for this node group, if it hasn't already been done:

      - **Kubernetes labels**: key `addonNodes`, value `dedicated`.
      - **Node taints**: effect `NoSchedule`, key `addonNodes`, value `dedicated`.

   
   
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
   1. Click the name of the required cluster.
   1. Go to the **Addons** tab.
   1. Click the **Install** button on the `docker-registry` add-on card, then click **Install addon**.
   1. (Optional) Edit:

      - the application name
      - the namespace where to install the add-on

   1. Edit the [add-on settings code](#editing_addon_settings_code_during_installation).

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
   <tabpanel>
   
   
   
   Use the instructions from the standard add-on installation. In the add-on settings, set the necessary exceptions (tolerations) and node selectors (nodeSelector).

   
   
   </tabpanel>
   </tabs>

1. [Get the data to access the registry](#k8s-install-advanced-registry-connect).

</tabpanel>
</tabs>

## Editing add-on settings code during installation {params[anchor=editing_addon_settings_code_during_installation]}

<info>



- When editing the add-on settings code, use the information [obtained earlier](#k8s-install-advanced-registry-prepare).
- You can find the full add-on settings code along with the description of the fields on [GitHub](https://github.com/twuni/docker-registry.helm/blob/main/values.yaml).

</info>

Specify:

1. Details for authorization in the Docker registry:

   ```yaml
   secrets:
     htpasswd: "<login>:<encrypted password>"
   ```

1. Details for accessing the bucket for storing Docker images:

   ```yaml
   secrets:
     s3:
       secretRef: ""
       accessKey: "<Access Key ID>"
       secretKey: "<Secret Key>"
   ```

   ```yaml
   s3:
     bucket: <bucket name>
   ```

1. IP address for the load balancer through which access to the service is provided:

   ```yaml
   service:
     name: registry
     type: LoadBalancer
     loadBalancerIP: <selected floating IP address>
   ```

Once done with editing the add-on code, continue with the installation process.

## Connecting to registry {params[anchor=k8s-install-advanced-registry-connect]}

1. Write down the data that was used in the add-on settings code when installing it:

   - Login.
   - Password.
   - The IP address of the registry. The Docker registry URL looks like this: `<IP address>:5000`.

1. [Connect](/en/kubernetes/k8s/connect/docker-registry) to Docker Registry.
