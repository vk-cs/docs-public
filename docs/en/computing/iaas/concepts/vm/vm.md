# Virtual machines {params[number=1;position=prefix;anchor=iaas-concepts-vm]}

A virtual machine (VM) is a set of resources that emulates the behavior of a real computer. It is a fully-fledged virtual server suitable for applications and services that run continuously. Examples: web servers, Telegram bots.

For its operation, a virtual machine uses the [resources of a physical server](../../../../computing/iaas/concepts/vm/cpu-generation#iaas-cpu-generation) (host). Multiple VMs can be hosted on a single host.

When creating a virtual machine, its [configuration](../../../../computing/iaas/concepts/vm/flavor#iaas-flavor) is specified:

- number of processors (CPU);
- amount of RAM;
- disk type and size;
- availability zone;
- operating system.

<info>


Virtual machines created in VK Cloud use BIOS emulation. UEFI emulation is not supported.

</info>