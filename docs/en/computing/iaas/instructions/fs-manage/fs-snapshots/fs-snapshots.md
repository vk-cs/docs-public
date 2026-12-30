# Working with snapshots {params[number=1;position=prefix;anchor=iaas-fs-snapshots]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Creating a snapshot {params[number=1.1;position=prefix;anchor=iaas-fs-snapshots-creating]}

<tabs>
<tablist>
<tab>Personal account</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Select the [project](../../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects) where the desired file storage is located.
1. Go to **Cloud Computing** → **File Storage**.
1. Click ![ ](../../../../../assets/more-icon.svg "inline") for the desired storage and select **Create Snapshot**.
1. (Optional) Change the snapshot name and add a description.
1. Click **Create Snapshot**.

</tabpanel>
<tabpanel>



1. Make sure the OpenStack client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. Make sure the Manila client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. Run the command:

   ```console
   openstack share snapshot create --name <SNAPSHOT_NAME> <STORAGE>
   ```
   Here:

   - `<SNAPSHOT_NAME>` — name for the file storage snapshot being created.
   - `<STORAGE>` — name or identifier of the file storage.

</tabpanel>
</tabs>

## Getting a list of snapshots {params[number=1.2;position=prefix;anchor=iaas-fs-snapshots-getting]}

<tabs>
<tablist>
<tab>Personal account</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Select the [project](../../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects) where the desired file storage is located.
1. Go to **Cloud Computing** → **File Storage**.
1. Click ![ ](../../../../../assets/more-icon.svg "inline") for the desired storage and select **Snapshot List**. Information about the snapshots will be displayed.

</tabpanel>
<tabpanel>



1. Make sure the OpenStack client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. Make sure the Manila client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. Run the command:

   ```console
   openstack share snapshot list --share <STORAGE>
   ```

   Here `<STORAGE>` — name or identifier of the file storage.

</tabpanel>
</tabs>

## Restoring storage from a snapshot {params[number=1.3;position=prefix;anchor=iaas-fs-snapshots-restoring]}

<tabs>
<tablist>
<tab>Personal account</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Select the [project](../../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects) where the desired file storage is located.
1. Go to **Cloud Computing** → **File Storage**.
1. Click ![ ](../../../../../assets/more-icon.svg "inline") for the desired storage and select **Snapshot List**.
1. Click ![ ](../../../../../assets/more-icon.svg "inline") for the desired snapshot and select **Restore File Storage**.
1. Click **Confirm**. The process of creating a new storage from the snapshot will begin.

</tabpanel>
<tabpanel>



1. Make sure the OpenStack client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. Make sure the Manila client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. Run the command:

   ```console
   openstack share create --snapshot-id <SNAPSHOT_ID> --share-type <STORAGE_TYPE> --name <STORAGE_NAME> <PROTOCOL> <SIZE>
   ```

   Here:

   - `<SNAPSHOT_ID>` — identifier of the snapshot on which the new file storage will be based.
   - `<STORAGE_TYPE>` — type of the file storage being created.
   - `<STORAGE_NAME>` — name for the file storage being created.
   - `<PROTOCOL>` — protocol for accessing the storage from the operating system: CIFS or NFS.
   - `<SIZE>` — size of the file storage in GB.

   The values of `<STORAGE_TYPE>`, `<PROTOCOL>`, and `<SIZE>` must match the corresponding characteristics of the snapshot.

</tabpanel>
</tabs>

## Deleting a snapshot {params[number=1.4;position=prefix;anchor=iaas-fs-snapshots-deleting]}

<tabs>
<tablist>
<tab>Personal account</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Select the [project](../../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects) where the desired file storage is located.
1. Go to **Cloud Computing** → **File Storage**.
1. Click ![ ](../../../../../assets/more-icon.svg "inline") for the desired storage and select **Snapshot List**.
1. Click ![ ](../../../../../assets/more-icon.svg "inline") for the desired snapshot and select **Delete Snapshot**.
1. Click **Confirm**.

</tabpanel>
<tabpanel>



1. Make sure the OpenStack client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. Make sure the Manila client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. Run the command:

   ```console
   openstack share snapshot delete <SNAPSHOT>
   ```

   Here `<SNAPSHOT>` — name or identifier of the snapshot to be deleted.

</tabpanel>
</tabs>