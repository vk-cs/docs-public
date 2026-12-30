# ivkcs_agent_init resource {params[number=1;position=prefix;anchor=ivkcs_agent_init]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Resource arguments

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 15.3846%;">
<col style="width: 38.4615%;">
<col style="width: 15.3846%;">
<col style="width: 15.3846%;">
<col style="width: 15.3847%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Format</th>
<th class="tableblock halign-left valign-top">Required</th>
<th class="tableblock halign-left valign-top">Resource recreation on value change</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`uuid`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Service instance identifier</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`hosts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">List of host names for agent initialization</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, list elements — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`options`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Agent initialization options</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">set, list arguments — in the [table](#agent_init_options).</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

### Agent initialization options {params[anchor=agent_init_options]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 18.1818%;">
<col style="width: 45.4545%;">
<col style="width: 18.1818%;">
<col style="width: 18.1819%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Format</th>
<th class="tableblock halign-left valign-top">Default value</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`memory_limit`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Limit of RAM used for the agent, MB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">256</p></td>
</tr>
</tbody>
</table>

<info>



Use the `options.memory_limit` option to limit the RAM for the agent.

</info>

## Returned parameters

The `ivkcs_agent_init` resource returns the `agent` attribute in the format of a list of strings. The index in the list corresponds to the index of the host passed in the `hosts` argument. The value is a bash script. The bash script functions:

* Requests the agent from the configuration management service.
* Downloads the agent and installs it on the hosts.
* Issues access keys to the hosts for the configuration management service.

## Example of resource description

```hcl
resource "ivkcs_agent_init" "init" {
	uuid = "<UUID>"
	hosts = ["<LIST_OF_HOST_NAMES>"]
	options {
		memory_limit = 512
	}
}
```

Here:

* `<UUID>` — service instance identifier.
* `<LIST_OF_HOST_NAMES>` — list of host names on which monitoring will be performed. The host names must exactly match the VM names defined in your Terraform configuration (usually in the `vkcs_compute_instance` resource).


### Examples of specifying host names {params[anchor=if-hosts-names-examples]}

- Using a local variable (recommended approach):

    ```hcl
    locals {
    hosts_name = "${substr(var.instance_uuid, 0, 8)}-myapp"
    }

    resource "ivkcs_agent_check" "health" {
    hosts = [local.hosts_name]  # Use the value from locals
    uuid  = var.instance_uuid
    # ...
    }
    ```

- Specifying the host name directly:

    ```hcl
    resource "ivkcs_agent_check" "health" {
    hosts = ["myapp-production-server"]  # Specify a fixed host name
    uuid  = var.instance_uuid
    # ...
    }
    ```

- Specifying the host name via a variable in the `vkcs_compute_instance` resource:

    ```hcl
    resource "vkcs_compute_instance" "app_server" {
    name = "app-production-vm"  # Define a variable containing the host name
    # ...
    }

    resource "ivkcs_agent_check" "health" {
    hosts = [vkcs_compute_instance.app_server.name]  # Use the value of the host name variable
    uuid  = var.instance_uuid
    # ...
    }
    ```
