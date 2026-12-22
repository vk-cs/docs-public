# Cannot delete a bucket {params[number=1;position=prefix;anchor=s3-bucket-delete-problem]}



<info>


This article was translated with the help of artificial intelligence.

</info>

A bucket cannot be deleted via the management console or AWS CLI.

This problem may occur if the bucket contains objects.


<warn>


A bucket with the `Backup` storage class cannot be deleted, but objects stored in the bucket can be [deleted via the Cloud Backup service](../../../backups/instructions/manage-backup-copy#backup-copy-delete).

</warn>

### Solution {params[anchor=s3-bucket-delete-problem-resolve]}

1. [Make sure](../../instructions/objects/object-lock#s3-instructions-object-lock) that the object deletion lock is disabled.
1. [Delete all objects](../../instructions/objects/manage-object#s3-instructions-manage-object-delete) from the bucket.
1. [Delete incomplete multipart uploads](../../instructions/objects/manage-object#s3-instructions-manage-object-parts-delete) from the bucket, if any.
1. [Delete](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete) the bucket.