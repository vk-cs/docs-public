# Quotas and limits {params[number=1;position=prefix;anchor=mk8s-concepts-quotasandlimits]}



<info>


This article was translated with the help of artificial intelligence.

</info>


Quotas are the restrictions applied to the project:

- on the use of virtual computing resources of the platform;
- on the creation of objects in specific services.

Technical limits are restrictions due to the architectural specifics of VK Cloud that cannot be exceeded.

For more information on what quotas and limits in a project are and how to increase them, see the [Quotas and limits](/en/tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) section of the project.

<!-- Kubernetes containers -->


<!--Networks-->




<!--Cloud Backup-->


<!--S3-->



Below is a list of quotas and limits for container resources within a single project.



<!-- Kubernetes containers -->


## Container resources for a single project {params[number=1.1;position=prefix;anchor=quotasandlimits-k8s-one-project]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 28.5714%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2858%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in management console</th>
<th class="tableblock halign-left valign-top"> Basic quota</th>
<th class="tableblock halign-left valign-top"> Increased quota</th>
<th class="tableblock halign-left valign-top"> Limit</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of Kubernetes clusters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes clusters**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of [nodes](../../../../kubernetes/k8s/concepts/architecture#k8s-architecture-topology)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes nodes**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of worker node groups</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes node groups**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of vCPUs of all nodes</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes vCPU**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 40 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Total amount of RAM of all nodes</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes RAM**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of disks of all nodes</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes disks**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Total disk size of all nodes</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes disk size**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
</tbody>
</table>

## Limits without quotas {params[number=1.2;position=prefix;anchor=include-quotasandlimits-k8s-no-quotas-limits]}

In addition to the quotas listed above, the use of the Managed Containers service is also limited by certain technical limits.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 60%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Limit</th>
<th class="tableblock halign-left valign-top">Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Length of Kubernetes cluster name and node group name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of nodes in a group</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of master nodes in a cluster</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1, 3, or 5 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of nodes in a single [availability zone](../../../../start/concepts/architecture#architecture-az)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">200 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of node groups in a cluster</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of [pods](../../../../kubernetes/k8s/reference/pods#k8s-pods) per cluster</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50000 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of pods per node</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">110 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of services per cluster</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of namespaces per cluster</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of objects per cluster</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100000 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Size of the [etcd](https://etcd.io/) database</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">6 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Volume of resources of a single type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">800 MB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Non-hard limits can be exceeded without approval from a manager. For recommendations on these and other parameters, see the [official Kubernetes documentation](https://kubernetes.io/docs/setup/best-practices/cluster-large/). The limit on the number of nodes in a node group is not due to Kubernetes requirements; this restriction is introduced at the VK Cloud level.

<!--Networks-->




<!--Cloud Backup-->


<!--S3-->

