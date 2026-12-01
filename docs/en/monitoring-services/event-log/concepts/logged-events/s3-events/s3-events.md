# {heading(VK Object Storage events)[id=event-log-s3]}

{include(/en/_includes/_translated_by_ai_en.md)}

Events that VK Object Storage sends to Cloud Audit.

[cols="2,1,3", options="header"]
|===
|Event
|Method
|Description

3+|**Accounts and access keys**

|Account creation
|PUT
|![](../../../../../assets/no.svg "inline")

|Adding a second access key to an existing account
|PUT
|![](../../../../../assets/no.svg "inline")

|Deactivating an access key
|PUT
|![](../../../../../assets/no.svg "inline")

|Deleting an access key
|DEL
|![](../../../../../assets/no.svg "inline")

|Deleting an account
|DEL
|![](../../../../../assets/no.svg "inline")

3+|**Prefixed access keys**

|`CreatePrefixKey`
|PUT
|Creating a prefixed access key

|`ListPrefixKeys`
|GET
|Getting the list of prefixed access keys

|`DeletePrefixKey`
|DEL
|Deleting a prefixed access key

3+|**Buckets**

|`CreateBucket`
|PUT
|Creating a bucket

|`HeadBucket`
|HEAD
|Checking whether a bucket exists

|`ListBuckets`
|GET
|Getting the list of buckets

|`ListObjects`
|GET
|Getting the list of objects in a bucket

|`ListObjectsV2`
|GET
|Getting the list of objects in a bucket (API version 2)

|`GetBucketLocation`
|GET
|Getting the bucket's region

|`DeleteBucket`
|DEL
|Deleting a bucket

3+|**Static website**

|`GetBucketWebsite`
|GET
|Getting the bucket's static website settings

|`PutBucketWebsite`
|PUT
|Configuring the bucket's static website

|`DeleteBucketWebsite`
|DEL
|Disabling the bucket's static website

3+|**Access control lists (ACL)**

|`GetBucketACL`
|GET
|Getting the bucket's access control list

|`PutBucketACL`
|PUT
|Changing the bucket's access control list

|`GetObjectACL`
|GET
|Getting the object's access control list

|`PutObjectACL`
|PUT
|Changing the object's access control list

3+|**Policies**

|`GetBucketPolicy`
|GET
|Getting the bucket policy

|`GetBucketPolicyStatus`
|GET
|Getting the bucket policy status

|`PutBucketPolicy`
|PUT
|Setting the bucket policy

|`DeleteBucketPolicy`
|DEL
|Deleting the bucket policy

3+|**Lifecycle**

|`GetBucketLifecycle`
|GET
|Getting the bucket's lifecycle rules

|`PutBucketLifecycle`
|PUT
|Setting the bucket's lifecycle rules

|`DeleteBucketLifecycle`
|DEL
|Deleting the bucket's lifecycle rules

|`GetBucketLifecycleConfiguration`
|GET
|Getting the bucket's lifecycle configuration

|`PutBucketLifecycleConfiguration`
|PUT
|Setting the bucket's lifecycle configuration

3+|**CORS**

|`GetBucketCORS`
|GET
|Getting the bucket's CORS settings

|`PutBucketCors`
|PUT
|Setting the bucket's CORS settings

|`DeleteBucketCORS`
|DEL
|Deleting the bucket's CORS settings

{ifdef(s3,s3-pdf)}
3+|**Encryption**

|`GetBucketEncryption`
|GET
|Getting the bucket's encryption settings

|`PutBucketEncryption`
|PUT
|Setting the bucket's encryption

|`DeleteBucketEncryption`
|DEL
|Disabling the bucket's encryption

{/ifdef}
3+|**Notifications**

|`GetBucketNotification`
|GET
|Getting the bucket's notification settings

|`PutBucketNotification`
|PUT
|Setting the bucket's notifications

|`DeleteBucketNotification`
|DEL
|Deleting the bucket's notifications

|`GetBucketNotificationConfiguration`
|GET
|Getting the bucket's notification configuration

|`PutBucketNotificationConfiguration`
|PUT
|Setting the bucket's notification configuration

|`DeleteBucketNotificationConfiguration`
|DEL
|Deleting the bucket's notification configuration

3+|**OwnershipControls**

|`GetBucketOwnershipControls`
|GET
|Getting the bucket's object ownership settings, including the access policy

|`PutBucketOwnershipControls`
|PUT
|Setting the bucket's object ownership settings

|`DeleteBucketOwnershipControls`
|DEL
|Deleting the bucket's object ownership settings

3+|**Objects**

|`HeadObject`
|HEAD
|Checking whether an object exists

|`PutObjectCopy`
|PUT
|Copying an object

|`GetObjectRange`
|GET
|Getting a byte range of an object

|`GetObject`
|GET
|Getting an object. Only events with severity `WARNING`, `ERROR`, `CRITICAL`, `ALERT`, and `EMERGENCY` are sent

|`PutObject`
|PUT
|Uploading an object. Only events with severity `WARNING`, `ERROR`, `CRITICAL`, `ALERT`, and `EMERGENCY` are sent

|`OptionsObject`
|OPTIONS
|Checking allowed CORS requests to an object

|`DeleteObject`
|DEL
|Deleting an object

|`DeleteMultipleObjects` / `DeleteObjects`
|DEL
|Deleting multiple objects

|`GetObjectAttributes`
|GET
|Getting an object's attributes

3+|**Object versions**

|`ListObjectVersions`
|GET
|Getting the list of a bucket's object versions

3+|**Multipart upload**

|`InitiateMultipart`
|POST
|Starting a multipart object upload

|`UploadPart`
|PUT
|Uploading a part of an object

|`AbortMultipart`
|DEL
|Aborting a multipart object upload

|`ListParts`
|GET
|Getting the list of uploaded object parts

|`CompleteMultipart`
|POST
|Completing a multipart object upload

|`ListMultiparts`
|GET
|Getting the list of incomplete multipart uploads

|`UploadPartCopy`
|PUT
|Copying a part of an object from another object

3+|**Object Lock**

|`GetObjectLegalHold`
|GET
|Getting an object's legal hold status

|`GetObjectLockConfiguration`
|GET
|Getting the bucket's object lock configuration

|`GetObjectRetention`
|GET
|Getting the retention status of an object

|`PutObjectLegalHold`
|PUT
|Setting an object's legal hold

|`PutObjectLockConfiguration`
|PUT
|Setting the bucket's object lock configuration

|`PutObjectRetention`
|PUT
|Setting or changing an object's retention period

3+|**Object tags**

|`GetObjectTagging`
|GET
|Getting an object's tags

|`PutObjectTagging`
|PUT
|Setting an object's tags

|`DeleteObjectTagging`
|DEL
|Deleting an object's tags
|===
