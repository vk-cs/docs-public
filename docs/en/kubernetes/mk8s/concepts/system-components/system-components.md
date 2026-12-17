System components are service applications of a Kubernetes cluster that ensure its stable operation. They are located in the [isolated part of the cluster](/en/kubernetes/mk8s/concepts/cluster-generations) that the Managed Containers service manages. You have access to some of the system component parameters and can [change them](/en/kubernetes/mk8s/instructions/manage-system-components) in the management console. VK Cloud will expand the list of configurable components and their parameters.

System components are located within the managed part of the cluster, so you cannot modify their configuration directly via `kubectl`. You can adjust certain parameters via the management console. For each system component, you have a list of parameters that are safe to modify. You cannot change other settings. The cluster remains in managed mode, and VK Cloud continues to manage the control plane.

Before VK Cloud applies your custom settings, it verifies the new configuration. If the settings fail to apply, or the component stops working, Managed Containers restores the last working configuration automatically.

After you apply the settings, the system component switches to one of the following statuses, which you can [view](/en/kubernetes/mk8s/instructions/manage-system-components#view) in the management console:

{include(/en/kubernetes/_includes/_system_comp_status.md)}

{note:warn}
You can manage system components in clusters of [version 1.33](/en/kubernetes/mk8s/concepts/versions/version-support) and higher. For existing clusters, this functionality becomes available only after you [update](/en/kubernetes/mk8s/instructions/update) the cluster version.
{/note}

## {heading(Available system components)[id=available]}

### {heading(Cluster Autoscaler)[id=cluster-autoscaler]}

{tabs}

{tab(Description)}

[Cluster Autoscaler](/en/kubernetes/mk8s/concepts/cluster-autoscaler) monitors the load on cluster nodes and automatically adds nodes to groups when pods lack resources and, vice versa, removes nodes that are no longer needed.

Cluster Autoscaler is pre-installed in all Kubernetes clusters that you create in the Managed Containers service, but it is not enabled by default. You need to enable automatic scaling manually for each group of worker nodes when you [configure its settings](/en/kubernetes/mk8s/instructions/manage-node-group).

Choose the value of each Cluster Autoscaler parameter depending on the specifics of your workloads. Default parameter values might differ for different cluster versions. The management console displays the current default values for your cluster in the parameter row.

{/tab}

{tab(Parameters)}

[cols="2a,3a,6a", options="header"]
|===
|Group in the UI
|Parameter
|What it defines

.2+|**Node scanning and creation**
|`--scan-interval`
|How often Cluster Autoscaler checks the state of the cluster

|`--max-node-provision-time`
|The maximum time Cluster Autoscaler waits for a new node to appear and register in the cluster

.2+|**Scale down conditions**
|`--scale-down-utilization-threshold`
|The node utilization threshold below which the node can be removed. Utilization is calculated based on pod requests (`requests`): the larger of the CPU and memory values is used. The higher the threshold, the more aggressive the removal

|`--scale-down-unneeded-time`
|How long a node must be idle before it is removed

.3+|**Scale down delays**
|`--scale-down-delay-after-add`
|How long to wait after it adds a new node before it removes the previous nodes

|`--scale-down-delay-after-delete`
|How long to wait after it removes a node before it removes the next one

|`--scale-down-delay-after-failure`
|How long to wait after a failed attempt to remove a node before it retries or tries to remove another node

.2+|**Scale down behavior**
|`--max-scale-down-parallelism`
|How many nodes can be removed simultaneously, including empty nodes and nodes that require pod eviction

|`--max-graceful-termination-sec`
|How many seconds to wait for pods to terminate gracefully when it evicts a node

.4+|**Unavailable nodes**
|`--scale-down-unready-enabled`
|Whether nodes in the `NotReady` state can be removed

|`--scale-down-unready-time`
|How long a node in the `NotReady` state must remain unneeded before it is removed. Cluster Autoscaler considers a node unneeded if its pods can be moved to other nodes of the cluster without losses and without violating constraints

|`--max-total-unready-percentage`
|The maximum percentage of nodes in the `NotReady` state, above which Cluster Autoscaler suspends its operation

|`--ok-total-unready-count`
|The allowed number of nodes in the `NotReady` state regardless of the percentage

.4+|**Strategy and balancing**
|`--expander`
|Which node group Cluster Autoscaler selects when it scales up:

- `least-waste` — the node group that will have the least unused resources after the scale-up. Suitable if the cluster has nodes of different classes, for example, with a large amount of CPU or memory, and they need to be added only when there are pods that require a lot of specific resources.
- `most-pods` — the node group that will be able to accommodate the largest number of pods after the scale-up.
- `random` — a random node group

|`--balance-similar-node-groups`
|Whether to balance similar node groups with each other. Relevant when node groups are located in several availability zones

|`--skip-nodes-with-local-storage`
|Whether to skip nodes with pods that use local storage when it removes nodes. If the parameter is enabled, such nodes are not removed

|`--skip-nodes-with-system-pods`
|Whether to skip nodes with system pods from the `kube-system` namespace when it removes nodes. If the parameter is enabled, such nodes are not removed

.5+|**Other**
|`--max-drain-parallelism`
|How many nodes with pods can be drained simultaneously

|`--new-pod-scale-up-delay`
|How long after a pod appears Cluster Autoscaler needs to take it into account when scaling up

|`--scale-up-from-zero`
|Whether a node group can be scaled up from zero nodes. Useful for specialized node groups, for example, with GPUs, and to save resources. For this, the node group must have correct labels, taints, and templates

|`--daemonset-eviction-for-empty-nodes`
|Whether `DaemonSet` pods are gracefully evicted from empty nodes before the nodes are removed

|`--daemonset-eviction-for-occupied-nodes`
|Whether `DaemonSet` pods can be evicted from occupied nodes
|===

For more information about Cluster Autoscaler parameters, see the [official documentation](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/FAQ.md#what-are-the-parameters-to-ca).

{/tab}

{/tabs}
