# Disk goes into read-only state {params[number=1;position=prefix;anchor=iaas-disk-read-only]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The VM disk goes into the `read-only` state.

This is an OS protection mechanism against data loss or corruption. The problem can be caused by various reasons.

### Solution {params[anchor=iaas-disk-read-only-decision]}

1. Check the system logs for I/O errors (I/O error). Use the `dmesg` or `journalctl` commands to search for errors.
1. Check the file system integrity by running the `fsck` utility check on reboot.
1. Contact the [technical support](/en/contacts) and attach the logs with errors to the request.

If the problem is caused by a hardware failure, changing the availability zone may help.