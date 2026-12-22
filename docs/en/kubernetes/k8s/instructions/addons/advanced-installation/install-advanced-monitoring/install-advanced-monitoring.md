## Before you begin {params[anchor=prep]}


1. Review the [system requirements](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) of the add-on to make sure you have enough resources to install it.
1. (Optional) Perform [manual scaling](/en/kubernetes/mk8s/instructions/scale#scale_worker_nodes) of worker node groups or set up [automatic scaling](/en/kubernetes/mk8s/instructions/scale#autoscale_worker_nodes).

## Installing add-on {params[anchor=installing_addon]}

[Several installation options](/en/kubernetes/k8s/concepts/addons-and-settings/addons#k8s-addons-install-features) are available for the add-on.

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
   <tab>Terraform</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
   1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
   1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
   1. Click the name of the required cluster.
   1. Go to the **Addons** tab.
   1. Click the **Install** button on the `kube-prometheus-stack` add-on card, then click **Install addon**.
   1. (Optional) Edit:

      - the application name
      - the namespace where to install the add-on
      - the [add-on settings code](#editing_addon_settings_code_during_installation)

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
         resource "vkcs_kubernetes_addon" "kube-prometheus-stack" {
            cluster_id = vkcs_kubernetes_cluster.k8s-cluster.id
            addon_id = data.vkcs_kubernetes_addon.kube-prometheus-stack.id
            namespace = "prometheus-monitoring"
            configuration_values = templatefile("./kube-prometheus-stack-all.yaml",{openstack-internal-load-balancer= "false"})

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

1. If necessary, [change the Prometheus disk size](#k8s-install-advanced-monitoring-disk-change).
1. If necessary, [get the password for Grafana from the Kubernetes secret](#k8s-install-advanced-monitoring-get-password).
1. If necessary, in your browser, [connect to the Grafana web interface](/en/kubernetes/k8s/connect/addons-ui#web-ui) included in the Kube Prometheus Stack addon.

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
   1. Click the **Install** button on the `kube-prometheus-stack` add-on card, then click **Install addon**.
   1. (Optional) Edit:

      - the application name
      - the namespace where to install the add-on
      - the [add-on settings code](#editing_addon_settings_code_during_installation)

   1. Set the necessary tolerations and nodeSelector in the add-on settings code:

      <tabs>
      <tablist>
      <tab>Ttolerations</tab>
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

      Set this toleration for fields:

      - `grafana.tolerations`;
      - `alertmanager.alertmanagerSpec.tolerations`;
      - `prometheusOperator.tolerations`;
      - `prometheusOperator.admissionWebhooks.patch.tolerations`;
      - `prometheus.prometheusSpec.tolerations`;
      - `kube-state-metrics.tolerations`.

      
      
      </tabpanel>
      <tabpanel>
      
      
      
      ```yaml
      nodeSelector:
        addonNodes: dedicated
      ```

      Set this selector for fields:

      - `grafana.nodeSelector`;
      - `alertmanager.alertmanagerSpec.nodeSelector`;
      - `prometheusOperator.nodeSelector`;
      - `prometheusOperator.admissionWebhooks.patch.nodeSelector`;
      - `prometheus.prometheusSpec.nodeSelector`;
      - `kube-state-metrics.nodeSelector`.

      
      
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

1. If necessary [change the Prometheus disk size](#k8s-install-advanced-monitoring-disk-change).
1. If necessary [get the password for Grafana from the Kubernetes secret](#k8s-install-advanced-monitoring-get-password).

</tabpanel>
<tabpanel>



<info>



During quick installation, the add-on settings code is not edited. A Kubernetes secret is created, containing a permanent password to sign in to the Grafana web interface.

If this does not suit you, perform a **standard installation** or **installation on dedicated worker nodes**.

</info>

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
   1. Click the **Install** button on the `kube-prometheus-stack` add-on card, then click **Install addon**.
   1. (Optional) Edit:

      - the application name
      - the namespace where to install the add-on

   1. Click the **Install addon** button.

      The installation of the add-on in the cluster begins. This process can take a long time.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   Use the instructions from the standard add-on installation.

   
   
   </tabpanel>
   </tabs>

1. If necessary [change the Prometheus disk size](#k8s-install-advanced-monitoring-disk-change).
1. [Get the password for Grafana from the Kubernetes secret](#k8s-install-advanced-monitoring-get-password).

</tabpanel>
</tabs>

## Editing add-on settings code during installation {params[anchor=editing_addon_settings_code_during_installation]}

<info>



- Editing the add-on code is applicable for standard installation and installation on dedicated worker nodes.
- You can find the full add-on settings code along with the description of the fields on [GitHub](https://github.com/prometheus-community/helm-charts/blob/main/charts/kube-prometheus-stack/values.yaml).

</info>

### Setting temporary password for Grafana web interface {params[anchor=k8s-install-advanced-monitoring-temp-password]}

When installing an add-on with default parameters, a Kubernetes secret is created containing a permanent password to sign in to the Grafana web interface.

Also, when installing the add-on, you can specify a temporary user password. In this case, the first authorization to the Grafana web interface is performed with this password, then you are prompted to change it. To do this, change the value of the field in the add-on settings code:

```yaml
grafana:
  adminPassword: "<temporary user password>"
```

Once done with editing the add-on code, continue with the installation process.

## Changing Prometheus disk size {params[anchor=k8s-install-advanced-monitoring-disk-change]}

This operation is [available](#installing_addon) if the monitoring add-on `kube-prometheus-stack` is installed in the cluster.

The Prometheus disk stores cluster monitoring data. If there is not enough space for them, or you want to increase the performance of the Prometheus disk, increase the disk size.

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
2. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
3. Go to **Kubernetes Clusters → Kubernetes Clusters**.
4. Click the name of the required cluster.
5. Go to the **Addons** tab.
6. Click ![ ](/en/assets/more-icon.svg "inline") for the `kube-prometheus-stack` add-on and select **Change Prometheus disk size**.
7. Set the required disk size. The operation works only in the direction of increase.
8. Click the **Confirm** button.

</tabpanel>
</tabs>

## Getting Grafana password from Kubernetes secret {params[anchor=k8s-install-advanced-monitoring-get-password]}

If the add-on was installed without specifying a temporary password, the password value for entering the Grafana web interface can be obtained from the Kubernetes secret.

<info>



If, when adding an add-on, a service name other than `kube-prometheus-stack` or a namespace other than `prometheus-monitoring` were selected, adjust the steps below.

</info>

<tabs>
<tablist>
<tab>Kubernetes Dashboard</tab>
<tab>kubectl</tab>
</tablist>
<tabpanel>



1. [Connect to the cluster](/en/kubernetes/k8s/connect/k8s-dashboard) via Kubernetes Dashboard.
1. In the drop-down list next to the left of the search bar, select a namespace `prometheus-monitoring`.
1. Go to **Config and Storage → Secrets**.
1. Find `kube-prometheus-stack-grafana` in the list of secrets and click on the secret name.
1. In the **Data** block, click on the eye icon next to the `admin-password` parameter.

   The password is displayed.

</tabpanel>
<tabpanel>



1. [Make sure](/en/kubernetes/k8s/connect/kubectl#check_connection) that you can connect to the cluster using `kubectl`.

1. Get the password to sign in to Grafana from the Kubernetes secret:

   <tabs>
   <tablist>
   <tab>Windows (PowerShell)</tab>
   <tab>Linux (bash)/macOS (zsh)</tab>
   </tablist>
   <tabpanel>
   
   
      
   ```console
   $ENCODED = kubectl -n prometheus-monitoring get secret kube-prometheus-stack-grafana -o jsonpath='{.data.admin-password}'; `
   [System.Text.Encoding]::Utf8.GetString([System.Convert]::FromBase64String($ENCODED)) | Write-Output
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   ```console
   kubectl -n prometheus-monitoring get secret kube-prometheus-stack-grafana -o jsonpath='{.data.admin-password}' | base64 --decode
   ```

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Resetting Grafana password {params[anchor=k8s-install-advanced-monitoring-reset-password]}

If the add-on was installed without specifying a temporary password, the password value for entering the Grafana web interface can be obtained from the Kubernetes secret. If this secret has been lost, you can reset the password to access Grafana again.

<info>



Further the `kube-prometheus-stack` service name and the `prometheus-monitoring` namespace are used. If other parameters have been selected when adding the add-on, modify the commands accordingly.

</info>

1. Get the name of the Grafana pod:

   ```console
   kubectl -n prometheus-monitoring get pod -l app.kubernetes.io/name=grafana
   ```

   **The format of the pod name from the command output:**

   ```text
   kube-prometheus-stack-grafana-XXXXXXXXX-XXXXX
   ```

1. Reset the password by executing the command inside the Grafana pod:

   ```console
   kubectl -n prometheus-monitoring exec <Grafana pod name> -- sh -c "grafana cli --debug admin reset-admin-password <new password>"
   ```

   If the password is successfully reset, the command output contains the following message: `Admin password changed successfully ✔`.
