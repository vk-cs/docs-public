## Before you start {params[anchor=prep]}


1. Review the [system requirements](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) of the add-on to make sure you have enough resources to install it.
1. (Optional) Perform [manual scaling](/en/kubernetes/mk8s/instructions/scale#scale_worker_nodes) of worker node groups or set up [automatic scaling](/en/kubernetes/mk8s/instructions/scale#autoscale_worker_nodes).

## Install the add-on {params[anchor=installing_addon]}

For the [Fluent Bit](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-fluent-bit) add-on, only the [standard installation option](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-install-features) is available.

The add-on is installed as a [DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/) to all nodes of the cluster, including the master nodes.

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



 1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
 1. Select the project where the required cluster is located.
 1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
 1. Click the name of the required cluster.
 1. Go to the **Addons** tab.
 1. Click the **Install** button on the `fluent-bit` add-on card, then click **Install addon**.
 1. (Optional) Edit:

     - the selected version
     - the application name
     - the namespace to install the add-on in

 1. Edit the [add-on settings code](#edit-code): in the `Output` section, specify the parameters for log delivery to the selected service. Leave the other parameters unchanged or edit them as needed.

     <warn>

     
     If you configure the add-on code incorrectly, the installation might fail or the add-on might not work.
     

     </warn>

 1. Click the **Install addon** button.

    Installation of the add-on in the cluster starts. This process can take a while.

</tabpanel>
</tabs>

## Edit the add-on settings code during installation {params[anchor=edit-code]}

The full add-on settings code with field descriptions is available in the management console.

Before you install the add-on, edit the settings code: you must specify the log delivery parameters.

1. In the `Output` section of the code, specify the delivery parameters for the selected service.

   <details>
   <summary>Example of log delivery configuration for Elasticsearch</summary>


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
   For details on Elasticsearch parameters, see the [official documentation](https://docs.fluentbit.io/manual/pipeline/outputs/elasticsearch).

   
   </details>

   <details>
   <summary>Example of log delivery configuration for Loki</summary>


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

   For details on Loki parameters, see the [official Fluent Bit documentation](https://docs.fluentbit.io/manual/pipeline/outputs/loki).

   
   </details>

1. (Optional) Edit other parameters of the settings code. For details on configuration file parameters, see the [official Fluent Bit documentation](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit/classic-mode/configuration-file). An example of the Fluent Bit settings code is also available on [GitHub](https://github.com/fluent/helm-charts/blob/main/charts/fluent-bit/values.yaml).

   <warn>

   
   Do not delete the fields required for the correct installation and operation of the add-on, or the values set in these fields.

   The add-on settings code contains comments that help you find such fields.
   

   </warn>

1. After you edit the code, [continue the installation](#installing_addon).

For details on the pipeline, see the [official documentation](https://docs.fluentbit.io/manual/pipeline).
