## Before you begin {params[anchor=prep]}


1. Review the [system requirements](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) of the add-on to make sure you have enough resources to install it.
1. (Optional) Perform [manual scaling](/en/kubernetes/mk8s/instructions/scale#scale_worker_nodes) of worker node groups or set up [automatic scaling](/en/kubernetes/mk8s/instructions/scale#autoscale_worker_nodes).

## Installing add-on {params[anchor=installing_addon]}

Only [standard installation](/en/kubernetes/k8s/concepts/addons-and-settings/addons#k8s-addons-install-features) is available for the add-on.

The add-on is installed as a [DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/) controller on all nodes in the cluster, including master nodes.

   <tabs>
   <tablist>
   <tab>Management console</tab>
   <tab>Terraform</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
   1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
   1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
   1. Click the name of the cluster.
   1. Go to the **Addons** tab.
   1. Click the **Install** button on the `fluent-bit` add-on card, then click **Install addon**.
   1. (Optional) Edit:

      - the selected version
      - the application name
      - the namespace where to install the add-on

   1. Edit the [add-on settings code](#editing_addon_settings_code_during_installation): in the `Output` section set the parameters of logs delivery to the selected service. Leave other parameters at your discretion.

        <warn>

        

        Incorrect configuration of the add-on code might lead to issues during the installation process or render the add-on inoperable.

        

        </warn>

   1. Click the **Install addon** button.

      The installation of the add-on in the cluster begins. This process can take a long time.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. [Install Terraform and configure the environment](/en/tools-for-using-services/terraform/quick-start), if it is not already done.
   1. Add to your Terraform configuration files that describe the cluster the following resource and data sources:

      - The [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md) resource
      - The [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) data source
      - The [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md) data source

      If necessary, adapt the given examples of the resource and the data sources usage to your task and Terraform configuration. For example, you can edit the add-on settings code by changing the `vkcs_kubernetes_addon` resource.

      <warn>

      
      Incorrect configuration of the add-on code might lead to issues during the installation process or render the add-on inoperable.
      

      </warn>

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

## Editing add-on settings code during installation {params[anchor=editing_addon_settings_code_during_installation]}

The full add-on settings code along with the description of the fields is available:

- In your management console.
- In the `configuration_values` attribute from the [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) data source if Terraform is used.

Installation of the add-on is impossible without editing the settings code. It is required to set the parameters of log delivery:

1. In the `Output` section of the code, set the delivery parameters to the selected service.

   <details>
   <summary>Example for configuring log delivery to Elasticsearch</summary>


   <!-- prettier-ignore -->
   ```yaml
   outputs: |
      [OUTPUT]
         Name es
         Match k8s.*
         Host XX.XX.XX.XX
         Logstash_Format On
         Logstash_Prefix k8s
         Logstash_Prefix_Key $kubernetes['pod_name']
         Retry_Limit False
         TLS off
         TLS.debug 4
         TLS.verify off
         Suppress_Type_Name on
         Trace_Error On
         Trace_Output Off
         Replace_Dots On

      [OUTPUT]
         Name es
         Match host.*
         Host XX.XX.XX.XX
         Logstash_Format On
         Logstash_Prefix host
         Logstash_Prefix_Key $_HOSTNAME
         Retry_Limit False
         TLS off
         TLS.debug 4
         TLS.verify off
         Suppress_Type_Name on
         Trace_Error On
         Trace_Output Off
         Replace_Dots On
   ```
   See the [official documentation](https://docs.fluentbit.io/manual/pipeline/outputs/elasticsearch) for details on parameters for Elasticsearch.

   
   </details>

   <details>
   <summary>Example for configuring log delivery to Loki</summary>


   <!-- prettier-ignore -->
   ```yaml
   outputs: |
      [OUTPUT]
         Name loki
         host XX.XX.XX.XX
         match k8s.*
         labels source=kubernetes, pod=$kubernetes['pod_name'], namespace=$kubernetes['namespace_name']

      [OUTPUT]
         Name loki
         host XX.XX.XX.XX
         match host.*
         labels source=systemd, host=$_HOSTNAME, service=$_SYSTEMD_UNIT
   ```

   See the [official Fluent Bit documentation](https://docs.fluentbit.io/manual/pipeline/outputs/loki) for details on parameters for Loki.

   
   </details>

1. (Optional) Edit other parameters of the settings code. Read more about configuration file parameters in the [official Fluent Bit documentation](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit/classic-mode/configuration-file). Also, an example of the Fluent Bit settings code is available on [GitHub](https://github.com/fluent/helm-charts/blob/main/charts/fluent-bit/values.yaml).

   <warn>

   

   Do not delete fields that are required for correct installation and operation of the add-on, as well as the values set in these fields.

   Comments in the add-on settings code allow you to find such fields.

   

   </warn>

1. Once done with editing the add-on code, continue with the installation process.

You can read more about the pipeline in the [official documentation](https://docs.fluentbit.io/manual/pipeline).
