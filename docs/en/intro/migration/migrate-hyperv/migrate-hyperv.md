## 1. Check the possibility of migration {params[anchor=migration-migrate-hyperv-check]}

The Hyper-V virtual machine must meet the following requirements:

- The VM operating system has a 64-bit architecture.
- VM uses BIOS emulation.
- The current user has administrator rights.
- At least one disk is connected to the VM.

## 2. Prepare the VM for migration {params[anchor=migration-migrate-hyperv-vm-prepare]}

<tabs>
<tablist>
<tab>Linux</tab>
<tab>Windows</tab>
</tablist>
<tabpanel>



1. [Check](../check-virtio) availability of VirtIO drivers in the system.
2. Check availability QEMU Guest Agent:

   ```console
   systemctl status qemu-guest-agent
   ```

   If necessary, [install](https://pve.proxmox.com/wiki/Qemu-guest-agent) QEMU Guest Agent.

</tabpanel>
<tabpanel>



1. [Install](https://github.com/virtio-win/virtio-win-pkg-scripts/blob/master/README.md) VirtIO drivers.
2. [Install](https://pve.proxmox.com/wiki/Qemu-guest-agent) QEMU Guest Agent.
3. Add driver information to the Windows registry:

   1. [Download](http://migration.platform9.com.s3-us-west-1.amazonaws.com/virtio.reg) Virtio Registry File.
   2. Run the file and allow changes to be made to the registry.

</tabpanel>
</tabs>

## 3. Export the virtual machine {params[anchor=migration-migrate-hyperv-export]}

<tabs>
<tablist>
<tab>Hyper-V Manager</tab>
<tab>PowerShell</tab>
</tablist>
<tabpanel>



1. Stop the VM.
2. Start the Hyper-V Manager.
3. Right-click on the required VM and select **Export**.
4. Select where to place the VM files and click **Export**.

</tabpanel>
<tabpanel>



1. Stop the VM.
2. Run PowerShell as an administrator.
3. Run the command:

   ```shell
   Export-VM -Name <VM name> -Path <file export path>
   ```

</tabpanel>
</tabs>

## 4. Import the VM image to VK Cloud {params[anchor=migration-migrate-hyperv-image-import]}

To load a VM image, use the OpenStack CLI to avoid possible errors when processing large files by the web interface.

1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.
2. [Convert](/en/computing/iaas/how-to-guides/packer#iaas-packer-convert-image) the resulting export file `.vhdx` to RAW format.
3. Upload the file to an existing VK Cloud project:

   ```console
   openstack image create --private --container-format bare --disk-format raw --property store=s3 --file <file_path.raw> <image name>
   ```

   If the VM needs to support backup, upload the file `.raw` indicating the metadata of the presence of a guest agent:

   ```console
   openstack image create --private --container-format bare --disk-format raw --file <file_path.raw> --property hw_qemu_guest_agent=yes --property store=s3 --property os_require_quiesce=yes <image name>
   ```

4. Check the image download in [management console](https://msk.cloud.vk.com/app/en/) VK Cloud in section **Cloud Servers → Images** or via CLI:

   ```console
   openstack image list
   ```

   The image should appear in the list and have the status `ACTIVE`.

<warn>



When creating a VM from a downloaded image, choose a disk size that is 25% larger than the size of the image, since it is stored in compressed form.

</warn>
