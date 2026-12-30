# Error when integrating with VK Object Storage {params[number=1;position=prefix;anchor=s3-error-tier-is-alredy-in-use]}



<info>


This article was translated with the help of artificial intelligence.

</info>

When integrating with VK Object Storage storage, MinIO displays the message `Tier is already in use`.

This means that a configuration for the remote S3 storage (remote tier) already exists.

### Solution {params[anchor=s3-error-tier-is-alredy-in-use-resolve]}

Delete the existing configuration in MinIO before creating a new one.