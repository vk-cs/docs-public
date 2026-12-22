# Cannot delete a security group {params[number=1;position=prefix;anchor=vnet-secgroups-delete-problem]}



<info>


This article was translated with the help of artificial intelligence.

</info>

When deleting a security group, an error occurs:

```text
Failed to delete group with name or ID 'f4ad1825-XXXX-XXXX-XXXX': ConflictException: 409:
Client Error for url: https://infra.mail.ru:9696/v2.0/security-groups/f4ad1825-XXXX-XXXX-XXXX,
Security Group f4ad1825-XXXX-XXXX-XXXX in use.
1 of 1 groups failed to delete.
```

The problem occurs if the security group is in use and attached to ports.

### Solution {params[anchor=vnet-secgroups-delete-problem-resolve]}

1. Make sure the OpenStack client is [installed](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), and [authenticate](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. Make sure the additional `neutron` package is [installed](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. Get a list of port IDs associated with the security group:

   ```console
   neutron port-list -c id -c name -c security_groups | grep <SECURITY_GROUP_ID> | awk '{print $2}'
   ```
   Here, `<SECURITY_GROUP_ID>` is the [security group ID](../../../../networks/vnet/instructions/secgroups#vnet-secgroups-view) that could not be deleted.

1. Detach the security group from each port:

   ```console
   openstack port unset --security-group <SECURITY_GROUP_ID> <PORT_ID>
   ```
   Here:

   - `<SECURITY_GROUP_ID>` — the ID of the security group that could not be deleted.
   - `<PORT_ID>` — the port ID from the list obtained earlier.

1. Delete the security group:

   ```console
   openstack security group delete <SECURITY_GROUP_ID>
   ```

1. If the problem persists, contact [technical support](/en/contacts).