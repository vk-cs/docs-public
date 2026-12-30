# Creating a file storage {params[number=1;position=prefix;anchor=iaas-fs-create]}



<info>


This article was translated with the help of artificial intelligence.

</info>

In Cloud Servers, you can create file storages via the management console, OpenStack CLI or API. To create a file storage using the API, use the [OpenAPI specification for managing file storages](../../../../../tools-for-using-services/api/api-spec/iaas-api/manila-api#api-spec-manila).

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Select the [project](../../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects) where you need to create the file storage.
1. Go to the **Cloud Computing** → **File Storage** section.
1. Click the **Create Storage** or **Create** button.
1. Set the file storage parameters:

   - **File storage name**: can only consist of Latin letters, digits, and the special characters `-`, `_`, and `.`.
   - **Storage size**: the storage size in GB. It must be within the quota, at least 10 GB and no more than 10000 GB.
   - **Protocol**: to access the storage from Windows OS, select the CIFS protocol, from Linux — NFS.
   - **Network**: select from the available ones or create a new one. For a new network, also specify the **Subnet Address**.
   - **File storage network**: select from the available ones or create a new one.
   
1. Click the **Next Step** button.
1. (Optional) Add access rules for the storage:

   1. Click **Add New Rule**.
   1. Enter the IP address or the source subnet address.
   1. Select the access mode.
   1. Click the **Add Rule** button.

   <info>

   
   Access rules can also be [added](../../../../../computing/iaas/instructions/fs-manage/fs-access-rules#iaas-fs-access-rules-adding) after the file storage has been created.
   

   </info>

1. Click **Add File Server**.

</tabpanel>
<tabpanel>



1. Make sure that the OpenStack client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), and [authenticate](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. Make sure that the Manila client is [installed](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. Select an existing file storage network or create a new one.

   <tabs>
   <tablist>
   <tab>Selecting an existing network</tab>
   <tab>Creating a new network</tab>
   </tablist>
   <tabpanel>
   
   
        
   1. Get a list of existing file storage networks by running the command:

      ```console
      openstack share network list
      ```

      Write down the name or ID of the desired network.

   1. (Optional) View the properties of the selected network by running the command:

      ```console
      openstack share network show <NETWORK>
      ```

      Here `<NETWORK>` is the name or ID of a file storage network existing in the project.

   
   
   </tabpanel>
   <tabpanel>
   
   
    
   Run the command:

   ```console
   openstack share network create --neutron-net-id <NETWORK_ID> --neutron-subnet-id <SUBNET_ID> --name <NETWORK_NAME>
   ```

   Here:

   - `<NETWORK_ID>` is the ID of a private network existing in the project.
   - `<SUBNET_ID>` is the ID of its subnet.
   - `<NETWORK_NAME>` is the name for the file storage network being created.

   Write down the name or ID of the created network.

   
   
   </tabpanel>
   </tabs>

1. Create the file storage using the command:

   ```console
   openstack share create --name <STORAGE_NAME> --share-network <NETWORK> <PROTOCOL> <SIZE> 
   ```

   Here:

   - `<STORAGE_NAME>` is the name of the file storage being created.
   - `<NETWORK>` is the name or ID of the network selected or created in the previous step.
   - `<PROTOCOL>` is the access protocol. To access the storage from Windows OS, specify the CIFS protocol, from Linux — NFS.
   - `<SIZE>` is the desired file storage size in GB. It must be within the quota, at least 10 GB and no more than 10000 GB.

</tabpanel>
</tabs>