# Working with ISO images {params[number=1;position=prefix;anchor=bare-metal-manage-image]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Uploading ISO images to Bare Metal allows you to:

- install your desired OS on your own;
- use utilities that run in the boot environment.

## Uploading an ISO image {params[number=1.1;position=prefix;anchor=bare-metal-image-upload]}

<tabs>
<tablist>
<tab>Personal account</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the management console of VK Cloud.
1. Navigate to the **Cloud Computing** → **Images** section.
1. Click **Create**.
1. Select **File** for the **Source** parameter.
1. In the **Select file** field, click the row; a file selection window will open.
1. Select the ISO image file.
1. Enter the image name.
1. Click **Create image**.
1. Wait for the image to finish uploading.

   To avoid an error, do not close the window until the upload is complete.

</tabpanel>
<tabpanel>



1. Make sure that the OpenStack client is [installed](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in the project.
1. Upload the ISO image:

   ```console
   openstack image create "<IMAGE_NAME>" \
     --file <PATH_TO_FILE> \
     --disk-format iso \
     --container-format bare \
     --property store=s3 \
     --private
   ```

   Here:

   - `<IMAGE_NAME>` — the name under which the image will be displayed in the image list.
   - `<PATH_TO_FILE>` — the full path to the ISO file on your device, including the file name. For example, for a file in the home directory: `~/ubuntu-24.04-live-server-amd64.iso` or `/home/<USER_NAME>/ubuntu-24.04-live-server-amd64.iso`.

   <details>
   <summary>Example command for uploading an ISO image</summary>


   Uploading the `ubuntu-24.04-live-server-amd64.iso` image from the current directory:

   ```console
   openstack image create "ubuntu-24.04-iso" \
     --file ubuntu-24.04-live-server-amd64.iso \
     --disk-format iso \
     --container-format bare \
     --property store=s3 \
     --private
   ```

   
   </details>

1. Wait for the image to finish uploading.

   If the command is successful, the terminal will display the parameters of the uploaded image.

1. Get the list of images:

   ```console
   openstack image list
   ```

1. Make sure that the uploaded image is in the list and has the `active` status.

   You can identify the uploaded image by the `id` from the output of the `openstack image create` command or by the name specified during the upload instead of `<IMAGE_NAME>`.

</tabpanel>
</tabs>