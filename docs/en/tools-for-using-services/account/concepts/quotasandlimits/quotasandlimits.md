# Quotas and limits {params[number=1;position=prefix;anchor=tools-account-concepts-quotasandlimits]}

Two types of restrictions may apply in VK Cloud services:

- Quotas — organizational restrictions used to control consumption.

- Technical limits — restrictions related to the architectural features of a service.

## Quotas {params[number=1.1;position=prefix;anchor=account-quotasandlimits-quotas]}

Quotas are the restrictions applied to the project:

- for the use of virtual computing resources of the platform;
- to create [resources](../resources#tools-account-concepts-resources) in specific services.

For example, the available quotas are checked when a new virtual machine is created. If the quotas allow you to create another virtual machine, and there are enough computing resources (vCPU, memory and disk space) to create it, the virtual machine is successfully created.

Quotas are not shared between several projects of the same owner and are not inherited by one project from another.

The list of quotas varies for different [regions](../regions#tools-account-concepts-regions).

After activating the services, _basic quotas_ become available to the project. They have default values that apply to all new projects in the region. These quotas can be [increased](#account-quotasandlimits-increase) once a certain level of consumption is reached.

Quotas can be [viewed](../../instructions/project-settings/quotas#project-view-quotas):

- short list — in the management console;
- extended list — via the OpenStack CLI.

There are implicit quotas that cannot be seen in any way, they manifest themselves as error messages when trying to create a new object. An example of an implicit quota is [quota for the number of projects](#quotasandlimits-general), which can be created by a single user.

Quotas are closely related to [technical limits](#account-quotasandlimits-tech-limits).

## Technical limits {params[number=1.2;position=prefix;anchor=account-quotasandlimits-tech-limits]}

Technical limits are maximum parameter values set at the platform and VK Cloud service level. A limit defines the upper boundary to which a quota can be increased. There are two types of limits:

- Hard — determined by the architectural features of VK Cloud. They cannot be exceeded either independently or upon request.
- Non-hard — not related to physical limitations and based on the operational requirements of the services. For example, [network limits](#nets) are imposed to ensure optimal network performance and stable operation. Such limits can be exceeded, but this may negatively affect service stability.

For some technical limits, there are no corresponding quotas, meaning resource parameters are limited only by the limit. An example of such a limitation is [limits on the number of computing resources](#limits_without_quotas) for a single instance.

The type of limit is indicated in the quota and limit tables.

## Increasing quotas and limits {params[number=1.3;position=prefix;anchor=account-quotasandlimits-increase]}

Quotas can be [increased](../../instructions/project-settings/quotas#project-increase-quota) within the technical limits. By default, increasing quotas requires approval from a manager via email at [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru), but you can raise the basic quota for a new project or automatically add up to 30% of the current quota value if all of the following conditions are met:

- Conditions for a fast increase:

   
   
   - The project payments exceed 5000 rubles in the Moscow [region](/en/tools-for-using-services/account/concepts/regions) or 10000 tenge in the Kazakhstan region.
   - The project is at the basic level with minimal quotas.
   
   
   

- Conditions for an automatic increase:

   
   
   - One of the billing conditions is met:
   
      - The amount spent over the last 3 months is more than 10000 rubles in the Moscow [region](/en/tools-for-using-services/account/concepts/regions) or 65000 tenge in the Kazakhstan region.
      - The remaining funds on the balance are 8000 rubles or more in the Moscow region or 52000 tenge or more in the Kazakhstan region.
   
   - The number of resources ordered in the project is: 4 or more [virtual machines](/en/computing/iaas/concepts/about#virtual_machines) or 2 or more [load balancers](/en/networks/balancing/concepts/about).
   - Less than 50 [Floating IP-addresses](/en/networks/vnet/concepts/ips-and-inet#floating-ip) have been allocated to the project.
   
   
   

### Which restrictions can be changed {params[number=1.3.1;position=prefix;anchor=account-quotasandlimits-increase-what]}

Whether a restriction can be changed depends on what exactly limits the parameter:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Type of restriction</th>
<th class="tableblock halign-left valign-top"> Can it be increased</th>
<th class="tableblock halign-left valign-top"> How to increase</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> A quota whose value is lower than the limit</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Yes, up to the limit value</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Via the management console or a manager. From the basic level — once certain consumption values are reached</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> A quota whose value is already equal to a hard limit</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> No</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The quota cannot be increased</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Implicit quota</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Depends on the parameter</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The quota is not visible in the management console or CLI. If an error occurs when creating an object, contact technical support</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Non-hard limit</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Yes, but not recommended</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Via a manager or independently, if the service allows it. Stable operation is not guaranteed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Hard limit</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> No</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The value cannot be exceeded</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> A parameter with no quota, only a limit</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> No if the limit is hard. Yes if the limit is non-hard</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> As for the corresponding type of limit</p></td>
</tr>
</tbody>
</table>

## Common quotas and limits {params[number=1.4;position=prefix;anchor=quotasandlimits-general]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6669%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota</th>
<th class="tableblock halign-left valign-top"> Basic quota</th>
<th class="tableblock halign-left valign-top"> Limit</th>
<th class="tableblock halign-left valign-top"> Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The number of projects the user has</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of administrators in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 people</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 people</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of SSH key pairs</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `key-pairs` in CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 key pairs</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

## Virtual machines

### Total number of VMs and vCPUs
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2858%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in management console</th>
<th class="tableblock halign-left valign-top"> Quota in CLI</th>
<th class="tableblock halign-left valign-top"> Basic quota</th>
<th class="tableblock halign-left valign-top"> Limit</th>
<th class="tableblock halign-left valign-top"> Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of instances in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Virtual machines**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `instances`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 15 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1000 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of vCPUs in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **vCPU**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `cores`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 48 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Total amount of RAM in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **RAM**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `ram`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 73728 MB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

The limit on the number of instances in the project can be exceeded if the corresponding quota is [increased](/en/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota).

<info>



No more than 1000 virtual machines can be displayed in the management console.

</info>

### Limits without quotas {params[number=1.4.1;position=prefix;anchor=limits_without_quotas]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of vCPUs per instance</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">32 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of High-Freq vCPUs per instance</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of GPUs per instance</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">4 pcs.

(8 pcs. for [Tesla H200](/en/computing/gpu/concepts/about))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">The amount of RAM per instance</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1024 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Limits on the number of processors (vCPU and High-Freq vCPU) and RAM are associated with the limitations of standard hypervisors. If you need more vCPUs or High-Freq vCPUs, contact [technical support](mailto:support@mcs.mail.ru) and order a dedicated hypervisor with the necessary characteristics.

The GPU limit for a single instance is a limitation of KVM technology, which does not allow connecting more than one video card to a single virtual machine.

## Managed Containers {params[number=1.5;position=prefix;anchor=k8s]}

### Container resources for one project

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 16.6668%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in management console</th>
<th class="tableblock halign-left valign-top"> Basic quota</th>
<th class="tableblock halign-left valign-top"> Limit</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of Kubernetes clusters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes clusters**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of [nodes](/en/kubernetes/mk8s/concepts/architecture#cluster_topologies)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes nodes**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of worker node groups</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes node-group**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of vCPUs of all nodes</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes vCPU**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Total amount of RAM of all nodes</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes RAM**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 64 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of disks of all nodes</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes disks**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 30 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Total disk capacity of all nodes</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes disk size**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 200 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
</tbody>
</table>

### Limits without quotas

Aside from the quotas listed above, Managed Containers has specific technical limits.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Length of a Kubernetes cluster and node group name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24 characters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of nodes in a node group</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of master nodes in a cluster</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1, 3, 5 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of nodes in an [availability zone](/en/intro/start/concepts/architecture#architecture-az)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">200 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of node groups in a cluster</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of [pods](/en/kubernetes/mk8s/reference/pods) in a cluster</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50000 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of pods in a node</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">110 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of services in a cluster</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of namespaces in a cluster</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of objects in a cluster</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100000 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Volume of an [etcd](https://etcd.io/) base</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">6 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Volume of one type resources</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">800 MB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Non-rigid limits can be exceeded without contacting technical support. Recommendations for these and other parameters in [official Kubernetes documentation](https://kubernetes.io/docs/setup/best-practices/cluster-large/). The limit on the number of nodes in a node group is not due to the requirements of Kubernetes, the limit is introduced at the VK Cloud level.

## Disks and images {params[number=1.6;position=prefix;anchor=images-volumes]}

### Disk capacity

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 10%;">
<col style="width: 10%;">
<col style="width: 10%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in management console</th>
<th class="tableblock halign-left valign-top"> Quota in CLI</th>
<th class="tableblock halign-left valign-top"> Basic quota</th>
<th class="tableblock halign-left valign-top"> Increased quota</th>
<th class="tableblock halign-left valign-top"> Limit</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The total volume of disks in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Disk size**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Total volume of High-IOPS SSD disks</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS SSD size**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Total volume of High-IOPS HA SSD disks</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS HA SSD size**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_high-iops-ha`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Total volume of High-IOPS SSD disks in [availability zone](/en/intro/start/concepts/architecture#architecture-az) GZ1 (legacy)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS SSD size in the (DP1) area**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_dp1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Total volume of High-IOPS SSD disks in [availability zone](/en/intro/start/concepts/architecture#architecture-az) MS1 (legacy)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS SSD size in the Moscow (MS1) (MS1) area**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_ko1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
</tbody>
</table>

For Low Latency NVMe disks, there are no quotas or limits on the total disk size.

Quotas for the total volume of disks in the project take into account all types of disks, including High-IOPS SSDs. Quotas for the total volume of High-IOPS SSD disks take into account disks created in both availability zones. If you [increase](/en/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) the quota included in another quota, the higher-level quota will be increased proportionally.

### Number of disks

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 22.2222%;">
<col style="width: 22.2222%;">
<col style="width: 11.1111%;">
<col style="width: 11.1112%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in PA</th>
<th class="tableblock halign-left valign-top"> Quota in CLI</th>
<th class="tableblock halign-left valign-top"> Basic quota</th>
<th class="tableblock halign-left valign-top"> Limit</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of disks in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Disks**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 60 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of High-IOPS SSD disks in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS SSD**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 60 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of High-IOPS HA SSD disks in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS HA SSD**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_high-iops-ha`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 60 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of High-IOPS SSD drives in [availability zone](/en/intro/start/concepts/architecture#architecture-az) GZ1 (legacy)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS SSD volumes in - (DP1) area**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_dp1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 32 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of High-IOPS SSD drives in [availability zone](/en/intro/start/concepts/architecture#architecture-az) MS1 (legacy)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **High-IOPS SSD volumes in Moscow (MS1) (MS1) area**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_ko1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 32 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
</tr>
</tbody>
</table>

For Low Latency NVMe disks, there are no quotas or limits on the total number of disks.

Quotas for the total number of disks in the project take into account all types of disks, including High-IOPS SSDs. Quotas for the total number of High-IOPS SSD disks take into account disks created in both availability zones. If you [increase](/en/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) the quota included in another quota, the higher-level quota will be increased proportionally.

### Limits without quotas

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 37.5%;">
<col style="width: 12.5%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Limit</th>
<th class="tableblock halign-left valign-top">Comment</th>
<th class="tableblock halign-left valign-top">Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of disks per instance</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">25 pcs. when configuration disk is enabled.

26 pcs. when configuration disk is disabled</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The limit is associated with PCI bus limitations.

If, while [creating VM](/en/computing/iaas/instructions/vm/vm-create), the **Use configuration disk** option is enabled in the VK Cloud management console or the `--use-config-drive` parameter is used in OpenStack CLI, the maximum number of disks is 25. Use configuration disk in networks without a DHCP server.

If the **Use configuration disk** option is disabled or the `--use-config-drive` parameter is not used, the maximum number of disks is 26</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Size of one HDD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5 TB via the VK Cloud management console
(1 TB with [antifraud](/en/intro/it-security/platform-security#monitoring_and_countering_attacks) restrictions enabled).

100 TB using OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Certain VK Cloud services may have their own disk size limits.

[Antifraud](/en/intro/it-security/platform-security#monitoring_and_countering_attacks) restrictions can be removed by contacting [technical support](mailto:support@mcs.mail.ru)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Size of one SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5 TB via the VK Cloud management console
(1 TB with [antifraud](/en/intro/it-security/platform-security#monitoring_and_countering_attacks) restrictions enabled).

100 TB using OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Certain VK Cloud services may have their own disk size limits.

[Antifraud](/en/intro/it-security/platform-security#monitoring_and_countering_attacks) restrictions can be removed by contacting [technical support](mailto:support@mcs.mail.ru)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Size of one High-IOPS SSD disk</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 TB via the VK Cloud management console
(1 TB with [antifraud](/en/intro/it-security/platform-security#monitoring_and_countering_attacks) restrictions enabled).

10 TB using OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A disk created over the limit (10 TB) is no different in performance, but restoring or migrating such a disk will take considerable time and will involve risks. The limit can be exceeded by contacting [technical support](mailto:support@mcs.mail.ru).

[Antifraud](/en/intro/it-security/platform-security#monitoring_and_countering_attacks) restrictions can be removed by contacting [technical support](mailto:support@mcs.mail.ru).

Certain VK Cloud services may have their own disk size limits</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Size of one High-IOPS HA SSD disk</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 TB via the VK Cloud management console
(1 TB with [antifraud](/en/intro/it-security/platform-security#monitoring_and_countering_attacks) restrictions enabled).

10 TB using OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A disk created over the limit (10 TB) is no different in performance, but restoring or migrating such a disk will take considerable time and will involve risks. The limit can be exceeded by contacting [technical support](mailto:support@mcs.mail.ru).

[Antifraud](/en/intro/it-security/platform-security#monitoring_and_countering_attacks) restrictions can be removed by contacting [technical support](mailto:support@mcs.mail.ru).

Certain VK Cloud services may have their own disk size limits</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Size of one Low Latency NVMe disk</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 TB via the VK Cloud management console
(1 TB with [antifraud](/en/intro/it-security/platform-security#monitoring_and_countering_attacks) restrictions enabled).

10 TB using OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The limit (10 TB) can be exceeded by contacting [technical support](mailto:support@mcs.mail.ru).

[Antifraud](/en/intro/it-security/platform-security#monitoring_and_countering_attacks) restrictions can be removed by contacting [technical support](mailto:support@mcs.mail.ru).

Certain VK Cloud services may have their own disk size limits</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Size of one image</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100 GB via the VK Cloud management console.

 500 GB using OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">This is a hard limit for the Glance service.

If you need to download a larger image, use the [instruction](/en/storage/s3/how-to-guides/load-large-image)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Total volume of images</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 TB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The limit can be exceeded by contacting [technical support](mailto:support@mcs.mail.ru)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Total number of disks snapshots</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">200 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The limit can be exceeded by contacting [technical support](mailto:support@mcs.mail.ru)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

## File storage

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 37.5%;">
<col style="width: 25%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in management console</th>
<th class="tableblock halign-left valign-top"> Basic quota</th>
<th class="tableblock halign-left valign-top"> Limit</th>
<th class="tableblock halign-left valign-top"> Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of file storages in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **NFS/CIFS file storage**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 15 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The total volume of all file storages in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Size of NFS/CIFS file shares**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The total volume of snapshots of file storages in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **NFS/CIFS snapshot size**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of file storage networks</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **NFS / CIFS file storage networks**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Size of one file storage</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 TB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

Quota for the number of file storage networks (**NFS / CIFS file storage networks**) is a quota for internal use.

## Cloud networks {params[number=1.7;position=prefix;anchor=nets]}

The limits in this section are determined by the requirements of operation, they are used to ensure the stable operation of networks. It is not recommended to [increase](/en/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) quotas exceeding the corresponding limits.

### Networks, subnets and IP addresses

<tabs>
<tablist>
<tab>Sprut</tab>
<tab>Neutron</tab>
</tablist>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 10%;">
<col style="width: 10%;">
<col style="width: 10%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in management console</th>
<th class="tableblock halign-left valign-top"> Quota in CLI</th>
<th class="tableblock halign-left valign-top"> Basic quota</th>
<th class="tableblock halign-left valign-top"> Limit</th>
<th class="tableblock halign-left valign-top"> Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of networks in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut networks**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `network`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 pcs</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of subnets in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut subnets**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `subnet`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 pcs</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of floating IP addresses</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut floating IP addresses**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `floatingip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 10%;">
<col style="width: 10%;">
<col style="width: 10%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in management console</th>
<th class="tableblock halign-left valign-top"> Quota in CLI</th>
<th class="tableblock halign-left valign-top"> Basic quota</th>
<th class="tableblock halign-left valign-top"> Limit</th>
<th class="tableblock halign-left valign-top"> Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of networks in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron networks**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `network`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 15 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 pcs</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of subnets in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron subnets**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `subnet`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 15 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 pcs</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of floating IP addresses</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron floating IP addresses**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `floatingip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 6 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>

Even if the quota for the total number of subnets in the project has been [increased](/en/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota), it is not recommended to create more than 20 subnets in one network.

### Other parameters {params[number=1.7.1;position=prefix;anchor=quotasandlimits-nets-other]}

<tabs>
<tablist>
<tab>Sprut</tab>
<tab>Neutron</tab>
<tab>Octavia</tab>
</tablist>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 10%;">
<col style="width: 10%;">
<col style="width: 10%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in management console</th>
<th class="tableblock halign-left valign-top"> Quota in CLI</th>
<th class="tableblock halign-left valign-top"> Basic quota</th>
<th class="tableblock halign-left valign-top"> Limit</th>
<th class="tableblock halign-left valign-top"> Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of routers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut routers**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of advanced routers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Advanced routers**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `dc_router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 3 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of security groups in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut firewall groups**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of security rules in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut firewall rules**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group_rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of ports in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut ports**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of external Neutron or Sprut ports in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut external network ports**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `external_port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 12 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of Anycast IP addresses</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `anycastip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 10%;">
<col style="width: 10%;">
<col style="width: 10%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in management console</th>
<th class="tableblock halign-left valign-top"> Quota in CLI</th>
<th class="tableblock halign-left valign-top"> Basic quota</th>
<th class="tableblock halign-left valign-top"> Limit</th>
<th class="tableblock halign-left valign-top"> Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of routers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron routers**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 12 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of advanced routers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron routers**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `dc_router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 3 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 3 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of security groups in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron firewall groups**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 24 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of security rules in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron firewall rules**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group_rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 200 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of ports in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron ports**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 3000 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of external Neutron or Sprut ports in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron external network ports**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `external_port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 6 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 6 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2858%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in management console</th>
<th class="tableblock halign-left valign-top"> Quota in CLI</th>
<th class="tableblock halign-left valign-top"> Basic quota</th>
<th class="tableblock halign-left valign-top"> Limit</th>
<th class="tableblock halign-left valign-top"> Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of load balancers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Octavia balancers**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `load_balancers`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 12 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of balancing rules per load balancer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 pcs. via PA, 30 pcs. via CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>

You can exceed the limit on the number of balancing rules per load balancer (10 pcs.) without contacting technical support. To do this, create rules using the OpenStack CLI. For stable operation, it is not recommended to use more than 30 rules per load balancer.

The quota **Neutron balancers**, which is displayed in the VK Cloud management console, is not used.

## Cloud Backup

| Parameter                                     | Quota in CLI | Basic quota  | Limit | Hard |
|-----------------------------------------------|---------------------------------|--------------------|--|--|
| Number of backups                             | `backup`| ![](/en/assets/no.svg "inline") | not limited | ![](/en/assets/no.svg "inline") |
| Number of snapshots                           | [quota](../../instructions/project-settings/quotas#project-view-quotas)  `snapshot` in the extended list | 600 pcs. | not limited | ![](/en/assets/no.svg "inline") |
| Size of one backup                  | ![](/en/assets/no.svg "inline") | ![](/en/assets/no.svg "inline") | 320 TB        | ![](/en/assets/no.svg "inline") |
| Total volume of images                           | ![](/en/assets/no.svg "inline") | ![](/en/assets/no.svg "inline") | 2 TB          | ![](/en/assets/no.svg "inline") |

The limit on the backup size (320 TB) is due to the limit on the file size in the VK Object Storage service (S3), this service is used to store backups. This limit can be increased by contacting [technical support](mailto:support@mcs.mail.ru).

## VK Object Storage

There are no quotas for the VK Object Storage service. The use of these services is limited only by technical limits.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 10%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Limit</th>
<th class="tableblock halign-left valign-top"> Comment</th>
<th class="tableblock halign-left valign-top"> Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of accounts</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of buckets</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of objects in the bucket</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of objects in the bucket</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 32 GB, 320 TB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 32 GB for a regular file, 320 TB for a multipart</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Size of one bucket</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Rate limit: normal requests</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1000 request/sec</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> unlimited, maximum known value among all projects: 9000 requests/sec</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Rate limit: listing requests</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 250 request/sec</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> unlimited, maximum known value among all projects: 500 requests/sec</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of lifecycle rules</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

The rate limits can be increased by contacting [technical support](mailto:support@mcs.mail.ru).
