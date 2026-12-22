# Introduction {params[number=1;position=prefix;anchor=s3-concepts-about]}



<info>


This article was translated with the help of artificial intelligence.

</info>

VK Object Storage is a [data storage type](../../../../computing/iaas/concepts/data-storage/storage-types#iaas-concepts-storage-types) in VK Cloud built on top of the S3 protocol. It is suitable for storing large amounts of data that is rarely accessed. You can work with VK Object Storage in the VK Cloud [management console](https://msk.cloud.vk.com/app/en), using the AWS CLI, as well as a number of [other tools](#s3-concepts-about-tools).

VK Object Storage is distinguished by:

- low data storage cost compared to other [storage types](../../../../computing/iaas/concepts/data-storage/storage-types#iaas-concepts-storage-types) in VK Cloud;
- high scalability and availability;
- easy integration with applications.

Data in VK Object Storage is stored in [buckets](#s3-concepts-about-bucket) as independent [objects](#s3-concepts-about-object) and their [metadata](#s3-concepts-about-metadata).

## Bucket {params[number=1.1;position=prefix;anchor=s3-concepts-about-bucket]}

A *bucket* is a container for storing [objects](#s3-concepts-about-object). Any number of objects can be uploaded to a bucket. The total volume of objects in a bucket is also unlimited. The user who created the bucket gets full access rights to the bucket and the objects in it and can share these rights with others.

Each bucket has a name that is used to access the objects inside it. The name must meet certain [requirements](#s3-concepts-about-bucket-naming). After a bucket is created, its name cannot be changed.

You can create LINK_NOT_DEFINED(../../../../tools-for-using-services/account/concepts/quotasandlimits) in a project, but you cannot nest one bucket inside another. Inside each bucket, you can build a directory hierarchy. To do this, add [prefixes](#s3-concepts-about-object-key) to object names, which VK Object Storage interprets as directory names.

A bucket can be used for static website hosting by [attaching a custom domain](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-domain) to it, as well as in the [CDN service as an origin](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-cdn).

VK Object Storage supports:

- [automatic deletion](../../concepts/lifecycle#s3-concepts-lifecycle) of objects from a bucket according to specified rules;
- configuring [notifications](../../concepts/features#s3-concepts-features-webhooks) about bucket events;
- [synchronization](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-sync) of the bucket contents and a local directory;
- cross-domain resource requests in the bucket using the LINK_NOT_DEFINED(../../instructions/access-management/cors) technology.

### Bucket naming rules {params[number=1.1.1;position=prefix;anchor=s3-concepts-about-bucket-naming]}

The bucket name must:

- be unique across the entire VK Object Storage service.
- contain from 3 to 63 characters.
- start and end with a letter or a digit.
- consist only of lowercase Latin letters, digits, and the following characters: `.`, `-`.

  For better compatibility, it is recommended to avoid using dots (`.`) in bucket names. If you include dots in a bucket name, you will not be able to use virtual-hosted-style addressing over HTTPS unless you perform your own certificate verification. This is because the security certificates used for virtual hosting of buckets do not work for buckets with dots in their names.

  This limitation does not affect buckets used for static website hosting, since static website hosting is available only over HTTP.

The bucket name must not:

- match the names of other buckets of the VK Object Storage service.
- start with the `xn--` prefix.
- start or end with the `-` and `.` characters.
- contain two consecutive dots `..`, a hyphen and a dot `-.`, or a dot and a hyphen `.-`.

  Examples: `my..bucket`, `my-.bucket`, `my.-bucket`.

- have the format of an IP address or one similar to it, for example `192.168.5.4`.

The bucket name is contained in the URLs of the objects located in it, so do not use sensitive information in the name. It will be displayed in the link to the object if you grant public access to it.

<details>
<summary>Examples of bucket names that comply with the recommended rules</summary>


- `docexamplebucket1`
- `log-delivery-march-2020`
- `my-hosted-content`
</details>

<details>
<summary>Examples of invalid bucket names</summary>


- `doc_example_bucket` (contains underscores)
- `DocExampleBucket` (contains uppercase letters)
- `doc-example-bucket-` (ends with a hyphen)
</details>

## Object {params[number=1.2;position=prefix;anchor=s3-concepts-about-object]}

An *object* is a file uploaded to the storage together with its [metadata](#s3-concepts-about-metadata). The file can be of any format, for example: a media file, a backup, a BigData data array.

Objects in VK Object Storage are stored in [buckets](#s3-concepts-about-bucket). Depending on the file size, [standard or multipart upload](../../concepts/features#s3-concepts-features-object-uploading) of the object to the bucket is used.

When an object is uploaded, the following are assigned to it:

- an [object key](#s3-concepts-about-object-key) — a special identifier used to access the object;
- [metadata](#s3-concepts-about-metadata) describing the object properties;
- an [access level](../../instructions/objects/manage-object#s3-instructions-manage-object-access);
- a [storage class](#s3-concepts-about-storage-class).

Along with the operations of uploading, downloading, copying, and deleting objects, VK Object Storage supports:

- [changing the access level](../../instructions/objects/manage-object#s3-instructions-manage-object-access) for an object;
- granting access to an object via a LINK_NOT_DEFINED(../../instructions/access-management/signed-url);
- temporary and permanent LINK_NOT_DEFINED(../../concepts/objects-lock) of an object against deletion or overwriting.

## Object key {params[number=1.3;position=prefix;anchor=s3-concepts-about-object-key]}

An *object key* is a combination of the object name and prefixes to the name. Prefixes are separated from each other and from the object name by the `/` delimiter. Prefixes are optional, but they allow you to organize the object storage structure for more convenient identification.

The VK Object Storage data model is a flat structure: you create a bucket in which objects are stored. There is no hierarchy of nested buckets. However, if the key contains prefixes to the object name, VK Object Storage will use them as directory names in the bucket. For example, for an object with the key `photos/myphoto1.jpg`, the prefix is `photos/`. If a new object with the key `photos/myphoto2.jpg` is uploaded, they will be combined by the common prefix `photos/`. For user convenience, in LINK_NOT_DEFINED(../../connect/s3-file-managers) and the VK Cloud management console, the objects `photos/myphoto1.jpg` and `photos/myphoto2.jpg` will be displayed as the files `myphoto1.jpg` and `myphoto2.jpg` in the `photos/` directory.

When choosing the object name and prefixes, it is recommended to follow the rules below.

### Object key creation recommendations {params[number=1.3.1;position=prefix;anchor=s3-concepts-about-object-key-rules]}

An object key consists of Unicode characters. The key length in UTF-8 encoding is no more than 1024 bytes.

You can use any Unicode character in an object key. However, some characters can cause problems with a number of applications and web protocols. To avoid problems, follow the recommendations:

- It is recommended to use only Latin letters, digits, and the special characters `/`, `!`, `-`, `_`, `.`, `*`, `'`, `(`, `)` in the object key. The `/` character separates prefixes and the object name from each other.
- The object key must not:

  - end with a slash `/`;
  - contain two consecutive dots: `..`;
  - consist of a single dot: `.`;
  - consist of only a space or contain leading or trailing spaces.

- It is not recommended to use the characters listed below in the object key. Some of them require encoding when used in URLs, and some are non-printable and may not be processed by your browser. To ensure correct addressing of an object with such characters in its key, additional processing of the object key in code is required.

  Undesirable characters:

  - special characters `$`, `&`, `@`, `=`, `;`, `:`, `+`, `\`, `%`, `,`, `?`, `#`;
  - characters with ASCII codes `00h`–`1Fh` (decimal codes `0`–`31`);
  - the `DEL` character with ASCII code `7Fh` (decimal code `127`);
  - a space, since in some cases significant sequences of spaces may be lost, especially when there are multiple spaces;
  - all invisible Unicode characters.

<details>
<summary>Examples of object keys that comply with the recommendations</summary>


- `Development/Projects.xls`
- `Finance/statement1.pdf`
- `Finance/taxdocument.pdf`
- `s3-dg.pdf`

Based on the `Development/` and `Finance/` prefixes, VK Object Storage will create directories in the bucket. Opening the `Development` directory, you will see the `Projects.xls` object in it; in the `Finance` directory you will find the `statement1.pdf` and `taxdocument.pdf` objects. The `s3-dg.pdf` name has no prefix, so this object will be placed at the root level of the bucket.
</details>

## Object metadata {params[number=1.4;position=prefix;anchor=s3-concepts-about-metadata]}

Each VK Object Storage object has *metadata*. These are key/value pairs describing the object properties. There are metadata assigned by the service (for example, the storage class or creation date) and custom metadata. Some service metadata is available to the user for management, in particular the object storage class.

You can set the object metadata during its upload. After the upload, the object metadata cannot be changed directly. The only way to do this is to [copy](../../instructions/objects/manage-object#s3-instructions-manage-object-copy) the object. When copying, you need to specify the object key as both the source and the target and set new metadata for the copy. This way you can change:

- custom metadata,
- user-managed system metadata, such as the storage class.

Service-managed metadata will be reset. For example, the object creation date will be reset.

## Limits {params[number=1.5;position=prefix;anchor=s3-concepts-about-limits]}


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 10%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Limit</th>
<th class="tableblock halign-left valign-top">Comment</th>
<th class="tableblock halign-left valign-top">Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of accounts</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of buckets</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of objects in a bucket</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">unlimited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Size of a single file</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">32 GB for a regular file, 320 TB for a multipart upload</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Size of a single bucket</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">unlimited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Rate limit: regular requests</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1000 requests/s</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">unlimited, maximum known value across all projects: 9000 requests/s</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Rate limit: listing requests</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">250 requests/s</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">unlimited, maximum known value across all projects: 500 requests/s</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Number of lifecycle rules</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>


## Storage tools {params[number=1.6;position=prefix;anchor=s3-concepts-about-tools]}

The following tools are available for working with the VK Object Storage object storage:

- [Management console](https://msk.cloud.vk.com/app/en) of VK Cloud.
- LINK_NOT_DEFINED(../../connect/s3-cli): AWS CLI, s3cmd CLI.
- LINK_NOT_DEFINED(../../connect/s3-file-managers): CyberDuck, WinSCP, Disk-O:, s3fs.
- LINK_NOT_DEFINED(../../connect/s3-sdk): SDKs for Java, .NET, JavaScript, Ruby, Python (Boto), PHP, Go, AWS tools for PowerShell, Mobile SDK for iOS and Android.
- [VK Object Storage API](../../api#s3-api).

## Storage classes {params[number=1.7;position=prefix;anchor=s3-concepts-about-storage-class]}

Storage classes differ in the purpose and [storage cost](https://cloud.vk.ru/pricelist) of data and are available for buckets, objects, and multipart uploads. VK Object Storage supports several storage classes:

- `Hotbox` — for storing and quickly serving a large number of files for high-load websites, applications, media services, online media, sites with user-generated content, and mobile applications. In the API it is designated as `STANDARD`.
- `Icebox` — for rarely used data: backups, logs, media content, scientific and statistical data, as well as working archives. In the API it is designated as `STANDARD_IA`.
- `BackupBucket` (for buckets only) — for [instance backups](../../../../storage/backups#cloud-backup) created both automatically and manually. Buckets of this class cannot be created or deleted by the user. After the backups are deleted, the BackupBucket bucket may remain empty. The object storage needs it for further work with backup plans in the project. In the API it is designated as `BACKUP`.

## Storage connection encryption {params[number=1.8;position=prefix;anchor=s3-concepts-about-connect]}

Connection to VK Object Storage is possible both with encryption (TLS 1.2 and TLS 1.3 protocols) and without it.

TLS 1.2 ciphers (`ssl_ciphers`):

- `ECDHE-ECDSA-AES128-GCM-SHA256`,
- `ECDHE-ECDSA-AES256-GCM-SHA384`,
- `ECDHE-RSA-AES128-GCM-SHA256`,
- `ECDHE-RSA-AES256-GCM-SHA384`,
- `ECDHE-ECDSA-CHACHA20-POLY1305`,
- `ECDHE-RSA-CHACHA20-POLY1305`.

TLS 1.3 ciphers (`ssl_conf_command Ciphersuites`):

- `TLS_AES_128_GCM_SHA256`,
- `TLS_AES_256_GCM_SHA384`,
- `TLS_CHACHA20_POLY1305_SHA256`.
