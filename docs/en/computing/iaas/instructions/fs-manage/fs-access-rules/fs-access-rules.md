# Managing access rules {params[number=1;position=prefix;anchor=iaas-fs-access-rules]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Adding an access rule {params[number=1.1;position=prefix;anchor=iaas-fs-access-rules-adding]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Select the [project](../../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects) where the desired file storage is located.
1. Go to the **Cloud Computing** → **File Storage** section.
1. Click on the name of the desired file storage.
1. Go to the **Access Rules** tab.
1. Click **Add new rule**.
1. Specify the IP or subnet address of the source and the access mode.
1. Click **Add rule**.

</tabpanel>
<tabpanel>



1. Make sure that the OpenStack client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. Make sure that the Manila client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. Add an access rule using the command:

   ```console
   openstack share access create <STORAGE> ip <NETWORK_IP> --access-level <ACCESS_MODE>
   ```

   Here:

   - `<STORAGE>` — name or identifier of the file storage.
   - `<NETWORK_IP>` — network address of the file storage in CIDR format.
   - `<ACCESS_MODE>` — an argument that takes the values `rw` (read and write) or `ro` (read only).

1. Verify that the rule was created successfully by requesting the list of access rules:

   ```console
   openstack share access list <STORAGE>
   ```

   Here `<STORAGE>` — name or identifier of the file storage.

</tabpanel>
</tabs>

## Deleting an access rule {params[number=1.2;position=prefix;anchor=iaas-fs-access-rules-deleting]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Select the [project](../../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects) where the desired file storage is located.
1. Go to the **Cloud Computing** → **File Storage** section.
1. Click on the name of the desired file storage.
1. Go to the **Access Rules** tab.
1. Click ![ ](../../../../../assets/more-icon.svg "inline") for the desired rule and select **Delete**.
1. Click **Confirm**.

</tabpanel>
<tabpanel>



1. Make sure that the OpenStack client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. Make sure that the Manila client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. Get the identifier of the desired rule by requesting the list of access rules:

   ```console
   openstack share access list <STORAGE>
   ```

   Here `<STORAGE>` — name or identifier of the file storage.

1. Delete the access rule using the command:

   ```console
   openstack share access delete <STORAGE> <RULE_ID>
   ```

   Here:

   - `<STORAGE>` — name or identifier of the file storage.
   - `<RULE_ID>` — identifier of the access rule to be deleted.

</tabpanel>
</tabs>