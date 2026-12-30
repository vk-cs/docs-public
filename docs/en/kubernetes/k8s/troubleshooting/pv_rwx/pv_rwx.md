# RWX mode does not work {params[number=1;position=prefix;anchor=k8s-pv-rwx]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The ReadWriteMany (RWX) volume access mode does not work: the cluster nodes have no access to the disk.

This may be due to the fact that in Managed Containers, access to PVC in RWX mode is not implemented.

### Solution {params[anchor=k8s-pv-rwx-solution]}

To organize shared access to data from multiple pods on different nodes, deploy a [NFS server](../../../../computing/iaas/instructions/fs-manage#iaas-fs-manage) on a separate virtual machine.