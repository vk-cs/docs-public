# Monitoring {params[number=1;position=prefix;anchor=bare-metal-monitoring]}



<info>


This article was translated with the help of artificial intelligence.

</info>

When [installing](../instructions/os-setup#bare-metal-os-setup) an OS, as well as when [ordering](../instructions/manage-service#bare-metal-manage-service-order) a new server, the **Enable monitoring** option is available. It installs the telegraf monitoring agent.

<info>


The monitoring agent is available only when installing an OS from VK Cloud images.

</info>

The agent collects Bare Metal server metrics and sends them to the [Cloud Monitoring](../../../monitoring-services/monitoring#monitoring) service. This allows you to track CPU load, memory and disk space usage, network load, and other indicators.

You can [view](../instructions/manage-server#bare-metal-server-get-info) a minimal set of server metrics in the server card in the VK Cloud management console or [create](../../../monitoring-services/monitoring/instructions/manage-dashboards/manage-charts#monitoring-create-custom-chart) your own dashboard with charts.

## Bare Metal server metrics {params[number=1.1;position=prefix;anchor=bare-metal-monitoring-metrics]}

The agent collects operating system metrics every 10 seconds and sends them to the `mcs/baremetal` [namespace](../../../monitoring-services/monitoring/concepts/architecture#monitoring-namespace).

Bare Metal service [labels](../../../monitoring-services/monitoring/concepts/architecture#monitoring-label) in Cloud Monitoring:

- `service_id` — has the value `BMaaS`.
- `group_id` — has the value `Server`.
- `stream_id` — the server ID, which you can [find out](../instructions/manage-server#bare-metal-server-get-info) in the server card.

### CPU {params[number=1.1.1;position=prefix;anchor=bare-metal-monitoring-metrics-cpu]}

All metrics show the current value summed across all CPU cores.

Label in Cloud Monitoring: `cpu=cpu-total`.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Metric</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The share of time during which the CPU processes user processes.

Used to estimate the load created by user applications.

Unit: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_system`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The share of time during which the CPU processes system processes at the OS kernel level.

Allows you to detect anomalies in system operation, for example, frequent system calls or intensive disk and network activity.

Unit: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_iowait`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The share of time during which the CPU is idle waiting for I/O operations to complete.

Used to identify delays in the storage subsystem. The causes may vary: the drive cannot cope with the load; processes compete for I/O; a driver or low-level software is malfunctioning, or the data bus or the drive itself is faulty.

Unit: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_irq`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The share of time during which the CPU handles hardware interrupts.

Allows you to detect high load when handling requests from hardware, for example, from network adapters under heavy traffic.

Unit: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_guest`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The share of time during which the CPU executes guest OS code.

Allows you to estimate resource utilization by virtual machines if a hypervisor is used on the server.

Unit: %</p></td>
</tr>
</tbody>
</table>

### Memory {params[number=1.1.2;position=prefix;anchor=bare-metal-monitoring-metrics-mem]}

All metrics show the current value. Cloud Monitoring labels are not used.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Metric</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_used_percent`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The share of used RAM relative to the total amount.

Used to estimate memory consumption.

Unit: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_used`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The amount of used RAM.

Used to estimate memory consumption in absolute values.

Unit: bytes</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_available_percent`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The share of available memory relative to the total amount.

Allows you to estimate the RAM available for new user applications.

Unit: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_available`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The amount of memory available to applications without using the swap file.

Allows you to estimate the RAM available for new user applications in absolute values.

Unit: bytes</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_cached`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The amount of memory occupied by the file system cache.

Allows you to estimate the amount of RAM used by the OS to speed up disk operations.

Unit: bytes</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_dirty`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The amount of data in memory queued for writing.

Allows you to identify delays in the storage subsystem if the value is high or grows quickly together with `cpu_usage_iowait`. Possible causes are described for the `cpu_usage_iowait` metric.

Unit: bytes</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_free`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The amount of memory that is not used in any way.

Allows you to distinguish truly free memory from other memory types.

Unit: bytes</p></td>
</tr>
</tbody>
</table>

### File systems {params[number=1.1.3;position=prefix;anchor=bare-metal-monitoring-metrics-fs]}

The current value is collected for each file system.

Cloud Monitoring labels:
- `device` — the device name without the `/dev/` prefix;
- `path` — the mount point;
- `fstype` — the file system type.

The system file systems `tmpfs`, `devtmpfs`, `devfs`, `iso9660`, `overlay`, `aufs`, `squashfs` are not taken into account.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Metric</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disk_used_percent`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">File system usage.

Used to track drive space utilization.

Unit: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disk_free`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The amount of free space in the file system.

Used to estimate the available drive capacity in absolute values.

Unit: bytes</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disk_inodes_free`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of free index descriptors (inodes) in the file system.

Allows you to detect a shortage of index descriptors (inodes) for storing metadata. Their number is limited, and if there are many small files, inodes may run out before disk space does, which makes it impossible to create new objects.

Unit: pieces</p></td>
</tr>
</tbody>
</table>

### Disk I/O {params[number=1.1.4;position=prefix;anchor=bare-metal-monitoring-metrics-diskio]}

A separate value is collected for each disk. All metrics show the counter value since the OS boot.

Cloud Monitoring uses the `name` label — the device name without the `/dev/` prefix.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Metric</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_reads`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of completed read operations.

Used to estimate the intensity of read operations (IOPS).

Unit: pieces</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_writes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of completed write operations.

Used to estimate the intensity of write operations (IOPS).

Unit: pieces</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_read_bytes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The amount of data read.

Used to estimate the disk read speed by comparing intermediate values.

Unit: bytes</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_write_bytes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The amount of data written.

Used to estimate the disk write speed by comparing intermediate values.

Unit: bytes</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_read_time`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The total time spent on read operations.

Allows you to identify an increase in read latency by comparing intermediate values.

Unit: milliseconds</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_write_time`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The total time spent on write operations.

Allows you to identify an increase in write latency by comparing intermediate values.

Unit: milliseconds</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_io_time`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The time during which the disk was busy with I/O operations.

Allows you to identify an increase in the total time spent on I/O operations by comparing intermediate values.

Unit: milliseconds</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_weighted_io_time`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The disk busy time weighted by the number of requests in the queue.

Allows you to identify disk overload: the value grows faster than `diskio_io_time` if requests are queued.

Unit: milliseconds</p></td>
</tr>
</tbody>
</table>

### Network {params[number=1.1.5;position=prefix;anchor=bare-metal-monitoring-metrics-net]}

A separate value is collected for each network interface. Except for `netstat_tcp_established`, all metrics show the counter value since the OS boot. For `netstat_tcp_established`, the current value is shown.

Cloud Monitoring uses the `interface` label — the network interface name used at the Linux kernel level.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Metric</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_bytes_sent`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The amount of data sent.

Used to estimate outgoing traffic.

Unit: bytes</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_bytes_recv`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The amount of data received.

Used to estimate incoming traffic.

Unit: bytes</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_packets_sent`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of packets sent.

Used to estimate the intensity of outgoing traffic in packets.

Unit: pieces</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_packets_recv`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of packets received.

Used to estimate the intensity of incoming traffic in packets.

Unit: pieces</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_err_in`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of errors when receiving packets.

Allows you to identify problems with network equipment or the communication channel by an increase in the count.

Unit: pieces</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_err_out`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of errors when sending packets.

Allows you to identify problems with network equipment or the communication channel by an increase in the count.

Unit: pieces</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_drop_in`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of dropped incoming packets.

Allows you to identify overload of the network interface or the OS.

Unit: pieces</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_drop_out`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of dropped outgoing packets.

Allows you to identify overload of the network interface or the OS.

Unit: pieces</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`netstat_tcp_established`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of established TCP connections.

Used to estimate the number of active connections to the server.

Unit: pieces</p></td>
</tr>
</tbody>
</table>

### GPU {params[number=1.1.6;position=prefix;anchor=bare-metal-monitoring-metrics-gpu]}

For servers with a GPU, a separate value is collected for each device. All metrics show the current value requested using the `nvidia-smi` utility.

Cloud Monitoring uses the following labels:

- `index` — the GPU sequence number on the server, starting from `0`;
- `uuid` — the unique GPU ID;
- `name` — the GPU model.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Metric</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_utilization_gpu`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GPU compute core utilization.

Used to estimate the GPU load.

Unit: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_utilization_memory`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GPU memory bus utilization.

Allows you to identify performance limitations caused by VRAM access speed.

Unit: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_memory_used`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The amount of used GPU memory.

Used to track VRAM utilization.

Unit: MiB</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_memory_free`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The amount of free GPU memory.

Used to track free VRAM capacity.

Unit: MiB</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_memory_total`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The total amount of GPU memory.

Allows you to estimate the total VRAM capacity and compare it with the `nvidia_smi_memory_used` and `nvidia_smi_memory_free` values.

Unit: MiB</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_temperature_gpu`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GPU temperature.

Used to track temperature in order to prevent frequency throttling.

Unit: °C</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_power_draw`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The power consumed by the GPU.

Used to estimate power consumption.

Unit: W</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_clocks_current_graphics`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The current frequency of the graphics processor.

Allows you to track frequency throttling caused by overheating or power limits.

Unit: MHz</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_clocks_current_memory`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The current GPU memory frequency.

Allows you to track memory frequency reduction caused by overheating or power limits.

Unit: MHz</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_fan_speed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The GPU fan speed as a percentage of the maximum.

Used to check the operation of the cooling system.

Unit: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_pcie_link_gen_current`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The current generation of the PCIe interface through which the GPU is connected.

Allows you to analyze GPU performance taking the interface generation into account.

Unit: generation number</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_pcie_link_width_current`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The current number of PCIe lanes through which the GPU is connected.

Allows you to analyze GPU performance taking the number of lanes into account.

Unit: number of lanes</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_retired_pages_double_bit`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of GPU memory pages retired due to uncorrectable ECC errors.

Allows you to identify VRAM faults.

Unit: pieces</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_remapped_rows_uncorrectable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of GPU memory rows remapped due to uncorrectable errors.

Allows you to identify VRAM faults.

Unit: pieces</p></td>
</tr>
</tbody>
</table>

## Standard dashboard charts {params[number=1.2;position=prefix;anchor=bare-metal-monitoring-dashboard]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Chart</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">RAM Used</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Allows you to estimate memory consumption.

Metrics: `mem_used_percent`.

Unit: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Current IOWait</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Allows you to identify delays in the storage subsystem. Possible causes are described for the `cpu_usage_iowait` metric.

Metrics: `cpu_usage_iowait`.

Unit: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Current CPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Allows you to estimate the overall CPU load.

Metrics: the sum of `cpu_usage_user`, `cpu_usage_system`, `cpu_usage_iowait`, `cpu_usage_irq`, `cpu_usage_guest`.

Unit: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk Used</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Allows you to track file system space utilization.

Metrics: `disk_used_percent` (the maximum value among all file systems).

Unit: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">CPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Allows you to track how the application load and I/O wait change over time.

Metrics: `cpu_usage_user` (the **User** series), `cpu_usage_iowait` (the **IO wait** series).

Unit: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">RAM</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Allows you to track how RAM usage changes over time.

Metrics: `mem_used_percent` (the **Used** series).

Unit: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk IO</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Allows you to track how the disk read and write speed changes over time.

Metrics: `diskio_read_bytes` (the **Reads** series), `diskio_write_bytes` (the **Writes** series), as a rate of change (`rate`), summed across all disks.

Unit: bytes/s</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk used</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Allows you to track how the usage of each file system changes over time.

Metrics: `disk_used_percent`, one series for each file system.

Unit: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Network</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Allows you to track how the speed of sending and receiving data over the network changes over time.

Metrics: `net_bytes_sent` (the **Sent** series), `net_bytes_recv` (the **Received** series), as a rate of change (`rate`), summed across all network interfaces.

Unit: bytes/s</p></td>
</tr>
</tbody>
</table>
