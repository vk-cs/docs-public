# Access policies (bucket policy) {params[number=1;position=prefix;anchor=s3-concepts-bucket-policy]}



<info>


This article was translated with the help of artificial intelligence.

</info>

_An access policy (bucket policy)_ is a way to manage access to the contents and settings of a [bucket](../../about#s3-concepts-about-bucket). Unlike an [access control list (ACL)](../s3-acl#s3-concepts-acl), an access policy provides a more predictable and flexible access model.

The joint use of an access policy and an ACL is governed by the bucket parameter `OwnershipControls`, which has two modes:
- `BucketOwnerEnforced` — only the access policy is used, the ACL is not used (disabled). The recommended way for flexible rights management in one place.
- `BucketOwnerPreferred` — access is first checked by the policy, then the ACL is checked. It can be used, for example, to maintain backward compatibility. Enabled by default.

Using `BucketOwnerPreferred` can cause conflicts between the access policy and the ACL. Where possible, it is recommended to [disable](../../../instructions/access-management/bucket-policy#s3-instructions-bucket-acl-enable-and-disable) the ACL in the bucket settings, after which the `OwnershipControls` mode will be changed to `BucketOwnerEnforced`.

Examples of using an access policy:

- managing access to objects within a bucket;
- controlling bucket access for external read or write;
- granting access permissions to individual users or projects;
- restricting access by IP addresses, path prefixes, or other conditions.

## Configuration {params[number=1.1;position=prefix;anchor=s3-concepts-bucket-policy-config]}

The access policy configuration is specified in JSON format, which contains one or more rules.

Structure of the JSON file:

```json
{
  "Version": "2012-10-17",
  "Id": "",
  "Statement": [
    {
      "Sid": "",
      "Action": [""],
      "Effect": "",
      "Principal": {
        "AWS":[""]
      },
      "Resource": [""],
      "Condition": {
        ...
      }
    },
  ...
  ]
}
```

Here:

- `Id` — a unique identifier (name) of the access policy.
- `Statement` — an array of access policy rules.
- `Sid` — a unique identifier (name) of the rule.
- `Action` — a string or an array of strings with the [actions](#s3-concepts-bucket-policy-actions) to which the rule applies.
- `Effect` — [allow or deny](#s3-concepts-bucket-policy-effect) for performing the action.
- `Principal` — a string or an array of strings with the [principals](#s3-concepts-bucket-policy-principal) (subjects) to which the rule applies.
- `Condition` — defines under which [conditions](#s3-concepts-bucket-policy-conditions) the rule is triggered.
- `Resource` — a string or an array of strings in the `arn:aws:s3:::<RESOURCE>` format specifying the [resource](#s3-concepts-bucket-policy-resources) for which the rule is set.

Detailed descriptions of the `Action`, `Effect`, `Principal`, `Condition`, and `Resource` parameters are provided below.

## Actions {params[number=1.2;position=prefix;anchor=s3-concepts-bucket-policy-actions]}

The `Action` parameter defines which actions with buckets and objects will be [allowed or denied](#s3-concepts-bucket-policy-effect).

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:AbortMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Abort a multipart upload and delete already uploaded parts</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:ListMultipartUploadParts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the parts of a multipart upload</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:ListBucketMultipartUploads`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the list of incomplete multipart uploads in a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request (download) the contents of an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectVersion`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request (download) the contents of a specific version of an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectAttributes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the extended attributes of an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectVersionAttributes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the extended attributes of a specific version of an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Upload or overwrite an object (with versioning enabled, create a new version)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:DeleteObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Delete an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:DeleteObjectVersion`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Delete a specific version of an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the ACL of an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectVersionAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the ACL of a specific version of an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutObjectAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Set or overwrite the ACL of an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutObjectVersionAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Set or overwrite the ACL of a specific version of an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the tags of an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Set or overwrite the tags of an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:DeleteObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Delete the tags of an object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectLegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Check the status of an object's indefinite (legal) hold</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutObjectLegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Set or remove an object's indefinite (legal) hold</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Get the status of an object's temporary retention</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutObjectRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Set or change an object's temporary retention</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:BypassGovernanceRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Bypass a temporary retention</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:ListBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the list of objects in a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:ListBucketVersions`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the list of object versions and delete markers</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the ACL of a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Set or overwrite the ACL of a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketPolicy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the access policy of a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketPolicy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Set or overwrite the access policy of a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:DeleteBucketPolicy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Delete the access policy of a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketPolicyStatus`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the bucket status indicating public access</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketOwnershipControls`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the access management configuration of a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketOwnershipControls`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Set or overwrite the access management configuration of a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketObjectLockConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the object lock configuration at the bucket level</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketObjectLockConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Set or overwrite the object lock configuration at the bucket level</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the CORS configuration of a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Set or overwrite the CORS configuration of a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketWebsite`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the static website configuration of a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketWebsite`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Set or overwrite the static website configuration of a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:DeleteBucketWebsite`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Delete the static website configuration from a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketNotification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the notification configuration</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketNotification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Set or overwrite the notification configuration</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketVersioning`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the versioning status of a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketVersioning`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Enable or suspend versioning of a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetEncryptionConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the encryption configuration of a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutEncryptionConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Set or overwrite the encryption configuration of a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetLifecycleConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request the lifecycle rules of a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutLifecycleConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Set or overwrite the lifecycle rules of a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketLocation`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Get the region of a bucket</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:DeleteBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Delete a bucket</p></td>
</tr>
</tbody>
</table>

## Allow and deny {params[number=1.3;position=prefix;anchor=s3-concepts-bucket-policy-effect]}

All [actions](#s3-concepts-bucket-policy-actions) can be allowed (`Allow`) or denied (`Deny`) both implicitly and explicitly.
- Implicit allow: set automatically by VK Object Storage and applied by default to all internal [principals](#s3-concepts-bucket-policy-principal).
- Implicit deny: set automatically by VK Object Storage and applied by default to all external [principals](#s3-concepts-bucket-policy-principal).
- Explicit allow: [set](../../../instructions/access-management/bucket-policy#s3-instructions-bucket-acl-enable-and-disable) by the user using access policies via the `Effect` parameter:

    ```json
    ...
    "Effect": "Allow"
    ...
    ```

- Explicit deny: [set](../../../instructions/access-management/bucket-policy#s3-concepts-bucket-policy-principal) by the user using access policies via the `Effect` parameter:

    ```json
    ...
    "Effect": "Deny"
    ...
    ```

Accordingly:

- internal principals are allowed all actions by default (implicit allow), and access is restricted by explicit denies (explicit deny);
- external principals: all actions are denied by default (implicit deny), and access is expanded through explicit allows (explicit allow).

## Principals {params[number=1.4;position=prefix;anchor=s3-concepts-bucket-policy-principal]}

  <info>

  

  VK Object Storage does not support identifying a principal by [Canonical User ID](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html#principal-federated-web-identity), nor a principal as part of a [federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html#principal-federated-web-identity).

  

  </info>

The `Principal` parameter defines who exactly is allowed or denied the actions. Several principal options are supported.

- Public access without authentication (anonymous). For example, for publishing static websites.

  <warn>

  
  It is not recommended to [allow](#s3-concepts-bucket-policy-effect) anonymous access without authentication unless necessary. Public publishing involves certain risks: data loss, unwanted uploads to storage, and unplanned configuration changes.
  

  </warn>

  ```json
  ...
  "Principal": "*"
  ...
  ```
  
- Project-based access — the policy applies to the users and service accounts of the VK Cloud project.

  ```json
  ...
  "Principal": {
      "AWS": "<PROJECT_ID>"
  }
  ...
  ```

  Here `<PROJECT_ID>` is the identifier of the project to which the policy should be applied. It can point to your own project or to another VK Cloud project.

- Granting access to a specific VK Object Storage account.

  ```json
  ...
  "Principal": {
      "AWS": "arn:aws:iam::<PROJECT_ID>:user/<S3_ACCOUNT>"
  }
  ...
  ```

  Here:
  
    - `<PROJECT_ID>` — the identifier of the project to which the policy should be applied. It can point to your own project or to another VK Cloud project.
    - `<S3_ACCOUNT>` — the name of the VK Object Storage account.

- Access for applications or services using a service account.

  ```json
  ...
  "Principal": {
      "AWS": "arn:aws:iam::<PROJECT_ID>:user/serviceusers-<SERVICE_USER>"
  }
  ...
  ```

  Here:
  
    - `<PROJECT_ID>` — the identifier of the project to which the policy should be applied. It can point to your own project or to another VK Cloud project.
    - `<SERVICE_USER>` — the name of the VK Cloud service user for VK Object Storage.

- VK Object Storage prefix key:

  ```json
  ...
  "Principal": {
      "AWS": "arn:aws:iam::<PROJECT_ID>:user/<PREFIX_KEY>"
  }
  ...
  ```

  Here:
  
    - `<PROJECT_ID>` — the identifier of the project to which the policy should be applied. Only prefix keys bound to one of the buckets in the project are supported.
    - `<PREFIX_KEY>` — the name of the VK Object Storage prefix key.

## Conditions {params[number=1.5;position=prefix;anchor=s3-concepts-bucket-policy-conditions]}

The `Condition` parameter defines under which conditions the rule will be triggered. It is specified using two parameters: an [operator](#s3-concepts-bucket-policy-conditions-operator) and a [key](#s3-concepts-bucket-policy-conditions-keys).

### Operators {params[number=1.5.1;position=prefix;anchor=s3-concepts-bucket-policy-conditions-operator]}

It is specified inside the `Condition` block and defines how the values will be checked.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 83.3334%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`StringEquals`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Check for an exact match of the string value of the condition key against the specified value (or one of the values in the list)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`StringNotEquals`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Check for the absence of an exact match of the string value of the condition key against the specified value (or none of the values in the list)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NumericEquals`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Check for an exact match of the numeric value of the condition key against the specified number (or one of the numbers in the list)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NumericLessThan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">True if the numeric value of the condition key is less than the specified number</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DateEquals`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">True if the date and time value equals the specified value in [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) format</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`IpAddress`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">True if the IP address of the request source falls within the specified IPv4 or IPv6 CIDR range</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NotIpAddress`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">True if the IP address of the request source does not fall within the specified IPv4 or IPv6 CIDR range</p></td>
</tr>
</tbody>
</table>

### Keys {params[number=1.5.2;position=prefix;anchor=s3-concepts-bucket-policy-conditions-keys]}

It is specified inside the [operator](#s3-concepts-bucket-policy-conditions-operator) in key/value format.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 36.3636%;">
<col style="width: 63.6364%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3:object-lock-legal-hold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The status of an object's indefinite (legal) hold. Allows or denies operations depending on whether the legal hold is enabled. Possible values: `ON`, `OFF`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3:object-lock-mode`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The temporary retention mode of an object. Used to control operations depending on the retention mode. Possible values: `GOVERNANCE`, `COMPLIANCE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3:object-lock-remaining-retention-days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of days remaining until the object's temporary retention expires. Used to control operations depending on the number of remaining retention days. Numeric values of 0 or greater are supported</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3:object-lock-retain-until-date`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The date and time until which the object is retained, in [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) format. Used to control operations depending on the retention end date</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`aws:SourceIp`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The IP address of the client from which the request came. Used to restrict access by IPv4 or IPv6 CIDR ranges</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3:x-amz-server-side-encryption`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The encryption algorithm. Used to restrict uploading to the storage without [SSE-S3](../../encryption#s3-concepts-encryption-process-sse-s3) encryption. Possible value: `AES256`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3:x-amz-server-side-encryption-customer-algorithm`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The encryption algorithm. Used to restrict uploading to the storage without [SSE-C](../../encryption#s3-concepts-encryption-process-sse-c) encryption. Possible value: `AES256`</p></td>
</tr>
</tbody>
</table>

## Resources {params[number=1.6;position=prefix;anchor=s3-concepts-bucket-policy-resources]}

The `Resource` parameter can contain:
- a string pointing to a bucket:

  ```json
  "Resource": "arn:aws:s3:::<BUCKET_NAME>"
  ```

- a string pointing to an object:

  ```json
  "Resource": "arn:aws:s3:::<BUCKET_NAME>/<OBJECT_KEY>"
  ```

- a string with a `*` (wildcard) mask pointing to objects with a specific object key prefix:

  ```json
  "Resource": "arn:aws:s3:::<BUCKET_NAME>/<PART_OF_OBJECT_KEY>/*"
  ```

  or

  ```json
  "Resource": "arn:aws:s3:::<BUCKET_NAME>/<PART_OF_OBJECT_KEY>*"
  ```

- a string with a `*` (wildcard) mask pointing to objects with a specific object key suffix:

  ```json
  "Resource": "arn:aws:s3:::<BUCKET_NAME>/*<PART_OF_OBJECT_KEY>"
  ```

- an array of strings with several resources:

  ```json
  "Resource": [
    "arn:aws:s3:::<BUCKET_NAME>",
    "arn:aws:s3:::<BUCKET_NAME>/<OBJECT_KEY>"
  ]
  ```

  In this case, actions for buckets will be applied only to buckets, and actions for objects — only to objects.

## Configuration examples {params[number=1.7;position=prefix;anchor=s3-concepts-bucket-policy-examples]}

- Allow anonymous users (external [principals](#s3-concepts-bucket-policy-effect)) to download objects only from the specified IP address range:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AllowGetOnlyFromCIDR",
        "Effect": "Allow",
        "Principal": "*",
        "Action": "s3:GetObject",
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "IpAddress": {
            "aws:SourceIp": ["203.0.113.0/24", "198.51.100.0/24"]
          }
        }
      }
    ]
  }
  ```

- Deny a specific user (an internal [principal](#s3-concepts-bucket-policy-effect)) to download objects from the specified IP address:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyGetFromSingleIP",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-b"
        },
        "Action": "s3:GetObject",
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "IpAddress": {
            "aws:SourceIp": "198.51.100.10/32"
          }
        }
      }
    ]
  }
  ```

- Grant some users (external [principals](#s3-concepts-bucket-policy-effect) from another project `mcs9876543210`) full access to objects with a specific prefix:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "UserAFullAccessToFolderA",
        "Effect": "Allow",
        "Principal": {
          "AWS": "arn:aws:iam::mcs9876543210:user/user-external-a"
        },
        "Action": [
          "s3:GetObject",
          "s3:GetObjectAttributes",
          "s3:PutObject",
          "s3:DeleteObject",
          "s3:GetObjectTagging",
          "s3:PutObjectTagging",
          "s3:DeleteObjectTagging",
          "s3:GetObjectAcl",
          "s3:PutObjectAcl",
          "s3:AbortMultipartUpload",
          "s3:ListMultipartUploadParts"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/folder-a/*"]
      },
      {
        "Sid": "UserBFullAccessToFolderB",
        "Effect": "Allow",
        "Principal": {
          "AWS": "arn:aws:iam::mcs9876543210:user/user-external-b"
        },
        "Action": [
          "s3:GetObject",
          "s3:GetObjectAttributes",
          "s3:PutObject",
          "s3:DeleteObject",
          "s3:GetObjectTagging",
          "s3:PutObjectTagging",
          "s3:DeleteObjectTagging",
          "s3:GetObjectAcl",
          "s3:PutObjectAcl",
          "s3:AbortMultipartUpload",
          "s3:ListMultipartUploadParts"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/folder-b/*"]
      }
    ]
  }
  ```

- Grant users or service accounts (external [principals](#s3-concepts-bucket-policy-effect) from another project `mcs9876543210`) full access to objects with a specific prefix:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "ProjectFullAccessToSharedFolder",
        "Effect": "Allow",
        "Principal": {
          "AWS": "mcs9876543210"
        },
        "Action": [
          "s3:GetObject",
          "s3:GetObjectAttributes",
          "s3:PutObject",
          "s3:DeleteObject",
          "s3:GetObjectTagging",
          "s3:PutObjectTagging",
          "s3:DeleteObjectTagging",
          "s3:GetObjectAcl",
          "s3:PutObjectAcl",
          "s3:AbortMultipartUpload",
          "s3:ListMultipartUploadParts"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/shared/*"]
      }
    ]
  }
  ```

- Allow users or service accounts (external [principals](#s3-concepts-bucket-policy-effect) from another project `mcs9876543210`) to write objects only from specific IP addresses:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AllowPutOnlyFromCIDR",
        "Effect": "Allow",
        "Principal": {
          "AWS": "mcs9876543210"
        },
        "Action": "s3:PutObject",
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "IpAddress": {
            "aws:SourceIp": ["203.0.113.0/24"]
          }
        }
      }
    ]
  }
  ```

- Deny a specific user (an internal [principal](#s3-concepts-bucket-policy-effect)) to download any objects and prevent bypassing this denial:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyDownloadObjectAndVersions",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-b"
        },
        "Action": [
          "s3:GetObject",
          "s3:GetObjectVersion"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/*"]
      },
  
      {
        "Sid": "DenyBypassPrevention",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-b"
        },
        "Action": [
          "s3:PutBucketPolicy",
          "s3:DeleteBucketPolicy"
        ],
        "Resource": ["arn:aws:s3:::my-bucket"]
      }
    ]
  }
  ```

- Deny a specific user (an internal [principal](#s3-concepts-bucket-policy-effect)) to delete any objects and prevent bypassing this denial:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyDeleteObjectAndVersions",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:DeleteObject",
          "s3:DeleteObjectVersion"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/*"]
      },
      
      {
        "Sid": "DenyBypassPreventionObject",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:PutObject"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/*"]
      },

      {
        "Sid": "DenyBypassPreventionBucket",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:PutLifecycleConfiguration",
          "s3:PutBucketPolicy",
          "s3:DeleteBucketPolicy",
          "s3:PutBucketVersioning" 
        ],
        "Resource": ["arn:aws:s3:::my-bucket"]
      }
    ]
  }
  ```

- Allow a specific user (an external [principal](#s3-concepts-bucket-policy-effect) from another project `mcs9876543210`) to set or change the object lock retention period, provided the requested period does not exceed 10 days:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AllowShortRetention",
        "Effect": "Allow",
        "Principal": {
          "AWS": "arn:aws:iam::mcs9876543210:user/user-external-a"
        },
        "Action": [
          "s3:PutObjectRetention"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "NumericLessThan": {
            "s3:object-lock-remaining-retention-days": 11
          }
        }
      }
    ]
  }
  ```

- Completely deny a user (an internal [principal](#s3-concepts-bucket-policy-effect)) access to the bucket:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "ExplicitDenyInternalUser",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": "s3:*",
        "Resource": [
          "arn:aws:s3:::my-bucket",
          "arn:aws:s3:::my-bucket/*"
        ]
      }
    ]
  }
  ```

- Allow a user (an external [principal](#s3-concepts-bucket-policy-effect) from another project `mcs9876543210`) to only view the list of versions (history) of the bucket itself:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AllowExternalUserListBucket",
        "Effect": "Allow",
        "Principal": {
          "AWS": "arn:aws:iam::mcs9876543210:user/user-external-a"
        },
        "Action": [
          "s3:ListBucket",
          "s3:ListBucketVersions",
        ],
        "Resource": ["arn:aws:s3:::my-bucket"]
      }
    ]
  }
  ```

- Set a set of rules for a specific bucket, object, or prefix for external and internal [principals](#s3-concepts-bucket-policy-effect):

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "Allow list-object to anonymous users",
        "Effect": "Allow",
        "Principal": "*",
        "Action": "s3:ListBucket",
        "Resource": ["arn:aws:s3:::my-bucket"]
      },
      {
        "Sid": "Deny viewing, editing, and deleting the object my-object-1 to the internal user user-internal-a",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:GetObject",
          "s3:GetObjectVersion",
          "s3:PutObject",
          "s3:DeleteObject",
          "s3:DeleteObjectVersion"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/my-object-1"]
      },
      {
        "Sid": "Deny changing the bucket and its objects lifecycle rules to the internal user user-internal-a",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:PutLifecycleConfiguration"
        ],
        "Resource": ["arn:aws:s3:::my-bucket"]
      },
      {
        "Sid": "Deny changing and deleting the my-bucket bucket policy to the internal user user-internal-a",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:PutBucketPolicy",
          "s3:DeleteBucketPolicy"
        ],
        "Resource": ["arn:aws:s3:::my-bucket"]
      },
      {
        "Sid": "Allow list-bucket for get-object of objects only with the 'directory' prefix to external users from another project mcs9876543210",
        "Effect": "Allow",
        "Principal": {
            "AWS": "mcs9876543210"
        },
        "Action": [
          "s3:ListBucket"
        ],
        "Resource": ["arn:aws:s3:::my-bucket"]
      },
      {
        "Sid": "Allow get-object of objects only with the 'directory' prefix to external users from another project mcs9876543210",
        "Effect": "Allow",
        "Principal": {
            "AWS": "mcs9876543210"
        },
        "Action": [
          "s3:GetObject"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/directory/*"]
      }     
    ]
  }
  ```

- Deny a specific user (an internal [principal](#s3-concepts-bucket-policy-effect)) to change the indefinite object lock, if it is enabled:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyPutLegalHold",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:PutObjectLegalHold"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "StringEquals": {
            "s3:object-lock-legal-hold": "ON"
          }
        }
      }
    ]
  }
  ```

- Deny a specific user (an internal [principal](#s3-concepts-bucket-policy-effect)) to change the temporary object lock, where the `GOVERNANCE` mode is set:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyPutObjectRetention",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:PutObjectRetention",
          "s3:BypassGovernanceRetention"
        ],
        "Resource": ["arn:aws:s3:::test-bucket-1/*"],
        "Condition": {
          "StringEquals": {
            "s3:object-lock-mode": "COMPLIANCE"
          }
        }
      }
    ]
  }
  ```

- Allow users (external [principals](#s3-concepts-bucket-policy-effect) from another project `mcs9876543210`) to set the object retention period, provided the requested date is `2026-09-17`:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "ExplicitAllowForExternalPrincipals",
        "Effect": "Allow",
        "Principal": {
          "AWS": "mcs9876543210" 
        },
        "Action": [
          "s3:PutObjectRetention",
          "s3:BypassGovernanceRetention"
        ],
        "Resource": ["arn:aws:s3:::test-bucket-1/*"],
        "Condition": {
          "DateEquals": {
            "s3:object-lock-retain-until-date": "2026-09-17T00:00:00Z"
          }
        }
      }
    ]
  }
  ```

- Prohibit uploading objects without SSE-S3 encryption:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyUnencryptedUploads",
        "Effect": "Deny",
        "Principal": "*",
        "Action": "s3:PutObject",
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "StringNotEquals": {
            "s3:x-amz-server-side-encryption": "AES256"
          }
        }
      }
    ]
  }
  ```

- Prohibit uploading objects without SSE-C encryption:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyUploadsWithoutSSEC",
        "Effect": "Deny",
        "Principal": "*",
        "Action": "s3:PutObject",
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "StringNotEquals": {
            "s3:x-amz-server-side-encryption-customer-algorithm": "AES256"
          }
        }
      }
    ]
  }
  ```
