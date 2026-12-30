You can install extensions for DB instances and change extension parameters. Depending on the type of DB instance, different extensions will be available.

## Viewing installed extensions

<tabs>
<tablist>
<tab>OpenSearch</tab>
<tab>Other DBMS</tab>
</tablist>
<tabpanel>



1. Go to VK Cloud [management console](https://msk.cloud.vk.com/app/en).
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required DB instance is located.
1. Go to **Databases → Database instances**.
1. Click on the instance name and go to the **Plugins** tab.

</tabpanel>
<tabpanel>



1. Go to VK Cloud [management console](https://msk.cloud.vk.com/app/en).
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required DB instance is located.
1. Go to **Databases → Database instances**.
1. Click on the instance name and go to the **Extensions** tab.

</tabpanel>
</tabs>

## Installing the extension

<warn>



Deleting extensions is not available in the VK Cloud platform. Deleting them using alternative methods does not guarantee database instance stability.

</warn>

<tabs>
<tablist>
<tab>OpenSearch</tab>
<tab>Other DBMS</tab>
</tablist>
<tabpanel>



1. Go to VK Cloud [management console](https://msk.cloud.vk.com/app/en).
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required DB instance is located.
1. Go to **Databases → Database instances**.
1. Make sure that the required DB instance is running.
1. Click on the instance name and go to the **Plugins** tab.
1. Click the **Add** button.
1. Select one or more extensions to install from the list.
1. Click the **Install selected plugins**.

   The installation of the extension will begin. After the process is completed, the extension will appear in the general list.

</tabpanel>
<tabpanel>



1. Go to VK Cloud [management console](https://msk.cloud.vk.com/app/en).
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required DB instance is located.
1. Go to **Databases → Database instances**.
1. Make sure that the required DB instance is running.
1. Click on the instance name and go to the **Extensions** tab.
1. Click the **Add** button.
1. Select the extension to install from the list.
1. Set the required extension parameters.
1. If necessary, edit the optional extension parameters:

   1. Click the link **Add parameter**.
   1. Select the required parameter from the drop-down list and specify its value. If necessary, add more parameters.

      <info>

      

      To delete a parameter, click on the icon ![Trash](./assets/trash-icon.svg "inline").

      

      </info>

1. Click the **Add** button.

   The installation of the extension will begin. After the process is completed, the extension will appear in the general list.

</tabpanel>
</tabs>

## Changing extension parameters

<warn>



Changing extension parameters is not available for OpenSearch.

</warn>

To change the extension settings:

1. Go to VK Cloud [management console](https://msk.cloud.vk.com/app/en).
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required DB instance is located.
1. Go to **Databases → Database instances**.
1. Make sure that the required DB instance is running.
1. Click on the instance name and go to the **Extensions** tab.
1. Click on the icon ![Pencil](./assets/pencil-icon.svg "inline") in the extension line whose parameters you want to change.
1. Change the extension settings.
1. Click the **Save** button.

## Deleting the extension

Deleting extensions is not available in the VK Cloud platform.

<warn>



Deleting extensions using alternative methods does not guarantee database instance stability.

</warn>
