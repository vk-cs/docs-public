## Viewing list of groups {params[anchor=origin_group_list]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to the **CDN → Source groups** section.

A list of origin groups will be displayed.

</tabpanel>
</tabs>

## Creating group {params[anchor=cdn-manage-origin-groups-add-group]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to the **CDN → Source groups** section.
1. Click ![ ](/en/assets/plus-icon.svg "inline") **Create source group**.
1. Enter the origin group name.
1. [Add](#cdn-manage-origin-groups-add-origin) one or several origins to group.
1. (Optional) [Edit](#cdn-manage-origin-groups-add-origin) the list of origins in the group.
1. Make sure, that DNS records are configured for the domains of all added sources (including disabled ones).

   <warn>

   

   If VK Cloud cannot check the availability of these domains using a DNS query, the origin group will not be created.

   

   </warn>




1. Enable the **Use next origin from the list on 4XX and 5XX response codes from the origin** to manage the order of origins that CDN servers request content from.

   When the option is enabled, CDN servers turn to the next origin in the list if the current origin is unavailable. If all origins are unavailable, CDN servers return the response of the last origin in the list when requesting content. Read more about origins selection in the [Origin groups](/en/networks/cdn/concepts/origin-groups) section.

   The option is available if there is more than one origin is set up in the origin group.







1. Click **Create group**.

</tabpanel>
</tabs>

## Adding origin to group {params[anchor=cdn-manage-origin-groups-add-origin]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to the **CDN → Source groups** section.
1. Open the group editing page by one of the following ways:

   - Click the name of the group you need.
   - Click ![ ](/en/assets/more-icon.svg "inline") for the required group and select **Group settings**.



1. Click ![plus-icon](/en/assets/plus-icon.svg "inline") **Add source**.
1. Specify the origin URL in the **Address** fileld. CDN servers will access to the origin by that URL. There are some requirements:

   - The URL may only contain Latin letters, numbers, and special characters `.`, `-`.
   - The URL must not contain a protocol scheme `http://` or `https://`. It is added automatically as `http(s)://`. The **Source interaction protocol** option determines protocol when [creating](../create-resource) or editing a CDN resource.
   - Only Fully Qualified Domain Name (FQDN) is allowed in the URL.
   - The maximum length of the entire URL is 255 characters. The maximum length of a subdomain is 63 characters.

   <details>
   <summary>Examples</summary>


   - `example.org`
   - `images.example.com`
   
   </details>

1. Specify the type of origin in the **Source type** parameter. It can be active or reserve.

   This option affects the order in which origins are selected when CDN servers request content. By default, content is requested from active origins only. Reserve origins are used if active are not available. Read more about origin selection in the [Origin groups](/en/networks/cdn/concepts/origin-groups) section.

   The first added origin will always be active. Add other origins to select their type.

1. Click **Add source**.

1. (Optional) Add other origins.

1. (Optional) Enable or disable origins you need. You cannot disable an `Active` origin if it is the only origin of its type in the group. A disabled origin will not be used when CDN servers request content.

1. (Optional) To change the settings of an origin click ![pencil-icon](/en/assets/pencil-icon.svg "inline") to the right of the origin type.

1. (Optional) To remove an origin click ![trash-icon](/en/assets/trash-icon.svg "inline") to the right of the origin type. You cannot remove an `Active` origin if it is the only enabled origin in the group.

1. Make sure that DNS records are configured for the domains of all added origins (including disabled ones).

   <warn>

   

   If VK Cloud cannot verify the domain's availability through a DNS query, the origin group is not created.

   

   </warn>











1. Enable the **Use next origin from the list on 4XX and 5XX response codes from the origin** to manage the order of origins that CDN servers request content from.

   When the option is enabled, CDN servers turn to the next origin in the list if the current origin is unavailable. If all origins are unavailable, CDN servers return the response of the last origin in the list when requesting content. Read more about origins selection in the [Origin groups](/en/networks/cdn/concepts/origin-groups) section.

   The option is available if there is more than one origin is set up in the origin group.

</tabpanel>
</tabs>

## Editing origins in group {params[anchor=cdn-manage-origin-groups-edit-origin]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to the **CDN → Source groups** section.
1. Open the group editing page by one of the following ways:

   - Click the name of the group you need.
   - Click ![ ](/en/assets/more-icon.svg "inline") for the required group and select **Group settings**.

1. (Optional) Use the toggle to the right from the origin to enable or disable it. You cannot disable `Active` origin if it is the only enabled origin in the group. The disabled origin will not answer requests of CDN servers.

1. (Optional) Edit the URL of the origin:

   1. Click ![pencil-icon](/en/assets/pencil-icon.svg "inline") to the right from the origin.

   
   
   
   
   1. Edit the **Address** field. CDN servers will access the origin by the URL. There are some requirements:
   
      - The URL may only contain Latin letters, numbers, and special characters `.`, `-`.
      - The URL must not contain a protocol scheme `http://` or `https://`. It is added automatically as `http(s)://`. The **Source interaction protocol** option determines protocol when [creating](../create-resource) or editing a CDN resource.
      - Only Fully Qualified Domain Name (FQDN) is allowed in the URL.
      - The maximum length of the entire URL is 255 characters. The maximum length of a subdomain is 63 characters.
   
      <details>
      <summary>Examples</summary>

   
      - `example.org`
      - `images.example.com`
      
      </details>
   
   
   
   
   
   
   

   1. Click **Save changes**.

1. (Optional) Edit the origin type:

   1. Click ![pencil-icon](./assets/pencil-icon.svg "inline") to the right from the origin.
   1. Change the origin type in the **Source type** parameter. You cannot change the origin type if it is the only enabled `Active` origin in the group.
   1. Click **Save changes**.

1. (Optional) Remove the origin. Click ![trash-icon](./assets/trash-icon.svg "inline") to the right from the origin. You cannot remove the origin type if it is the only enabled `Active` origin in the group.

1. Click **Save changes**.

</tabpanel>
</tabs>

## Editing group {params[anchor=cdn-manage-origin-groups-edit-group]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to the **CDN → Source groups** section.
1. Open the group editing page by one of the following ways:

   - Click the name of the group you need.
   - Click ![ ](/en/assets/more-icon.svg "inline") for the required group and select **Group settings**.

1. (Optional) Edit the group name.
1. (Optional) [Add](#cdn-manage-origin-groups-add-origin) one or more origins.
1. (Optional) [Edit](#cdn-manage-origin-groups-edit-origin) origins in the group.
1. Make sure, that DNS records are configured for the domains of all added sources (including disabled ones).

   <warn>

   

   If VK Cloud cannot check the availability of these domains using a DNS query, the origin group will not be created.

   

   </warn>




1. Enable the **Use next origin from the list on 4XX and 5XX response codes from the origin** to manage the order of origins that CDN servers request content from.

   When the option is enabled, CDN servers turn to the next origin in the list if the current origin is unavailable. If all origins are unavailable, CDN servers return the response of the last origin in the list when requesting content. Read more about origins selection in the [Origin groups](/en/networks/cdn/concepts/origin-groups) section.

   The option is available if there is more than one origin is set up in the origin group.







1. Click **Create group**.

</tabpanel>
</tabs>

## Deleting group {params[anchor=cdn-manage-origin-groups-delete]}

<warn>



You cannot delete the origin group if CDN servers use it. To delete such group, firstly link another origin group with the CDN servers or [delete CDN servers](../delete-resource).

</warn>

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



This is a group operation: you can delete several groups at once by setting the checkboxes.

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to the **CDN → Source groups** section.
1. Delete the orgin group with one of the following ways:

   - Set the checkbox for the required group, then click **Delete** above the table.
   - Click ![ ](/en/assets/more-icon.svg "inline") for the required group and select **Delete group**.
1. Confirm the deletion.

</tabpanel>
</tabs>
