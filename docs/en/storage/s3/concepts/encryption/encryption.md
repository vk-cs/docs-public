# Object encryption {params[number=1;position=prefix;anchor=s3-concepts-encryption]}



<info>


This article was translated with the help of artificial intelligence.

</info>

VK Object Storage can encrypt objects on the server side (Server-Side Encryption, SSE): before being written to storage, objects are encrypted with the AES-256 algorithm, and before being downloaded, they are decrypted.

Encryption is performed only when a new object is created, namely:
- regular upload;
- multipart upload;
- creating a copy of an already uploaded object.

Objects smaller than 21 bytes are not encrypted regardless of the encryption settings.

Two encryption modes are used:

- SSE-S3 — encryption with keys that are managed by VK Object Storage without user involvement. For SSE-S3, there are two ways to encrypt an object:

    - Encrypting individual objects by manually specifying encryption parameters when [uploading](../../instructions/objects/upload-object#s3-instructions-upload-object) to the storage or [copying](../../instructions/objects/manage-object#s3-instructions-manage-object-copy).
    - Default encryption, [enabled](../../instructions/buckets/manage-encryption#s3-instructions-manage-encryption) for all new objects in the bucket when they are [uploaded](../../instructions/objects/upload-object#s3-instructions-upload-object) to the storage or [copied](../../instructions/objects/manage-object#s3-instructions-manage-object-copy). You do not need to specify encryption parameters, they are applied automatically.

      <warn>

      
      Enabling default encryption does not affect objects that have already been uploaded to the bucket. If an object was encrypted, it continues to use the same key material. If an object was not encrypted, it remains unencrypted.
      

      </warn>

- SSE-C — manual encryption only, with your own keys. You manage the encryption keys and ensure their storage yourself. Default encryption at the bucket level is not available. The key must be passed in every request: when [uploading](../../instructions/objects/upload-object#s3-instructions-upload-object), [copying](../../instructions/objects/manage-object#s3-instructions-manage-object-copy), [reading](../../instructions/objects/manage-object#s3-instructions-manage-object-download) an object, or [viewing](../../instructions/objects/manage-object#s3-instructions-manage-object-view) its metadata.

## Encryption and decryption processes {params[number=1.1;position=prefix;anchor=s3-concepts-encryption-process]}

### SSE-S3 {params[number=1.1.1;position=prefix;anchor=s3-concepts-encryption-process-sse-s3]}

SSE-S3 mode uses a two-level encryption scheme (envelope encryption): the object content is encrypted with a data encryption key (DEK), and the DEK itself is encrypted with a key encryption key (KEK).

When an object is uploaded or copied, the process works as follows:

1. A new file is uploaded to the VK Object Storage bucket or an existing one is copied.
1. A random symmetric DEK is generated, which is used to encrypt the file content with the AES-256 algorithm. In a multipart upload, all parts of the object are encrypted with the same key.
1. VK Object Storage creates an object with the encrypted content of the uploaded file in the bucket.
1. The symmetric DEK is encrypted with the KEK, which VK Object Storage manages on its own according to internal rules.
1. VK Object Storage stores the keys:

    - The KEK is stored in a separate isolated key management service. VK Object Storage accesses this service to encrypt and decrypt the DEK. The KEK itself is not transferred to VK Object Storage.
    - The DEK is stored in encrypted form together with the object and is not accessible to the user.

   The user has no direct access to either the KEK or the DEK.

When a request to read an object in SSE-S3 mode is made, the reverse process is performed:

1. VK Object Storage decrypts the DEK using the KEK.
1. The obtained DEK is used to decrypt the object content.
1. The decrypted content is returned to the user.

### SSE-C {params[number=1.1.2;position=prefix;anchor=s3-concepts-encryption-process-sse-c]}

When a new object is uploaded or an existing object is copied in SSE-C mode:

1. A new file is uploaded to the VK Object Storage bucket or an existing one is copied. The encryption key is also passed during the upload.
1. The specified key is used for encryption with the AES-256 algorithm. In a multipart upload, all parts of the object are encrypted with the same key.
1. VK Object Storage creates an object with the encrypted content of the uploaded file in the bucket.

When a request to read an object in SSE-C mode is made, the reverse process is performed:

1. VK Object Storage decrypts the object content using the specified encryption key.
1. The decrypted content is returned to the user.

## Capabilities of encryption modes {params[number=1.2;position=prefix;anchor=s3-concepts-encryption-capabilities]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Characteristic</th>
<th class="tableblock halign-left valign-top">SSE-S3</th>
<th class="tableblock halign-left valign-top">SSE-C</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Key management</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Keys are managed by VK Object Storage, and their storage is the responsibility of the service. The user has no access to key management and cannot use their own keys</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The user manages the keys independently, including ensuring their storage. If a key is lost, access to the content is irretrievably lost</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Protocol for object requests</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">HTTP and HTTPS</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">HTTPS only</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Content decryption</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Performed for all users who have read access</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Performed only when the encryption key is specified</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Content encryption</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Performed if the request explicitly includes SSE-S3 encryption parameters or default encryption is enabled for the bucket. In the latter case, all uploaded objects are encrypted</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Performed only when the encryption key is specified. Default encryption at the bucket level is not supported</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Key rotation</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Key rotation is not provided. The DEK is issued once when a file is uploaded, and the KEK is managed by a separate isolated key management service</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Rotation is not provided. The only way to update the encryption key is to upload the file again, encrypted with the new key</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">When to use</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">When storing data in plain text is not acceptable, for example, to meet compliance or regulatory requirements</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">When more control over keys is needed, for example, for more flexible access control to the content of encrypted objects. This mode requires more complex configuration and integration</p></td>
</tr>
</tbody>
</table>
