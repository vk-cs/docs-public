*vGPU* technology uses a special driver to share the resources of a physical GPU between multiple VMs with [Cloud GPU](/en/computing/gpu/concepts/about) support.

This technology benefits users who do not need full physical GPU allocation.

## Comparison with physical GPU {params[anchor=comparison]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Feature</th>
<th class="tableblock halign-left valign-top">Physical GPU</th>
<th class="tableblock halign-left valign-top">vGPU</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Cost efficiency</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The entire physical GPU is allocated and charged for, and cost reduction by resource limitation is not available</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Lower-cost configurations are available via partial allocation of GPU resources, and the configuration can be changed later if needed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">GPU allocation per VM</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100% of the total physical GPU resource</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Up to 100%, varies depending on internal resource allocation policies for physical GPUs</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Available VRAM</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100% of total physical GPU memory</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Up to 100%, depending on the [profile used](#profiles)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">OS configuration steps</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Only the installation of the graphics driver is required</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">In addition to driver installation, the OS also needs to be configured to connect to the [license server](#licensing).</p></td>
</tr>
</tbody>
</table>

## Profiles {params[anchor=profiles]}

In addition to the standard characteristics (CPU, RAM, etc.), [the name of the flavor](/en/computing/iaas/concepts/about#name_of_vm_configuration_templates_cef204b0) with vGPU also includes the *vGPU profile*.

The vGPU profile contains two parts:

* Profile type, defined by a specific letter. Determines the type of tasks that will be processed by the GPU. Cloud GPU provides universal Q-series profiles. They are suitable for rendering the interface and advanced 3D projects, as well as for complex calculations (AI, ML, HPC) based on CUDA.
* Available video memory (VRAM) in GB.

For example, a flavor with 2 CPUs, 8 GB RAM, an L4 GPU, and 1 GB VRAM would be named `vGPU-2-8-L4-1Q`.

## Flavors {params[anchor=flavors]}

Cloud GPU provides flavors with vGPU based on NVIDIA® L4.

| Flavor | CPU | RAM | GPU | Profile | VRAM, MB |
| :--- | :--- | :--- | :--- | :--- | :--- |
| vGPU-2-8-L4-1Q | 2   | 8   | L4  | 1Q  | 1024 |
| vGPU-2-8-L4-2Q | 2   | 8   | L4  | 2Q  | 2048 |
| vGPU-4-8-L4-2Q | 4   | 8   | L4  | 2Q  | 2048 |
| vGPU-4-16-L4-4Q | 4   | 16  | L4  | 4Q  | 4096 |
| vGPU-8-16-L4-8Q | 8   | 16  | L4  | 8Q  | 8192 |
| vGPU-16-32-L4-12Q | 16  | 32  | L4  | 12Q | 12288 |
| vGPU-32-64-L4-24Q | 32  | 64  | L4  | 24Q | 24576 |

## Licensing {params[anchor=licensing]}

Cloud GPU uses NVIDIA® vGPU Virtual Workstation license for Q-series profiles.

The license check in VK Cloud is performed by the local NVIDIA® License Server. Depending on which OS image is used, additional configuration may be required:

- OS image provided by VK Cloud: no additional actions are required, as the licensing server is already configured.
- Custom VM image: additional system configuration is required to use vGPU. See [Installing the Windows vGPU driver and configuring the licensing token](../../instructions/driver-install/vgpu-windows#gpu-instructions-driver-install-vgpu-windows) or [Installing the Linux vGPU driver and configuring the licensing token](../../instructions/driver-install/vgpu-linux#gpu-instructions-driver-install-vgpu-linux).

If the check fails, the VM operates in trial mode for up to 20 minutes.