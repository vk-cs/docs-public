# Slow disk performance {params[number=1;position=prefix;anchor=iaas-slow-disk]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Disk performance can be affected by the following factors:

- background processes of the operating system;
- backup mechanisms;
- automatic updates (relevant for Windows);
- running third-party software.

### Solution {params[anchor=iaas-slow-disk-decision]}

1. Make sure that the factors listed above are absent.
1. Collect disk performance statistics using one of the methods:

   - `disk utilization` — using the `iostat` [utility](https://www.cyberciti.biz/tips/linux-disk-performance-monitoring-howto.html);
   - `load average` — [using](https://www.digitalocean.com/community/tutorials/load-average-in-linux) `top`.

1. Compare the obtained metrics with the [guaranteed disk performance](../../../../computing/iaas/concepts/data-storage/volume-sla#iaas-volume-sla) provided by VK Cloud. If significant deviations are observed, contact [technical support](/en/contacts).

   <info>

   
   To increase performance, you can [change the disk type](../../../../computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage-chance-disk-type).
   

   </info>