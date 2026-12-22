# Access control (ACL) {params[number=1;position=prefix;anchor=s3-concepts-acl]}



<info>


This article was translated with the help of artificial intelligence.

</info>

ACL (Access Control List) in the VK Object Storage service defines which storage accounts or groups are granted access to a bucket or object. Each bucket or object has its own ACL, which can contain up to 100 entries. Each entry specifies the [grantee](#s3-concepts-acl-permittees) and the type of [permission](#s3-concepts-acl-permissions) granted to it. When a request to a bucket or object is received, VK Object Storage checks the corresponding ACLs to verify whether the requester has the required permissions.

The VK Object Storage service supports a set of [pre-defined ACLs](#s3-concepts-acl-pre-set) — ready-made lists of grantees and the permissions assigned to them. When creating a bucket, VK Object Storage applies the `private` pre-defined ACL by default. This ACL grants the bucket owner full control over the bucket and denies access to all other users.

An object ACL can be assigned:

- When uploading a new object to a bucket via the management console, you select one of the [pre-defined ACLs](#s3-concepts-acl-pre-set) for it.
- When uploading via the API, you can specify the object ACL in the request body or headers.

If no ACL is specified, the `private` pre-defined ACL with maximally restricted access will be assigned to the new bucket or object: when creating a bucket, only the bucket owner will get access; when adding an object, only the object owner will get access.

The ACL for a bucket or object can be changed later. The ACL of a bucket and the ACL of an object inside it may differ.

ACL parameters can be [passed](../../../instructions/access-management/acl#s3-instructions-acl) via [configuration](../../../api/acl#api-spec-s3-acl-request-body) in the following formats:

- XML, when sending a request via the API;
- JSON, if AWS CLI is used.

## Grantees {params[number=1.1;position=prefix;anchor=s3-concepts-acl-permittees]}

Access to buckets and objects can be granted to the following categories of grantees:

- A project VK Cloud.
- Pre-defined metagroups:

    - `AuthenticatedUsers` — all VK Object Storage accounts in any VK Cloud project.
    - `AllUsers` — any anonymous user, including those who are not VK Object Storage or VK Cloud users.

<warn>


Use metagroups only when necessary.

Once you grant access to a bucket and its objects to an unrestricted group of people, you will not be able to control operations with these resources, including paid ones. Payment for bucket operations is borne by its owner.

</warn>

## Permissions {params[number=1.2;position=prefix;anchor=s3-concepts-acl-permissions]}


In the table below are the types of permissions that VK Object Storage supports in ACLs. For each permission, the rights it grants and the operations it allows are shown for when it is granted on a bucket and on an object.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 42.8571%;">
<col style="width: 42.8572%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">ACL permission</th>
<th class="tableblock halign-left valign-top">Granted on a bucket</th>
<th class="tableblock halign-left valign-top">Granted on an object</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`READ`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Lists the objects in the bucket

HeadBucket, ListMultiparts, ListObjects, ListParts</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Reads the object's content and metadata

GetObject, HeadObject</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`WRITE`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creates, overwrites, and deletes any object in the bucket

AbortMultipartUpload, CompleteMultipartUpload, InitiateMultipartUpload, UploadPart, PutObject, DeleteObject</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Not applicable</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`READ_ACP`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Reads the bucket's ACL

GetBucketAcl</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Reads the object's ACL

GetObjectAcl</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`WRITE_ACP`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Sets the ACL for the bucket

PutBucketAcl</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Sets the ACL for the object

PutObjectAcl</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`FULL_CONTROL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">All rights within the bucket permissions: `READ`, `WRITE`, `READ_ACP`, and `WRITE_ACP`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">All rights within the object permissions: `READ`, `READ_ACP`, and `WRITE_ACP`</p></td>
</tr>
</tbody>
</table>


Information about the operations listed in the table can be found in the [section describing the VK Object Storage API](../../../api#s3-api).

## Pre-defined ACLs {params[number=1.3;position=prefix;anchor=s3-concepts-acl-pre-set]}

VK Object Storage provides pre-configured access control lists — pre-defined ACLs. These lists can be used in API requests for access to a bucket, object, or their current ACLs.

A pre-defined ACL is specified in a request using the `x-amz-acl` HTTP header. Only one pre-defined ACL can be specified. When VK Object Storage receives a request containing a pre-defined ACL, it adds the pre-configured permissions to the ACL of the corresponding bucket or object.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 14.2857%;">
<col style="width: 57.1429%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Pre-defined ACL</th>
<th class="tableblock halign-left valign-top">Scope</th>
<th class="tableblock halign-left valign-top">Pre-configured permissions</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`private`

(default)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Bucket and object</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The owner has full rights (`FULL_CONTROL`). Other users have no access rights</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`public-read`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Bucket and object</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The owner has full rights (`FULL_CONTROL`). The `AllUsers` metagroup has read access (`READ`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`authenticated-read`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Bucket and object</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The owner has full rights (`FULL_CONTROL`). The `AuthenticatedUsers` metagroup has read rights (`READ`)

If this pre-defined ACL is specified when creating a bucket, VK Object Storage will ignore it</p></td>
</tr>
</tbody>
</table>