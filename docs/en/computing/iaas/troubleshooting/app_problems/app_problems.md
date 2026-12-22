# Application operation problems {params[number=1;position=prefix;anchor=iaas-app-problems]}



<info>


This article was translated with the help of artificial intelligence.

</info>

An application hosted on a VM has started experiencing problems. Example: files have stopped uploading.

The problems can be caused by various reasons.

### Solution {params[anchor=iaas-app-problems-decision]}

1. Check the VM status in the [VK Cloud management console](https://msk.cloud.vk.ru/app/) in the **Cloud Computing** → **Virtual Machines** section. Make sure the VM status is `Active`.
1. [Check](../../../../networks/vnet/instructions/secgroups#vnet-secgroups-view) the security groups. Make sure there is a rule that allows incoming traffic to the required port.
1. Analyze the application logs.
1. Check if the VM has enough resources: free disk space, CPU and RAM.
1. Check the access permissions for the directories.