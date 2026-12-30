# The x-amz-content-sha256 error when working with AWS CLI v2 {params[number=1;position=prefix;anchor=s3-error-x-amz-content-sha256]}



<info>


This article was translated with the help of artificial intelligence.

</info>

When working with object storage, the message `x-amz-content-sha256 must be UNSIGNED-PAYLOAD` appears.

This may be caused by the use of AWS CLI version 2.

### Solution {params[anchor=s3-error-x-amz-content-sha256-resolve]}

Add the `--no-sign-request` flag to your command or configure your AWS CLI profile to use signature version 2 (SigV2).