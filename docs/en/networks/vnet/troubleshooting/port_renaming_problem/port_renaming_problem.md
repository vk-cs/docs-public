# Port is not renamed after security group unbinding {params[number=1;position=prefix;anchor=vnet-port-renaming-problem]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Unbinding a security group from a port should not affect the ability to rename it in the interface.

### Solution {params[anchor=vnet-port-renaming-problem-resolve]}

Change the port name via the OpenStack CLI:

```console
openstack port set --name <NEW_NAME> <PORT_ID>
```

If the problem persists, contact [technical support](/en/contacts).