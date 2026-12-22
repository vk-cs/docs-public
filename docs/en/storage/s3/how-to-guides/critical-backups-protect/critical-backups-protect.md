# Critical data protection {params[number=1;position=prefix;anchor=s3-critical-backups-protect]}



<info>


This article was translated with the help of artificial intelligence.

</info>

VK Object Storage allows you to protect objects by [locking them against deletion or overwriting](../../concepts/objects-lock#s3-concepts-object-lock) (Object Lock). Use object locking for critical data, such as backups or data that must be kept immutable for specified periods to ensure audit and legal validity.

## Preparation steps {params[number=1.1;position=prefix;anchor=s3-critical-backups-protect-prepare]}

Make sure that you have [installed and configured](../../connect/s3-cli#s3-connect-cli) AWS CLI.

## 1. Prepare a bucket {params[number=1.2;position=prefix;anchor=s3-critical-backups-protect-create]}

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

## 2. Upload an object and apply a lock to it {params[number=1.3;position=prefix;anchor=s3-critical-backups-protect-download]}

1. Create an object:

   ```console
   echo "CRITICAL_DATA" > <OBJECT_NAME> \
   gzip <OBJECT_NAME>
   ```

1. Upload the object with a temporary lock applied in [strict mode](../../concepts/objects-lock#s3-concepts-object-lock-compliance) (`COMPLIANCE`):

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

## 3. Make sure the lock is applied {params[number=1.4;position=prefix;anchor=s3-critical-backups-protect-block-on]}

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

The response should contain a JSON structure confirming the lock mode and expiration date.

## 4. Make sure the object cannot be deleted {params[number=1.5;position=prefix;anchor=s3-critical-backups-protect-not-delete]}

Try to delete the object:

```console
aws s3api delete-object \
   --bucket <BUCKET_NAME> \
   --key <OBJECT_KEY> \
   --version-id <VERSION_ID> \
   --endpoint-url <ENDPOINT_URL>
```

Here:

- `<BUCKET_NAME>` — name of the bucket where the object is located.
- `<OBJECT_KEY>` — full name of the object, including its path.
- `<VERSION_ID>` — [version identifier](../../concepts/versioning#s3-concepts-versioning-version-id) of the object in a bucket with [versioning](../../concepts/versioning#s3-concepts-versioning).
- `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

   - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
   - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.

The response should be an `Access Denied` error. This confirms that the WORM protection is active.

## 5. Check access to the object {params[number=1.6;position=prefix;anchor=s3-critical-backups-protect-access]}

Download the object:

```console
aws s3api get-object \
  --bucket <BUCKET_NAME> \
  --key <OBJECT_KEY> \
  --version-id <VERSION_ID> \
  <FILE_NAME> \
  --endpoint-url <ENDPOINT_URL>
```

Here:

- `<BUCKET_NAME>` — name of the bucket that contains the desired object.
- `<OBJECT_KEY>` — name of the object and its path, including directories, if any.
- `<VERSION_ID>` — [version identifier](../../concepts/versioning#s3-concepts-versioning-version-id) of the object in a bucket with versioning. If the `--version-id` parameter is not specified, the current version will be used.
- `<FILE_NAME>` — the name that will be assigned to the downloaded file.
- `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

  - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
  - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.

The object remains available for reading and downloading, which allows you to use it for recovery.
