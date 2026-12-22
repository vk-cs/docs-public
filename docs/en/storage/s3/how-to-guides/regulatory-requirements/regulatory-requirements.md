# Configuring storage for regulatory compliance {params[number=1;position=prefix;anchor=s3-regulatory-requirements]}



<info>


This article was translated with the help of artificial intelligence.

</info>

VK Object Storage allows you to protect objects by [locking them against deletion or overwriting](../../concepts/objects-lock#s3-concepts-object-lock) (Object Lock). Use object locking for critical data (for example, personal data) that, according to regulatory or legal requirements, must be stored in an immutable form for specified periods followed by destruction. This helps ensure auditability and legal validity.

## Preparation steps {params[number=1.1;position=prefix;anchor=s3-regulatory-requirements-prepare]}

Make sure that you have [installed and configured](../../connect/s3-cli#s3-connect-cli) AWS CLI.

## 1. Prepare a bucket {params[number=1.2;position=prefix;anchor=s3-regulatory-requirements-bucket-create]}

1. Create a new bucket:

   ```console
   aws s3api create-bucket \
       --bucket <BUCKET_NAME> \
       --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<BUCKET_NAME>` — name of the bucket, matching the [recommended rules](../../concepts/about#s3-concepts-about-bucket-naming).

     Once the bucket is created, its name cannot be changed.

   - `<ENDPOINT_URL>` — the VK Object Storage service domain, must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — Moscow region domain;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Kazakhstan region domain.

1. Enable [versioning](../../concepts/versioning#s3-concepts-versioning):

   ```console
   aws s3api put-bucket-versioning \
     --bucket <BUCKET_NAME> \
     --versioning-configuration Status=Enabled \
     --endpoint-url <ENDPOINT_URL>  
   ```

   Here:

   - `<BUCKET_NAME>` — name of the bucket.
   - `<ENDPOINT_URL>` — the VK Object Storage service domain, must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — Moscow region domain;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Kazakhstan region domain.

1. Enable [object locking](../../concepts/objects-lock#s3-concepts-object-lock):

   ```console
   aws s3api put-object-lock-configuration \
     --bucket <BUCKET_NAME> \
     --object-lock-configuration '{
       "ObjectLockEnabled": "Enabled"
       }' \
     --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<BUCKET_NAME>` — name of the bucket.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.

## 2. Configure the default retention policy for the bucket {params[number=1.3;position=prefix;anchor=s3-regulatory-requirements-policy-settings]}

Set a temporary lock for the bucket in [strict mode](../../concepts/objects-lock#s3-concepts-object-lock-compliance) (`COMPLIANCE`) and specify the exact data retention period:

```console
aws s3api put-object-lock-configuration \
  --bucket <BUCKET_NAME> \
  --object-lock-configuration '{
    "ObjectLockEnabled": "Enabled",
    "Rule": {
      "DefaultRetention": {
        "Mode": "<LOCK_MODE>",
        "Days": <RETENTION_PERIOD>
      }
    }
  }' \
  --endpoint-url <ENDPOINT_URL>
```

Here:

- `<BUCKET_NAME>` — name of the bucket.
- `<LOCK_MODE>` — lock mode:
  - `GOVERNANCE` — [governance lock mode](../../concepts/objects-lock#s3-concepts-object-lock-governance) that allows it to be bypassed;
  - `COMPLIANCE` — [strict lock mode](../../concepts/objects-lock#s3-concepts-object-lock-compliance) that does not allow it to be removed until the specified period expires.
- `<RETENTION_PERIOD>` — the lock period in days (`Days`) or years (`Years`) from the moment the object is uploaded. You cannot specify `Days` and `Years` at the same time. Example: `1825` days (5 years).
- `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

  - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
  - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.

<err>


Once the `COMPLIANCE` mode is set, it cannot be weakened or disabled, but the data retention period can be extended.

</err>

## 3. (Optional) Set an individual retention period for an object {params[number=1.4;position=prefix;anchor=s3-regulatory-requirements-shelf-life]}

An individual retention period can be set for objects that belong to different categories and have different retention periods.

Set the lock when uploading the object:

```console
aws s3api put-object \
  --body <PATH> \
  --bucket <BUCKET_NAME> \
  --key <OBJECT_KEY> \
  --object-lock-mode COMPLIANCE \
  --object-lock-retain-until-date "<RETENTION_PERIOD>" \
  --endpoint-url <ENDPOINT_URL>
```

Here:

- `<PATH>` — path to the directory containing the objects whose retention period needs to be changed.
- `<BUCKET_NAME>` — name of the bucket.
- `<OBJECT_KEY>` — full name of the object, including its path.
- `<RETENTION_PERIOD>` — date and time when the lock expires, in [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) format. Example: `2030-01-01T00:00:00.000Z`.
- `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

  - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
  - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.

## 4. Check the lock status {params[number=1.5;position=prefix;anchor=s3-regulatory-requirements-status-block]}

To find out the temporary lock status of an object, run the command:

```console
aws s3api get-object-retention \
  --bucket <BUCKET_NAME> \
  --key <OBJECT_KEY> \
  --endpoint-url <ENDPOINT_URL>
```

Here:

- `<BUCKET_NAME>` — name of the bucket that contains the desired object.
- `<OBJECT_KEY>` — name of the object and its path, including directories, if any.
- `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

  - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
  - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.

<details>
<summary>Example of command output</summary>


```json
{
  "Retention": {
    "Mode": "COMPLIANCE",
    "RetainUntilDate": "2030-01-01T00:00:00+00:00"
  }
}
```
</details>

## 5. (Optional) Set an indefinite lock {params[number=1.6;position=prefix;anchor=s3-regulatory-requirements-legal-hold-lock]}

Upon receiving an official request to retain data for an indefinite period, use an [indefinite lock](../../concepts/objects-lock#s3-concepts-object-lock-legal-hold) (legal hold). It takes precedence over any retention periods and indefinitely prohibits deletion or modification of the object until it is explicitly removed.

1. Set the lock:

   ```console
   aws s3api put-object-legal-hold \
     --bucket <BUCKET_NAME> \
     --key <OBJECT_KEY> \
     --legal-hold Status=ON \
     --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<BUCKET_NAME>` — name of the bucket that contains the desired object.
   - `<OBJECT_KEY>` — full name of the object, including its path.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.

1. Check the lock status:

   ```console
   aws s3api get-object-legal-hold \
     --bucket <BUCKET_NAME> \
     --key <OBJECT_KEY> \
     --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<BUCKET_NAME>` — name of the bucket.
   - `<OBJECT_KEY>` — full name of the object, including its path.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.
   
   <details>
   <summary>Example of command output</summary>

   
   ```json
   {
     "LegalHold": {
       "Status": "ON"
     }
   }
   ```
   
   
   </details>

<warn>


[Removing the lock](../../instructions/objects/object-lock#s3-instructions-object-lock-legal-hold) is only possible with the appropriate permissions and is performed using a command with the `Status=OFF` parameter.

</warn>
