# Encryption {params[number=1;position=prefix;anchor=api-spec-s3-encryption]}



<info>


This article was translated with the help of artificial intelligence.

</info>


Methods for working with object encryption:

- [GetBucketEncryption](#api-spec-s3-get-bucket-encryption) — get the encryption configuration set for the bucket.
- [PutBucketEncryption](#api-spec-s3-put-bucket-encryption) — set object encryption for the bucket.
- [DeleteBucketEncryption](#api-spec-s3-delete-bucket-encryption) — delete object encryption.

## GetBucketEncryption {params[number=1.1;position=prefix;anchor=api-spec-s3-get-bucket-encryption]}

The `GetBucketEncryption` method returns the encryption configuration set for the bucket.

Request example:

```curl
GET /?encryption HTTP/1.1
Host: my-test-bucket1.hb.bizmrg.com
x-amz-expected-bucket-owner: ExpectedBucketOwner
```

Example of a successful response:

```curl
HTTP/1.1 200
<?xml version="1.0" encoding="UTF-8"?>
<ServerSideEncryptionConfiguration>
   <Rule>
      <ApplyServerSideEncryptionByDefault>
         <KMSMasterKeyID>string</KMSMasterKeyID>
         <SSEAlgorithm>string</SSEAlgorithm>
      </ApplyServerSideEncryptionByDefault>
      <BucketKeyEnabled>boolean</BucketKeyEnabled>
   </Rule>
   ...
</ServerSideEncryptionConfiguration>
```

**Error code**

HTTP: 400. Error `ServerSideEncryptionConfigurationNotFoundError` — no default configuration.

## PutBucketEncryption {params[number=1.2;position=prefix;anchor=api-spec-s3-put-bucket-encryption]}

The `PutBucketEncryption` method sets the default encryption for the bucket. If encryption is not set, new objects uploaded to the bucket are not encrypted. Key generation and decryption are performed by KMS. The encryption algorithm used is AES256.

Request example:

```curl
PUT /?encryption HTTP/1.1
Host: my-test-bucket1.hb.bizmrg.com
Content-MD5: ContentMD5
x-amz-sdk-checksum-algorithm: ChecksumAlgorithm
x-amz-expected-bucket-owner: ExpectedBucketOwner
<?xml version="1.0" encoding="UTF-8"?>
<ServerSideEncryptionConfiguration xmlns="<http://hb.bizmrg.com/doc/2006-03-01/>">
					      <Rule>
                  <ApplyServerSideEncryptionByDefault>
                     <SSEAlgorithm>AES256</SSEAlgorithm>
                  </ApplyServerSideEncryptionByDefault>
               </Rule>
            </ServerSideEncryptionConfiguration>
```

**Path parameters**

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 42.8572%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Required</th>
<th class="tableblock halign-left valign-top">Data type</th>
<th class="tableblock halign-left valign-top">Value</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Bucket</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Yes</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">bucket-name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> <!--- EMPTY CELL  ---></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> <!--- EMPTY CELL  ---></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">SSEAlgorithm</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Yes</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">enum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">AES256</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Server-side encryption algorithm used for storage. When this header is added, the object stored in the bucket must be encrypted on the server side</p></td>
</tr>
</tbody>
</table>

**Response code**

HTTP: 200 OK.

## DeleteBucketEncryption {params[number=1.3;position=prefix;anchor=api-spec-s3-delete-bucket-encryption]}

The `DeleteBucketEncryption` method deletes the object encryption configuration set for the bucket, if one is set.

Request example:

```curl
DELETE /?encryption HTTP/1.1
Host: my-test-bucket1.hb.bizmrg.com
x-amz-expected-bucket-owner: ExpectedBucketOwner
```

**Response code**

HTTP: 204 No Content — the server successfully processed the request.
