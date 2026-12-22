# Managing Microsoft RDS licenses {params[number=1;position=prefix;anchor=iaas-vm-lic-manage]}



<info>


This article was translated with the help of artificial intelligence.

</info>

By default, after installing the Windows Server OS, only two concurrent connections to the virtual machine (console or RDP) are available. To allow more connections, use [Remote Desktop Services](../../../../../computing/vm-licenses/ms-lic#vm-licenses-microsoft-rds).

## Activating client access licenses {params[number=1.1;position=prefix;anchor=iaas-vm-lic-manage-activation]}

Contact [technical support](/en/contacts) and provide:

- [project ID (PID)](../../../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view);
- the ID of the VM with Microsoft Windows Server;
- the required number of licenses;
- the remote desktop connection parameters.

## Changing the number of client access licenses {params[number=1.2;position=prefix;anchor=iaas-vm-lic-manage-edit-licenses]}

Contact [technical support](/en/contacts) and provide:

- [project ID (PID)](../../../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view);
- the ID of the VM with Microsoft Windows Server;
- the new number of licenses;
- the remote desktop connection parameters.

## Changing the client access license type {params[number=1.3;position=prefix;anchor=iaas-vm-lic-manage-edit-type]}

<warn>


[User licenses](../../../../../computing/vm-licenses/ms-lic#vm-licenses-microsoft-rds) are available only if the RDS server is joined to an Active Directory domain.

</warn>


1. Edit the group policy that configures the remote desktop licensing type:

   1. Connect to the RDS server.
   1. Open the group policy editor:

      1. Right-click **Start** and select **Run**.
      1. Enter `gpedit.msc` and click **OK**.

   1. Go to **Computer Configuration** → **Administrative Templates** → **Windows Components** → **Remote Desktop Services** → **Remote Desktop Session Host** → **Licensing**.
   1. Right-click the **Set the Remote Desktop licensing mode** policy and select **Properties**.
   1. Change the policy type to the one you need: **Per Device** or **Per User**.
   1. Apply the changes.


1. Contact [technical support](/en/contacts) to change the license type, providing the following details:

   - [project ID (PID)](../../../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view);
   - the ID of the VM with Microsoft Windows Server;
   - the remote desktop connection parameters;
   - the required license type corresponding to the policy type.

   Wait until the request is processed.

1. Restart the RDS server.