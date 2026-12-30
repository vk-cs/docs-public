# Cannot upload a VM image {params[number=1;position=prefix;anchor=iaas-image-loading-problem]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Problems with uploading a virtual machine image may occur due to the following reasons:

- the uploaded file is too large;
- the file format is not compatible with VK Cloud;
- the limit on the total volume of images has been exhausted.

### Solution {params[anchor=iaas-image-loading-problem-decision]}

1. Make sure the uploaded file format is RAW. If your image is in a different format, [convert it](../../../../computing/iaas/how-to-guides/packer#iaas-packer-convert-image).
1. Make sure the size of the uploaded file does not exceed 500 GB. If you need to upload a larger image, use the [instruction](../../../../storage/s3/how-to-guides/load-large-image#s3-load-large-image).
1. Try to [upload the image](../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-import) using OpenStack CLI.
1. If the problem persists, contact [technical support](/en/contacts).

<info>


The limit on the total volume of uploaded images is 2 TB. To increase the limit, contact [technical support](/en/contacts).

</info>