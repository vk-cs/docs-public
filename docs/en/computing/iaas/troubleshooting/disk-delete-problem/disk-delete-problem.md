# Unable to delete a disk {params[number=1;position=prefix;anchor=iaas-disk-delete-problem]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The disk cannot be deleted via the management console or using OpenStack CLI.

This may be caused by the disk not being detached from a virtual machine or by existing disk snapshots.

### Solution {params[anchor=iaas-disk-delete-problem-decision]}

1. Make sure the disk is [detached](../../../../computing/iaas/instructions/volumes/volumes-connect#iaas-volumes-connect-dismount-disk) from the VM and its snapshots are [deleted](../../../../computing/iaas/instructions/volumes/volumes-snapshots#iaas-volumes-snapshots).
1. Try to [delete](../../../../computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage) the disk.
1. If the issue persists, contact [technical support](/en/contacts).