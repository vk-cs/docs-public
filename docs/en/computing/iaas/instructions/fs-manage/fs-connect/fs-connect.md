# Mounting and unmounting file storage {params[number=1;position=prefix;anchor=iaas-fs-connect]}



<info>


This article was translated with the help of artificial intelligence.

</info>

<!-- #todo на раздел есть ссылка в Руководстве администратора VK Private Cloud. -->

Mounting and unmounting file storage, as well as writing and reading data, are available only on virtual machines VK Cloud.

## Mounting file storage {params[number=1.1;position=prefix;anchor=iaas-fs-connect-mount]}

The method of mounting file storage depends on the virtual machine operating system, [Windows](#iaas-fs-connect-mount-windows) or [Linux](#iaas-fs-connect-mount-linux), and the protocol selected when creating the storage.


### Windows {params[number=1.1.1;position=prefix;anchor=iaas-fs-connect-mount-windows]}

<tabs>
<tablist>
<tab>NFS protocol</tab>
<tab>CIFS protocol</tab>
</tablist>
<tabpanel>



You can mount file storage via the NFS protocol in Windows using the Windows Server component — Client for NFS.

1. [Connect](../../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-win#iaas-vm-connect-win) to the VK Cloud virtual machine.
1. Install the Client for NFS from the Server Manager interface or using PowerShell:

   <tabs>
   <tablist>
   <tab>Server Manager</tab>
   <tab>PowerShell</tab>
   </tablist>
   <tabpanel>
   
   
        
   1. Open Server Manager and in the **Manage** menu, select **Add Roles and Features**.
   1. Go to the **Installation Type** section, select the **Role-based or feature-based installation** option, and click **Next**.
   1. Go to the **Features** section and select **Client for NFS** from the list.
   1. In the same list, expand the options **Remote Server Administration Tools** → **Role Administration Tools** → **File Services Tools** and select **Services for NFS Management Tools**. Click **Next**.
   1. Verify that all necessary components are selected and click **Install**.
   1. Wait for the installation to complete and restart the server.

   
   
   </tabpanel>
   <tabpanel>
   
   
    
   1. Install the Client for NFS and the services for NFS management tools:

      ```console
      Install-WindowsFeature NFS-Client, RSAT-NFS-Admin
      ```

   1. Wait for the installation to complete and restart the server.

   
   
   </tabpanel>
   </tabs>

1. Change the client settings using Server Manager:

   1. In the **Tools** menu, select **Services for NFS**.
   1. Select **Client for NFS** and click the **Display properties window** icon.
   1. Set the required settings.

1. Mount the file storage:

   ```console
   mount <МОНТ POINT> <DRIVE_LETTER>:
   ```

   Here:

   - `<MOUNT POINT>` — the file storage address. To find it out, [view](../../../../../computing/iaas/instructions/fs-manage/fs-operations#iaas-fs-operations-info-view) the file storage information.
   - `<DRIVE_LETTER>` — an uppercase Latin letter that is not used by other drives.

</tabpanel>
<tabpanel>



1. [Connect](../../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-win#iaas-vm-connect-win) to the VK Cloud virtual machine.
1. Mount the file storage:

   ```console
   net use <DRIVE_LETTER>: <MOUNT POINT>
   ```
   
   Here:
   
   - `<MOUNT POINT>` — the file storage address. To find it out, [view](../../../../../computing/iaas/instructions/fs-manage/fs-operations#iaas-fs-operations-info-view) the file storage information.
   - `<DRIVE_LETTER>` — an uppercase Latin letter that is not used by other drives.

</tabpanel>
</tabs>

### Linux {params[number=1.1.2;position=prefix;anchor=iaas-fs-connect-mount-linux]}

<tabs>
<tablist>
<tab>NFS protocol</tab>
<tab>CIFS protocol</tab>
</tablist>
<tabpanel>



1. [Connect](../../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix) to the VK Cloud virtual machine.
1. Install the package for working with the NFS protocol:

   <tabs>
   <tablist>
   <tab>apt</tab>
   <tab>dnf</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo apt-get install nfs-common
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo dnf install nfs-utils
   ```
   
   
   </tabpanel>
   </tabs>

1. Create a directory for mounting the storage:

   ```console
   mkdir <DIRECTORY_NAME>
   ```

1. Mount the file storage:

   ```console
   mount -t nfs <MOUNT POINT> ./<DIRECTORY_NAME>
   ```

   Here:

   - `<MOUNT POINT>` — the file storage address. To find it out, [view](../../../../../computing/iaas/instructions/fs-manage/fs-operations#iaas-fs-operations-info-view) the file storage information.
   - `<DIRECTORY_NAME>` — the name of the previously created directory.

</tabpanel>
<tabpanel>



1. [Connect](../../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix) to the VK Cloud virtual machine.
1. Install the package for working with the CIFS protocol:

   <tabs>
   <tablist>
   <tab>apt</tab>
   <tab>dnf</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo apt install -y cifs-utils
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo dnf install cifs-utils
   ```
   
   
   </tabpanel>
   </tabs>

1. Create a directory for mounting the storage:

   ```console
   mkdir <DIRECTORY_NAME>
   ```

1. Mount the file storage:

   ```console
   sudo mount -o user=,password= -t cifs <MOUNT POINT> ./<DIRECTORY_NAME>
   ```

   Here:

   - `<MOUNT POINT>` — the file storage address. To find it out, [view](../../../../../computing/iaas/instructions/fs-manage/fs-operations#iaas-fs-operations-info-view) the file storage information.
   - `<DIRECTORY_NAME>` — the name of the previously created directory.

</tabpanel>
</tabs>

## Unmounting file storage {params[number=1.2;position=prefix;anchor=iaas-fs-connect-unmount]}

The method of unmounting file storage depends on the virtual machine operating system and the protocol selected when creating the storage.

<tabs>
<tablist>
<tab>Windows</tab>
<tab>Linux</tab>
</tablist>
<tabpanel>



1. [Connect](../../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-win#iaas-vm-connect-win) to the VK Cloud virtual machine.
1. Unmount the file storage by running the command:

   <tabs>
   <tablist>
   <tab>NFS protocol</tab>
   <tab>CIFS protocol</tab>
   </tablist>
   <tabpanel>
   
   
   
   ```console
   umount <DRIVE_LETTER>:
   ```
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   ```console
   net use <DRIVE_LETTER>: /delete
   ```
   
   
   
   </tabpanel>
   </tabs>

</tabpanel>
<tabpanel>



1. [Connect](../../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix) to the VK Cloud virtual machine.
1. Unmount the file storage by running the command:

   <tabs>
   <tablist>
   <tab>NFS/CIFS protocols</tab>
   </tablist>
   <tabpanel>
   
   
   
   ```console
   sudo umount <МОНТ POINT>
   ```
   Here `<МОНТ POINT>` — the directory where the file storage is mounted.
   
   
   </tabpanel>
   </tabs>

<info>


After the VM is restarted, the system automatically mounts the file storages specified in the `/etc/fstab` configuration file. To prevent this, remove the entry for this file storage from the `/etc/fstab` file.

</info>

</tabpanel>
</tabs>
