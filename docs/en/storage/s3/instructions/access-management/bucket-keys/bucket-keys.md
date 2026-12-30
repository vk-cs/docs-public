# Bucket access keys {params[number=1;position=prefix;anchor=s3-instructions-bucket-keys]}



<info>


This article was translated with the help of artificial intelligence.

</info>

To grant someone access to the objects in a bucket, add [access keys](../../../concepts/access/account-and-keys#s3-concepts-account-and-keys-bucket-access-keys) to it. Keys associated with a bucket provide access to the entire bucket or to the objects in it that share a common [prefix](../../../concepts/about#s3-concepts-about-object-key).

## Adding access keys {params[number=1.1;position=prefix;anchor=s3-instructions-bucket-keys-add]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>API</tab>
</tablist>
<tabpanel>




1. [Navigate](https://msk.cloud.vk.ru/app) to the VK Cloud management console.


1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the desired bucket.
1. Go to the **Object Storage** → **Buckets** section.
1. Click the name of the desired bucket.
1. Go to the **Keys** tab and click the **Add key** button.
1. Enter the key name. Name requirements:

   - it must be from 4 to 74 characters long;
   - it must start and end with a letter or a digit;
   - it must consist only of lowercase Latin letters, digits, and the following characters: `.`, `-`, `_`;
   - it must be unique across the entire VK Cloud platform in all regions.

1. Enable the **Restrict access** option if you need to grant access to only some objects in the bucket. If the option is disabled, the created key will provide access to all objects in the bucket.
1. Enter the object prefix — access will be granted only to the objects whose name contains the specified prefix. If you specify a prefix that does not yet exist in the bucket, an empty directory named after the prefix will be added.
1. Click the **Create** button.
1. A window will open containing the key identifier (**Access Key ID**) and the secret key (**Secret Key**). Copy the value of the **Secret Key** field and save it on your device.

<warn>


After the window is closed, the secret key cannot be restored. If the key is lost, create a new one.

</warn>

</tabpanel>
<tabpanel>



Use the `CreatePrefixKey` method of the [service REST API](../../../api/pak#api-spec-s3-pak-create).

</tabpanel>
</tabs>

## Viewing access keys {params[number=1.2;position=prefix;anchor=s3-instructions-bucket-keys-view]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>API</tab>
</tablist>
<tabpanel>




1. [Navigate](https://msk.cloud.vk.ru/app) to the VK Cloud management console.


1. Select the project that contains the desired bucket.
1. Go to the **Object Storage** → **Buckets** section.
1. Click the name of the desired bucket and go to the **Keys** tab.

The **Keys** tab displays a list of the access keys added to the bucket.

</tabpanel>
<tabpanel>



Use the `ListPrefixKeys` method of the [service REST API](../../../api/pak#api-spec-s3-pak-list).

</tabpanel>
</tabs>

## Deleting access keys {params[number=1.3;position=prefix;anchor=s3-instructions-bucket-keys-delete]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>API</tab>
</tablist>
<tabpanel>



This is a group operation: if necessary, you can delete multiple keys at once by selecting them using the checkboxes.


1. [Navigate](https://msk.cloud.vk.ru/app) to the VK Cloud management console.


1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the desired bucket.
1. Go to the **Object Storage** → **Buckets** section.
1. Click the name of the desired bucket and go to the **Keys** tab.
1. Delete the key in one of the following ways:

   - Click the ![trash-icon](../../../assets/trash-icon.svg "inline") icon next to the key you want to delete.
   - Select the key using a checkbox, then click the ![trash-icon](../../../assets/trash-icon.svg "inline") **Delete** button.

1. Confirm the deletion.

</tabpanel>
<tabpanel>



Use the `DeletePrefixKey` method of the [service REST API](../../../api/pak#api-spec-s3-pak-delete).

</tabpanel>
</tabs>
