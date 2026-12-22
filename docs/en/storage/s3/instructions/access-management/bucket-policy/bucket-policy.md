# Access policy {params[number=1;position=prefix;anchor=s3-instructions-bucket-policy]}



<info>


This article was translated with the help of artificial intelligence.

</info>

VK Object Storage allows configuring access to a [bucket](../../../concepts/about#s3-concepts-about-bucket) and [objects](../../../concepts/about#s3-concepts-about-object) using an [access policy](../../../concepts/access/bucket-policy#s3-concepts-bucket-policy).

## Enabling and disabling the access policy {params[number=1.1;position=prefix;anchor=s3-instructions-bucket-policy-enable-and-disable]}


1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.


1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired bucket is located.
1. Go to the **Object Storage** → **Buckets** section.
1. Click ![more-icon](../../../assets/more-icon.svg "inline") for the desired bucket and select **Settings**.
1. Go to the **Access Policies** tab.
1. Click the **Edit Bucket Policy** button.
1. Enable or disable the access policies.

## Enabling and disabling ACL {params[number=1.2;position=prefix;anchor=s3-instructions-bucket-acl-enable-and-disable]}


1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.


1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired bucket is located.
1. Go to the **Object Storage** → **Buckets** section.
1. Click ![more-icon](../../../assets/more-icon.svg "inline") for the desired bucket and select **Settings**.
1. Go to the **Access Policies** tab.
1. Click the **Edit Ownership control ACL** button.
1. Enable or disable the **Access Control Lists (ACL)** option.

## Retrieving the current access policy configuration {params[number=1.3;position=prefix;anchor=s3-instructions-bucket-policy-view]}

1. Install and configure the [AWS CLI](../../../connect/s3-cli#s3-connect-cli), if it is not installed yet.
1. Retrieve the configuration using the command:

   ```console
   aws s3api get-bucket-policy \
     --bucket <BUCKET_NAME> \
     --query Policy \
     --output text \
     --endpoint <ENDPOINT_URL>
   ```

   Here:

   - `<BUCKET_NAME>` — the name of the bucket for which you need to retrieve the access policy configuration.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — the domain of the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — the domain of the Kazakhstan region.
     

## Applying a new access policy configuration {params[number=1.4;position=prefix;anchor=s3-instructions-bucket-policy-setup]}

<warn>



Applying a new [configuration](../../../concepts/static-site-hosting#s3-concepts-static-site-hosting-config) overwrites the existing one. To change the parameters of an existing configuration, [edit](#s3-instructions-bucket-policy-edit) it.

</warn>

1. Install and configure the [AWS CLI](../../../connect/s3-cli#s3-connect-cli), if it is not installed yet.
1. Create a new configuration file `<CONFIGURATION>.json`.
1. In the file, specify the access policy [configuration](../../../concepts/access/bucket-policy#s3-concepts-bucket-policy-config).
1. Upload the new configuration using the command:

   ```console
   aws s3api put-bucket-policy \
     --bucket <BUCKET_NAME> \
     --policy=file://<CONFIGURATION>.json
     --endpoint <ENDPOINT_URL>
   ```

   Here:

   - `<BUCKET_NAME>` — the name of the bucket for which you need to apply the access policy configuration.
   - `<CONFIGURATION>` — the name of the access policy configuration file in JSON format.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — the domain of the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — the domain of the Kazakhstan region.
     

## Editing the access policy configuration {params[number=1.5;position=prefix;anchor=s3-instructions-bucket-policy-edit]}

1. Install and configure the [AWS CLI](../../../connect/s3-cli#s3-connect-cli), if it is not installed yet.
1. Save the configuration locally to a file `<CONFIGURATION>.json` using the command:

   ```console
   aws s3api get-bucket-policy \
     --bucket <BUCKET_NAME> \
     --query Policy \
     --output text \
     --endpoint <ENDPOINT_URL> \
     > <CONFIGURATION>.json
   ```

   Here:

   - `<BUCKET_NAME>` — the name of the bucket for which you need to edit the access policy configuration.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — the domain of the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — the domain of the Kazakhstan region.
     
   - `<CONFIGURATION>` — the name of the access policy configuration file in JSON format.

1. Make the necessary changes to the `<CONFIGURATION>.json` file. If necessary, set other [configuration](../../../concepts/access/bucket-policy#s3-concepts-bucket-policy-config) parameters.
1. Apply the new configuration:

   ```shell
   aws s3api put-bucket-policy \
     --bucket <BUCKET_NAME> \
     --policy=file://<CONFIGURATION>.json
     --endpoint <ENDPOINT_URL>
   ```

   Here:

   - `<BUCKET_NAME>` — the name of the bucket for which you need to apply the access policy configuration.
   - `<CONFIGURATION>` — the name of the access policy configuration file in JSON format.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — the domain of the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — the domain of the Kazakhstan region.
     

## Deleting the access policy configuration {params[number=1.6;position=prefix;anchor=s3-instructions-bucket-policy-delete]}

1. Install and configure the [AWS CLI](../../../connect/s3-cli#s3-connect-cli), if it is not installed yet.
1. Delete the configuration using the command:

   ```shell
   aws s3api delete-bucket-policy \
     --bucket <BUCKET_NAME> \
     --endpoint <ENDPOINT_URL>
   ```

   Here:

   - `<BUCKET_NAME>` — the name of the bucket for which you need to delete the access policy configuration.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — the domain of the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — the domain of the Kazakhstan region.
     