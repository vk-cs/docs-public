# A VM backup is not created when security tools are used {params[number=1;position=prefix;anchor=storage-backups-unavailable-with-security-tools]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Security tools (antiviruses, DLP) installed inside a VM can affect backup creation if they block the file system or create a high disk load at the moment the snapshot is taken.

### Solution {params[anchor=storage-backups-unavailable-with-security-tools-decision]}

1. [Check](/en/computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-view-logs) the VM event log to see whether security tools are blocking access to files and disks.
2. Configure exclusions for backup processes.