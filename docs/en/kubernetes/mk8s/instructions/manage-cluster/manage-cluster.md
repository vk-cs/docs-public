<warn>


You cannot manage [VK Data Platform](/en/data-platform) clusters via the Managed Containers service. To do that, use the VK Data Platform section of the VK Cloud management console.

</warn>

## Start or stop cluster {params[anchor=mk8s-manage-cluster-start-stop]}

### Start cluster {params[anchor=start]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



This is a group operation: if necessary, you can start several stopped clusters at once by selecting them with checkboxes.

To start a cluster:

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Use the checkbox to select the required cluster.
1. Click the **Launch** button.
1. Confirm the operation.

</tabpanel>
</tabs>

### Stop cluster {params[anchor=stop]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



This is a group operation: if necessary, you can stop several started clusters at once by selecting them with checkboxes.

To stop a cluster:

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Use the checkbox to select the required cluster.
1. Click the **Stop** button.
1. Confirm the operation.

</tabpanel>
</tabs>

## Get cluster information {params[anchor=mk8s-manage-cluster-get-info]}

Different information is available for running and stopped clusters.

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Click on the name of the required cluster. A page with information opens.

</tabpanel>
</tabs>

## View cluster status dashboard {params[anchor=mk8s-manage-cluster-view-state]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Click on the name of the required cluster and go to the **Monitoring** tab.

   The [dashboard](/en/kubernetes/mk8s/monitoring#cluster_status_dashboard) with the cluster status data opens. It shows:

   - key indicators of CPU, memory, disk, and persistent volume usage
   - CPU and memory usage over time, node utilization, and network traffic
   - containers and volumes that use the most resources or are close to their limits

1. Specify the period for which to show the data: select a fixed period or set a custom one manually or with the calendar.
1. Select the required metrics from the list and click **Apply**. By default, all metrics are selected.

For more information about charts and alerts in Cloud Monitoring, see:

- [Managing dashboards and charts](/en/monitoring-services/monitoring/instructions/manage-dashboards)
- [Triggers](/en/monitoring-services/alerting/instructions/triggers#alerting-triggers-add)

</tabpanel>
</tabs>

## Get props for connecting to the cluster {params[anchor=mk8s-manage-cluster-get-requisites]}

Available props:

- `kubectl` configuration file;
- Headlamp secret (it can only be obtained when the cluster is running).

The operations to get these props are described in detail in [Connecting](/en/kubernetes/mk8s/connect) section.

## Change virtual machine type for master nodes {params[anchor=mk8s-manage-cluster-change-master-type]}

This operation is described in detail in [Cluster node scaling](/en/kubernetes/mk8s/instructions/scale). You can only perform it when the cluster is running.

## Set billing labels {params[anchor=mk8s-manage-cluster-labels]}


[Billing labels](/en/intro/billing/concepts/balance#billing-details-labels) are key/value pairs that help you analyze expenses by VK Cloud resources and split them into logical groups. The key provides the category by which you group expenses (for example, a project or environment), and the value provides for the indicator within this category. Labels are displayed in the [granular report](/en/intro/billing/concepts/balance#consumption-report) on resource consumption.

You can only set labels for existing resources. A resource can have more than one label.



<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. Select the project that contains the required cluster.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required cluster and select **Add billing labels**.
1. Assign a billing label to the cluster in one of the following ways:

   
   
   - Add a new label: specify the label key and value and click the ![ ](/en/assets/plus-icon.svg "inline") icon.
   - Use an existing label: enable the **Show created labels** option and select the labels you need.
   
   

1. Enable the **Add labels to all related services of the resource** option so that this label is inherited by all resources related to this cluster (for example, node VMs and disks). This way, the label will be displayed in the granular report not only in the row with this cluster, but also in the rows with all resources related to it.
1. Click the **Add** button.

</tabpanel>
</tabs>

## Delete cluster {params[anchor=k8s-manage-cluster-delete]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



This is a group operation: if necessary, you can delete multiple clusters at once by selecting them using the checkboxes.

To delete a cluster:

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Perform one of the actions for the required cluster:
   - Select the cluster using the checkbox, then click **Delete**.
   - Click ![ ](/en/assets/more-icon.svg "inline") for the cluster and select **Delete Cluster**.
1. In the window that appears:
   1. Select the option if you want to delete the cluster along with its disks.
   1. Click the **Delete cluster** button.

</tabpanel>
</tabs>
