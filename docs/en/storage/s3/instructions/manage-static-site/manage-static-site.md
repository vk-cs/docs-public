# Static website hosting {params[number=1;position=prefix;anchor=s3-instructions-manage-static-site]}



<info>


This article was translated with the help of artificial intelligence.

</info>

VK Object Storage allows using a [bucket](../../concepts/about#s3-concepts-about-bucket) for [static website hosting](../../concepts/static-site-hosting#s3-concepts-static-site-hosting).

## Get the static website configuration {params[number=1.1;position=prefix;anchor=s3-instructions-manage-static-site-view]}

1. Install and configure the [AWS CLI](../../connect/s3-cli#s3-connect-cli), if not already installed.
1. Get the configuration using the command:

   ```console
   aws s3api get-bucket-website --bucket <ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<ИМЯ_БАКЕТА>` — the name of the bucket for which to get the static website configuration.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — the Moscow region domain;
     - `https://hb.kz-ast.vkcloud-storage.ru` — the Kazakhstan region domain.
     

## Apply a new static website configuration {params[number=1.2;position=prefix;anchor=s3-instructions-manage-static-site-setup]}

<warn>



Applying a new [configuration](../../concepts/static-site-hosting#s3-concepts-static-site-hosting-config) overwrites the existing one. To change the parameters of an existing configuration, [edit](#s3-instructions-manage-static-site-edit) it.

</warn>

1. Install and configure the [AWS CLI](../../connect/s3-cli#s3-connect-cli), if not already installed.
1. [Create](../buckets/create-bucket#s3-instructions-create-bucket) a new bucket.
1. [Set](../access-management/acl#s3-instructions-object-acl-add-preset) the `public-read` ACL configuration for the bucket, if this has not been done earlier. This is required for public access to objects; otherwise, requests will fail with a `403` error.
1. Create a new configuration file `<КОНФИГУРАЦИЯ>.json`.
1. Specify the [configuration](../../concepts/static-site-hosting#s3-concepts-static-site-hosting-config) of the static website in the file.
1. Upload the new configuration using the command:

   ```console
   aws s3api put-bucket-website --bucket <ИМЯ_БАКЕТА> --website-configuration file://<КОНФИГУРАЦИЯ>.json --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<ИМЯ_БАКЕТА>` — the name of the bucket for which to apply the static website configuration.
   - `<КОНФИГУРАЦИЯ>` — the name of the static website configuration file in JSON format.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — the Moscow region domain;
     - `https://hb.kz-ast.vkcloud-storage.ru` — the Kazakhstan region domain.
     

1. Go to the static website page:

   ```text
   https://<ИМЯ_БАКЕТА>.hb-website.<ENDPOINT_HOSTNAME>/<PREFIX>
   ```


   Here:

   - `<ИМЯ_БАКЕТА>` — the name of the bucket for which the static website configuration was applied;


   - `<ENDPOINT_HOSTNAME>` — the hostname of the VK Object Storage service, must match the account [region](/ru/tools-for-using-services/account/concepts/regions):

     - `hb.vkcloud-storage.ru` or `hb.ru-msk.vkcloud-storage.ru` — the Moscow region domain;
     - `hb.kz-ast.vkcloud-storage.ru` — the Kazakhstan region domain.
     
   - `<PREFIX>` — the key prefix of the index page object. May be empty.

## Edit the static website configuration {params[number=1.3;position=prefix;anchor=s3-instructions-manage-static-site-edit]}

1. Install and configure the [AWS CLI](../../connect/s3-cli#s3-connect-cli), if not already installed.
1. Save the configuration locally to a file `<КОНФИГУРАЦИЯ>.json` using the command:

   ```console
   aws s3api get-bucket-website --bucket <ИМЯ_БАКЕТА> --output json --endpoint-url <ENDPOINT_URL> > <КОНФИГУРАЦИЯ>.json
   ```

   Here:

   - `<ИМЯ_БАКЕТА>` — the name of the bucket for which to edit the static website configuration.
   - `<КОНФИГУРАЦИЯ>` — the name of the static website configuration file in JSON format.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — the Moscow region domain;
     - `https://hb.kz-ast.vkcloud-storage.ru` — the Kazakhstan region domain.
     

1. Make the necessary changes to the `<КОНФИГУРАЦИЯ>.json` file. If necessary, set other [configuration](../../concepts/static-site-hosting#s3-concepts-static-site-hosting-config) parameters.
1. Apply the new configuration:

   ```shell
   aws s3api put-bucket-website --bucket <ИМЯ_БАКЕТА> --website-configuration file://<КОНФИГУРАЦИЯ>.json --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<ИМЯ_БАКЕТА>` — the name of the bucket for which to apply the static website configuration.
   - `<КОНФИГУРАЦИЯ>` — the name of the static website configuration file in JSON format.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — the Moscow region domain;
     - `https://hb.kz-ast.vkcloud-storage.ru` — the Kazakhstan region domain.
     

## Delete the static website configuration {params[number=1.4;position=prefix;anchor=s3-instructions-manage-static-site-delete]}

1. Install and configure the [AWS CLI](../../connect/s3-cli#s3-connect-cli), if not already installed.
1. Delete the configuration using the command:

   ```shell
   aws s3api delete-bucket-website --bucket <ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<ИМЯ_БАКЕТА>` — the name of the bucket for which to delete the static website configuration.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — the Moscow region domain;
     - `https://hb.kz-ast.vkcloud-storage.ru` — the Kazakhstan region domain.
     