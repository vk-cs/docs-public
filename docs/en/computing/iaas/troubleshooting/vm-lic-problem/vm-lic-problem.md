# RDS license issue {params[number=1;position=prefix;anchor=iaas-vm-lic-problem]}



<info>


This article was translated with the help of artificial intelligence.

</info>

When connecting to a VM via [RDS](../../../../computing/vm-licenses/ms-lic#vm-licenses-microsoft-rds), an information window appears about a licensing issue and about the session being terminated after 60 minutes.

The problem may occur if the [client access license type](../../../../computing/vm-licenses/ms-lic#vm-licenses-microsoft-rds) is incorrectly set in group policies.

### Solution {params[anchor=iaas-vm-lic-problem-decision]}

Change the client access license type in group policies:


1. Edit the group policy that configures the remote desktop licensing type:

   1. Connect to the RDS server.
   1. Open the group policy editor:

      1. Right-click **Start** and select **Run**.
      1. Enter `gpedit.msc` and click **OK**.

   1. Go to **Computer Configuration** → **Administrative Templates** → **Windows Components** → **Remote Desktop Services** → **Remote Desktop Session Host** → **Licensing**.
   1. Right-click the **Set the Remote Desktop licensing mode** policy and select **Properties**.
   1. Change the policy type to the one you need: **Per Device** or **Per User**.
   1. Apply the changes.


1. Restart the RDS server.
1. If the problem persists, contact [technical support](/en/contacts).