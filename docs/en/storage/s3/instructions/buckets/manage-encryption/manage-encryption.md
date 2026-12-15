# {heading(Managing bucket encryption)[id=s3-instructions-manage-encryption]}

{include(/en/_includes/_translated_by_ai_en.md)}

You can enable default {linkto(../../../concepts/encryption#s3-concepts-encryption-process-sse-s3)[text=SSE-S3]} encryption for a bucket. After it is enabled, the specified SSE-S3 encryption parameters are applied to every object uploaded or copied to the bucket. Encryption is not applied to objects previously added to this bucket.

{tabs}

{tab(Personal account{ifdef(s3,s3-pdf)} IAM Only{/ifdef})}

1. [Go to](https://cloud.vk.com/app/en) the {var(cloud)} management console.

1. {linkto(../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select)[text=Select the project]} that contains the desired bucket.
1. Go to the **Object Storage** → **Buckets** section.
1. Go to the bucket settings in one of the following ways:

   - Click ![ ](../../../assets/more-icon.svg "inline") for the desired bucket and select **Настройки** (Settings).
   - Click the name of the desired bucket, then on the bucket page click the **Bucket settings** button.

1. Go to the **Шифрование** (Encryption) tab.
1. Enable or disable encryption using the toggle. Depending on the action, one of the following results applies:

   - When encryption is enabled, new objects will be uploaded with encryption, and previously unencrypted objects will remain unencrypted.
   - When encryption is disabled, new objects will be uploaded without encryption, and previously encrypted objects will remain encrypted.

1. Click the **Save** button.

{/tab}

{tab(AWS CLI)}

1. Install and configure the {linkto(../../../connect/s3-cli#s3-connect-cli)[text=AWS CLI]} if you have not done so yet.
1. Open the console and perform the required action with the default bucket encryption:

   {tabs}

   {tab(Check the status)}

   ```console
   aws s3api get-bucket-encryption \
      --bucket <ИМЯ_БАКЕТА> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<ИМЯ_БАКЕТА>` — the name of the bucket whose encryption settings you want to view.
   - `<ENDPOINT_URL>` — endpoint address of {var(s3)}. Must match the account {linkto(../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=region]}:

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.

   {cut(Example of the command for viewing encryption settings)}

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

   {/cut}

   {/tab}

   {tab(Enable)}

   When encryption is enabled, new objects will be uploaded with encryption, and previously unencrypted objects will remain unencrypted.

   ```console
   aws s3api put-bucket-encryption \
      --bucket <ИМЯ_БАКЕТА> \
      --server-side-encryption-configuration '{"Rules": [{"ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "AES256"}}]}' \
      --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<ИМЯ_БАКЕТА>` — the name of the bucket for which you want to enable encryption.
   - `<ENDPOINT_URL>` — endpoint address of {var(s3)}. Must match the account {linkto(../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=region]}:

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.

   {cut(Example of the command for enabling encryption)}

   ```console
   aws s3api put-bucket-encryption \
      --bucket my-bucket \
      --server-side-encryption-configuration '{"Rules": [{"ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "AES256"}}]}' \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   The command produces no output.

   {/cut}

   {/tab}

   {tab(Disable)}

   When encryption is disabled, new objects will be uploaded without encryption, and previously encrypted objects will remain encrypted.

   ```console
   aws s3api delete-bucket-encryption \
      --bucket <ИМЯ_БАКЕТА> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<ИМЯ_БАКЕТА>` — the name of the bucket for which you want to disable encryption.
   - `<ENDPOINT_URL>` — endpoint address of {var(s3)}. Must match the account {linkto(../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=region]}:

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.

   {cut(Example of the command for disabling encryption)}

   ```console
   aws s3api delete-bucket-encryption \
      --bucket my-bucket \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   The command produces no output.

   {/cut}

   {/tab}

   {/tabs}

{/tab}

{/tabs}
