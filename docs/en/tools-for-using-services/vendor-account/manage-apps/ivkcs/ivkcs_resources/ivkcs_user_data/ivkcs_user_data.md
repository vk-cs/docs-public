# ivkcs_user_data resource {params[number=1;position=prefix;anchor=ivkcs_user_data]}



<info>


This article was translated with the help of artificial intelligence.

</info>

<warn>



To use the resource, the service image must contain the [cloud-init](https://cloudinit.readthedocs.io/en/latest) software package.

</warn>

The arguments of the `ivkcs_user_data` resource are given in [table 1](#tab_arguments).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_arguments" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 1 — Arguments of the ivkcs_user_data resource</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 23.5294%;">
<col style="width: 29.4117%;">
<col style="width: 11.7647%;">
<col style="width: 11.7647%;">
<col style="width: 11.7647%;">
<col style="width: 11.7648%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Format</th>
<th class="tableblock halign-left valign-top">Required</th>
<th class="tableblock halign-left valign-top">Default value</th>
<th class="tableblock halign-left valign-top">Resource recreation upon value change</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`uuid`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Service deployment identifier</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`hosts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
List of host names for agent initialization</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, list items — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`target_os`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Target OS (for details, see the section [The target_os argument](#target_os))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ssh_private_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Private key in `RSA` format for host identification. Used together with the `ssh_public_key` argument</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ssh_public_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Public key in `RSA` format for host identification. Used together with the `ssh_private_key` argument</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ssh_authorized_keys`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Keys for user authentication over SSH. Added to the default user</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, list items — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ca_certificates`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
List of root certificates to be installed in the OS as trusted</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, list items — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`agent_install`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Defines whether to install the agent or not</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`true`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`agent_memory_limit`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
RAM limit for the agent, MB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`512`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`packages`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Defines which packages must be installed (for details, see the section [The packages argument](#packages))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">set</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`user_script`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Scripts executed via Cloud-init</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`token_file_path`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Path to the file for writing the Marketplace API access token</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`token_rotate`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Defines whether to enable token rotation or not</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `false`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`token_file_owner`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">User assigned as the owner of the token file</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`token_file_group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Group assigned to the token file</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<info>



When installing the agent, use the `agent_memory_limit` argument to limit RAM.

</info>

The `ivkcs_user_data` resource returns the `user_data` attribute in the form of a list of strings. The index in the list corresponds to the index of the host passed in the `hosts` argument. The value is a cloud-config configuration in the MIME archive format. Use the obtained value in the `user_data` argument of the `vkcs_compute_instance` resource.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of using the `ivkcs_user_data` resource</div>
<div class="pp-caption-block__content">

```hcl

# Creating a key pair
resource "ivkcs_ssh_keypair" "test" {}

# Creating a cloud-config configuration. Retrieving data for agent initialization on the host
resource "ivkcs_user_data" "test" {
  uuid                = var.instance_uuid
  hosts               = ["host1"]
  target_os           = "almalinux9"

  ssh_authorized_keys = [
    ivkcs_ssh_keypair.test.public_key,
  ]
}

resource "vkcs_compute_instance" "single" {
  name              = "host1"
  ...

  # Applying the cloud-config configuration to configure the VM. Installing the agent

  # In [] specify the host number. If the service is deployed on a single VM, the value must be 0
  user_data = ivkcs_user_data.test.user_data[0]
  ...
}
```

</div>
</div>

## The target_os argument {params[number=1.1;position=prefix;anchor=target_os]}

The possible values of the `target_os` argument are given in [table 2](#tab_target_os). Each value corresponds to a specific base image of the cloud platform and a specific configuration of that image (a combination of the OS and the Cloud-init version).

Creation of a correct cloud-config configuration is guaranteed for the base images from the table.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_target_os" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 2 — Possible values of the target_os argument</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 22.2222%;">
<col style="width: 22.2222%;">
<col style="width: 22.2223%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Value</th>
<th class="tableblock halign-left valign-top">OS</th>
<th class="tableblock halign-left valign-top">Cloud-init version</th>
<th class="tableblock halign-left valign-top">Base OS</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`freebsd132`

<warn>



Agent installation is not supported.

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">FreeBSD 13.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">23.1.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">FreeBSD</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`debian114`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Debian 11.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">20.4.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Debian</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ubuntu2204`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ubuntu 22.04</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">22.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Debian</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`redos73`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">RedOS 7.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">21.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Debian</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`centos84`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">CentOS 8.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">19.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">RHEL</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`altserver10`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ALT Server 10</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">22.3.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Debian</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`astralinux17`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Astra Linux SE 1.7 «Voronezh»</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">20.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Debian</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`almalinux9`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">AlmaLinux 9</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">22.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">RHEL</p></td>
</tr>
</tbody>
</table>

</div>
</div>

If the table does not contain the required OS, use the value for the closest related OS or the closest base OS. For example, the closest related OS to Ubuntu 21.10 is Ubuntu 22.04, so specify the `ubuntu2204` value.

<info>



If the service only requires the agent and SSH keys for VM access `ssh_authorized_keys`, use any value of the `target_os` argument.

</info>

You can find out the ID of the base image in VK Cloud that corresponds to the `target_os` value by running the `openstack image list` command in [OpenStack CLI](/en/tools-for-using-services/cli/openstack-cli). The command outputs a list of all VM images available in the project. For each image, its ID, the `target_os` value, and the status are displayed.

## The packages argument {params[number=1.2;position=prefix;anchor=packages]}

The `packages` arguments are given in [table 3](#tab_packages).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_packages" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 3 — The packages arguments</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Format</th>
<th class="tableblock halign-left valign-top">Required</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Package name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`version`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Package version</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<warn>



For the ALT Server OS, the package name and version must be specified in a special format.

</warn>

To specify the package name and version for the ALT Server OS, use the format:

```txt
name: "<NAME>=<VERSION_PART_1>"
version: "<VERSION_PART_2>"
```

Here:

* `<NAME>` — package name.
* `<VERSION_PART_1>` — package version value before the first `-` character.
* `<VERSION_PART_2>` — package version value after the first `-` character.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of a package entry with the name mc and the version 4.8.28-alt1:p10+299225.100.2.1</div>
<div class="pp-caption-block__content">

```hcl
name: "mc=4.8.28"
version: "alt1:p10+299225.100.2.1"
```

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of the `ivkcs_user_data` resource with package installation</div>
<div class="pp-caption-block__content">

```hcl
resource "ivkcs_user_data" "user_data" {
  uuid      = var.instance_uuid
  hosts     = ["host1"]
  target_os = "almalinux9"

  packages {
    name    = "mc"
    version = "4.8.30"
  }

  packages {
    name    = "tmux"
    version = "3.3a"
  }
}
```

</div>
</div>

## The user_script argument {params[number=1.3;position=prefix;anchor=user_script]}

The `user_script` arguments are given in [table 4](#tab_userscript).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_userscript" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 4 — The user_script arguments</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 42.8571%;">
<col style="width: 14.2857%;">
<col style="width: 14.2858%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Script name. Scripts are executed in alphabetical order</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`content_type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Script type. Defines when the script will be executed. Possible values:

  - `text/x-shellscript-per-boot`;
  - `text/x-shellscript-per-instance`;
  - `text/x-shellscript-per-once`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`content`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Script body</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

The script execution order is given in [table 5](#tab_scripttype).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_scripttype" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 5 — Script types</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 33.3333%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Execution order</th>
<th class="tableblock halign-left valign-top">Script type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-shellscript-per-boot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Executed in alphabetical order every time the system boots</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-shellscript-per-instance`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Executed in alphabetical order on the first boot of a new instance</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-shellscript-per-once`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Executed in alphabetical order once. Not run again when the instance changes</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of the `ivkcs_user_data` resource with `user_script`</div>
<div class="pp-caption-block__content">

```hcl

resource "ivkcs_user_data" "init" {
  uuid      = var.instance_uuid
  hosts     = [local.hosts_name]
  target_os = "almalinux9"

  ssh_authorized_keys = [
    ivkcs_ssh_keypair.keypair.public_key,
  ]
  
  user_script {
    name = "script1"
    content_type = "text/x-shellscript-per-once"
    content =<<-EOT
#!/bin/bash

echo "script1"
EOT
  }

  user_script {
    name = "script2"
    content_type = "text/x-shellscript-per-instance"
    content =<<-EOT
#!/bin/bash

echo "script2"
EOT
  }
}
```

</div>
</div>

Additional information:

- [Scripts Per Boot](https://cloudinit.readthedocs.io/en/latest/reference/modules.html#scripts-per-boot);
- [Scripts Per Instance](https://cloudinit.readthedocs.io/en/latest/reference/modules.html#scripts-per-instance);
- [Scripts Per Once](https://cloudinit.readthedocs.io/en/latest/reference/modules.html#scripts-per-once);
- [Scripts User](https://cloudinit.readthedocs.io/en/latest/reference/modules.html#scripts-user).