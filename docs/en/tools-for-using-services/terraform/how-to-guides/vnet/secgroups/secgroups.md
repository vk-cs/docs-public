The article provides examples of creating and setting security groups in the Cloud Network service using Terraform:

- allow traffic by specified protocol via specified ports
- allow traffic by specified protocol via all ports
- allow all incoming traffic

When creating and setting security groups the following is used:

- Resources:

  - [vkcs_networking_secgroup](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_secgroup.md)
  - [vkcs_networking_secgroup_rule](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_secgroup_rule.md)
  - [vkcs_networking_port](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_port.md)
  - [vkcs_networking_port_secgroup_associate](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_port_secgroup_associate.md)

- Data sources:

  - [vkcs_networking_secgroup](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/networking_secgroup.md)
  - [vkcs_networking_port](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/networking_port.md)

## Preperation steps {params[anchor=terraform-secgroups-prepare]}

1. Review the available resources and [quotas](/en/tools-for-using-services/account/concepts/quotasandlimits) for the [region](/en/tools-for-using-services/account/concepts/regions) where you want to create security groups and rules. Different regions may have different quotas configured.

   [Increase](/en/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) quotas for your project if necessary.

1. [Install Terraform and configure the environment](/en/tools-for-using-services/terraform/quick-start) if it is not already done.

## 1. Create a net manifest file {params[anchor=terraform-secgroups-net-file]}

[Create](../network) a Terraform configuration file `network.tf` to descride network infrasructure:

- Create a net with the Internet access if you need to set restrictions for all ports.
- Create a net with the Internet access and a port if you need to set restrictions for several ports.

## 2. Create a security manifest file {params[anchor=terraform-secgroups-file]}

Create a Terraform configuration file `secgroup.tf`.  The content depends on the security groups you need.

<tabs>
<tablist>
<tab>For individual ports</tab>
<tab>For all ports</tab>
<tab>Incoming traffic only</tab>
<tab>Preset groups</tab>
</tablist>
<tabpanel>



In the file, the following configuration is described:

  1. Create the `security_group` security group.
  1. In the group, create the rule that allows incoming traffic by TCP via the 22 port.
  1. Allow the rule with the port, added in `network.tf`.

  
  ```hcl
  
  # Create a security group
  resource "vkcs_networking_secgroup" "example" {
     name = "security_group"
     description = "terraform security group"
  }
  
  # Create a security rule
  resource "vkcs_networking_secgroup_rule" "example" {
     direction = "ingress"
     port_range_max = 22
     port_range_min = 22
     protocol = "tcp"
     remote_ip_prefix = "0.0.0.0/0"
     security_group_id = vkcs_networking_secgroup.example.id
     description = "secgroup_rule_22_tcp"
  }
  
  # Associate the port with the security group
  resource "vkcs_networking_port_secgroup_associate" "example" {
     port_id = vkcs_networking_port.example.id
     enforce = true
     security_group_ids = [
     vkcs_networking_secgroup.example.id,
     ]
  }
  
          
  
  
  
  
  ```
  

</tabpanel>
<tabpanel>



In the file, the following configuration is described:

  1. Create the `security_group` security group.
  1. In the group, create the rule that allows incoming traffic by TCP via all ports.

  
  ```hcl
  
  # Create a security group
  resource "vkcs_networking_secgroup" "example" {
     name = "security_group"
     description = "terraform security group"
  }
  
  # Create a security rule
  resource "vkcs_networking_secgroup_rule" "example" {
    description       = "All inbound UDP traffic"
    security_group_id = vkcs_networking_secgroup.example.id
    direction         = "ingress"
    protocol          = "udp"
    remote_ip_prefix  = "0.0.0.0/0"
  }
  
          
  
  
  
  
  ```
  

</tabpanel>
<tabpanel>



In the file, the following configuration is described:

  1. Create the `security_group` security group.
  1. In the group, create the rule that allow all incoming traffic.

  
  ```hcl
  
  # Create a security group
  resource "vkcs_networking_secgroup" "example" {
     name = "security_group"
     description = "terraform security group"
  }
  
  # Create a security rule
  resource "vkcs_networking_secgroup_rule" "example" {
    description       = "All inbound UDP traffic"
    security_group_id = vkcs_networking_secgroup.example.id
    direction         = "ingress"
    remote_ip_prefix  = "0.0.0.0/0"
  }
  
          
  
  
  
  
  ```
  

</tabpanel>
<tabpanel>



The file describes the configuration for adding [preset security groups](/ru/networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-secgroups) to the project.

<warn>



Do not change the rules or create preset security groups via Terraform if they already exist in the project.

</warn>


```hcl

        
# SSH
# Create a security group
resource "vkcs_networking_secgroup" "ssh" {
   name = "ssh"
   description = "Security group for SSH"
}

# Create a security rule
resource "vkcs_networking_secgroup_rule" "22-rule" {
  description       = "Ingress traffic 22 port"
  security_group_id = vkcs_networking_secgroup.ssh.id
  direction         = "ingress"
  protocol          = "tcp"
  port_range_max    = 22
  port_range_min    = 22        
  remote_ip_prefix  = "0.0.0.0/0"

# SSH+WWW
# Create a security group
resource "vkcs_networking_secgroup" "sshwww" {
   name = "ssh+www"
   description = "Security group for SSH and WWW"
}

# Create security rules
resource "vkcs_networking_secgroup_rule" "22-rule" {
  description       = "Ingress traffic 22 port"
  security_group_id = vkcs_networking_secgroup.sshwww.id
  direction         = "ingress"
  protocol          = "tcp"
  port_range_max    = 22
  port_range_min    = 22        
  remote_ip_prefix  = "0.0.0.0/0"

resource "vkcs_networking_secgroup_rule" "80-rule" {
  description       = "Ingress traffic 80 port"
  security_group_id = vkcs_networking_secgroup.sshwww.id
  direction         = "ingress"
  protocol          = "tcp"
  port_range_max    = 80
  port_range_min    = 80        
  remote_ip_prefix  = "0.0.0.0/0"

resource "vkcs_networking_secgroup_rule" "443-rule" {
  description       = "Ingress traffic 443 port"
  security_group_id = vkcs_networking_secgroup.sshwww.id
  direction         = "ingress"
  protocol          = "tcp"
  port_range_max    = 443
  port_range_min    = 443        
  remote_ip_prefix  = "0.0.0.0/0"

# RDP
# Create a security group
resource "vkcs_networking_secgroup" "rdp" {
   name = "rdp"
   description = "Security group for RDP"
}

# Create a security rule
resource "vkcs_networking_secgroup_rule" "3389-rule" {
  description       = "Ingress traffic 22 port"
  security_group_id = vkcs_networking_secgroup.rdp.id
  direction         = "ingress"
  protocol          = "tcp"
  port_range_max    = 3389
  port_range_min    = 3389        
  remote_ip_prefix  = "0.0.0.0/0"

# RDP+WWW
# Create a security group
resource "vkcs_networking_secgroup" "rdpwww" {
   name = "rdp+www"
   description = "Security group for RDP and WWW"
}

# Create security rules
resource "vkcs_networking_secgroup_rule" "3389-rule" {
  description       = "Ingress traffic 3389 port"
  security_group_id = vkcs_networking_secgroup.rdpwww.id
  direction         = "ingress"
  protocol          = "tcp"
  port_range_max    = 3389
  port_range_min    = 3389        
  remote_ip_prefix  = "0.0.0.0/0"

resource "vkcs_networking_secgroup_rule" "80-rule" {
  description       = "Ingress traffic 80 port"
  security_group_id = vkcs_networking_secgroup.rdpwww.id
  direction         = "ingress"
  protocol          = "tcp"
  port_range_max    = 80
  port_range_min    = 80        
  remote_ip_prefix  = "0.0.0.0/0"

resource "vkcs_networking_secgroup_rule" "443-rule" {
  description       = "Ingress traffic 443 port"
  security_group_id = vkcs_networking_secgroup.rdpwww.id
  direction         = "ingress"
  protocol          = "tcp"
  port_range_max    = 443
  port_range_min    = 443        
  remote_ip_prefix  = "0.0.0.0/0"

# ALL
# Create a security group
resource "vkcs_networking_secgroup" "all" {
   name = "all"
   description = "Security group to allow all the ingress traffic"
}

# Create a security rule
resource "vkcs_networking_secgroup_rule" "all-rule" {
  description       = "Ingress traffic all ports"
  security_group_id = vkcs_networking_secgroup.all.id
  direction         = "ingress"
  protocol          = "tcp"
  remote_ip_prefix  = "0.0.0.0/0"
```

</tabpanel>
</tabs>

Here:

- `enforce` — whether to replace or append the list of security groups:

  - `true` — the security groups that the port already has will be replaced with those specified in the manifest.
  - (by default) `false` — security groups that the port already has will not be deleted. New groups will be added.

- `direction` — traffic direction: incoming `ingress` or outgoing `egress`.

- `port_id` — the port ID, which will be allocated a floating IP address. You can specify ID in the manifest or get it from the data source or resource.

  <details>
  <summary>Examples</summary>


  - `port_id = vkcs_networking_port.example.id`: the port ID will be taken after creating the `vkcs_networking_port` resource.
  - `port_id = data.vkcs_networking_port.example.id`: the port ID is taken from the `vkcs_networking_port` data source.
  - `port_id = "bb76507d-aaaa-aaaa-aaaa-2bca1a4c4cfc"`: the port ID is taken from the [list of ports](/en/networks/vnet/instructions/ports#vnet-ports-view) in the VK Cloud account or via the Openstack CLI.

  
  </details>

- `port_range_max` — the upper limit of the allowed port range, an integer from 1 to 65535. To select all ports, omit the `port_range_min` and `port_range_max` arguments.

- `port_range_min`— the lower limit of the allowed port range, an integer from 1 to 65535. To select all ports, omit the `port_range_min` and `port_range_max` arguments.

- `protocol` — the data transfer protocol. Possible values: `tcp`, `udp`, `icmp`, `ah`, `dccp`, `egp`, `esp`, `gre`, `igmp`, `ospf`, `pgm`, `rsvp`, `sctp`, `udplite`, `vrrp`.

- `remote_ip_prefix` — the remote CIDR, the value must be valid.

- `security_group_id` — the ID of the security group for which the rule is being created. You can specify ID in the manifest or get it from the data source or resource.

  <details>
  <summary>Examples</summary>


  - `port_id = vkcs_networking_port.example.id`: the security group ID will be taken after creating the `vkcs_networking_secgroup` resource.
  - `port_id = data.vkcs_networking_port.example.id`: the security group ID is taken from the `vkcs_networking_secgroup` data source.
  - `port_id = "bb76507d-bbbb-bbbb-bbbb-2bca1a4c4cfc"`: the security group ID is taken from the [list of security groups](/en/networks/vnet/instructions/secgroups#vnet-secgroups-view) in the VK Cloud account or via the Openstack CLI.

  
  </details>

- `security_group_ids` — the array of the security group IDs.

## 3. Create the necessary resources using Terraform {params[anchor=terraform-secgroups-create-resource]}

1. Put the Terraform configuration files in one directory:

   - `vkcs_provider.tf`;
   - `network.tf`;
   - `secgroup.tf`.

1. Open this directory.
1. Make sure that the configuration files are correct and contain the required changes:

   ```console
   terraform validate && terraform plan
   ```

1. Apply the changes:

   ```console
   terraform apply
   ```

   Enter `yes` to confirm.

1. Wait for the operation to complete.

## 4. Check configuration application {params[anchor=terraform-secgroups-check]}

Verify that the security rules and groups were successfully created:

1. [Go to](https://cloud.vk.com/app/en) your VK Cloud management console.
1. Go to **Virtual networks** → **Firewall settings**. Make sure the security group is created and includes all rules added in the example.

## Delete unused resources {params[anchor=terraform-secgroups-delete]}

If you no longer need the Terraform resources, delete them:

1. Open the directory that contains the Terraform configuration files.
1. Run the command:

   ```console
   terraform destroy
   ```

   Enter `yes` to confirm.

1. Wait for the operation to complete.
