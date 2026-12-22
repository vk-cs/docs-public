System components are service applications of a Kubernetes cluster that ensure its stable operation. They are located in the [isolated part of the cluster](/en/kubernetes/mk8s/concepts/cluster-generations) that the Managed Containers service manages. You have access to some of the system component parameters and can [change them](/en/kubernetes/mk8s/instructions/manage-system-components) in the management console. VK Cloud will expand the list of configurable components and their parameters.

System components are located within the managed part of the cluster, so you cannot modify their configuration directly via `kubectl`. You can adjust certain parameters via the management console. For each system component, you have a list of parameters that are safe to modify. You cannot change other settings. The cluster remains in managed mode, and VK Cloud continues to manage the control plane.

Before VK Cloud applies your custom settings, it verifies the new configuration. If the settings fail to apply, or the component stops working, Managed Containers restores the last working configuration automatically.

After you apply the settings, the system component switches to one of the following statuses, which you can [view](/en/kubernetes/mk8s/instructions/manage-system-components#view) in the management console:


- `Pending` — the settings are accepted. After they apply successfully, the component switches to the `Running` status.
- `Running` — the system component is configured correctly and runs in the cluster.
- `Failed` — Managed Containers could not apply the settings, or the settings made the component inoperable. You receive an error message with the reason. Managed Containers automatically restores the last working configuration of the system component within a few minutes.

<warn>


You can manage system components in clusters of [version 1.33](/en/kubernetes/mk8s/concepts/versions/version-support) and higher. For existing clusters, this functionality becomes available only after you [update](/en/kubernetes/mk8s/instructions/update) the cluster version.

</warn>

## Available system components {params[anchor=available]}

### Cluster Autoscaler {params[anchor=cluster-autoscaler]}

<tabs>
<tablist>
<tab>Description</tab>
<tab>Parameters</tab>
</tablist>
<tabpanel>



[Cluster Autoscaler](/en/kubernetes/mk8s/concepts/cluster-autoscaler) monitors the load on cluster nodes and automatically adds nodes to groups when pods lack resources and, vice versa, removes nodes that are no longer needed.

Cluster Autoscaler is pre-installed in all Kubernetes clusters that you create in the Managed Containers service, but it is not enabled by default. You need to enable automatic scaling manually for each group of worker nodes when you [configure its settings](/en/kubernetes/mk8s/instructions/manage-node-group).

Choose the value of each Cluster Autoscaler parameter depending on the specifics of your workloads. Default parameter values might differ for different cluster versions. The management console displays the current default values for your cluster in the parameter row.

</tabpanel>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 18.1818%;">
<col style="width: 27.2727%;">
<col style="width: 54.5455%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Group in the UI</th>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">What it defines</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><div class="content"><div class="paragraph">
<p>**Node scanning and creation**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scan-interval`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>How often Cluster Autoscaler checks the state of the cluster</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--max-node-provision-time`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>The maximum time Cluster Autoscaler waits for a new node to appear and register in the cluster</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><div class="content"><div class="paragraph">
<p>**Scale down conditions**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-utilization-threshold`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>The node utilization threshold below which the node can be removed. Utilization is calculated based on pod requests (`requests`): the larger of the CPU and memory values is used. The higher the threshold, the more aggressive the removal</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-unneeded-time`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>How long a node must be idle before it is removed</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="3"><div class="content"><div class="paragraph">
<p>**Scale down delays**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-delay-after-add`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>How long to wait after it adds a new node before it removes the previous nodes</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-delay-after-delete`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>How long to wait after it removes a node before it removes the next one</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-delay-after-failure`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>How long to wait after a failed attempt to remove a node before it retries or tries to remove another node</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><div class="content"><div class="paragraph">
<p>**Scale down behavior**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--max-scale-down-parallelism`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>How many nodes can be removed simultaneously, including empty nodes and nodes that require pod eviction</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--max-graceful-termination-sec`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>How many seconds to wait for pods to terminate gracefully when it evicts a node</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="4"><div class="content"><div class="paragraph">
<p>**Unavailable nodes**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-unready-enabled`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Whether nodes in the `NotReady` state can be removed</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-unready-time`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>How long a node in the `NotReady` state must remain unneeded before it is removed. Cluster Autoscaler considers a node unneeded if its pods can be moved to other nodes of the cluster without losses and without violating constraints</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--max-total-unready-percentage`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>The maximum percentage of nodes in the `NotReady` state, above which Cluster Autoscaler suspends its operation</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--ok-total-unready-count`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>The allowed number of nodes in the `NotReady` state regardless of the percentage</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="4"><div class="content"><div class="paragraph">
<p>**Strategy and balancing**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--expander`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Which node group Cluster Autoscaler selects when it scales up:

- `least-waste` — the node group that will have the least unused resources after the scale-up. Suitable if the cluster has nodes of different classes, for example, with a large amount of CPU or memory, and they need to be added only when there are pods that require a lot of specific resources.
- `most-pods` — the node group that will be able to accommodate the largest number of pods after the scale-up.
- `random` — a random node group</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--balance-similar-node-groups`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Whether to balance similar node groups with each other. Relevant when node groups are located in several availability zones</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--skip-nodes-with-local-storage`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Whether to skip nodes with pods that use local storage when it removes nodes. If the parameter is enabled, such nodes are not removed</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--skip-nodes-with-system-pods`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Whether to skip nodes with system pods from the `kube-system` namespace when it removes nodes. If the parameter is enabled, such nodes are not removed</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="5"><div class="content"><div class="paragraph">
<p>**Other**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--max-drain-parallelism`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>How many nodes with pods can be drained simultaneously</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--new-pod-scale-up-delay`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>How long after a pod appears Cluster Autoscaler needs to take it into account when scaling up</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-up-from-zero`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Whether a node group can be scaled up from zero nodes. Useful for specialized node groups, for example, with GPUs, and to save resources. For this, the node group must have correct labels, taints, and templates</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--daemonset-eviction-for-empty-nodes`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Whether `DaemonSet` pods are gracefully evicted from empty nodes before the nodes are removed</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--daemonset-eviction-for-occupied-nodes`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Whether `DaemonSet` pods can be evicted from occupied nodes</p>
</div></div></td>
</tr>
</tbody>
</table>

For more information about Cluster Autoscaler parameters, see the [official documentation](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/FAQ.md#what-are-the-parameters-to-ca).

</tabpanel>
</tabs>
