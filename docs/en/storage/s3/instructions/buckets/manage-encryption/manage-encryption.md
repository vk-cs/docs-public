# Managing bucket encryption {params[number=1;position=prefix;anchor=s3-instructions-manage-encryption]}



<info>


This article was translated with the help of artificial intelligence.

</info>

You can enable default [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) encryption for a bucket. After it is enabled, the specified SSE-S3 encryption parameters are applied to every object uploaded or copied to the bucket. Encryption is not applied to objects previously added to this bucket.

<tabs>
<tablist>
<tab>Personal account</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://cloud.vk.com/app/en) the VK Cloud management console.

1. [Select the project](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the desired bucket.
1. Go to the **Object Storage** → **Buckets** section.
1. Go to the bucket settings in one of the following ways:

   - Click ![ ](../../../assets/more-icon.svg "inline") for the desired bucket and select **Настройки** (Settings).
   - Click the name of the desired bucket, then on the bucket page click the **Bucket settings** button.

1. Go to the **Шифрование** (Encryption) tab.
1. Enable or disable encryption using the toggle. Depending on the action, one of the following results applies:

   - When encryption is enabled, new objects will be uploaded with encryption, and previously unencrypted objects will remain unencrypted.
   - When encryption is disabled, new objects will be uploaded without encryption, and previously encrypted objects will remain encrypted.

1. Click the **Save** button.

</tabpanel>
<tabpanel>



1. Install and configure the [AWS CLI](../../../connect/s3-cli#s3-connect-cli) if you have not done so yet.
1. Open the console and perform the required action with the default bucket encryption:

   <tabs>
   <tablist>
   <tab>Check the status</tab>
   <tab>Enable</tab>
   <tab>Disable</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   aws s3api get-bucket-encryption \
      --bucket <ИМЯ_БАКЕТА> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<ИМЯ_БАКЕТА>` — the name of the bucket whose encryption settings you want to view.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.

   <details>
   <summary>Example of the command for viewing encryption settings</summary>


   Example command:

   ```console
   aws s3api get-bucket-encryption \
      --bucket my-bucket \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Example response:

   ```console
   {
      "ServerSideEncryptionConfiguration": {
         "Rules": [
            {
               "ApplyServerSideEncryptionByDefault": {
                  "SSEAlgorithm": "AES256"
               }
            }
         ]
      }
   }
   ```

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   When encryption is enabled, new objects will be uploaded with encryption, and previously unencrypted objects will remain unencrypted.

   ```console
   aws s3api put-bucket-encryption \
      --bucket <ИМЯ_БАКЕТА> \
      --server-side-encryption-configuration '{"Rules": [{"ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "AES256"}}]}' \
      --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<ИМЯ_БАКЕТА>` — the name of the bucket for which you want to enable encryption.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.

   <details>
   <summary>Example of the command for enabling encryption</summary>


   ```console
   aws s3api put-bucket-encryption \
      --bucket my-bucket \
      --server-side-encryption-configuration '{"Rules": [{"ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "AES256"}}]}' \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   The command produces no output.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   When encryption is disabled, new objects will be uploaded without encryption, and previously encrypted objects will remain encrypted.

   ```console
   aws s3api delete-bucket-encryption \
      --bucket <ИМЯ_БАКЕТА> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<ИМЯ_БАКЕТА>` — the name of the bucket for which you want to disable encryption.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.

   <details>
   <summary>Example of the command for disabling encryption</summary>


   ```console
   aws s3api delete-bucket-encryption \
      --bucket my-bucket \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   The command produces no output.

   
   </details>

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>
