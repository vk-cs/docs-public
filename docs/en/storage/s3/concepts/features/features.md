# Object and bucket management capabilities {params[number=1;position=prefix;anchor=s3-concepts-features]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The VK Object Storage service supports the following capabilities for working with buckets and objects:

<!-- fix links: for version management after release 2341, for access management after release 1865 -->
- [standard and multipart upload](#s3-concepts-features-object-uploading) of objects to a bucket;
- configuring [automatic deletion](../../concepts/lifecycle#s3-concepts-lifecycle) of objects (lifecycle);
- [copying objects](#s3-concepts-features-objects-copying);
- [object deletion lock](../../concepts/objects-lock#s3-concepts-object-lock) (object lock);
- [notifications](#s3-concepts-features-webhooks) about bucket events;
- a set of tools for [access management](../../concepts/access#s3-concepts-access) for buckets and objects;
- an [API](#s3-concepts-features-s3-api) for programmatically managing buckets and objects using standard HTTP requests.

## Standard and multipart object upload {params[number=1.1;position=prefix;anchor=s3-concepts-features-object-uploading]}

Files of any type can be uploaded to a [bucket](../../concepts/about#s3-concepts-about-bucket), for example, images, backups, videos. After upload, the file is stored as a VK Object Storage [object](../../concepts/about#s3-concepts-about-object).

Depending on the file size, different upload methods are recommended:

- Up to 1 GB — [standard upload](../../instructions/objects/upload-object#s3-instructions-upload-object-standard) in any convenient way: via the management console, [file managers](../../connect/s3-file-managers#s3-connect-file-managers), [CLI](../../connect/s3-cli#s3-connect-cli), [SDK](../../connect/s3-sdk#s3-connect-sdk), or [API](../../api#s3-api).
- Over 1 GB — [CLI](../../connect/s3-cli#s3-connect-cli), [SDK](../../connect/s3-sdk#s3-connect-sdk), or [API](../../api#s3-api).
- Over 32 GB — only [multipart upload](../../instructions/objects/upload-object#s3-instructions-upload-object-multipart) via [CLI](../../connect/s3-cli#s3-connect-cli), [SDK](../../connect/s3-sdk#s3-connect-sdk), or [API](../../api#s3-api).

With multipart upload, data is divided into several parts that are uploaded independently, one by one, in any order. If the transfer of any part fails, it can be retransmitted without affecting the other parts. Once all parts are uploaded, the storage assembles them together in the specified order and creates the object.

Advantages of multipart upload:

- Parts of a large file can be uploaded in parallel, thereby reducing upload time.
- If some part was not uploaded due to a network error, it is faster to re-upload it than a large file.
- The upload can be paused and resumed later.
- The upload can be started before the final file size is known, i.e. the file can be uploaded as it is being created.

<info>


Limits on the size of uploaded files:

- The maximum size of a non-multipart object or a part of a multipart object is 32 GB.
- The maximum size of a multipart object is 320 TB.
- The number of parts in a multipart upload is from 1 to 10000.

</info>

<!--## {heading(Multipart upload process)[id=s3-concepts-features-multipart-upload-process]}

Multipart upload is a three-step process: you initiate the upload, then upload the parts of the object, and after all parts are uploaded, you complete the multipart upload. Upon receiving the complete multipart upload request, VK Object Storage constructs the object from the uploaded parts, and then you can access the object just like any other object in your bucket.

You can list all the multipart uploads you have in progress or get a list of the parts you have uploaded for a specific multipart upload.

1. Initiating a multipart upload.

   When you send a request to initiate a multipart upload, VK Object Storage returns a response with an upload ID, which is a unique identifier for your multipart upload. This upload ID must be used each time you upload parts of files, list details, complete or abort the upload. If you want to provide any metadata describing the object being uploaded, you must specify it in the request to initiate the multipart upload.

1. Uploading file parts.

   When uploading parts of a file, in addition to the upload ID, you must specify the part number. You can choose any part number from 1 to 10,000. The part number uniquely identifies a part and its position in the object being uploaded. The part number you choose does not have to be sequential (for example, it can be 1, 5, and 14). If you upload a new part of a file using the same part number as a previously uploaded part, the part is overwritten.

   Each time you upload a part, VK Object Storage returns an ETag header in its response. For each file part upload, you must record the part number and the ETag value. You must include these values in the subsequent request to complete the multipart upload.

1. Completing a multipart upload.

   When you complete a multipart upload, VK Object Storage creates the object by concatenating the parts in ascending order based on the file part number. If any object metadata was provided in the multipart upload initiation request, VK Object Storage associates that metadata with the object. After the request is successfully completed, the file parts no longer exist.

   Your complete multipart upload request must include the upload ID and a list of file part numbers with their corresponding ETag values. The VK Object Storage response includes an ETag that uniquely identifies the concatenated object data.

   Optionally, you can abort a multipart upload. After a multipart upload is aborted, you cannot upload any part using that upload ID again. When a multipart upload is aborted, all previously uploaded file parts are deleted. If the upload of any part was in progress, it may still succeed or fail even after you abort the multipart upload. To free up all storage used by all file parts, you must abort the multipart upload only after all parts have been uploaded.-->

## Copying objects {params[number=1.2;position=prefix;anchor=s3-concepts-features-objects-copying]}

VK Object Storage allows you to create copies of stored objects. Copying is performed [using CLI, SDK, file manager](../../instructions/objects/manage-object#s3-instructions-manage-object-copy) or [API](../../api/object#api-spec-s3-copy-object).

With copying, you can:

- Create additional copies of objects in the same or a different bucket.
- Rename objects.

  Direct renaming of objects in a bucket is not supported. You can work around this limitation by creating a copy of the object with a new name and then deleting the original object. In [file managers](../../connect/s3-file-managers#s3-connect-file-managers), these actions are performed automatically.

- Change object metadata.

  When an object is uploaded to a bucket, it is assigned metadata in key/value format. The only way to change it after upload is to create a copy of the object with the same name, specifying new metadata in the copy request. This way, you can change user metadata and some system metadata, for example, the [storage class](../../concepts/about#s3-concepts-about-storage-class).

- Copy the tags of the source object or set new tags on the new object.

## Bucket event notifications {params[number=1.3;position=prefix;anchor=s3-concepts-features-webhooks]}

VK Object Storage allows you to configure sending notifications about bucket events using webhooks. Each webhook specifies the event type and the URL to which a message or HTTP/HTTPS request is sent when an event of the specified type occurs in the bucket. You can create webhooks for the following event types:

- object creation;
- object copying;
- object deletion;
- multipart upload completion.

Using webhooks allows you to:

- inform the user about an event that occurred in the bucket;
- configure file processing and conversion after upload;
- configure interaction with external systems;
- enable logging for object storage.

The webhook configuration for a bucket is created [via the management console](../../instructions/buckets/manage-webhook#s3-instructions-manage-webhook) or [using the API](../../api/webhook#s3-api-webhooks).

## Tagging objects {params[number=1.4;position=prefix;anchor=s3-concepts-features-tagging]}

Object tagging allows you to logically group objects. Tagging is done with tags (tag).
A tag is a key/value pair.

<warn>


Tagging is not supported for buckets.

</warn>

Limits:

- For an object with a tag:

  - An object can have up to 10 tags.
  - Tags associated with objects must have unique keys.

- For a tag key and value:

  - Key length — up to 128 Unicode characters, but no more than 256 bytes.
  - Value length — up to 256 Unicode characters, but no more than 528 bytes.
  - Encoding — UTF-16.
  - The key and value are case-sensitive.
  - Allowed characters — Latin letters, digits, spaces, and the symbols `+`, `-`, `=`, `.`, `_`, `:`, `/`.

<!--- //* Reserved prefix for keys and values is `aws:`, the `user:` prefix is used in billing reports. -->

<warn>


It is not recommended to use confidential information in key and tag names.

</warn>

Tags can be added to new objects upon upload or to existing objects.

## Using the API {params[number=1.5;position=prefix;anchor=s3-concepts-features-s3-api]}

VK Object Storage provides a RESTful XML [API](../../api#s3-api) for programmatically managing buckets and objects using standard HTTP requests. The VK Object Storage API is designed to interoperate with the [Amazon Web Service S3 API](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) and has a compatible interface. Access to the VK Object Storage API uses the protocol created for the AWS S3 service.

You can send API requests via [CLI](../../connect/s3-cli#s3-connect-cli), [SDK](../../connect/s3-sdk#s3-connect-sdk), or [file managers](../../connect/s3-file-managers#s3-connect-file-managers).

Some AWS S3 API methods are not implemented in the VK Object Storage service. Requests for such methods return an S3-compatible `NotImplemented` error response in XML format.

<details>
<summary>AWS S3 API methods implemented in VK Object Storage</summary>

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Method</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Bucket**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CreateBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creates a new bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deletes a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HeadBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Checks whether the bucket exists and whether the user has access permissions to it</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListBuckets`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Returns a list of buckets</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketLocation`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Returns the bucket region</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Object**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CopyObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creates a copy of an existing object (in the same or a different bucket)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deletes an object from a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteObjects`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deletes multiple objects with a single request</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Returns the object content</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HeadObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Returns the object metadata</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListObjects`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Returns up to 1000 objects. This is a legacy method, supported for compatibility</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListObjectsV2`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Returns up to 1000 objects. The current method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Adds an object to a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectRange`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Returns only the specified byte range of an object (range request)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`OptionsObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Processes a CORS preflight request (`OPTIONS` method) to an object. Returns permission headers</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Object lock**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectLegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Returns the current state of the indefinite (legal hold) lock for an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Returns information about the current temporary lock (retention) of an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectLegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Sets or removes the indefinite (legal hold) lock of an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectLockConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creates or modifies the default lock settings in a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Sets or updates the temporary lock (retention) for an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Access management (ACL)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectACL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Returns the object ACL (access control list)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectACL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Sets the object ACL</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Returns the bucket ACL</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Sets the bucket ACL</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Object lifecycle**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketLifecycleConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Returns the bucket lifecycle configuration</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketLifecycleConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creates or fully replaces the bucket lifecycle configuration</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketLifecycle`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deletes the bucket lifecycle configuration</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Multipart upload**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AbortMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Aborts an incomplete multipart upload and releases resources</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CompleteMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Completes a multipart upload by assembling the parts into the final object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CreateMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Initiates a multipart upload of an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListMultipartUploads`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Returns a list of current incomplete multipart uploads in the bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListParts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Returns a list of uploaded object parts</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`UploadPart`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Uploads an object part</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`UploadPartCopy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Uploads an object part by copying data from an existing object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Object ownership policies (ownership controls)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketOwnershipControls`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Sets or updates the rules that determine the owner of objects uploaded to the bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketOwnershipControls`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deletes the policies for managing object ownership in a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Object tagging**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Returns the tags assigned to an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Assigns or updates object tags</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deletes object tags</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Cross-domain requests (CORS)**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Returns the current CORS configuration of the bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Sets or replaces the bucket CORS configuration</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deletes the bucket CORS configuration</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Notifications**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GetBucketNotificationConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Returns the current notification configuration for the bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PutBucketNotificationConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Sets or updates the notification configuration</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeleteBucketNotificationConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deletes the bucket notification configuration</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>API methods unique to VK Object Storage</summary>

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Method</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CreatePrefixKey`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creates a user with prefix access keys for accessing objects with the specified prefix</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ListPrefixKeys`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Returns a list of users with prefix access keys</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DeletePrefixKey`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Deletes prefix access keys together with the user</p></td>
</tr>
</tbody>
</table>
</details>
