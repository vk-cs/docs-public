# VM Flavors {params[number=1;position=prefix;anchor=iaas-flavor]}



<info>


This article was translated with the help of artificial intelligence.

</info>

In VK Cloud, the number of processors and the amount of VM RAM are set using flavors.


## VM Categories {params[number=1.1;position=prefix;anchor=iaas-flavor-vm-categories]}

In the management console, VM flavors are grouped by categories:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Category</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Display condition</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel Cascade Lake (Intel Xeon Gen 2)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VMs on servers with Intel Cascade Lake CPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Available by default</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel Ice Lake (Intel Xeon Gen 3)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VMs on servers with Intel Ice Lake CPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Available by default</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Legacy VM types</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Old VM flavors</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Hidden by default when filtering</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">High-performance CPUs</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VMs on [servers](../../../../../computing/iaas/concepts/vm/cpu-generation#iaas-cpu-generation) with increased CPU clock frequency</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Displayed when ordering the corresponding VM types via [technical support](/en/contacts)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">VMs with GPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VMs with a dedicated [graphics accelerator](../../../../../computing/gpu/concepts/about#gpu-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Displayed when ordering the corresponding VM types via the [Cloud GPU](https://cloud.vk.ru/cloud-gpu/) service</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">VMs with vGPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VMs with a [graphics accelerator](../../../../../computing/gpu/concepts/about#gpu-about) based on the [vGPU technology](../../../../../computing/gpu/concepts/vgpu#gpu-vgpu)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Displayed when ordering the corresponding VM types via the [Cloud GPU](https://cloud.vk.ru/cloud-gpu/) service</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">VMs with local disks</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VMs with the ability to use hypervisor local disks</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Displayed when ordering the corresponding VM types via [technical support](/en/contacts)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">VMs on dedicated servers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VMs on hypervisors dedicated to a single customer's needs</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Displayed when ordering the corresponding VM types via your account manager</p></td>
</tr>
</tbody>
</table>

By default, only current flavors are displayed: on servers with Intel Cascade Lake and Intel Ice Lake CPUs, as well as VMs with an attached graphics card, on high-performance or dedicated servers, if they have been added to the project.

To add individual VM configurations to the list, including VMs with more than 16 vCPU and 64 GB of RAM, contact [technical support](/en/contacts).

Legacy VM flavors are available when selecting the **Legacy VM types** category. The server for creating a legacy-configuration VM is selected at random: Intel Cascade Lake or Intel Ice Lake. If the server becomes unavailable (for example, during maintenance), these VMs may be migrated to a server of a different generation.

<details>
<summary>Legacy VM types</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 33.3333%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Configuration parameters</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Basic</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Up to 2 vCPU <br/> Up to 4 GB RAM</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Basic configurations for creating VMs with low performance</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Standard</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">From 2 to 4 vCPU <br/> From 4 GB to 16 GB RAM</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Configurations with an increased number of CPUs and amount of RAM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Advanced</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">From 8 to 16 vCPU <br/> From 16 GB to 64 GB RAM</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Configurations for creating high-performance VMs</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Heavy</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">From 16 vCPU <br/> From 64 GB RAM</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Individual configurations for creating high-performance VMs</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Custom</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Unlimited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Individual configurations</p></td>
</tr>
</tbody>
</table>
</details>

To create additional VM flavors (for example, with a larger amount of resources), contact [technical support](/en/contacts). In this case, the VM cost is calculated individually for each request.

<info>


The number and type of CPUs, as well as the amount of RAM of an already created VM, can be changed by switching the VM flavor. This process requires a VM reboot.

</info>

## VM Flavor Names {params[number=1.2;position=prefix;anchor=iaas-flavor-vm-names]}

The flavor name structure differs depending on the VM category, but has the general form:

```plaintext
<VM_CATEGORY>-<CPU_COUNT>-<RAM_AMOUNT>-...
```

If there are additional parameters specific to certain VM categories, they are specified at the end.

Examples:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">VM flavor name</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">STD2-2-4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM with an Intel Cascade Lake processor, 2 vCPU and 4 GB of RAM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">STD3-4-8</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM with an Intel Ice Lake processor, 4 vCPU and 8 GB of RAM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">GPU1A-32-96-A100-1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM with an AMD EPYC 7662 processor and one attached Nvidia Tesla A10040GB graphics card</p></td>
</tr>
</tbody>
</table>

## Preemptible VMs {params[number=1.3;position=prefix;anchor=iaas-flavor-preemptible]}

A preemptible VM is a lower-cost virtual machine that can be stopped by VK Cloud at any moment, but no later than 24 hours after its last start. Such VMs are suitable for tasks that tolerate interruption and a manual restart: CI/CD, batch data processing, model training with intermediate state saving, development and test environments, and background tasks that can be scaled. Because a VM can be stopped at any moment, it is recommended to regularly export the results of your work to other storage systems, for example, [file storage](../../data-storage/file-share#iaas-file-share) or [VK Object Storage](../../../../../storage/s3/concepts/about#s3-concepts-about).

It is not recommended to use preemptible VMs for services that require constant availability: databases and business-critical systems. The [Service Level Agreement (SLA)](/en/start/legal/offer/service-level-agreement) does not apply to preemptible VMs.

The preemptible VM mode is selected when [creating](../../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create) the VM. After that, a preemptible VM cannot be made regular, and, conversely, a regular VM cannot be made preemptible. [Configuration templates](#iaas-flavor-vm-categories) with local disks and GPUs do not support the preemptible VM mode.

At a random moment or after 24 hours, a preemptible VM is shut down. First, an attempt is made to shut down the operating system gracefully (graceful shutdown). If the attempt fails, the VM is powered off forcibly (power off). Data on disks, network ports, IP addresses, and MAC addresses are retained.

There is no automatic restart or stop notification. To continue working, you must [start](../../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) the VM yourself. However, a repeated start is not guaranteed: if there are no free resources in the cloud, the start attempt will fail.

Also, for a preemptible VM:

- Backup using the Cloud Backup service is unavailable.
- The available operations are limited to starting, stopping, rebooting, deleting, and attaching and detaching disks and network interfaces.

[Charging](../../../../../computing/iaas/tariffication#iaas-tariffication-preemptible) for preemptible VMs follows its own rules.
