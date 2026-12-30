# Bucket management {params[number=1;position=prefix;anchor=s3-instructions-manage-bucket]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Viewing the list of buckets {params[number=1.1;position=prefix;anchor=s3-instructions-manage-bucket-view]}

<tabs>
<tablist>
<tab>Personal account</tab>
<tab>AWS CLI</tab>
<tab>Golang SDK</tab>
<tab>Python SDK</tab>
</tablist>
<tabpanel>




1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.


1. Select a project.
1. Go to the **Object Storage** → **Buckets** section. The list of buckets in the project will open.
1. (Optional) Sort the list by bucket name using the arrows in the header of the corresponding column.

   - Ascending sort order: `a`–`z` / `-` / `.` / `0`–`9`.
   - Descending sort order: `9`–`0` / `.` / `-` / `z`–`a`.

   <warn>

   
   The sorting applies not to the entire list, but only to the part of it displayed on the screen.
   

   </warn>

</tabpanel>
<tabpanel>



1. Install and configure [AWS CLI](../../../connect/s3-cli#s3-connect-cli) if it is not already installed.
1. Run the command in the console:

   ```console
   aws s3 ls --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.
     

   <details>
   <summary>Example of a command to view the list of buckets</summary>


   Example command:

   ```console
   aws s3 ls --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Example response:

   ```console
   2022-12-27 13:55:01 bucket-1
   2024-04-17 12:44:31 bucket-2
   2024-03-11 13:38:27 bucket-3
   2024-03-18 16:00:57 bucket-4
   ```

   
   </details>

A description of all parameters for the bucket list output command is available in the [official AWS CLI documentation](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/ls.html).

</tabpanel>
<tabpanel>



1. Install and configure the [SDK](../../../connect/s3-sdk#s3-connect-sdk) for Go if it is not already installed.
1. Add the [connection credentials](../../../connect/s3-sdk#s3-connect-sdk) for VK Object Storage to environment variables or a configuration file if this has not been done previously.
1. Add the code to your project:

   ```go
   package main

   import (
	   "github.com/aws/aws-sdk-go/aws"
	   "github.com/aws/aws-sdk-go/aws/session"
	   "github.com/aws/aws-sdk-go/service/s3"
	   "log"
   )

   const (
	   vkCloudHotboxEndpoint = "https://hb.ru-msk.vkcloud-storage.ru"
	   defaultRegion = "ru-msk"
   )

   func main() {
	   // Создание сессии
	   sess, _ := session.NewSession()

	   // Подключение к сервису VK Object Storage
	   svc := s3.New(sess, aws.NewConfig().WithEndpoint(vkCloudHotboxEndpoint).WithRegion(defaultRegion))

	   if res, err := svc.ListBuckets(nil); err != nil {
           log.Fatalf("Unable to list buckets, %v", err)
	   } else {
	       for _, b := range res.Buckets {
		       log.Printf("* %s created on %s \n", aws.StringValue(b.Name), aws.TimeValue(b.CreationDate))
		   }
	   }
   }
   ``` 
   The values of the `vkCloudHotboxEndpoint` and `defaultRegion` variables must match the account [region](../../../../../tools-for-using-services/account/concepts/regions):

   - `vkCloudHotboxEndpoint`:

      - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
      - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.

   - `defaultRegion`:

      - `ru-msk` — for the Moscow region;
      - `kz-ast` — for the Kazakhstan region.
   

The `ListBuckets` command is described in detail in the [official aws-sdk-go library documentation](https://docs.aws.amazon.com/sdk-for-go/api/service/s3/#S3.ListBuckets).

</tabpanel>
<tabpanel>



1. Install and configure the [SDK](../../../connect/s3-sdk#s3-connect-sdk) for Python if it is not already installed.
1. Add the [connection credentials](../../../connect/s3-sdk#s3-connect-sdk) for VK Object Storage to environment variables or a configuration file if this has not been done previously.
1. Add the code to your project:

   ```python
   import boto3
   session = boto3.session.Session()
   s3_client = session.client(service_name='s3', endpoint_url='https://hb.ru-msk.vkcloud-storage.ru')

   response = s3_client.list_buckets()
   print(response)

   for key in response['Buckets']:
     print(key['Name'])
   ```
   The value of the `endpoint_url` variable must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

   - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
   - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.
   

The `list_buckets` command is described in detail in the [official boto3 library documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3/client/list_buckets.html).

</tabpanel>
</tabs>

## Domain binding {params[number=1.2;position=prefix;anchor=s3-instructions-manage-bucket-domain]}

Binding a domain to a bucket will allow you to access the bucket objects through your domain, as well as use the bucket as a repository for your website.

<tabs>
<tablist>
<tab>Personal account</tab>
</tablist>
<tabpanel>



1. Register a domain with any domain name registrar if this has not been done previously. Only a third-level or higher domain can be bound, for example: `mysite.mycompany.ru`, `my.site.mycompany.ru`.


1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.


1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the desired bucket.
1. Go to the **Object Storage** → **Buckets** section.
1. Go to the bucket settings in one of the following ways:

   - Click ![ ](../../../assets/more-icon.svg "inline") for the desired bucket and select **Настройки** (Settings).
   - Click the name of the desired bucket, then on the bucket page click the **Bucket settings** button.

1. Go to the **Домен** (Domain) tab and click the button ![plus-icon](../../../assets/plus-icon.svg "inline") **Привязать домен** (Bind domain).
1. In the window that opens, copy the value for the CNAME record of the form `<ИМЯ_БАКЕТА>.<ENDPOINT_ДОМЕН>`. Example record: `mybucket.hb.ru-msk.vkcloud-storage.ru`.
1. Go to the management console of your domain provider. Add any CNAME record for your domain, and as the record value, add the copied text.
1. Wait for the changes to take effect. This usually takes 15–20 minutes.
1. Return to the VK Cloud management console. In the **Домен** (Domain) field, enter the name of your domain.

After binding, the bucket will be available via a link of the form `http://<ИМЯ_БАКЕТА>.<ИМЯ_ДОМЕНА>`, for example `http://mybucket.mysite.mycompany.ru`.

</tabpanel>
</tabs>

<warn>


If the bucket name contains a dot, it will only be accessible using the HTTP protocol. To use the HTTPS protocol, install an SSL certificate.

</warn>


## Using CDN {params[number=1.3;position=prefix;anchor=s3-instructions-manage-bucket-cdn]}



<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go](https://msk.cloud.vk.ru/app) to the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the bucket you need. If you don't have a bucket yet, [create one](../../../../../storage/s3/instructions/buckets/create-bucket#s3-instructions-create-bucket).
1. Go to the **Object Storage** → **Buckets** section.
1. Go to the bucket settings using one of the following methods:

   - Click ![ ](../../../../../assets/more-icon.svg "inline") for the bucket you need and select **Settings**.
   - Click the name of the bucket you need, then on the bucket page click the **Bucket settings** button.


1. Go to the **CDN** tab.
1. Select the **Use CDN for this bucket** option.

   For the bucket to be able to act as a source for a CDN resource, select the `public-read` ACL when [adding objects to this bucket](../../../../../storage/s3/instructions/objects/upload-object#s3-instructions-upload-object).


1. Set up one or more custom domains.

   1. Specify the domains to be used for the CDN. When these domains are accessed for content, the content will be delivered via the CDN.

      You can specify one domain in the **Custom domain** field. Use the fully qualified domain name (FQDN). Don't add the root domain name to it: `cdn.example.com` is valid, but `cdn.example.com.` is not.

      To specify multiple domains, click ![plus-icon](../../../../../assets/plus-icon.svg "inline") **Add domain**. You can remove domains you don't need by clicking the ![trash-icon](../../../../../assets/trash-icon.svg "inline") icon next to them.



      <warn>

      
      Once a CDN resource is created, these custom domains cannot be changed.
      

      </warn>

   1. Save the service domain name that you need to specify in the CNAME record for the domains you specified.

      A hint with this information is provided below.

   1. Add a CNAME record for each custom domain in your DNS zone settings. Use the service domain name as the alias.

      If you use the DNS service from VK Cloud, follow [the instructions](../../../../../networks/dns/instructions/publicdns/records#dns-records-add).


      You can also add CNAME records after the CDN resource is created.

1. Select the cache TTL you need from the drop-down list.

   This parameter allows you to cache responses with the following HTTP statuses for the specified time: [200](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200), [201](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201), [204](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/204), [206](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/206), [301](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/301), [302](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/302), [303](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/303), [304](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/304), [307](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/307), [308](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/308).

   Responses with other statuses are not cached.

   (Optional) You can disable caching completely by selecting **Don't cache**.

1. Click **Save changes**.
1. Wait for the origin group and the CDN resource for the bucket to be created. The created objects will be available in the **CDN** section of the management console.
1. [Set](../../../../../networks/cdn/instructions/manage-cdn/origin-settings#cdn-origin-settings-host-header) the Host header in the format `<BUCKET_NAME>.<SERVICE_DOMAIN>`.

   Where:

   - `<BUCKET_NAME>` is the name of the VK Object Storage bucket containing the content you need.
   - `<SERVICE_DOMAIN>` is the VK Object Storage service domain, which must match the [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) of your account:
     - `hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` for the Moscow region;
     - `hb.kz-ast.vkcloud-storage.ru` for the Kazakhstan region.

</tabpanel>
</tabs>

## Synchronizing a local directory with a bucket {params[number=1.4;position=prefix;anchor=s3-instructions-manage-bucket-sync]}

VK Object Storage allows you to synchronize bucket objects and files of a local directory. During synchronization, VK Object Storage checks the presence of the file or object, their size, and the date of the last modification. The comparison occurs at the moment the command or request is executed. Depending on the command or request, the contents of either the bucket or the local directory are updated.

### Updating the local directory to match the bucket {params[number=1.4.1;position=prefix;anchor=s3-instructions-manage-bucket-sync-local]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. Install and configure [AWS CLI](../../../connect/s3-cli#s3-connect-cli) if it is not already installed.
1. In the console, go to the local directory that needs to be synchronized with the bucket.
1. Run the command in the console depending on the [encryption mode](../../../concepts/encryption#s3-concepts-encryption):

   <tabs>
   <tablist>
   <tab>No encryption or SSE-S3</tab>
   <tab>SSE-C</tab>
   </tablist>
   <tabpanel>
   
   

   Use the command if the objects in the bucket are not encrypted or are encrypted in [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) mode. You do not need to specify a key in the request.

   ```console
   aws s3 sync s3://<ИМЯ_БАКЕТА> . --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<ИМЯ_БАКЕТА>` — bucket name to synchronize the local directory with.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Use the command if the objects in the bucket are encrypted in [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) mode. You must specify in the request the key that was used to encrypt them.

   ```console
   aws s3 sync s3://<ИМЯ_БАКЕТА> . --endpoint-url <ENDPOINT_URL> --sse-c AES256 --sse-c-key fileb://<ФАЙЛ_КЛЮЧА>
   ```

   Here:

   - `<ИМЯ_БАКЕТА>` — bucket name to synchronize the local directory with.
   - `<ENDPOINT_URL>` — must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.
   - `--sse-c AES256` — specifies the [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) encryption mode for the downloaded objects. Must be specified together with `--sse-c-key`. SSE-C requests are only executed over HTTPS, so use an endpoint with the `https://` protocol.

     <warn>

     
     The encryption key is not stored in the VK Object Storage service. If you lose the key, the data cannot be recovered.
     

     </warn>

   - `--sse-c-key fileb://<ФАЙЛ_КЛЮЧА>` — the encryption key that was used to encrypt the objects. `<ФАЙЛ_КЛЮЧА>` is the path to the file with a 256-bit key.

   
   
   </tabpanel>
   </tabs>

   <details>
   <summary>Example of a command to update the local directory to match the bucket</summary>


   Example command:

   ```console
   aws s3 sync s3://example-bucket . --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Example response:

   ```console
   download: s3://example-bucket/my-object.pdf to .\my-object.pdf
   ```

   
   </details>

</tabpanel>
</tabs>

### Updating the bucket to match the local directory {params[number=1.4.2;position=prefix;anchor=s3-instructions-manage-bucket-sync-bucket]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. Install and configure [AWS CLI](../../../connect/s3-cli#s3-connect-cli) if it is not already installed.
1. In the console, go to the local directory that needs to be synchronized with the bucket.
1. Run the command in the console depending on the [encryption mode](../../../concepts/encryption#s3-concepts-encryption):

   <tabs>
   <tablist>
   <tab>No encryption</tab>
   <tab>SSE-S3</tab>
   <tab>SSE-C</tab>
   </tablist>
   <tabpanel>
   
   

   Use the command if the uploaded objects do not need to be encrypted. The objects will be encrypted only if default SSE-S3 encryption is [enabled](../../buckets/manage-encryption#s3-instructions-manage-encryption) for the bucket.

   ```console
   aws s3 sync . s3://<ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<ИМЯ_БАКЕТА>` — bucket name to synchronize the local directory with.
   - `<ENDPOINT_URL>` — must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Use the command to encrypt the uploaded objects in [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) mode. The encryption keys are managed by VK Object Storage, so you do not need to specify a key.

   ```console
   aws s3 sync . s3://<ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL> --sse AES256
   ```

   Here:

   - `<ИМЯ_БАКЕТА>` — bucket name to synchronize the local directory with.
   - `<ENDPOINT_URL>` — must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.
   - `--sse AES256` — specifies the [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) encryption mode for the uploaded objects: the objects are encrypted with keys managed by VK Object Storage. The parameter is not needed if default encryption is [enabled](../../buckets/manage-encryption#s3-instructions-manage-encryption) for the bucket.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Use the command to encrypt the uploaded objects in [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) mode. You must create the encryption key and store it yourself.

   ```console
   aws s3 sync . s3://<ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL> --sse-c AES256 --sse-c-key fileb://<ФАЙЛ_КЛЮЧА>
   ```

   Here:

   - `<ИМЯ_БАКЕТА>` — bucket name to synchronize the local directory with.
   - `<ENDPOINT_URL>` — must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.
   - `--sse-c AES256` — specifies the [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) encryption mode for the uploaded objects: the objects are encrypted with the key that you pass in the request. Must be specified together with `--sse-c-key`. SSE-C requests are only executed over HTTPS, so use an endpoint with the `https://` protocol.

     <warn>

     
     The encryption key is not stored in the VK Object Storage service. If you lose the key, the data cannot be recovered.
     

     </warn>

   - `--sse-c-key fileb://<ФАЙЛ_КЛЮЧА>` — the SSE-C encryption key. `<ФАЙЛ_КЛЮЧА>` is the path to the file with a 256-bit key. AWS CLI will encode the key in Base64 on its own and pass its MD5 hash.

   
   
   </tabpanel>
   </tabs>

   <details>
   <summary>Example of a command to update the bucket to match the local directory</summary>


   Example command:

   ```console
   aws s3 sync . s3://example-bucket --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Example response:

   ```console
   upload: .\my-file.svg to s3://example-bucket/my-file.svg
   ```

   
   </details>

</tabpanel>
</tabs>

## Deleting a bucket {params[number=1.5;position=prefix;anchor=s3-instructions-manage-bucket-delete]}


<warn>


A bucket with the Backup storage class cannot be deleted. The objects contained in it can be deleted via the backup service.

</warn>

<tabs>
<tablist>
<tab>Personal account</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



This is a group operation: if necessary, you can delete several buckets at once by selecting them using checkboxes.


1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.


1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the desired bucket.
1. Go to the **Object Storage** → **Buckets** section.
1. [Delete the objects](../../objects/manage-object#s3-instructions-manage-object-delete) from the bucket you want to delete if this has not been done previously.
1. Delete the bucket in one of the following ways:

   - Click ![ ](../../../assets/more-icon.svg "inline") for the desired bucket and select **Удалить** (Delete).
   - Select the bucket using the checkbox, then click the button ![trash-icon](../../../assets/trash-icon.svg "inline") **Удалить** (Delete).

1. Confirm the deletion.

</tabpanel>
<tabpanel>



1. Install and configure [AWS CLI](../../../connect/s3-cli#s3-connect-cli) if it is not already installed.
1. Run the command in the console:

   ```console
   aws s3 rb s3://<ИМЯ_БАКЕТА> --force --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - (Optional) `force` — deletes the bucket and all objects in it. Without this parameter, the bucket will only be deleted if it contains no objects.
   - `<ENDPOINT_URL>` — the VK Object Storage service domain, must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — the domain of the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — the domain of the Kazakhstan region.

     

   <details>
   <summary>Example of a command to delete a bucket and all objects in it</summary>


   Example command:

   ```console
   aws s3 rb s3://example-bucket --force --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Example response:

   ```console
   delete: s3://example-bucket/images/picture-1.jpg
   delete: s3://example-bucket/images/picture-2.jpg
   delete: s3://example-bucket/input/
   remove_bucket: example-bucket
   ```

   
   </details>

A description of all parameters of the bucket deletion command is available in the [official AWS CLI documentation](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/rb.html).

</tabpanel>
</tabs>