# Accounts and access keys {params[number=1;position=prefix;anchor=s3-concepts-account-and-keys]}



<info>


This article was translated with the help of artificial intelligence.

</info>

VK Object Storage uses two types of keys independent of each other to access buckets and objects:

- [Access keys tied to the VK Object Storage account](#s3-concepts-account-and-keys-access-keys). They provide access to all account buckets.
- [Access keys tied to a bucket](#s3-concepts-account-and-keys-bucket-access-keys). They provide access to one bucket or a subset of objects in that bucket.

## VK Object Storage account and its access keys {params[number=1.1;position=prefix;anchor=s3-concepts-account-and-keys-access-keys]}

In the VK Cloud management console, access keys are not used to work with the VK Object Storage service. However, if you want to work with buckets and objects via [CLI](../../../connect/s3-cli#s3-connect-cli), [API](../../../api#s3-api) or [file managers](../../../connect/s3-file-managers#s3-connect-file-managers), you need to [create](../../../instructions/access-management/access-keys#s3-instructions-access-keys-new-account-access-key) a VK Object Storage account and access keys tied to it in the project.

You can create multiple VK Object Storage accounts. Their number in a single project is limited by [limits](../../../concepts/about#s3-concepts-about-limits). An access key is created automatically along with the account. An account access key is a pair consisting of a public key identifier (Access Key ID) and a secret key (Secret Key). The secret key is available only when the pair is created; it cannot be recovered later, but you can [create](../../../instructions/access-management/access-keys#s3-instructions-access-keys-existing-account-access-key) a new access key. Up to two keys can be tied to one account.

Managing VK Object Storage accounts and their tied keys is available only in the VK Cloud management console.

## Bucket access keys {params[number=1.2;position=prefix;anchor=s3-concepts-account-and-keys-bucket-access-keys]}

Bucket access keys are tied to a specific bucket, not to an account. They grant the user the right to work with objects only in that bucket or in one of its directories, but do not provide access to other buckets and objects in the project.

A bucket access key is a pair consisting of a public key identifier (Access Key ID) and a secret key (Secret Key). The secret key is available only when the pair is created; it cannot be recovered later, but you can [create](../../../instructions/access-management/bucket-keys#s3-instructions-bucket-keys-add) a new access key.

When adding an access key to a bucket, you can specify [a prefix to the object name](../../../concepts/about#s3-concepts-about-object-key) as a parameter, which VK Object Storage interprets as a directory name in the bucket. Such a key is called a prefix access key. A prefix key provides access only to objects in the bucket directory specified by the prefix. A key created without a prefix provides access to all objects in the bucket.

The following limitations apply when working with prefix access keys:

- The user will only get access to the objects in their bucket and to buckets whose path starts with that user's prefix.
- The secret key (Secret Key) is available only at creation. Save it: it cannot be retrieved again.
- A user created with prefix access keys can be linked to only one bucket.
- A user can have only one pair of prefix access keys.

To simplify the use of prefix access keys, it is recommended to give users names related to the prefix they are granted access by. For example: `username = user/folder1/file1`, `prefix = folder1/file1`.
