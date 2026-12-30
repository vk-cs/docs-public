# Load Balancer Statuses {params[number=1;position=prefix;anchor=balancing-lb-statuses]}

## Provisioning statuses {params[number=1.1;position=prefix;anchor=balancing-lb-statuses-provisioning]}

The provisioning status is a status that indicates the lifecycle stage the load balancer is currently in. It shows the state and success of creating, updating, or deleting the load balancer.

Possible provisioning statuses:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name in the management console</th>
<th class="tableblock halign-left valign-top">Technical name</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Active</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ACTIVE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The load balancer has been successfully created and is ready for operation; the configuration has been applied</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Error</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ERROR`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An error occurred while creating or changing the load balancer settings. Its exact state is unknown. Contact [technical support](mailto:support@mcs.mail.ru)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creating</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PENDING_CREATE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The load balancer is being created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Updating</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PENDING_UPDATE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The load balancer is being updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deleting</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PENDING_DELETE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The load balancer is being deleted</p></td>
</tr>
</tbody>
</table>

## Operating statuses {params[number=1.2;position=prefix;anchor=balancing-lb-statuses-operating]}

Operating statuses are of two types:

- Common — displayed at the top level, for example, in the management console.
- Special — displayed only at the pool and backend level; can be viewed using the OpenStack CLI.

### Common operating statuses {params[number=1.2.1;position=prefix;anchor=balancing-lb-statuses-operating-common]}

The load balancer’s common status may change depending on the combination of special operating statuses specific to an individual backend. A backend is one or more servers that accept requests and are located behind the load balancer.

Possible common operating statuses:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ONLINE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The status is assigned if at least one of the following conditions is met:
- The load balancer is operating normally (all system processes of the load balancer are functioning correctly and accepting connections). This condition is checked even if no backends have been added to the load balancing pool.
- All pool members (backends, load balancing rules) are healthy and respond to the health check</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DEGRADED`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The status is assigned if at least one of the following conditions is met:
- One or more pool members (backend) are in the `ERROR` state (do not respond to the health check).
- One of the [Amphoras](https://docs.openstack.org/octavia/latest/admin/amphora-image-build.html) in the `Active`-`Standby` high-availability cluster stopped responding to the health check; the service continues to handle requests on the node operating in `Active` mode</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ERROR`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The status is assigned if at least one of the following conditions is met:
- All pool members (backends) do not respond to the health check.
- All pool members have a weight coefficient of 0 (the administrator enabled `DRAINING` on all backends).
- An infrastructure failure occurred, as a result of which both nodes of the Amphora cluster do not respond to health checks.
- All pool members (backends) are turned off (the administrator switched all backends to the `OFFLINE` state).
- An infrastructure failure occurred because the HAProxy daemon failed to apply the configuration</p></td>
</tr>
</tbody>
</table>

### Special operating statuses {params[number=1.2.2;position=prefix;anchor=balancing-lb-statuses-operating-special]}

Special statuses reflect the state of the load balancing pool or its members. A pool or its member can also take one of the common statuses; in this case, such a status participates in forming the common status displayed at the top level. For details, see the [status mapping matrix](#balancing-lb-statuses-operating-matrix).

Possible special operating statuses:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DRAINING`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The administrator has determined that one or more pool members do not accept new connections</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`OFFLINE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The administrator switched the pool or backend to an inactive state</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NO_MONITOR`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">No mechanism for checking backend health is configured for the pool</p></td>
</tr>
</tbody>
</table>

### Operating status mapping matrix {params[number=1.2.3;position=prefix;anchor=balancing-lb-statuses-operating-matrix]}

Below is an example of how the load balancer’s common operating statuses depend on the operating statuses of members of a load balancing pool consisting of two backends.

In this example, a backend in the `ERROR` state indicates a failure at the web application level when the HTTP health check fails. A backend in the `ONLINE` state indicates a normally operating backend that responds to the health check.

| Backend-1 status    | Backend-2 status    | Common status           |
| ------------------- | ------------------- | ---------------------- |
| `ONLINE`            | `ONLINE`            | `ONLINE`               |
| `ONLINE`            | `ERROR`             | `DEGRADED`             |
| `ERROR`             | `ERROR`             | `ERROR`                |
| `ONLINE`            | `DRAINING`          | `ONLINE`               |
| `DRAINING`          | `DRAINING`          | `ERROR`                |
| `ONLINE`            | `OFFLINE`           | `ONLINE`               |
| `OFFLINE`           | `OFFLINE`           | `ERROR`                |