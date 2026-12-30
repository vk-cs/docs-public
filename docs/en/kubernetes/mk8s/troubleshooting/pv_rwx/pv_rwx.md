# RWX mode does not work {params[number=1;position=prefix;anchor=mk8s-pv-rwx]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The ReadWriteMany (RWX) volume access mode does not work: the cluster nodes have no access to the disk.

This may be due to the fact that in Managed Containers, PVC access in RWX mode is not implemented.

### Solution {params[anchor=mk8s-pv-rwx-solution]}

To organize shared data access from multiple pods on different nodes, deploy a [NFS server](../../../../computing/iaas/instructions/fs-manage#iaas-fs-manage) on a separate virtual machine.