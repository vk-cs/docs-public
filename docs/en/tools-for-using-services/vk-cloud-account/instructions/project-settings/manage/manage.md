# Project settings {params[number=1;position=prefix;anchor=vk-cloud-account-project-manage]}



<info>


This article was translated with the help of artificial intelligence.

</info>

<info>



Additional project settings are available in [VK Cloud  Management Console](/en/tools-for-using-services/account/instructions/project-settings/manage).

</info>

## Getting project ID {params[number=1.1;position=prefix;anchor=vk-cloud-account-project-pid]}


Each project has a unique identifier (PID) of the form `mcsNNNNNNNNNN`, for example, **mcs0123456789**. It is assigned automatically and is used when contacting technical support.


To get the PID::

<tabs>
<tablist>
<tab>VK Cloud Account</tab>
<tab>VK Cloud Management Console</tab>
</tablist>
<tabpanel>




1. [Go to](https://cloud.vk.com/account) VK Cloud Account.
1. Copy the PID of the required project.

</tabpanel>
<tabpanel>




1. [Go to](https://msk.cloud.vk.com/app/en) VK Cloud Management Console.
1. In the header of your management console, click on the name of the project.

    A list of projects in which you are a member will open.

1. To copy the PID of the required project, hover over the project name and click on the icon ![Copy](assets/copy-icon.svg "inline") which will appear on the right.

</tabpanel>
</tabs>

## Changing project name {params[number=1.2;position=prefix;anchor=vk-cloud-account-project-name]}

The project name can be changed at any stage of the project life.

<tabs>
<tablist>
<tab>VK Cloud Account</tab>
<tab>VK Cloud Management Console</tab>
</tablist>
<tabpanel>




1. [Go to](https://cloud.vk.com/account) VK Cloud Account.
1. Click ![](/ru/assets/more-icon.svg "inline") for the required project and select **Rename**.
1. Enter a new name.

    Name requirements:

   - length from 4 to 63 characters;
   - only lowercase Latin letters, numbers and special characters are allowed:
      - `_`, `-` – except for the last character;
      - `.`, `+`, `@`, `#` — except for the first and last characters.

1. Click the **Save** button.

</tabpanel>
<tabpanel>




1. [Go to](https://msk.cloud.vk.com/app/en) VK Cloud Management Console.
1. In the header of your management console, click on the name of the project.

    A list of projects in which you are a member will open.

1. Click ![](/ru/assets/more-icon.svg "inline") for the required project and select **Change name**.

1. Enter a new name.

    Name requirements:

   - length from 4 to 63 characters;
   - only lowercase Latin letters, numbers and special characters are allowed:
      - `_`, `-` – except for the last character;
      - `.`, `+`, `@`, `#` — except for the first and last characters.

1. Click the **Save** button.

</tabpanel>
</tabs>


For projects created automatically — for example, when registering an account — the project name by default matches its identifier.

<info>



Only users with the [role](/en/access/iam/concepts/rolesandpermissions) of the project owner or superadministrator can change the project name.

</info>

