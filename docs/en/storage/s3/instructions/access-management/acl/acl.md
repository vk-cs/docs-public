# Access Control Lists {params[number=1;position=prefix;anchor=s3-instructions-acl]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Getting a bucket ACL {params[number=1.1;position=prefix;anchor=s3-instructions-bucket-acl-view]} 

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Set up [AWS CLI](../../../connect/s3-cli#s3-connect-cli), if not done earlier.
1. Run the command in the console:

   ```console
   aws s3api get-bucket-acl --bucket <BUCKET_NAME> --endpoint-url <ENDPOINT_URL>
   ```
   Here:

   - `<BUCKET_NAME>` — the name of the bucket whose ACL you want to retrieve.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.
     

   <details>
   <summary>Command example</summary>


   Example of a command to output the ACL of the `kuber_backup` bucket:

   ```console
   aws s3api get-bucket-acl --output text --no-cli-pager --bucket kuber_backup --endpoint-url https://hb.vkcloud-storage.ru
   ```
   
   </details>

   Full information about the `get-bucket-acl` command is available on the [developer website](https://docs.aws.amazon.com/cli/latest/reference/s3api/get-bucket-acl.html).

</tabpanel>
<tabpanel>



Use the `GET /?acl` method of the [service REST API](../../../api/acl#api-spec-s3-get-bucket-acl).

</tabpanel>
</tabs>

## Getting an object ACL {params[number=1.2;position=prefix;anchor=s3-instructions-object-acl-view]} 

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Install and set up [AWS CLI](../../../connect/s3-cli#s3-connect-cli), if not installed yet.
1. Run the command in the console:

   ```console
   aws s3api get-object-acl --bucket <BUCKET_NAME> --key <OBJECT_KEY> --endpoint-url <ENDPOINT_URL>
   ```
   Here:

   - `<BUCKET_NAME>` — the name of the bucket for which you want to set the ACL.
   - `<OBJECT_KEY>` — the full name of the object, including the path to it.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.
     

   <details>
   <summary>Command example</summary>


   Example of a command to output the ACL for the `backups/keycloak/keycloak.tar.gz` object in the `kuber_backup` bucket:

   ```console
   aws s3api get-object-acl --output text --no-cli-pager --bucket kuber_backup --key backups/keycloak/keycloak.tar.gz --endpoint-url https://hb.vkcloud-storage.ru
   ```
   
   </details>

   Full information about the `get-object-acl` command is available on the [developer website](https://docs.aws.amazon.com/cli/latest/reference/s3api/get-object-acl.html).

</tabpanel>
<tabpanel>



Use the `GET /{object}?acl` method of the [service REST API](../../../api/acl#api-spec-s3-get-object-acl).

</tabpanel>
</tabs>

## Setting an ACL for a bucket {params[number=1.3;position=prefix;anchor=s3-instructions-bucket-acl-add]}

<info>



A bucket ACL does not extend to object ACLs.

</info>

### Setting an ACL configuration for a bucket {params[number=1.3.1;position=prefix;anchor=s3-instructions-bucket-acl-add-config]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Install and set up [AWS CLI](../../../connect/s3-cli#s3-connect-cli), if not installed yet.
1. Prepare a file with the [ACL configuration](../../../api/acl#api-spec-s3-acl-request-body).
1. Run the command in the console:

   ```console
   aws s3api put-bucket-acl --bucket <BUCKET_NAME>  --access-control-policy file://<FILE_NAME>.json --endpoint-url <ENDPOINT_URL>
   ```
   Here:

   - `<BUCKET_NAME>` — the name of the bucket for which you want to set the ACL.
   - `<FILE_NAME>` — the name of the file with the ACL configuration.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.
     

   <details>
   <summary>Command example</summary>


   Example of a command to set an ACL for the `kuber_backup` bucket:

   ```console
   aws s3api put-bucket-acl --output text --no-cli-pager --bucket kuber_backup --access-control-policy file://acl.json --endpoint-url https://hb.vkcloud-storage.ru
   ```

   Example of an ACL configuration file in JSON format for granting read (`READ`) permission to the `AllUsers` metagroup:

   ```json
   {
      "Owner": {
         "ID": "owner-canonical-id",
         "DisplayName": "owner-display-name"
      },
      "Grants": [
         {
            "Grantee": {
                "Type": "Group",
                "URI": "http://acs.amazonaws.com/groups/global/AllUsers"
            },
            "Permission": "READ"
         }
      ]
   }
   ```
   
   </details>

   Full information about the `put-bucket-acl` command is available on the [developer website](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-bucket-acl.html).

</tabpanel>
<tabpanel>



Use the `PUT /?acl` method of the [service REST API](../../../api/acl#api-spec-s3-put-bucket-acl).

</tabpanel>
</tabs>

### Setting a predefined ACL for a bucket {params[number=1.3.2;position=prefix;anchor=s3-instructions-bucket-acl-add-preset]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Install and set up [AWS CLI](../../../connect/s3-cli#s3-connect-cli), if not installed yet.
1. Run the command:

   ```console
   aws s3api put-bucket-acl \
       --bucket <BUCKET_NAME> \
       --acl <PREDEFINED_ACL> \
       --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<BUCKET_NAME>` — the name of the bucket for which you want to set the ACL.
   - `<PREDEFINED_ACL>` — the name of the [standard ACL](../../../concepts/access/s3-acl#s3-concepts-acl-pre-set) to be set for the bucket.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.
     

</tabpanel>
<tabpanel>



Use the `PUT /?acl` method of the [service REST API](../../../api/acl#api-spec-s3-put-bucket-acl).

</tabpanel>
</tabs>

### Setting individual ACL permissions for a bucket {params[number=1.3.3;position=prefix;anchor=s3-instructions-bucket-acl-add-permission]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Install and set up [AWS CLI](../../../connect/s3-cli#s3-connect-cli), if not installed yet.
1. Run the command:

   ```console
   aws s3api put-bucket-acl \
       --bucket <BUCKET_NAME> \
       --<PERMISSION_TYPE> <PERMISSION_GRANTEE> \
       --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<BUCKET_NAME>` — the name of the bucket for which you want to set the ACL.
   - `<PERMISSION_TYPE>` — can be one of the following:

     - `--grant-read` — the `READ` [permission](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) will be set for the bucket.
     - `--grant-write` — the `WRITE` [permission](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) will be set for the bucket.
     - `--grant-read-acp` — the `READ_ACP` [permission](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) will be set for the bucket.
     - `--grant-write-acp` — the `WRITE_ACP` [permission](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) will be set for the bucket.
     - `--grant-full-control` — the `FULL_CONTROL` [permission](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) will be set for the bucket.
      
   - `<PERMISSION_GRANTEE>` — the [grantee](../../../concepts/access/s3-acl#s3-concepts-acl-permittees) who will be granted the permission for the bucket.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.
     

</tabpanel>
<tabpanel>



Use the `PUT /?acl` method of the [service REST API](../../../api/acl#api-spec-s3-put-bucket-acl).

</tabpanel>
</tabs>

## Setting an ACL for an object {params[number=1.4;position=prefix;anchor=s3-instructions-object-acl-add]}

### Setting an ACL configuration for an object {params[number=1.4.1;position=prefix;anchor=s3-instructions-object-acl-add-config]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Install and set up [AWS CLI](../../../connect/s3-cli#s3-connect-cli), if not installed yet.
1. Prepare a file with the [ACL configuration](../../../api/acl#api-spec-s3-acl-request-body).
1. Run the command in the console:

   ```console
   aws s3api put-object-acl --bucket <BUCKET_NAME> --key <OBJECT_KEY> --access-control-policy file://<FILE_NAME>.json --endpoint-url <ENDPOINT_URL>
   ```
   Here:

   - `<BUCKET_NAME>` — the name of the bucket where the object is located.
   - `<OBJECT_KEY>` — the full name of the object for which you want to set the ACL, including the path to it.
   - `<FILE_NAME>` — the name of the file with the ACL configuration.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.
     

   <details>
   <summary>Command example</summary>


   Example of a command to set an ACL for the `backups/keycloak/keycloak.tar.gz` object in the `kuber_backup` bucket:

   ```console
   aws s3api put-object-acl --bucket kuber_backup --key backups/keycloak/keycloak.tar.gz --access-control-policy file://acl.json --endpoint-url https://hb.vkcloud-storage.ru
   ```

   Example of an ACL configuration file in JSON format for granting read (`READ`) permission to all authenticated users of VK Object Storage in all VK Cloud projects:

   ```json
   {
      "Owner": {
         "ID": "owner-canonical-id",
         "DisplayName": "owner-display-name"
      },
      "Grants": [
         {
            "Grantee": {
                "Type": "Group",
                "URI": "http://acs.amazonaws.com/groups/global/AuthenticatedUsers"
            },
            "Permission": "READ"
         }
      ]
   }
   ```
   
   </details>

   Full information about the `put-object-acl` command is available on the [developer website](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-object-acl.html).

</tabpanel>
<tabpanel>



Use the `PUT /{object}?acl` method of the [service REST API](../../../api/acl#api-spec-s3-put-object-acl).

</tabpanel>
</tabs>

### Setting a predefined ACL for an object {params[number=1.4.2;position=prefix;anchor=s3-instructions-object-acl-add-preset]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Install and set up [AWS CLI](../../../connect/s3-cli#s3-connect-cli), if not installed yet.
1. Run the command:

   ```console
   aws s3api put-object-acl \
     --bucket <BUCKET_NAME> \
     --key <OBJECT_KEY> \
     --acl <PREDEFINED_ACL> \
     --endpoint-url <ENDPOINT_URL>
   ```

   Here:

   - `<BUCKET_NAME>` — the name of the bucket where the object is located.
   - `<OBJECT_KEY>` — the full name of the object for which you want to set the ACL, including the path to it.
   - `<PREDEFINED_ACL>` — the name of the [standard ACL](../../../concepts/access/s3-acl#s3-concepts-acl-pre-set) to be set for the object.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.
     

</tabpanel>
<tabpanel>



Use the `PUT /{object}?acl` method of the [service REST API](../../../api/acl#api-spec-s3-put-object-acl).

</tabpanel>
</tabs>

### Setting individual ACL permissions for an object {params[number=1.4.3;position=prefix;anchor=s3-instructions-object-acl-add-permission]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Install and set up [AWS CLI](../../../connect/s3-cli#s3-connect-cli), if not installed yet.
1. Run the command:

   ```console
   aws s3api put-object-acl \
     --endpoint-url <ENDPOINT_URL> \
     --bucket <BUCKET_NAME> \
     --key <OBJECT_KEY> \
     <PERMISSION_TYPE> <PERMISSION_GRANTEE>
   ```

   Here:

   - `<BUCKET_NAME>` — the name of the bucket where the object is located.
   - `<OBJECT_KEY>` — the full name of the object for which you want to set the ACL, including the path to it.
   - `<PERMISSION_TYPE>` — can be one of the following:

     - `--grant-read` — the `READ` [permission](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) will be set for the object.
     - `--grant-write` — the `WRITE` [permission](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) will be set for the object.
     - `--grant-read-acp` — the `READ_ACP` [permission](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) will be set for the object.
     - `--grant-write-acp` — the `WRITE_ACP` [permission](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) will be set for the object.
     - `--grant-full-control` — the `FULL_CONTROL` [permission](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) will be set for the object.

   - `<PERMISSION_GRANTEE>` — the [grantee](../../../concepts/access/s3-acl#s3-concepts-acl-permittees) who will be granted the permission for the object.
   - `<ENDPOINT_URL>` — endpoint address of VK Object Storage. Must match the account [region](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):

     - `https://hb.vkcloud-storage.ru` or `https://hb.ru-msk.vkcloud-storage.ru` — for the Moscow region;
     - `https://hb.kz-ast.vkcloud-storage.ru` — for the Kazakhstan region.
     

</tabpanel>
<tabpanel>



Use the `PUT /{object}?acl` method of the [service REST API](../../../api/acl#api-spec-s3-put-object-acl).

</tabpanel>
</tabs>