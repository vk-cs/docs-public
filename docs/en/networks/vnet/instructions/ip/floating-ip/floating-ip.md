You can manage floating IP addresses: view, add and remove them from a project, as well as bind and unbind these IP addresses.

## Viewing a list of floating IP addresses {params[anchor=vnet-floating-ip-view]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the necessary IP address is located.
1. Go to **Virtual networks** → **Floating IP**.

   A list of floating IP addresses will be displayed (**External IP** column).

</tabpanel>
<tabpanel>



1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. Run the command:

   ```console
   openstack floating ip list
   ```

</tabpanel>
</tabs>

## Adding floating IP address to the project {params[anchor=vnet-floating-ip-add]}

<warn>



A floating IP address is randomly assigned from a shared pool.

</warn>

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the necessary IP address is located.
1. Go to **Virtual networks** → **Floating IP**.
1. Click the **Add IP to project** button.
1. (Optional) Add a description.
1. Click the **Add IP** button.

</tabpanel>
<tabpanel>



1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. Run the command:

   ```console
   openstack floating ip create ext-net
   ```

</tabpanel>
</tabs>

## Editing floating IP address description {params[anchor=vnet-floating-ip-edit]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the necessary IP address is located.
1. Go to **Virtual networks** → **Floating IP**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required floating IP address and select **Edit description**.
1. Set the description.
1. Click the **Save** button.

</tabpanel>
<tabpanel>



1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. [Get list of floating IP addresses](#vnet-floating-ip-view). Find in the list the ID of the floating IP address for which you want to edit the description.

1. Run the command:

   ```console
   openstack floating ip set <floating IP ID> --description "<new description>"
   ```

</tabpanel>
</tabs>

## Setting billing labels {params[anchor=vnet-floating-ip-labels]}


[Billing labels](/en/intro/billing/concepts/balance#billing-details-labels) are key/value pairs that help you analyze expenses by VK Cloud resources and split them into logical groups. The key provides the category by which you group expenses (for example, a project or environment), and the value provides for the indicator within this category. Labels are displayed in the [granular report](/en/intro/billing/concepts/balance#consumption-report) on resource consumption.

You can only set labels for existing resources. A resource can have more than one label.



<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. Select the project where the required IP address is located.
1. Go to **Virtual networks** → **IP addresses**.
1. Go to the **Floating IP** tab.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required floating IP address and select **Add billing labels**.
1. Assign a billing label to the floating IP address in one of the following ways:

   
   
   - Add a new label: specify the label key and value and click the ![ ](/en/assets/plus-icon.svg "inline") icon.
   - Use an existing label: enable the **Show created labels** option and select the labels you need.
   
   

1. Click the **Add** button.

   The added label will be displayed in the **Billing labels** column in the floating IP address row.

</tabpanel>
</tabs>

## Bindind a floating IP address {params[anchor=vnet-floating-ip-associate]}

<warn>


You can bind a floating IP address only to a port that is located in a subnet connected to a router with access to the same [external network](../../../concepts/net-types#external_net) to which the floating IP address belongs.

If the router has no access to an external network, you cannot bind the floating IP address.

</warn>

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the necessary IP address is located.
1. Go to **Virtual networks** → **Floating IP**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the floating IP address, for which the **Internal IP** column shows `Unbinded', and select **Bind IP**.

   <info>

   

   Unbound IP addresses also contain a link to the binding in the adjacent column.

   To bind a floating IP to another internal IP, first [unbind](#vnet-floating-ip-disassociate) it from the current one.

   

   </info>

1. From the drop-down list, select the OpenStack port with the internal IP address to which you are binding.
1. Click the **Confirm** button.

</tabpanel>
<tabpanel>



1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. [Get list of floating IP addresses](#vnet-floating-ip-view). Find in the list the ID of the floating IP address that you want to bind to the port.
1. Get the list of ports. Find in the list the port ID of the port to which you want to bind the floating IP address.
1. Run the command:

   ```console
   openstack floating ip set <floating IP address ID> --port <port ID>
   ```

</tabpanel>
</tabs>

## Unbinding floating IP address {params[anchor=vnet-floating-ip-disassociate]}

<warn>


Existing floating IP addresses are billed even if they are not assigned to any port. If the unbound floating IP address is no longer needed, [delete](#vnet-floating-ip-delete) it.

</warn>

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the necessary IP address is located.
1. Go to **Virtual networks** → **Floating IP**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the floating IP address that is bound to the internal IP and select **Unbind IP**.
1. Click the **Confirm** button.

</tabpanel>
<tabpanel>



1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. [Get list of floating IP addresses](#vnet-floating-ip-view). Find in the list the ID of the floating IP address that you want to unbind from the port.

1. Run the command:

   ```console
   openstack floating ip unset <floating IP address ID> --port
   ```

</tabpanel>
</tabs>

## Removing floating IP address from the project {params[anchor=vnet-floating-ip-delete]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the necessary IP address is located.
1. Go to **Virtual networks** → **Floating IP**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required floating IP address and select **Remove IP from the project**. To remove multiple IPs at once, select them using the checkboxes and click **Remove IP from project**.
1. Click the **Confirm** button.

</tabpanel>
<tabpanel>



1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. [Get list of floating IP addresses](#vnet-floating-ip-view). Find in the list the ID of the floating IP address that you want to remove from the project.

1. Execute the command:

   ```console
   openstack floating ip delete <floating IP address ID>
   ```

</tabpanel>
</tabs>
