# Transferring resources between projects {params[number=1;position=prefix;anchor=project-concepts-object-transfer]}



<info>


This article was translated with the help of artificial intelligence.

</info>

You can [transfer disks](../../../../computing/iaas/instructions/volumes/volumes-transfer#iaas-volumes-transfer) from one project to another. This allows transferring virtual machines between projects.

Disk transfer is possible only within a single region. If the projects are located in different regions, [export](../../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-export) the disk image locally and [upload](../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-import) it to the new project.

Transferring [resources](../resources#tools-account-concepts-resources) of PaaS services between projects is not supported. For example, a virtual machine on which a database was deployed can be transferred to another project only as a regular virtual machine. It is impossible to transfer such a virtual machine as a database instance or to create a database instance with a disk transferred from another project.

Upon contacting [technical support](/en/contacts), the following resources can be transferred:

- Floating IP addresses;
- [external network](../../../../networks/vnet/concepts/net-types#vnet-net-types-external-net) addresses.