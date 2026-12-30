You can delete a CDN resource in two ways:

- [Through the CDN service interface](#cdn-delete-resource-cdn-interface).

- [Through the bucket interface](#cdn-delete-resource-cdn-interface) in the [VK Object Storage](/en/storage/s3) service. Use this if the CDN resource [was created trough the bucket interface](../create-resource#cdn-create-resource-bucket-ui).

## Deleting resource via CDN service interface {params[anchor=cdn-delete-resource-cdn-interface]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



This is a group operation: you can delete several CDN resources at once by setting the checkboxes.

To delete a CDN resource:



1. [Go to](https://cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) with the CDN resource you need.
1. Go to the **CDN → CDN resources** section.



1. Delete the resource in one of the following ways:

   - Set the checkbox for the required resource, then click **Delete** above the table.
   - Click ![ ](/en/assets/more-icon.svg "inline") for the required resource and select **Delete**.

1. Confirm the deletion.

</tabpanel>
</tabs>

## Deleting resource via bucket interface {params[anchor=cdn-delete-resource-bucket-interface]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) with the bucket you need.
1. Go to the **Cloud storage → Buckets** section.
1. Click the name of the bucket you need.
1. Go to the **CDN** tab.
1. Disable the **Use CDN for this bucket** option.

</tabpanel>
</tabs>
