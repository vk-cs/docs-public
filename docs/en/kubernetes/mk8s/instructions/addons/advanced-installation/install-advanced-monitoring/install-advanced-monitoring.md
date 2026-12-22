## Before you begin {params[anchor=prep]}


1. Review the [system requirements](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) of the add-on to make sure you have enough resources to install it.
1. (Optional) Perform [manual scaling](/en/kubernetes/mk8s/instructions/scale#scale_worker_nodes) of worker node groups or set up [automatic scaling](/en/kubernetes/mk8s/instructions/scale#autoscale_worker_nodes).

## Installing add-on {params[anchor=installing_addon]}

[Several installation options](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-install-features) are available for the add-on.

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
   1. Click the **Install** button on the `kube-prometheus-stack` add-on card, then click **Install addon**.
   1. (Optional) Edit:

      - the application name
      - the namespace where to install the add-on
      - the [add-on settings code](#editing_addon_settings_code_during_installation) (for example, to set a temporary password for the Grafana web interface)

        <warn>

        

        Incorrect configuration of the add-on code might lead to issues during the installation process or render the add-on inoperable.

        

        </warn>

   1. Click the **Install addon** button.

      The installation of the add-on in the cluster begins. This process can take a long time.

   
   
   </tabpanel>
   </tabs>


1. (Optional) [Change the Prometheus disk size](#mk8s-install-advanced-monitoring-disk-change).
1. (Optional) [Retrieve the Grafana password from a Kubernetes secret](#mk8s-install-advanced-monitoring-get-password).
1. (Optional) [Connect to the Grafana web interface](../../../../connect/addons-ui#web-ui) included in the Kube Prometheus Stack addon.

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

      - **Kubernetes labels**: key `addonNodes`, value `dedicated`.
      - **Node taints**: effect `NoSchedule`, key `addonNodes`, value `dedicated`.

   
   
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
   1. Click the **Install** button on the `kube-prometheus-stack` add-on card, then click **Install addon**.
   1. (Optional) Edit:

      - the application name
      - the namespace where to install the add-on
      - the [add-on settings code](#editing_addon_settings_code_during_installation) (for example, to set a temporary password for the Grafana web interface)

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
   </tabs>


1. (Optional) [Change the Prometheus disk size](#mk8s-install-advanced-monitoring-disk-change).
1. (Optional) [Retrieve the Grafana password from a Kubernetes secret](#mk8s-install-advanced-monitoring-get-password).
1. (Optional) [Connect to the Grafana web interface](../../../../connect/addons-ui#web-ui) included in the Kube Prometheus Stack addon.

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
   </tabs>


1. (Optional) [Change the Prometheus disk size](#mk8s-install-advanced-monitoring-disk-change).
1. (Optional) [Retrieve the Grafana password from a Kubernetes secret](#mk8s-install-advanced-monitoring-get-password).
1. (Optional) [Connect to the Grafana web interface](../../../../connect/addons-ui#web-ui) included in the Kube Prometheus Stack addon.

</tabpanel>
</tabs>

## Editing add-on settings code during installation {params[anchor=editing_addon_settings_code_during_installation]}

Editing the addon configuration applies to both standard installation and installation on dedicated worker nodes. The full addon configuration along with field descriptions is available on [GitHub](https://github.com/prometheus-community/helm-charts/blob/main/charts/kube-prometheus-stack/values.yaml).

### Setting temporary password for Grafana web interface {params[anchor=mk8s-install-advanced-monitoring-temp-password]}

When installing an add-on with default parameters, a Kubernetes secret is created containing a permanent password to sign in to the Grafana web interface.

Also, when installing the add-on, you can specify a temporary user password. In this case, the first authorization to the Grafana web interface is performed with this password, then you are prompted to change it. To do this, change the value of the field in the add-on settings code:

```yaml
grafana:
  adminPassword: "<TEMPORARY_PASSWORD>"
```

This field's value takes effect only during addon installation. If you change it for an already installed addon, the Kubernetes secret is updated, but the Grafana login password does not change: the `admin` user is stored in Grafana's database on PVC and isn't overwritten during updates. In this case, the password from the secret might not work for login.

To change the password on an already installed addon, [set](#mk8s-install-advanced-monitoring-reset-password) a new password using the reset command or [reinstall](#mk8s-install-advanced-monitoring-reinstall) the addon after deleting the Grafana PVC.

Once done with editing the add-on code, continue with the installation process.

## Additional operations with the addon {params[anchor=mk8s-install-advanced-monitoring-additional]}

### Changing the Prometheus disk size {params[anchor=mk8s-install-advanced-monitoring-disk-change]}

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

### Retrieving the Grafana password from a Kubernetes secret {params[anchor=mk8s-install-advanced-monitoring-get-password]}

If the add-on was installed without specifying a temporary password, the password value for entering the Grafana web interface can be obtained from the Kubernetes secret. If the `grafana.adminPassword` value was changed after installation, the password in the secret might not match the actual login password.

<tabs>
<tablist>
<tab>kubectl</tab>
</tablist>
<tabpanel>



1. [Make sure](/en/kubernetes/mk8s/connect/kubectl#check_connection) that you can connect to the cluster using `kubectl`.

1. Find the Grafana secret name:

   ```console
   kubectl -n <NAMESPACE> get secret -l app.kubernetes.io/name=grafana
   ```

   Here `<NAMESPACE>` is the namespace where the addon is installed. By default, it is `prometheus-monitoring`.

   The command output contains the Grafana secret name. It is based on the app name, for example `myapp-grafana`. If the app name was auto-generated when the addon was installed via the management console, the name looks like `addon-a0b1c2d3f4-grafana`.

1. Get the password to sign in to Grafana from the Kubernetes secret using this name:

   <tabs>
   <tablist>
   <tab>Windows (PowerShell)</tab>
   <tab>Linux (bash)/macOS (zsh)</tab>
   </tablist>
   <tabpanel>
   
   
      
   ```console
   $ENCODED = kubectl -n <NAMESPACE> get secret <GRAFANA_SECRET_NAME> -o jsonpath='{.data.admin-password}'; `
   [System.Text.Encoding]::Utf8.GetString([System.Convert]::FromBase64String($ENCODED)) | Write-Output
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   ```console
   kubectl -n <NAMESPACE> get secret <GRAFANA_SECRET_NAME> -o jsonpath='{.data.admin-password}' | base64 --decode
   ```

   
   
   </tabpanel>
   </tabs>

   Here:

   - `<NAMESPACE>` is the namespace where the addon is installed.
   - `<GRAFANA_SECRET_NAME>` is the secret name from the output of the previous command.

</tabpanel>
</tabs>

### Resetting the Grafana password {params[anchor=mk8s-install-advanced-monitoring-reset-password]}

If the password for the Grafana web interface has been lost or doesn't work (for example, the password in the Kubernetes secret doesn't match the actual password), you can set a new one.

1. Find the Grafana pod name:

   ```console
   kubectl -n <NAMESPACE> get pod -l app.kubernetes.io/name=grafana
   ```

   Here `<NAMESPACE>` is the namespace where the addon is installed. By default, it is `prometheus-monitoring`.

1. Reset the password by running the command inside the Grafana pod:

   ```console
   kubectl -n <NAMESPACE> exec <GRAFANA_POD_NAME> -- sh -c "grafana cli --debug admin reset-admin-password <NEW_PASSWORD>"
   ```

   Here:

   - `<NAMESPACE>` is the namespace where the addon is installed.
   - `<GRAFANA_POD_NAME>` is the pod name from the output of the previous command.
   - `<NEW_PASSWORD>` is the new password to sign in to Grafana.

   If the password is successfully reset, the command output contains the message `Admin password changed successfully ✔`.

### Reinstalling the addon with Grafana PVC deletion {params[anchor=mk8s-install-advanced-monitoring-reinstall]}

This method allows setting the Grafana password via the `grafana.adminPassword` field in the addon configuration.

<warn>


The PVC deletion also removes Grafana database data: custom dashboards, data sources, and other settings made through the web interface.

</warn>

1. [Delete the](../../manage-addons#removing_addon) `kube-prometheus-stack` addon.
1. Check if the Grafana PVC still exists:

   ```console
   kubectl -n <NAMESPACE> get pvc -l app.kubernetes.io/name=grafana
   ```

   Here `<NAMESPACE>` is the namespace where the addon was installed. By default, it is `prometheus-monitoring`.

1. If the PVC remains, delete it:

   ```console
   kubectl -n <NAMESPACE> delete pvc <GRAFANA_PVC_NAME>
   ```

   Here:

   - `<NAMESPACE>` is the namespace where the addon was installed.
   - `<GRAFANA_PVC_NAME>` is the PVC name from the output of the previous command.

1. Reinstall the addon and [set](#mk8s-install-advanced-monitoring-temp-password) the desired password in the configuration.
