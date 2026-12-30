# Object lifecycle in a bucket {params[number=1;position=prefix;anchor=s3-instructions-manage-lifecycle]}



<info>


This article was translated with the help of artificial intelligence.

</info>

VK Object Storage allows you to configure the [lifecycle](../../concepts/lifecycle#s3-concepts-lifecycle) of objects in a bucket. A lifecycle is the automated deletion of objects from a bucket according to specified rules.

## Viewing the lifecycle rules configuration {params[number=1.1;position=prefix;anchor=s3-instructions-manage-lifecycle-view]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>




1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.


1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the desired bucket.
1. Go to the **Object Storage** → **Buckets** section.
1. Open the bucket settings in one of the following ways:

   - Click ![ ](../../assets/more-icon.svg "inline") for the desired bucket and select **Settings**.
   - Click the name of the desired bucket, then on the bucket page click the **Bucket settings** button.

1. Go to the **Lifecycle** tab.

</tabpanel>
<tabpanel>



1. Install and configure [AWS CLI](../../connect/s3-cli#s3-connect-cli), if it is not installed yet.
1. Run the command in the console:

   ```console
   aws s3api get-bucket-lifecycle-configuration --bucket <BUCKET_NAME> --endpoint-url <ENDPOINT_URL>
   ```

   Where:

   - `<BUCKET_NAME>` — the name of the bucket whose rules configuration you want to get.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.
     

</tabpanel>
<tabpanel>



Use the `GET /lifecycle` method of the [service REST API](../../api/lifecycle#api-spec-s3-get-bucket-lifecycle-configuration).

</tabpanel>
</tabs>

## Adding lifecycle rules {params[number=1.2;position=prefix;anchor=s3-instructions-manage-lifecycle-add-rule]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>




1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.


1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the desired bucket.
1. Go to the **Object Storage** → **Buckets** section.
1. Open the bucket settings in one of the following ways:

   - Click ![ ](../../assets/more-icon.svg "inline") for the desired bucket and select **Settings**.
   - Click the name of the desired bucket, then on the bucket page click the **Bucket settings** button.

1. Go to the **Lifecycle** tab.
1. Click the **Add rule** button or ![plus-icon](../../assets/plus-icon.svg "inline") **Add new rule**, if the bucket already has added rules.
1. Set the rule parameters:

   - **Rule name**: only digits, Latin letters, and the characters `-`, `_`, `.` are allowed. The name must be unique within the bucket.
   - **Object key prefix**: the rule will be applied only to objects with the specified prefix keys. The filter can contain only one key. Examples of prefix keys: `image/`, `pre/`, `image/photo`.
   - **Delete data after a specified number of days**: specify the number of days after which the objects will be deleted.
   - **Activate the rule**: disable the option if the rule being added should not currently be applied to objects.

1. Click the **Add rule** button.

</tabpanel>
</tabs>

## Editing lifecycle rules {params[number=1.3;position=prefix;anchor=s3-instructions-manage-lifecycle-edit-rule]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>




1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.


1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the desired bucket.
1. Go to the **Object Storage** → **Buckets** section.
1. Open the bucket settings in one of the following ways:

   - Click ![ ](../../assets/more-icon.svg "inline") for the desired bucket and select **Settings**.
   - Click the name of the desired bucket, then on the bucket page click the **Bucket settings** button.

1. Go to the **Lifecycle** tab.
1. Click the ![pencil-icon](../../assets/pencil-icon.svg "inline") icon for the rule you want to edit.
1. Edit the rule [parameters](#s3-instructions-manage-lifecycle-add-rule).
1. Click the **Save** button.

</tabpanel>
</tabs>

## Disabling lifecycle rules {params[number=1.4;position=prefix;anchor=s3-instructions-manage-lifecycle-disable-rule]}

To prevent objects from being deleted according to a specified rule, disable it:

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>




1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.


1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the desired bucket.
1. Go to the **Object Storage** → **Buckets** section.
1. Open the bucket settings in one of the following ways:

   - Click ![ ](../../assets/more-icon.svg "inline") for the desired bucket and select **Settings**.
   - Click the name of the desired bucket, then on the bucket page click the **Bucket settings** button.

1. Go to the **Lifecycle** tab.
1. Disable the desired rule on the right.

</tabpanel>
</tabs>

## Deleting lifecycle rules {params[number=1.5;position=prefix;anchor=s3-instructions-manage-lifecycle-delete-rule]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>




1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.


1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the desired bucket.
1. Go to the **Object Storage** → **Buckets** section.
1. Open the bucket settings in one of the following ways:

   - Click ![ ](../../assets/more-icon.svg "inline") for the desired bucket and select **Settings**.
   - Click the name of the desired bucket, then on the bucket page click the **Bucket settings** button.

1. Go to the **Lifecycle** tab.
1. Click the ![trash-icon](../../assets/trash-icon.svg "inline") icon for the rule you want to delete.
1. Confirm the deletion.

</tabpanel>
</tabs>

## Setting the lifecycle rules configuration {params[number=1.6;position=prefix;anchor=s3-instructions-manage-lifecycle-add-configuration]}

<warn>


Adding a new rules configuration deletes the current configuration, including the rules set in the management console.

</warn>

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Install and configure [AWS CLI](../../connect/s3-cli#s3-connect-cli), if it is not installed yet.
1. Prepare a file in JSON format with the [lifecycle rules configuration](../../concepts/lifecycle#s3-concepts-lifecycle-config).
1. Open the console and run the command:

   ```console
   aws s3api put-bucket-lifecycle-configuration --bucket <BUCKET_NAME> --lifecycle-configuration file://<FILE_NAME>.json --endpoint-url <ENDPOINT_URL>
   ```

   Where:

   - `<BUCKET_NAME>` — the name of the bucket to which you want to add the rules configuration.
   - `<FILE_NAME>` — the name of the file with the lifecycle rules configuration.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.
     

</tabpanel>
<tabpanel>



Use the `PUT /lifecycle` method of the [service REST API](../../api/lifecycle#api-spec-s3-put-bucket-lifecycle).

</tabpanel>
</tabs>

## Deleting the lifecycle rules configuration {params[number=1.7;position=prefix;anchor=s3-instructions-manage-lifecycle-delete-configuration]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Install and configure [AWS CLI](../../connect/s3-cli#s3-connect-cli), if it is not installed yet.
1. Run the command in the console:

   ```console
   aws s3api delete-bucket-lifecycle --bucket <BUCKET_NAME> --endpoint-url <ENDPOINT_URL>
   ```
   
   Where:

   - `<BUCKET_NAME>` — the name of the bucket whose rules configuration you want to delete.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.
     

</tabpanel>
<tabpanel>



Use the `DELETE /lifecycle` method of the [service REST API](../../api/lifecycle#api-spec-s3-delete-bucket-lifecycle).

</tabpanel>
</tabs>