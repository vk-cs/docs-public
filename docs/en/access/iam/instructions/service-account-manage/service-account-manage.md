## Creating service account {params[anchor=create]}

Up to 300 service accounts can be created in a project.

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Make sure your [project role](/en/access/iam/concepts/rolesandpermissions) has the [permissions to manage service accounts](/en/access/iam/concepts//service-accounts). Creating service accounts is available for the following roles:

    - Project owner
    - Superadministrator
    - User access administrator

1. Go to **Manage access**, then go to the **Service users** tab.
1. Click the **Add** button.
1. In the **Name** box, specify a name for the service account. Requirements for the name:

    - The length must be from 3 to 32 characters.
    - Only uppercase and lowercase Latin letters, numbers, and symbols `-` and `_` are allowed.

1. Click the **Role in the project** button, select one or more roles from the list to assign the service account and click the **Add** button.
1. (Optional) Add a description (up to 256 characters).
1. Make sure that the parameters of the service account are specified correctly and click the **Create** button.

   <warn>

   
   Once created, the parameters of a service account cannot be changed.
   

   </warn>

1. In the window that opens, copy the login and password of the service account.

   <warn>

   
   The login and password of a service account cannot be restored if they are lost.
   

   </warn>

   You can see the new service account in the list on the **Service users** tab.

</tabpanel>
</tabs>

## Viewing list of project service accounts {params[anchor=view_list]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Make sure your [project role](/en/access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions) has the [permissions to manage service accounts](/en/access/iam/concepts//service-accounts).
1. Go to **Manage access**, then go to the **Service users** tab.

   The list of all service accounts in the project is displayed, sorted by name.

1. (Optional) Use the search bar to find the required service account.

</tabpanel>
</tabs>

## Viewing service account card {params[anchor=view_card]}

<warn>


Information in a service account's card is not editable.

</warn>

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Make sure your [project role](/en/access/iam/concepts/rolesandpermissions#general_project_management_roles) has the [permissions to manage service accounts](/en/access/iam/concepts//service-accounts).
1. Go to **Manage access**, then go to the **Service users** tab.

   The list of all service accounts in the project is displayed.

1. Open a service account details in one of the ways:

   - Click the name of the required service account.
   - Click ![ ](/ru/assets/more-icon.svg "inline") for the required service account and select **View**.

   The service account details include:

   - service account name
   - list of roles in the project
   - service account creation date
   - information about the creator of the service account: user email or service account name
   - description

</tabpanel>
</tabs>

## Downloading OpenStack RC file for working with API {params[anchor=download_rc_file]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Make sure your [project role](/en/access/iam/concepts/rolesandpermissions#general_project_management_roles) has the [permissions to manage service accounts](/en/access/iam/concepts//service-accounts).
1. Go to **Manage access**, then go to the **Service users** tab.

   The list of all service accounts in the project is displayed.

1. Click ![ ](/ru/assets/more-icon.svg "inline") for the required service account and select **Download OpenStack RC file**.

   An OpenStack RC file with the name in the format of `<SERVICE_ACCOUNT_NAME>-openrc.sh` will be downloaded to your device. This is a script that sets the values ​​for the environment variables required to work with the API.

</tabpanel>
</tabs>

## Authorizing in OpenStack CLI with service account {params[anchor=authorize]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install).
1. Go to the `<PATH_TO_FILE>` directory with the previously [downloaded OpenStack RC file](#download_rc_file):

   ```console
   cd <PATH_TO_FILE>
   ```

1. Set the values ​​for the environment variables required to work with the API. To do this, run the command:

   ```console
   source <FILE_NAME>
   ```

   Here, `<FILE_NAME>` is the name of the OpenStack RC file.

1. Enter the password obtained when [creating the service account](#create).

   <warn>

   
   No notification about the password verification result is displayed.
   

   </warn>

1. Check if the authorization was successful. To do this, perform any action you need in the OpenStack CLI, for example, run a command to create a network or disk.

   If the authorization was successful, you can see the result of the command, for example, a message about creating the network or disk.

   If you entered an incorrect password, the `401` authorization error is returned. If the requested action is not allowed for the role assigned to the service account at its creation, the `403` action validation error is returned.

</tabpanel>
</tabs>

## Deleting service account {params[anchor=delete]}

This is a group operation: if necessary, you can delete several service accounts at once by selecting them using the checkboxes.

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Make sure your [project role](/en/access/iam/concepts/rolesandpermissions#general_project_management_roles) has the [permissions to manage service accounts](/en/access/iam/concepts//service-accounts). Deleteng service users is available for the following roles:

    - Project owner
    - Superadministrator
    - User access administrator

1. Go to **Manage access**, then go to the **Service users** tab.

   The list of all service accounts in the project is displayed.

1. Delete a service account in one of the ways:

    - Click ![](/ru/assets/more-icon.svg "inline") for the required service account and select **Delete**.
    - Select the required service account using its checkbox and click the **Delete** button.
    - Click the name of the required service account, click ![](/ru/assets/more-icon.svg "inline") in the service account details and select **Delete**.

1. Confirm the deletion.

   <warn>

   
   The service account retains the access rights assigned at its creation for one hour after deletion.
   

   </warn>

</tabpanel>
</tabs>
