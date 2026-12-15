# {heading(Object encryption)[id=s3-concepts-encryption]}

{include(/en/_includes/_translated_by_ai_en.md)}

{var(s3)} can encrypt objects on the server side (Server-Side Encryption, SSE): before being written to storage, objects are encrypted with the AES-256 algorithm, and before being downloaded, they are decrypted.

Encryption is performed only when a new object is created, namely:
- regular upload;
- multipart upload;
- creating a copy of an already uploaded object.

Objects smaller than 21 bytes are not encrypted regardless of the encryption settings.

Two encryption modes are used:

- SSE-S3 — encryption with keys that are managed by {var(s3)} without user involvement. For SSE-S3, there are two ways to encrypt an object:

    - Encrypting individual objects by manually specifying encryption parameters when {linkto(../../instructions/objects/upload-object#s3-instructions-upload-object)[text=uploading]} to the storage or {linkto(../../instructions/objects/manage-object#s3-instructions-manage-object-copy)[text=copying]}.
    - Default encryption, {linkto(../../instructions/buckets/manage-encryption#s3-instructions-manage-encryption)[text=enabled]} for all new objects in the bucket when they are {linkto(../../instructions/objects/upload-object#s3-instructions-upload-object)[text=uploaded]} to the storage or {linkto(../../instructions/objects/manage-object#s3-instructions-manage-object-copy)[text=copied]}. You do not need to specify encryption parameters, they are applied automatically.

      {note:warn}
      Enabling default encryption does not affect objects that have already been uploaded to the bucket. If an object was encrypted, it continues to use the same key material. If an object was not encrypted, it remains unencrypted.
      {/note}

- SSE-C — manual encryption only, with your own keys. You manage the encryption keys and ensure their storage yourself. Default encryption at the bucket level is not available. The key must be passed in every request: when {linkto(../../instructions/objects/upload-object#s3-instructions-upload-object)[text=uploading]}, {linkto(../../instructions/objects/manage-object#s3-instructions-manage-object-copy)[text=copying]}, {linkto(../../instructions/objects/manage-object#s3-instructions-manage-object-download)[text=reading]} an object, or {linkto(../../instructions/objects/manage-object#s3-instructions-manage-object-view)[text=viewing]} its metadata.

## {heading(Encryption and decryption processes)[id=s3-concepts-encryption-process]}

### {heading(SSE-S3)[id=s3-concepts-encryption-process-sse-s3]}

SSE-S3 mode uses a two-level encryption scheme (envelope encryption): the object content is encrypted with a data encryption key (DEK), and the DEK itself is encrypted with a key encryption key (KEK).

When an object is uploaded or copied, the process works as follows:

1. A new file is uploaded to the {var(s3)} bucket or an existing one is copied.
1. A random symmetric DEK is generated, which is used to encrypt the file content with the AES-256 algorithm. In a multipart upload, all parts of the object are encrypted with the same key.
1. {var(s3)} creates an object with the encrypted content of the uploaded file in the bucket.
1. The symmetric DEK is encrypted with the KEK, which {var(s3)} manages on its own according to internal rules.
1. {var(s3)} stores the keys:

    - The KEK is stored in a separate isolated key management service. {var(s3)} accesses this service to encrypt and decrypt the DEK. The KEK itself is not transferred to {var(s3)}.
    - The DEK is stored in encrypted form together with the object and is not accessible to the user.

   The user has no direct access to either the KEK or the DEK.

When a request to read an object in SSE-S3 mode is made, the reverse process is performed:

1. {var(s3)} decrypts the DEK using the KEK.
1. The obtained DEK is used to decrypt the object content.
1. The decrypted content is returned to the user.

### {heading(SSE-C)[id=s3-concepts-encryption-process-sse-c]}

When a new object is uploaded or an existing object is copied in SSE-C mode:

1. A new file is uploaded to the {var(s3)} bucket or an existing one is copied. The encryption key is also passed during the upload.
1. The specified key is used for encryption with the AES-256 algorithm. In a multipart upload, all parts of the object are encrypted with the same key.
1. {var(s3)} creates an object with the encrypted content of the uploaded file in the bucket.

When a request to read an object in SSE-C mode is made, the reverse process is performed:

1. {var(s3)} decrypts the object content using the specified encryption key.
1. The decrypted content is returned to the user.

## {heading(Capabilities of encryption modes)[id=s3-concepts-encryption-capabilities]}

[cols="1,2,2",options="header"]
|===
|Characteristic
|SSE-S3
|SSE-C

|Key management
|Keys are managed by {var(s3)}, and their storage is the responsibility of the service. The user has no access to key management and cannot use their own keys
|The user manages the keys independently, including ensuring their storage. If a key is lost, access to the content is irretrievably lost

|Protocol for object requests
|HTTP and HTTPS
|HTTPS only

|Content decryption
|Performed for all users who have read access
|Performed only when the encryption key is specified

|Content encryption
|Performed if the request explicitly includes SSE-S3 encryption parameters or default encryption is enabled for the bucket. In the latter case, all uploaded objects are encrypted
|Performed only when the encryption key is specified. Default encryption at the bucket level is not supported

|Key rotation
|Key rotation is not provided. The DEK is issued once when a file is uploaded, and the KEK is managed by a separate isolated key management service
|Rotation is not provided. The only way to update the encryption key is to upload the file again, encrypted with the new key

|When to use
|When storing data in plain text is not acceptable, for example, to meet compliance or regulatory requirements
|When more control over keys is needed, for example, for more flexible access control to the content of encrypted objects. This mode requires more complex configuration and integration
|===
