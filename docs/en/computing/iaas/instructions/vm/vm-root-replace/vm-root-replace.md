# Replacing a VM root disk {params[number=1;position=prefix;anchor=iaas-vm-root-replace]}



<info>


This article was translated with the help of artificial intelligence.

</info>

<warn>


The new [root disk](../../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types-root-boot) must contain the components and system files required to boot and run the virtual machine's operating system. Their absence will render the VM inoperable.

</warn>

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Stop the VM](../../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) whose root disk needs to be replaced.
1. [Detach from the VM](../../../../../computing/iaas/instructions/volumes/volumes-connect#iaas-volumes-connect-dismount-disk) the disk that will be used to replace the root disk.
1. If necessary, [clone](../../../../../computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage-clone-volume) the target disk.
1. Open the page with the desired list of disks.

   - All disks: go to **Cloud Computing** → **Disks**.
   - Disks of a specific virtual machine:

     1. Go to **Cloud Computing** → **Virtual Machines**.
     1. In the list of virtual machines, click the name of the VM whose root disk needs to be replaced.
     1. On the VM page, go to the **Disks** tab.

1. Use one of the following methods to open the disk replacement window.

   - Via the disk context menu:

     1. In the list of disks, click ![ ](../../../../../assets/more-icon.svg "inline") for the desired disk.
     1. Select **Replace root disk**.

   - On the disk page:

     1. Click the name of the disk to be replaced.
     1. On the disk page, go to the **General Information** tab.
     1. Above the list of disks, click the **More** button and select **Replace root disk**.

1. In the window that opens, select the **New root disk** and click the **Replace** button.

   <info>

   
   If the desired disk is not in the list, check that it is [detached from the VM](../../../../../computing/iaas/instructions/volumes/volumes-connect#iaas-volumes-connect-dismount-disk).
   

   </info>

</tabpanel>
<tabpanel>



1. Make sure the OpenStack client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. Obtain an [access token](../../../../../tools-for-using-services/api/rest-api/case-keystone-token#rest-api-keystone-token-gen).
1. View the list of virtual machines and copy the ID of the virtual machine whose root disk needs to be replaced:

   ```console
   openstack server list
   ```
1. [Stop](../../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) this VM.
1. View the list of disks:

   ```console
   openstack volume list --long
   ```

1. Check the parameters of the disk selected to replace the root disk:

   - The disk is detached from the VM (`Status`: `available`). If not, [detach the disk](../../../../../computing/iaas/instructions/volumes/volumes-connect#iaas-volumes-connect-dismount-disk).
   - The disk is bootable (`Bootable`: `true`). If not, [make it bootable](../../../../../computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage-changing-bootable-attribute).

1. Copy the ID of the selected disk.
1. Replace the root disk:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   Run the command:

   ```console
   curl -g -i -X POST https://infra.mail.ru:8774/v2.1/servers/<VM_ID>/action \
        -H "Accept: application/json" \
        -H "Content-Type: application/json" \
        -H "User-Agent: python-cinderclient" \
        -H "X-Auth-Token: <TOKEN>" \
        -d '{"replaceRoot": {"volume_id": "<REPLACEMENT_DISK_ID>"}}'
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   In PowerShell, run the command:

   ```console
   curl.exe -g -i -X POST "https://infra.mail.ru:8774/v2.1/servers/<VM_ID>/action" `
            -H "Accept: application/json" `
            -H "Content-Type: application/json" `
            -H "User-Agent: python-cinderclient" `
            -H "X-Auth-Token: <TOKEN>" `
            -d "{\"replaceRoot\": {\"volume_id\": \"<REPLACEMENT_DISK_ID>\"}}"
   ```

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>