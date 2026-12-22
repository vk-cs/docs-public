# Object lifecycle {params[number=1;position=prefix;anchor=s3-concepts-lifecycle]}



<info>


This article was translated with the help of artificial intelligence.

</info>

VK Object Storage allows you to configure the lifecycle of objects in a bucket. Lifecycle is the automated deletion of objects or their [versions](../versioning#s3-concepts-versioning) from a bucket according to specified rules.

Rules are set at the level of a single bucket. It is not possible to configure the lifecycle for a group of buckets or for a project.

In the management console, lifecycle rules can be [managed](../../instructions/manage-lifecycle#s3-instructions-manage-lifecycle) only one at a time. Adding, deleting, and modifying multiple rules at once is possible via:

- [AWS CLI](../../connect/s3-cli#s3-connect-cli) using a lifecycle [JSON configuration](#s3-concepts-lifecycle-config).  
- [API](../../api/lifecycle#s3-api-lifecycle) using an XML configuration.

Features of creating lifecycle rules:

- The configuration must contain at least one rule.
- The rule name (the `ID` parameter) is a unique identifier consisting only of digits, Latin letters, and the `_`, `.`, and `-` characters.
- Each lifecycle rule includes:

  - A filter (the `Filter` parameter) to select objects covered by the rule. It may contain one or two types of filtering:

    - By object [key](../about#s3-concepts-about-object-key) prefix (the `Prefix` parameter). Prefix examples: `image`, `image/`, `image/photo`.

      A single rule can contain only one prefix. To filter objects by multiple prefixes, you need to create a separate rule for each prefix.

    - By object [tags](../features#s3-concepts-features-tagging) (the `Tag` or `Tags` parameter).

  - Object lifetime (the `Expiration` parameter). It defines the number of days after which the object will be deleted.

- To reduce storage costs, it is recommended to abort incomplete multipart uploads using the `AbortIncompleteMultipartUpload` parameter. It defines the number of days after the multipart upload initialization, upon expiration of which the incomplete upload will be aborted and the uploaded parts will be deleted.

- After a rule is added, it is automatically applied to the corresponding objects or object versions in the bucket.

    Afterwards, objects are deleted in the background: first, upon expiration of their lifetime, they become unavailable, and then they are deleted in queue order within the next 24 hours.

Limitations:

- Each bucket can have no more than 50 rules.
- When creating rules via the API, the size of the XML file with rules must not exceed 512 KB.

Lifecycle rules operate asynchronously in the background and do not affect the performance of the VK Object Storage service.

## Lifecycle rule configuration {params[number=1.1;position=prefix;anchor=s3-concepts-lifecycle-config]}

- `ID` — a unique rule identifier.
- `Status` — the rule status. Possible values:

For a JSON configuration, all rules are specified as a `Rules` array containing elements `Rules[i]` of the `object` format.

<warn>



Before using the templates for [setting](../../instructions/manage-lifecycle#s3-instructions-manage-lifecycle) the configuration, you must:

- in the `Expiration` block, from the `Days` and `ExpiredObjectDeleteMarker` elements, keep only one and delete the rest;
- delete all comments `// <COMMENT_TEXT>`;
- fill in the fields with the required values;
- delete the `NoncurrentVersionExpiration` configuration element if the bucket has no versioning.

Otherwise, the AWS CLI command may fail.

</warn>

<details>
<summary>JSON configuration template with a prefix and multiple tags</summary>


```json
{
  "Rules": [
    {
      "ID": "Object expiration rule",
      "Status": "Enabled",
      "Expiration": {
        "Days": 1,                                       // Specified instead of ExpiredObjectDeleteMarker
        "ExpiredObjectDeleteMarker": true                // Specified instead of Days (only for versioned buckets)
      },
      "ID": "string",
      "Status": "Enabled",
      "Filter": {
        "And": {
          "Prefix": "string",
          "Tags": [
            { "Key": "tagKey1", "Value": "tagValue1" },
            { "Key": "tagKey2", "Value": "tagValue2" },
            { "Key": "tagKey3", "Value": "tagValue3" }
          ]
        }
      },
      "NoncurrentVersionExpiration": {                   // Only for versioned buckets
        "NoncurrentDays": 30,
        "NewerNoncurrentVersions": 50
      },
      "AbortIncompleteMultipartUpload": {                // Aborting incomplete multipart uploads
        "DaysAfterInitiation": 7
      }
    }
  ]
}
```

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Expiration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The object lifetime. Depending on the current version of the object, the [versioning status](../versioning#s3-concepts-versioning-status) and the presence of a [delete marker](../versioning#s3-concepts-versioning-delete-marker), one of the actions will be applied to the object after this period expires.

For a bucket with versioning disabled, the object is deleted permanently.

For a bucket with versioning enabled:

- The current version is not a delete marker — a delete marker is created and becomes the current version.
- The current version is a delete marker — nothing happens. However, if there are no other versions and `ExpiredObjectDeleteMarker` is used instead of `Days`, the delete marker will be removed.

For a bucket with versioning suspended:

- `null` is the only version: the `null` version will be deleted.
- There are multiple versions and the current one is `null`: the `null` version will be deleted. If other versions of the object remain after deleting the `null` version, a delete marker with the `null` version will be created.
- There are multiple versions and the current one is not `null`: only a delete marker with the `null` version will be created.
- The current version is a delete marker — nothing happens. However, if there are no other versions and `ExpiredObjectDeleteMarker` is used instead of `Days`, the delete marker will be removed.

Specified using the `Days` or `ExpiredObjectDeleteMarker` configuration elements.

Format: `object`.

Full path: `Rules[i]` → `Expiration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of days after upload to the bucket.

Incompatible with the `Rules[i]` → `Expiration` → `ExpiredObjectDeleteMarker` configuration element.

Format: `integer`.

Full path: `Rules[i]` → `Expiration` → `Days`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ExpiredObjectDeleteMarker`

(only for versioned buckets)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An option that determines whether to remove the object delete marker from the bucket when no other versions of this object remain.

Format: `boolean` with the value `true`.

Full path: `Rules[i]` → `Expiration` → `ExpiredObjectDeleteMarker`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A unique rule identifier.

Format: `string`.

Full path: `Rules[i]` → `ID`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The rule status.

Format: `string`.

Possible values:

- `Enabled` — the rule is applied;
- `Disabled` — the rule is not applied.

Full path: `Rules[i]` → `Status`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Filter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A filter for the objects to which the rule applies.

Format: `object`.

Full path: `Rules[i]` → `Filter`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`And`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A configuration element that is used when both prefix-based and multiple tag-based filtering are applied in a single rule.

Format: `object`.

Full path: `Rules[i]` → `Filter` → `And`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Prefix`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The prefix of the [object key](../about#s3-concepts-about-object-key)

Format: `string`.

Full path: `Rules[i]` → `Filter` → `And` → `Prefix`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Tags`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The object [tags](../features#s3-concepts-features-tagging) as an array. Each element of the `Tags[i]` array has the `object` format and contains the `Key`/`Value` key-value pairs.

Format: `array`.

Full path: `Rules[i]` → `Filter` → `And` → `Tags`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The [tag](../features#s3-concepts-features-tagging) key.

Format: `string`.

Full path: `Rules[i]` → `Filter` → `And` → `Tags[i]` → `Key`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Value`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The [tag](../features#s3-concepts-features-tagging) value.

Format: `string`.

Full path: `Rules[i]` → `Filter` → `And` → `Tags[i]` → `Value`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NoncurrentVersionExpiration`

(only for versioned buckets)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Conditions for deleting noncurrent versions of an object.

Format: `object`.

Full path: `Rules[i]` → `NoncurrentVersionExpiration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NoncurrentDays`

(only for versioned buckets)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of days a noncurrent version of an object is stored, after which this version is deleted.

If used together with `NewerNoncurrentVersions`, the noncurrent version will be deleted only when both limits are reached.

Format: `integer`.

Full path: `Rules[i]` → `NoncurrentVersionExpiration` → `NoncurrentDays`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NewerNoncurrentVersions`

(only for versioned buckets)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of stored noncurrent versions of an object. When the specified limit is reached, older versions of the object will be deleted automatically.

If used together with `NoncurrentDays`, the noncurrent version will be deleted only when both limits are reached.

Format: `integer`, but no more than 100.

Full path: `Rules[i]` → `NoncurrentVersionExpiration` → `NewerNoncurrentVersions`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AbortIncompleteMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Conditions for aborting incomplete multipart uploads.

- If a multipart upload is not completed within the number of days after initiation specified in `DaysAfterInitiation`, VK Object Storage aborts the multipart upload and deletes all uploaded parts associated with it.
- If the multipart upload is completed within the specified number of days, no actions under this rule are performed.

The rule applies to all incomplete uploads, including existing ones. `AbortIncompleteMultipartUpload` does not delete objects, only incomplete parts of an uploaded object.

Format: `object`.

Full path: `Rules[i]` → `AbortIncompleteMultipartUpload`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DaysAfterInitiation`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of days after multipart upload initiation, after which the incomplete upload is aborted.

Format: `integer`.

Full path: `Rules[i]` → `AbortIncompleteMultipartUpload` → `DaysAfterInitiation`</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>JSON configuration template with prefixes only</summary>


```json
{
  "Rules": [
    {
      "Expiration": {
        "Days": 30,                              // Specified instead of ExpiredObjectDeleteMarker
        "ExpiredObjectDeleteMarker": true        // Specified instead of Days (only for versioned buckets)
      },
      "ID": "string",
      "Status": "Enabled",
      "Filter": {
        "Prefix": "string"
      },
      "NoncurrentVersionExpiration": {           // Only for versioned buckets
        "NoncurrentDays": 30,
        "NewerNoncurrentVersions": 50
      },
      "AbortIncompleteMultipartUpload": {        // Aborting incomplete multipart uploads
        "DaysAfterInitiation": 7
      }
    }
  ]
}
```

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Expiration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The object lifetime. Depending on the current version of the object, the [versioning status](../versioning#s3-concepts-versioning-status) and the presence of a [delete marker](../versioning#s3-concepts-versioning-delete-marker), one of the actions will be applied to the object after this period expires.

For a bucket with versioning disabled, the object is deleted permanently.

For a bucket with versioning enabled:

- The current version is not a delete marker — a delete marker is created and becomes the current version.
- The current version is a delete marker — nothing happens. However, if there are no other versions and `ExpiredObjectDeleteMarker` is used instead of `Days`, the delete marker will be removed.

For a bucket with versioning suspended:

- `null` is the only version: the `null` version will be deleted.
- There are multiple versions and the current one is `null`: the `null` version will be deleted. If other versions of the object remain after deleting the `null` version, a delete marker with the `null` version will be created.
- There are multiple versions and the current one is not `null`: only a delete marker with the `null` version will be created.
- The current version is a delete marker — nothing happens. However, if there are no other versions and `ExpiredObjectDeleteMarker` is used instead of `Days`, the delete marker will be removed.

Specified using the `Days` or `ExpiredObjectDeleteMarker` configuration elements.

Format: `object`.

Full path: `Rules[i]` → `Expiration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of days after upload to the bucket.

Incompatible with the `Rules[i]` → `Expiration` → `ExpiredObjectDeleteMarker` configuration element.

Format: `integer`.

Full path: `Rules[i]` → `Expiration` → `Days`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ExpiredObjectDeleteMarker`

(only for versioned buckets)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An option that determines whether to remove the object delete marker from the bucket when no other versions of this object remain.

Format: `boolean` with the value `true`.

Full path: `Rules[i]` → `Expiration` → `ExpiredObjectDeleteMarker`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A unique rule identifier.

Format: `string`.

Full path: `Rules[i]` → `ID`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The rule status.

Format: `string`.

Possible values:

- `Enabled` — the rule is applied;
- `Disabled` — the rule is not applied.

Full path: `Rules[i]` → `Status`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Filter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A filter for the objects to which the rule applies.

Format: `object`.

Full path: `Rules[i]` → `Filter`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Prefix`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The prefix of the [object key](../about#s3-concepts-about-object-key)

Format: `string`.

Full path: `Rules[i]` → `Filter` → `Prefix`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NoncurrentVersionExpiration`

(only for versioned buckets)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Conditions for deleting noncurrent versions of an object.

Format: `object`.

Full path: `Rules[i]` → `NoncurrentVersionExpiration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NoncurrentDays`

(only for versioned buckets)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of days a noncurrent version of an object is stored, after which this version is deleted.

If used together with `NewerNoncurrentVersions`, the noncurrent version will be deleted only when both limits are reached.

Format: `integer`.

Full path: `Rules[i]` → `NoncurrentVersionExpiration` → `NoncurrentDays`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NewerNoncurrentVersions`

(only for versioned buckets)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of stored noncurrent versions of an object. When the specified limit is reached, older versions of the object will be deleted automatically.

If used together with `NoncurrentDays`, the noncurrent version will be deleted only when both limits are reached.

Format: `integer`, but no more than 100.

Full path: `Rules[i]` → `NoncurrentVersionExpiration` → `NewerNoncurrentVersions`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AbortIncompleteMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Conditions for aborting incomplete multipart uploads.

- If a multipart upload is not completed within the number of days after initiation specified in `DaysAfterInitiation`, VK Object Storage aborts the multipart upload and deletes all uploaded parts associated with it.
- If the multipart upload is completed within the specified number of days, no actions under this rule are performed.

The rule applies to all incomplete uploads, including existing ones. `AbortIncompleteMultipartUpload` does not delete objects, only incomplete parts of an uploaded object.

Format: `object`.

Full path: `Rules[i]` → `AbortIncompleteMultipartUpload`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DaysAfterInitiation`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of days after multipart upload initiation, after which the incomplete upload is aborted.

Format: `integer`.

Full path: `Rules[i]` → `AbortIncompleteMultipartUpload` → `DaysAfterInitiation`</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>JSON configuration template with a single tag only</summary>


```json
{
  "Rules": [
    {
      "Expiration": {
        "Days": 30,                              // Specified instead of ExpiredObjectDeleteMarker
        "ExpiredObjectDeleteMarker": true        // Specified instead of Days (only for versioned buckets)
      },
      "ID": "string",
      "Status": "Enabled",
      "Filter": {
        "Tag": { "Key": "env", "Value": "prod" }
      },
      "NoncurrentVersionExpiration": {           // Only for versioned buckets
        "NoncurrentDays": 30,
        "NewerNoncurrentVersions": 50
      },
      "AbortIncompleteMultipartUpload": {        // Aborting incomplete multipart uploads
        "DaysAfterInitiation": 7
      }
    }
  ]
}
```
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Expiration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The object lifetime. Depending on the current version of the object, the [versioning status](../versioning#s3-concepts-versioning-status) and the presence of a [delete marker](../versioning#s3-concepts-versioning-delete-marker), one of the actions will be applied to the object after this period expires.

For a bucket with versioning disabled, the object is deleted permanently.

For a bucket with versioning enabled:

- The current version is not a delete marker — a delete marker is created and becomes the current version.
- The current version is a delete marker — nothing happens. However, if there are no other versions and `ExpiredObjectDeleteMarker` is used instead of `Days`, the delete marker will be removed.

For a bucket with versioning suspended:

- `null` is the only version: the `null` version will be deleted.
- There are multiple versions and the current one is `null`: the `null` version will be deleted. If other versions of the object remain after deleting the `null` version, a delete marker with the `null` version will be created.
- There are multiple versions and the current one is not `null`: only a delete marker with the `null` version will be created.
- The current version is a delete marker — nothing happens. However, if there are no other versions and `ExpiredObjectDeleteMarker` is used instead of `Days`, the delete marker will be removed.

Specified using the `Days` or `ExpiredObjectDeleteMarker` configuration elements.

Format: `object`.

Full path: `Rules[i]` → `Expiration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of days after upload to the bucket.

Incompatible with the `Rules[i]` → `Expiration` → `ExpiredObjectDeleteMarker` configuration element.

Format: `integer`.

Full path: `Rules[i]` → `Expiration` → `Days`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ExpiredObjectDeleteMarker`

(only for versioned buckets)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An option that determines whether to remove the object delete marker from the bucket when no other versions of this object remain.

Incompatible with the `Rules[i]` → `Expiration` → `Days` configuration element.

Format: `boolean` with the value `true`.

Full path: `Rules[i]` → `Expiration` → `ExpiredObjectDeleteMarker`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A unique rule identifier.

Format: `string`.

Full path: `Rules[i]` → `ID`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The rule status.

Format: `string`.

Possible values:

- `Enabled` — the rule is applied;
- `Disabled` — the rule is not applied.

Full path: `Rules[i]` → `Status`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Filter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A filter for the objects to which the rule applies.

Format: `object`.

Full path: `Rules[i]` → `Filter`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Tag`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The object [tag](../features#s3-concepts-features-tagging) as a `Key`/`Value` key-value pair.

Format: `object`.

Full path: `Rules[i]` → `Filter` → `Tag`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NoncurrentVersionExpiration`

(only for versioned buckets)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Conditions for deleting noncurrent versions of an object.

Format: `object`.

Full path: `Rules[i]` → `NoncurrentVersionExpiration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NoncurrentDays`

(only for versioned buckets)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of days a noncurrent version of an object is stored, after which this version is deleted.

If used together with `NewerNoncurrentVersions`, the noncurrent version will be deleted only when both limits are reached.

Format: `integer`.

Full path: `Rules[i]` → `NoncurrentVersionExpiration` → `NoncurrentDays`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NewerNoncurrentVersions`

(only for versioned buckets)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of stored noncurrent versions of an object. When the specified limit is reached, older versions of the object will be deleted automatically.

If used together with `NoncurrentDays`, the noncurrent version will be deleted only when both limits are reached.

Format: `integer`, but no more than 100.

Full path: `Rules[i]` → `NoncurrentVersionExpiration` → `NewerNoncurrentVersions`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AbortIncompleteMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Conditions for aborting incomplete multipart uploads.

- If a multipart upload is not completed within the number of days after initiation specified in `DaysAfterInitiation`, VK Object Storage aborts the multipart upload and deletes all uploaded parts associated with it.
- If the multipart upload is completed within the specified number of days, no actions under this rule are performed.

The rule applies to all incomplete uploads, including existing ones. `AbortIncompleteMultipartUpload` does not delete objects, only incomplete parts of an uploaded object.

Format: `object`.

Full path: `Rules[i]` → `AbortIncompleteMultipartUpload`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DaysAfterInitiation`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The number of days after multipart upload initiation, after which the incomplete upload is aborted.

Format: `integer`.

Full path: `Rules[i]` → `AbortIncompleteMultipartUpload` → `DaysAfterInitiation`</p></td>
</tr>
</tbody>
</table>
</details>