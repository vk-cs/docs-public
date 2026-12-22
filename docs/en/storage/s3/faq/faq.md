# Frequently asked questions {params[number=1;position=prefix;anchor=s3-faq]}



<info>


This article was translated with the help of artificial intelligence.

</info>

<details>
<summary>What is the request limit in VK Object Storage?</summary>

The limit on the number of requests to a bucket:

- Regular requests — no more than 1000 requests per second.
- Listing requests — no more than 250 requests per second.

The request limit is set separately for each bucket. If the number of requests exceeds the limit, the service will return the HTTP response code `503`.

For more information about [VK Object Storage service limits](../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-s3).
</details>

<details>
<summary>How do I view the total size of an VK Object Storage bucket?</summary>

You can view the total bucket size using AWS CLI:

1. Install and configure [AWS CLI](../connect/s3-cli#s3-connect-cli) if it is not installed yet.
1. Run the following command in the console:

   ```console
   aws s3 ls s3://<BUCKET_NAME> --summarize --human-readable --recursive --endpoint-url <ENDPOINT_URL>
   ```
   Where:

   - `<BUCKET_NAME>` — the name of the bucket whose total size you need to view.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.
     

   The total bucket size will be shown in the command response in the `Total Size` field.
</details>

<details>
<summary>Can deleted objects and buckets be restored?</summary>

Objects and buckets are deleted permanently. They cannot be restored, even via technical support.

To protect objects from deletion, use [versioning](../concepts/versioning#s3-concepts-versioning) and [object locking](../concepts/objects-lock#s3-concepts-object-lock). 
</details>

<details>
<summary>Is object versioning supported?</summary>

Yes, it is supported. [Learn more about object versioning in VK Object Storage buckets](../concepts/versioning#s3-concepts-versioning).
</details>

<details>
<summary>Can access to a bucket be restricted?</summary>

Yes, it can. To grant access only to the contents of a specific directory in a bucket, use [prefix keys](../../../tools-for-using-services/api/api-spec/s3-rest-api/pak-api#api-spec-s3-pak). 

To manage the operations available to a user, use [ACL (Access Control List)](../concepts/access/s3-acl#s3-concepts-acl).

Access to a bucket cannot be restricted by IP address.
</details>

<details>
<summary>Can I back up bucket objects?</summary>

Yes, you can. To back up bucket objects, create another bucket and copy all objects from the source bucket into it, for example, using [AWS CLI](../instructions/objects/manage-object#s3-instructions-manage-object-copy) or a [file manager](../connect/s3-file-managers#s3-connect-file-managers).

Data backup is performed using VK Object Storage features and is not provided as a separate service.
</details>

<details>
<summary>How do I install an SSL certificate on a bucket?</summary>

To install an SSL certificate, contact [technical support](/en/contacts):

- To install a [Let’s Encrypt](https://letsencrypt.org/ru) certificate, specify the bucket name or ID and the domain it is bound to in your request. 
- To install your own SSL certificate, specify the bucket name or ID, the domain it is bound to, and attach an archive with the certificate and private key to your request. The domain name to which the bucket is bound must be in RFC 1123 format.

  [How to view bucket information](../instructions/buckets/manage-bucket#s3-instructions-manage-bucket).
</details>

<details>
<summary>Can SSL certificates be issued for multiple domain names bound to a bucket?</summary>


Yes, a separate certificate is issued for each domain.
</details>

<details>
<summary>What data can be stored in object storage?</summary>

Object storage can hold data in any format, for example, media files, backups, BigData datasets, logs.
</details>

<details>
<summary>What file managers can be used to manage object storage?</summary>

Supported file managers:

- [CyberDuck](../connect/s3-file-managers#s3-connect-file-managers-cyberduck),
- [WinSCP](../connect/s3-file-managers#s3-connect-file-managers-winscp),
- [Disk-O:](../connect/s3-file-managers#s3-connect-file-managers-disk-o),
- [s3fs](../connect/s3-file-managers#s3-connect-file-managers-s3fs).
</details>

<details>
<summary>What does the cost of object storage depend on?</summary>

The cost of object storage is affected by:

- the amount of outgoing traffic;
- the amount of data in storage.

Incoming traffic and empty buckets are not billed. Payment is calculated per second and charged for each current billing period.

To optimize costs, choose the most suitable [storage class](../concepts/about#s3-concepts-about-storage-class). If bucket objects need frequent access, use the `Hotbox` storage class. If you need to store a large amount of data with rare access to it, use the `Icebox` storage class. Current prices are listed in the [price list](https://cloud.vk.ru/pricelist).
</details>

<details>
<summary>How many buckets can be created in one project?</summary>

No more than 100 buckets can be created in one project.

For more information about [VK Object Storage service limits](../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-s3).
</details>

<details>
<summary>How many objects can a bucket contain?</summary>

There is no limit on the number of objects in a bucket.

For more information about [VK Object Storage service limits](../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-s3).
</details>

<details>
<summary>How many objects from a bucket can be requested in a single request to VK Object Storage?</summary>


1000 objects.

For more information about [VK Object Storage service limits](../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-s3).
</details>

<details>
<summary>Are there any restrictions on the number of threads during multipart object upload?</summary>


With [multipart object upload](../concepts/features#s3-concepts-features-object-uploading), there are no such restrictions, but it is not recommended to split an object into parts of the maximum size (32 GB). Split objects into parts of 20–200 MB.
</details>

<details>
<summary>How many accounts can be created in VK Object Storage?</summary>

No more than 25 accounts can be created in one project.

For more information about [VK Object Storage service limits](../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-s3).
</details>

<details>
<summary>What storage types are available?</summary>

Three storage classes are supported: `Hotbox`, `Icebox` and `BackupBucket`.

For more information about [bucket storage classes](../concepts/about#s3-concepts-about-storage-class).
</details>

<details>
<summary>Can objects larger than 2 TB be uploaded?</summary>

Yes, but only using [multipart upload](../instructions/objects/upload-object#s3-instructions-upload-object-multipart). For objects larger than 32 GB, other upload methods to a bucket are not available.
</details>

<details>
<summary>Is there a correlation between the number of objects in a bucket and the speed of uploading new objects to it?</summary>

There is no such correlation. The upload speed depends only on the provider's bandwidth.
</details>

<details>
<summary>What is the object upload speed to a bucket in VK Object Storage?</summary>


The object upload speed to a bucket depends on the provider's bandwidth. In general, you can use the following values per thread as a guideline:

- about 100 Mbit/s for a 1 GB object;
- 80–100 Mbit/s for a set of 3 MB objects.
</details>

<details>
<summary>Can I get an activity log?</summary>

Yes, you can. To get an activity log for troubleshooting or verifying charges, contact [technical support](/en/contacts).
</details>

<details>
<summary>Does an object inherit access rights from the bucket?</summary>


No, the VK Object Storage service does not inherit access rights from a bucket to an object.

For more information about [assigning access rights to an object](../concepts/access/s3-acl#s3-concepts-acl).
</details>

<details>
<summary>How do I change the access level for all objects in a bucket?</summary>

To [change](../instructions/objects/manage-object#s3-instructions-manage-object-access) the access level for all objects in a bucket or its directory:

- In the VK Cloud management console: select all objects or directories using checkboxes.
- Using AWS CLI: use the `--recursive` parameter.
</details>

<details>
<summary>How do I protect data in a bucket from modification during backup?</summary>


Use the [object deletion lock](../instructions/objects/object-lock#s3-instructions-object-lock) mechanism. Grant the service account used for backup [rights](../instructions/access-management/acl#s3-instructions-acl) to write data only.
</details>

<details>
<summary>What does the upload speed to VK Object Storage object storage depend on?</summary>


The speed depends on your channel bandwidth and the upload method. To speed up uploading large files or many small files, use [multipart upload](../instructions/objects/upload-object#s3-instructions-upload-object-multipart).
</details>

<details>
<summary>How can I download VK Object Storage objects without logging into the management console?</summary>


- Use S3 clients. Examples: AWS CLI, Cyberduck, S3 Browser and others.
- [Generate](../instructions/access-management/signed-url#s3-instructions-signed-url) a Pre-signed URL for an object. This is a temporary link that allows access to an object in VK Object Storage without authentication.
- [Set up](../instructions/manage-static-site#s3-instructions-manage-static-site) static hosting. This makes objects in the bucket accessible via HTTP(S), as if they were part of a website.
</details>

<details>
<summary>What is the maximum size of object metadata?</summary>

The maximum size of [object metadata](../concepts/about#s3-concepts-about-object-key-rules) is 2048 bytes. For more information about metadata and working with it, see the [official Amazon S3 documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingMetadata.html).
</details>

<details>
<summary>I have set object lifecycle rules in a bucket. How often will cleanup occur?</summary>


[Lifecycle](../concepts/lifecycle#s3-concepts-lifecycle) rules are applied daily. A lifecycle rule is set for an object:

- when it is added to a bucket that already has a lifecycle rule specified;
- when lifecycle rules are added for the bucket where the object is located.

Objects are deleted in the background: they become unavailable once the specified time is reached and are deleted on a first-come, first-served basis. 

If an object has a number of days after upload specified instead of a deletion time, for example, 7 days, the object will become unavailable after 7 full days (168 hours) from the moment the rule is applied and will be deleted within the next 24 hours. If the queue for lifecycle operations is large, deletion may take longer.
</details>

<details>
<summary>What is the lifetime of VK Object Storage account access keys?</summary>


The lifetime of an access key is unlimited. The key remains valid until you [deactivate](../instructions/access-management/access-keys#s3-instructions-access-keys-deactivate-access-key) or [delete](../instructions/access-management/access-keys#s3-instructions-access-keys-delete-access-key) it manually. For security purposes, it is recommended to rotate keys periodically.
</details>

<details>
<summary>Can I view a cost breakdown for individual buckets?</summary>


No, a cost breakdown for individual buckets is not available. The **Balance and payments** section displays the total cost of using the VK Object Storage service.
</details>