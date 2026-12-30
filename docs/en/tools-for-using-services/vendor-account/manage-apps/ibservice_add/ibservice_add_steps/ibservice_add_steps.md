# Procedure {params[number=1;position=prefix;anchor=ibservice_add_steps]}



<info>


This article was translated with the help of artificial intelligence.

</info>

To add an image-based application to the store:

1. [Create a service image and upload it to the store](../ib_image_create).

   The recommended method is using Packer.

   <err>

   

   Before the service is published in the store, the image will be published in the cloud platform (for details, see the section [Publishing a service image](../ibservice_upload/ibservice_upload_publish_image#ibservice_upload_publish_image)). Instances of the service for users of the cloud platform will be deployed from the public image. The image data will be publicly available.

   

   </err>
1. [Create](../ib_structure) the file structure of the service package.
1. [Prepare](../ibservice_configure) the files describing the service configuration (tariff plans, options).
1. [Prepare](../tf_manifest) the files describing the service infrastructure configuration.
1. [Upload and publish](../ibservice_upload) the service in the store.